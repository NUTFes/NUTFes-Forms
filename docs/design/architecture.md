# 設計:サービス構成と横断方針

## 5. 設計(マイクロサービス)

### 5.1 サービス一覧

| サービス | 責務 | 外部公開パス | 担当要件 | 所有データ |
|---|---|---|---|---|
| `auth`(認証) | 作成者の Google ログイン、許可リスト、JWT の発行と公開鍵の提供 | `/auth/` | FR-001〜004、FR-006 | `auth_db` |
| `forms`(フォーム管理) | フォーム作成画面、フォーム定義(ドラフト・公開版)、受付状態、フォームごとの権限 | `/manage/` | FR-010〜025 | `forms_db` |
| `responses`(回答受付) | 回答画面、回答セッション、回答、アップロードファイル、サーバーイベントの発行 | `/f/`、`/uploads/` | FR-030〜049 | `responses_db`、アップロード用ボリューム |
| `events`(行動ログ) | 行動ログの受付・保存・提供、セッション要約の計算 | `/events/` | FR-050〜055 | `events_db` |
| `exports`(エクスポート) | CSV の生成とダウンロード、エクスポート記録 | `/exports/` | FR-060〜064 | `exports_db` |

共通ライブラリ(サービスではない。各サービスのイメージに同梱する):

| ライブラリ | 内容 | 制約 |
|---|---|---|
| `libs/nutfes_common` | JSON ログ、リクエスト ID、エラー応答の形式、内部 HTTP クライアント、サービストークン検証、JWT 検証ミドルウェア(FR-005)、セキュリティヘッダーのミドルウェア(NFR-013)、Slack 通知用ログハンドラー | DB にアクセスしない。業務ロジックを置かない |
| `libs/form_definition` | フォーム定義の Pydantic モデル、構造検証、公開時検証、JSON Schema の出力(FR-013〜019 の検証部分) | DB にアクセスしない。定義の「形」だけを扱い、表示条件の評価(5.7)は responses に置く |

**分割の理由**(G2 で承認を受ける。承認後 `docs/adr/0001-service-boundaries.md` に記録する)

- 負荷の性質で分ける:回答受付(responses)と行動ログ(events)は本番中に負荷が集中し、作成(forms)・エクスポート(exports)はほぼ負荷がない。events が落ちても回答は止めない(NFR-062)
- 個人情報の性質で分ける:行動ログは記録停止・削除の扱いが回答と異なるため、所有者を分ける
- auth を分けるのは、forms・responses・exports の 3 サービスが作成者の認証を必要とするため
- ファイルは回答の一部として responses が持つ。別サービスにするほどの量がない(4.1)

### 5.2 サービス間の連携

```mermaid
flowchart LR
  RB[回答者のブラウザ] -->|HTTPS| PX[リバースプロキシ Caddy]
  CB[作成者のブラウザ] -->|HTTPS| PX
  PX --> AUTH[auth]
  PX --> FORMS[forms]
  PX --> RESP[responses]
  PX --> EVT[events]
  PX --> EXP[exports]
  AUTH -->|OIDC| GG[Google]
  FORMS -->|同期 ユーザー照会| AUTH
  RESP -->|同期 入口・公開版・下書き・権限| FORMS
  EXP -->|同期 公開版・権限| FORMS
  EXP -->|同期 回答セッション| RESP
  EXP -->|同期 イベント・要約| EVT
  RESP -.->|非同期 Outbox: session.started ほか| EVT
  FORMS -.->|非同期 Outbox: form.deleted| RESP
  FORMS -.->|非同期 Outbox: form.deleted| EVT
```

- 実線は同期 API(HTTP/JSON)、点線は非同期メッセージ。回答者のブラウザから events へのクライアントイベントは、プロキシ経由の `POST /events/v1/batches` で送る
- forms・responses・exports は、auth の JWKS(公開鍵)を同期 API で取得して JWT を検証する(図では省略)。auth 自身は公開鍵を設定で持つ(FR-005)
- 同期 API は「読み取り」と「権限確認」に限る。他サービスの状態を変える連携は、すべて非同期メッセージで行う
- サービスは他サービスの DB に接続しない。DB ユーザーは自サービスの DB にしか権限を持たない(5.10)

**非同期メッセージの方式(Outbox)**

メッセージブローカーは導入しない。送り手は、状態の変更と同じトランザクションで自 DB の `OutboxMessage` に書き、ワーカー(同じイメージで `python manage.py run_outbox_worker` を動かす別コンテナ)が受け手の `POST /internal/{service}/v1/messages`(`{service}` は受け手) に送る。

- メッセージの `message_id` は `OutboxMessage.id` とする。配信は at-least-once で、受け手は `message_id` で重複を除く(冪等)
- 再送の間隔と `failed` にする条件は AC-042-3 のとおり。`failed` になったら ERROR ログを出す(Slack に通知される)
- 同じ受け手・同じ `session_id` のメッセージは作成順に送る。先に作られたメッセージが `pending` のまま再送待ちなら、後のメッセージは待つ。`failed` になったメッセージは順序の制御から外し、後のメッセージは送る(events は `occurred_at` で前後関係を復元できる)

メッセージの共通形式:

```json
{
  "message_id": "UUID",
  "type": "session.started",
  "producer": "responses",
  "occurred_at": "2027-09-18T01:23:45.678Z",
  "request_id": "メッセージを作ったリクエストの X-Request-ID(なければ null)",
  "data": {}
}
```

| type | 送り手 | 受け手 | data |
|---|---|---|---|
| `session.started` | responses | events | `session_id`、`form_id`、`version_id`、`started_at`、`first_section_id`(最初に表示したセクション)、`device_type`、`prefilled_item_ids` |
| `section.navigated` | responses | events | `session_id`、`form_id`、`version_id`、`from_section_id`、`to_section_id`、`direction`(`next`・`back`・`error`。`error` は送信時のエラーで前のセクションに移したとき(AC-036-7)) |
| `validation.failed` | responses | events | `session_id`、`form_id`、`version_id`、`section_id`、`action`(`next`・`submit`)、`errors`(`item_id` と `code` の配列) |
| `response.submitted` | responses | events | `session_id`、`form_id`、`version_id`、`submitted_at` |
| `session.logging_opted_out` | responses | events | `session_id`、`form_id` |
| `form.deleted` | forms | responses、events | `form_id` |

**回答の流れ**

```mermaid
sequenceDiagram
  participant B as 回答者のブラウザ
  participant R as responses
  participant F as forms
  participant E as events
  B->>R: GET /f/{slug}
  R->>F: GET /internal/forms/v1/entries/{slug}(入口キャッシュが古いとき。AC-031-3)
  R->>F: GET 公開版(スナップショットがなければ)
  R->>R: 回答セッション作成 + Outbox(session.started)
  R-->>B: 最初のセクション + ログトークン
  B->>E: POST /events/v1/batches(page_view など)
  B->>R: POST /f/{slug}(次へ)
  R->>R: 検証・下書き保存・遷移先決定 + Outbox(section.navigated)
  R-->>B: 303 → 次のセクション
  B->>R: POST /f/{slug}(送信)
  R->>R: 回答保存 + Outbox(response.submitted)
  R-->>B: 303 → 完了画面
  R--)E: Outbox ワーカーがメッセージを配信
```

### 5.9 サービス横断の方針

| 項目 | 方針 |
|---|---|
| ログ | 標準出力に JSON 1 行で出す。項目:`ts`、`level`、`service`、`logger`、`msg`、`request_id`、`method`、`path`(クエリ文字列を除く)、`status`、`duration_ms`、`user_id`(作成者)、`session_id`(回答者)。回答内容・事前入力の値・ファイル名・トークン・Cookie・メールアドレスは出さない(NFR-033) |
| リクエスト ID | Caddy が `X-Request-ID` を付ける(既にあれば引き継ぐ)。各サービスはログに出し、内部 API 呼び出しにも付ける。Outbox のメッセージにも `request_id` として記録する(5.2) |
| 回数制限 | クライアントの IP アドレスは、Caddy が付ける `X-Forwarded-For` の最後の値を使う(Caddy は受け取った値の末尾に接続元の IP を加えるため、最後の値は偽装できない)。カウンターは responses の DB の `RateLimitBucket` に、「秘密鍵と日付から作った鍵による IP アドレスの HMAC-SHA256」をキーとして 1 分単位で数える(gunicorn のワーカー間で共有するため)。5 分より古い行は削除する |
| ヘルスチェック | 各公開パス直下の `healthz`(例:`/f/healthz`。プロセスの生存のみ、外部公開)と `/internal/{service}/readyz`(DB 接続を確認、内部のみ)。responses だけは、これに加えて `/f/readyz`(responses の DB への接続を確認、外部公開。本文は `ok` だけで、失敗時は 503)を置き、外部監視と NFR-060 の停止時間の計測に使う。docker compose の healthcheck には `healthz` を使う。デプロイ後の確認(7.2 のステージ 13・14)と前日までの確認(10.1)では、全サービスの `healthz`・`/internal/{service}/readyz` と `/f/readyz` を確かめる |
| 監視・通知 | 外部の死活監視(【仮定】UptimeRobot 無料プラン、5 分間隔。Q-11)が各 `healthz` と `/f/readyz` を監視し Slack に通知する。ERROR 以上のログは `libs/nutfes_common` のハンドラーが Slack の Webhook に送る(同じメッセージは 1 分に 1 件まで) |
| 内部 HTTP クライアント | httpx を使う。タイムアウトは接続 1 秒・読み取り 3 秒(exports の一覧取得は 10 秒)。GET は接続エラーと 5xx のときに 2 回まで再試行する(0.2 秒・0.5 秒後)。状態を変える連携は Outbox で行い、同期 POST はしない |
| 設定 | すべて環境変数で渡す。サービスごとの一覧を `services/<サービス>/README.md` と `deploy/.env.example` に書く |
| マイグレーション | 後方互換を保つ(列の追加 → コードの切り替え → 不要な列の削除を別リリースに分ける)。デプロイ時はアプリの切り替え前に `migrate` を実行する |
| 時刻 | サーバーは NTP で同期する。DB は UTC、表示は JST(NFR-071) |
| 静的ファイル | 各サービスが WhiteNoise で各公開パス直下の `static/`(例:`/f/static/`)から配信する。外部 CDN は使わない |

### 5.10 リポジトリ構成と技術選定

```
/
├─ CLAUDE.md                     # エージェントのガードレールと作業記録(12章)
├─ .claude/skills/               # 作業手順の Skill(タスクの実装、AI レビュー)
├─ docs/
│  ├─ README.md                  # 仕様書の目次(章・節とファイルの対応)
│  ├─ overview.md・process.md・tasks.md・testing.md・operations.md・open-questions.md
│  ├─ requirements/              # 機能要件(サービスごと)・非機能要件
│  ├─ design/                    # 設計(5章・7章)
│  ├─ archive/                   # 仕様ではない過去の記録
│  ├─ adr/                       # 設計判断の記録
│  ├─ runbook.md                 # 運用手順書(T-068)
│  └─ prompts/                   # 仕様書作成の依頼文
├─ contracts/
│  ├─ openapi/                   # auth.yaml, forms.yaml, responses.yaml, events.yaml, exports.yaml
│  ├─ schemas/                   # form-definition.v1.json, messages/*.json, events/*.json
│  └─ consumers.yml              # 契約ごとの利用者(CI の対象選択に使う)
├─ libs/
│  ├─ nutfes_common/
│  └─ form_definition/
├─ services/
│  ├─ auth/                      # Django プロジェクト。pyproject.toml・uv.lock・Dockerfile・tests/ を持つ
│  ├─ forms/
│  ├─ responses/
│  ├─ events/
│  └─ exports/
├─ e2e/                          # Playwright による E2E テスト
├─ loadtest/                     # Locust のシナリオ
├─ deploy/                       # compose.yaml, compose.e2e.yaml, Caddyfile, DB 初期化, バックアップスクリプト
├─ scripts/                      # CI 用の検査スクリプト
└─ .github/                      # workflows, PR テンプレート, CODEOWNERS, dependabot.yml
```

- サービスは独立した Python パッケージで、他サービスのコードを import しない。`libs/` はパス依存として参照する
- PostgreSQL は 1 つのインスタンスにサービスごとの DB(`auth_db` など)と DB ユーザーを作り、各 DB ユーザーには自分の DB の権限だけを与える(`deploy/db/init.sql`)
- 各サービスの設定で `DATABASES` は `default` の 1 つだけとし、他サービスの DB 名を参照しない(CI の境界検査で確認する。7.2)

#### 技術選定

| 領域 | 採用 |
|---|---|
| 言語・FW | Python 3.12、Django 5.2 LTS |
| DB | PostgreSQL 17 |
| 画面 | Django テンプレート。作成画面は htmx 2 と SortableJS 1.15(同梱)。回答画面は JavaScript なしで動き、`logger.js`(素の JavaScript、ES2020)だけを読み込む |
| パッケージ管理 | uv(サービスごとの `uv.lock`) |
| アプリサーバー | gunicorn |
| リバースプロキシ | Caddy 2(HTTPS 証明書の自動取得) |
| 実行環境 | Docker、docker compose |
| CI/CD | GitHub Actions、GitHub Container Registry |

#### 承認済みの依存ライブラリ

ここにないライブラリ・イメージ・GitHub Action を追加するときは、PR を出す前に指示役の承認が必要(12.1)。

| 種別 | ライブラリ |
|---|---|
| 実行時(Python) | Django、psycopg[binary]、gunicorn、whitenoise、httpx、pydantic、PyJWT[crypto](cryptography を含む)、Authlib、filetype、jsonschema(events のイベント検証とメッセージの検証)、google-re2(検証ルールの正規表現) |
| 開発・テスト(Python) | pytest、pytest-django、pytest-cov、factory-boy、respx、openapi-core、ruff、mypy、django-stubs、diff-cover、pytest-playwright、axe-playwright-python、locust、pip-audit |
| フロントエンド(同梱ファイル) | htmx、SortableJS |
| JavaScript の Lint | Biome(単体バイナリ。Node.js は導入しない) |
| コンテナイメージ | python:3.12-slim、postgres:17、caddy:2、ghcr.io/navikt/mock-oauth2-server(E2E のみ) |
| GitHub Actions | actions/checkout、actions/upload-artifact、astral-sh/setup-uv、dorny/paths-filter、docker/setup-buildx-action、docker/login-action、docker/build-push-action、gitleaks/gitleaks-action |
| サーバー上のツール | Docker、docker compose、PostgreSQL 17 のクライアント(`pg_dump`・`pg_restore`)、age(バックアップの暗号化)、GitHub Actions のセルフホストランナー |
