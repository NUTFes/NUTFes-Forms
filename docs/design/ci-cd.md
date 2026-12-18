# 設計:CI/CD

## 7. CI/CD パイプライン

### 7.1 トリガー

| イベント | 実行するワークフロー |
|---|---|
| PR の作成・更新・Draft 解除(`opened`・`synchronize`・`reopened`・`ready_for_review`) | `pr-meta.yml`(PR メタ検査)と `ci.yml`(対象は 7.3) |
| PR のラベルの付け外し(`labeled`・`unlabeled`) | `pr-meta.yml` のみ(ラベルで結果が変わるのは PR メタ検査だけのため) |
| main へのマージ(push) | `ci.yml`(対象は 7.3)→ 成功したら `cd.yml`(イメージ公開 → ステージング → 本番は承認待ち) |
| 手動(workflow_dispatch) | `ci.yml` のサービス指定実行、`rollback.yml`(サービスと版を指定) |
| 毎週月曜(schedule) | `ci.yml` の全サービス実行(依存の脆弱性の検出)。Dependabot は `dependabot.yml` の設定で別に動く |

### 7.2 ステージと品質ゲート

| # | ステージ | 内容 | 合格条件 |
|---|---|---|---|
| 1 | 変更検出 | dorny/paths-filter で対象サービスを決める(7.3) | — |
| 2 | PR メタ検査 | `pr-meta.yml` で `scripts/` の検査スクリプトを実行する(必須チェック `pr-meta`) | (a) PR タイトルと全コミットメッセージが接頭辞(`feat:`・`fix:`・`doc:`・`test:`・`refactor:`・`ci:`・`chore:`・`perf:`・`build:`・`style:`・`revert:`)で始まる (b) 変更行数(テストを含み、マイグレーション・`uv.lock`・同梱ライブラリ・生成した JSON Schema を除く)が 700 行以下、超える場合は指示役が付けた `size-exception` ラベルがある (c) 変更が 1 つの範囲に閉じている。範囲は `services/` の各サービス、`libs/`、`contracts/`、リポジトリ共通(それ以外のすべて)の 8 つ。ただし、`e2e/tests/` へのテストの追加と、`libs/form_definition` から生成した `contracts/schemas/form-definition.v1.json` は、どの範囲の PR に含めてもよい。閉じない場合は `cross-service` ラベルがある(9.3 で「`cross-service` が必要」と書いたタスクは、指示役が PR 作成時に付ける) (d) テスト関数の削除・`skip` の追加がない、ある場合は `test-change-approved` ラベルがある (e) サービス境界の違反がない(他サービスのコードの import、他サービスの DB 名・テーブル名の参照、`DATABASES` が 2 つ以上) (f) `ai-reviewed` ラベルがある(Draft PR では検査しない) |
| 3 | インストール | `uv sync --frozen` | `uv.lock` と一致してインストールできる |
| 4 | Lint | `ruff check`、`ruff format --check`、Biome、`|safe`・`mark_safe` の検出 | エラー 0 件 |
| 5 | 型チェック | mypy | エラー 0 件 |
| 6 | テスト | pytest(単体・結合)。PostgreSQL 17 をサービスコンテナで起動 | 全テスト成功、6.3 のカバレッジ基準 |
| 7 | 契約テスト | OpenAPI・JSON Schema の構文検査、`contracts/examples/` の検証、各サービスの契約テスト、生成した定義スキーマとの一致 | 全テスト成功 |
| 8 | セキュリティ | pip-audit、gitleaks、本番設定での `manage.py check --deploy` | High 以上の脆弱性 0 件、秘密情報の検出 0 件、警告 0 件 |
| 9 | ビルド | サービスごとの `docker build`(PR ではビルドのみ) | ビルド成功 |
| 10 | E2E | `deploy/compose.e2e.yaml` で起動し、E-01〜E-09 を実行 | 全シナリオ成功(失敗時はスクリーンショットとトレースを成果物に保存) |
| 11 | 集約 | `ci.yml` の `ci-passed` ジョブが 3〜10 の結果をまとめる(スキップは成功扱い) | ブランチ保護の必須チェックは `ci-passed` と `pr-meta` の 2 つにする |
| 12 | イメージ公開 | main のみ。変更のあったサービスのイメージを `ghcr.io/nutfes/nutfes-forms-{service}:{コミットSHA}` で公開 | 公開成功 |
| 13 | ステージング反映 | 自動。`migrate` → `docker compose up -d --no-deps <サービス>` → スモークテスト(全 `healthz`・`readyz` と、ステージングに用意したスモークテスト用フォームへの回答・送信。Google ログインを伴う E-01 は自動化できないため含めない) | スモークテスト成功。失敗したら直前のイメージに自動で戻す |
| 14 | 本番反映 | **指示役の承認制**(GitHub Environment `production` の必須承認者)。手順は 13 と同じ | スモークテスト成功(本番では `healthz`・`readyz` のみ) |
| 15 | ロールバック | `rollback.yml` でサービスとコミット SHA を指定して戻す | 13 と同じ確認 |

### 7.3 変更のあったサービスだけを対象にする方法

PR メタ検査(ステージ 2)は、変更したパスに関係なく常に実行する。

| 変更したパス | サービスごとのステージ(3〜9・12〜14) | E2E(10) |
|---|---|---|
| `services/<サービス>/**` | そのサービス | 実行する |
| `libs/**` | `libs` 自体のテストと、すべてのサービス | 実行する |
| `contracts/openapi/<サービス>.yaml`・`contracts/schemas/**` | 契約の提供サービスと、`contracts/consumers.yml` に書いた利用サービス(+ 契約ジョブ) | 実行する |
| `deploy/**` | なし(本番構成の変更は 13・14 で全サービスを再起動) | 実行する |
| `e2e/**` | なし | 実行する |
| `.github/**`・`scripts/**` | すべてのサービス | 実行する |
| `docs/**`・`CLAUDE.md`・`README.md`・`.claude/**` のみ | なし | 実行しない |

- サービスごとの CI は再利用可能ワークフロー `_service-ci.yml`(入力:サービス名)にまとめ、`ci.yml` が対象サービスの数だけ matrix で呼ぶ。手動実行で任意のサービスだけを動かせる
- サービスごとに同時実行制御(`concurrency: deploy-<環境>-<サービス>`)を付け、デプロイを独立させる

### 7.4 ブランチ・マージのルール

- `main` は保護する。直接 push・force push を禁止し、PR からのみ変更する
- マージ条件:`ci-passed` と `pr-meta` が成功、指示役の承認(CODEOWNERS で全パスを指示役に割り当てる)、承認後の push で承認を取り消す設定
- マージ方式は squash のみ。squash 後のコミットメッセージは PR タイトルになるため、PR タイトルにも接頭辞を付ける
- ブランチ名は `<接頭辞>/<タスクID>-<短い英語の説明>`(例:`feat/T-014-auth-oidc-login`)。タスクに属さない PR は `<接頭辞>/<短い英語の説明>`(例:`doc/split-docs`)
- マージは開発者本人が行う(【仮定】Q-20)。Claude Code はマージしない

### 7.5 デプロイの実行方式

- 【仮定】団体または大学のサーバー上に GitHub Actions のセルフホストランナーを置き、デプロイジョブだけをそこで実行する。ランナーからは外向きの通信だけで済み、サーバーへの SSH を公開しなくてよい(Q-08)
- リポジトリが公開の場合に備え、セルフホストランナーには `deploy` ラベルを付けて main への push と手動実行のジョブだけが使い、PR のジョブは GitHub のホストランナーで実行する。フォークからの PR のワークフロー実行は承認制にする
- ステージングは同じサーバー上の別の compose プロジェクト(別の DB・別のサブドメイン)とする(【仮定】Q-07)
- 本番反映の凍結期間は NFR-063 のとおり
