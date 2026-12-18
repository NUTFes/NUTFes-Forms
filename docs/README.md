# NUTFes-Forms 仕様書

| 項目 | 内容 |
|---|---|
| 文書バージョン | 1.0(2026-12-17 に G1「仕様確定」として指示役が承認) |
| 作成日 | 2026-12-11 |
| 対象リポジトリ | https://github.com/NUTFes/NUTFes-Forms.git(モノレポ) |
| 読者 | 開発者本人、指示役、Claude Code(実装・AI レビュー用セッション) |

この文書と、次の表にあるファイル(`docs/` 配下の文書、9.1 の `.claude/skills/implement-task/SKILL.md`、`CLAUDE.md` の 12 章)をまとめて「仕様書」と呼ぶ(`docs/prompts/` と `docs/archive/` は含まない)。仕様書は、人間と AI エージェント(Claude Code)の両方が読んで作業する前提で書いている。

- 【仮定】と書かれた箇所は、情報不足のため仮に決めた内容である。13章の未決事項で人間が確定するまでは、この仮定に従って作業してよい
- 仕様書と、実装・`CLAUDE.md` の記録(決定事項・判明した前提・未解決事項・仕様との差分)が食い違う場合は仕様書を正とし、食い違いを `CLAUDE.md` に記録して人間に確認する(12章)
- API とメッセージの詳細スキーマは `contracts/` 配下の OpenAPI / JSON Schema を正とする。仕様書はその要約と設計意図を示す
- 仕様書で「開発方針 1〜10」「【プロジェクト情報】」と書いたものは、仕様書作成の依頼文 `docs/prompts/spec-request.md` の同名の節を指す

## 章・節とファイルの対応

本文中の「5.3」「12章」などの番号は、次のファイルにある同じ番号の見出しを指す。

| 章・節 | 内容 | ファイル |
|---|---|---|
| 1 章 | 概要(目的・対象ユーザー・成功指標・スコープ・用語) | [overview.md](overview.md) |
| 2 章 | 工程ごとの役割分担 | [process.md](process.md) |
| 3.1・3.2 | 機能要件の記述ルールと一覧 | [requirements/README.md](requirements/README.md) |
| 3.3〜3.7 | サービスごとの機能要件と AC | [requirements/](requirements/)`<サービス>.md` |
| 4 章 | 非機能要件 | [requirements/non-functional.md](requirements/non-functional.md) |
| 5.1・5.2・5.9・5.10 | サービス構成、サービス間の連携、横断の方針、リポジトリ構成と技術選定 | [design/architecture.md](design/architecture.md) |
| 5.3 | API 契約 | [design/api.md](design/api.md) |
| 5.4 | データモデル | [design/data-model.md](design/data-model.md) |
| 5.5・5.7 | フォーム定義、時間帯・属性による切り替え | [design/form-definition.md](design/form-definition.md) |
| 5.6・5.8 | 回答セッションID、ログインと権限管理 | [design/session-and-auth.md](design/session-and-auth.md) |
| 6.1〜6.3 | テストの種類、6.2 の共通の説明と E2E シナリオ、品質基準 | [testing.md](testing.md) |
| 6.2 のサービスごとの表 | 要件ごとに先に書くテスト | 各 [requirements/](requirements/)`<サービス>.md` の末尾 |
| 7 章 | CI/CD パイプライン | [design/ci-cd.md](design/ci-cd.md) |
| 8 章 | レビュープロセス | [process.md](process.md) |
| 9.1 | タスクの作業手順と完了条件 | [`.claude/skills/implement-task/SKILL.md`](../.claude/skills/implement-task/SKILL.md) |
| 9.2 | スケジュール | [process.md](process.md) |
| 9.3 | タスク一覧 | [tasks.md](tasks.md) |
| 10 章・13.2 | 運用、ホスティング先の候補比較 | [operations.md](operations.md) |
| 11 章 | 人間の関与ポイント(ゲート) | [process.md](process.md) |
| 12 章 | エージェントのガードレール | [`CLAUDE.md`](../CLAUDE.md) |
| 13.1 | 未決事項 | [open-questions.md](open-questions.md) |

初版の作成時に行った自己レビューの記録は [archive/spec-v1-self-review.md](archive/spec-v1-self-review.md) に移した(仕様の内容ではない)。

## 読む順番

- **人が全体を知りたいとき**:[overview.md](overview.md) → [process.md](process.md) → 必要な要件・設計
- **Claude Code がタスクを実装するとき**:9.1 の手順 1(`.claude/skills/implement-task/SKILL.md`)のとおりに読む
