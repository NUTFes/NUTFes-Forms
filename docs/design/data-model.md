# 設計:データモデル

### 5.4 データモデル

主キーは特記がなければ UUID。日時はすべて UTC の `timestamptz`。

#### auth(`auth_db`)

| エンティティ | 主な項目 | 備考 |
|---|---|---|
| User | `id`、`email`(小文字、一意)、`google_sub`(一意、初回ログインで設定)、`display_name`、`system_role`(`system_admin`・`creator`)、`is_active`、`created_at`、`last_login_at`、`created_by` | 許可リストを兼ねる |

#### forms(`forms_db`)

| エンティティ | 主な項目 | 関係・備考 |
|---|---|---|
| Form | `id`、`slug`(英数字 10 文字、一意)、`title`(一覧表示用にドラフトから複製)、`status`(`active`・`archived`)、`accepting_responses`、`open_at`、`close_at`、`created_by`、`created_at`、`updated_at` | — |
| FormDraft | `form_id`(主キー)、`definition`(JSONB)、`revision`、`updated_at`、`updated_by` | Form と 1 対 1 |
| FormVersion | `id`、`form_id`、`version_no`、`definition`(JSONB)、`published_at`、`published_by` | Form と 1 対多。(`form_id`, `version_no`) は一意。更新しない |
| FormMember | `form_id`、`user_id`、`email`、`role`(`owner`・`editor`)、`added_at` | Form と 1 対多。(`form_id`, `user_id`) は一意。`user_id` は auth の User.id(外部キーにはしない) |
| OutboxMessage | `id`(= メッセージの `message_id`)、`type`、`payload`(JSONB。メッセージの `data`)、`destination`、`session_id`(null 可。配信順の制御に使う)、`request_id`(null 可)、`status`(`pending`・`delivered`・`failed`)、`attempts`、`next_attempt_at`、`created_at`、`delivered_at` | 5.2 |

#### responses(`responses_db`)

| エンティティ | 主な項目 | 関係・備考 |
|---|---|---|
| FormEntryCache | `slug`(主キー)、`form_id`、`payload`(入口 API の応答)、`fetched_at` | forms の入口 API の複製(読み取り用)。AC-031-3 の有効期間を過ぎたら再取得、取得失敗時は古くても使う |
| FormSnapshot | `version_id`(主キー)、`form_id`、`version_no`、`definition`(JSONB)、`fetched_at` | forms の公開版の複製。公開版は不変なので再取得しない |
| Session | `id`(= 回答セッションID)、`form_id`、`slug`、`version_id`(FormSnapshot、プレビューは null)、`preview_definition`(プレビューのみ)、`status`(`in_progress`・`submitted`)、`is_preview`、`started_at`、`last_activity_at`、`submitted_at`、`current_section_id`、`section_history`(表示したセクション ID の配列)、`draft_answers`(JSONB)、`prefilled_item_ids`、`logging_opted_out`、`opted_out_at`、`user_agent`(512 文字まで)、`device_type`、`shuffle_seed` | インデックス:(`form_id`, `started_at`)、(`form_id`, `status`, `submitted_at`) |
| Response | `session_id`(主キー、Session と 1 対 1)、`form_id`、`version_id`、`answers`(JSONB)、`submitted_at` | 送信時に作成 |
| UploadedFile | `id`、`session_id`、`item_id`、`original_name`、`content_type`、`size`、`sha256`、`storage_path`、`created_at`、`deleted_at` | Session と 1 対多 |
| ProcessedMessage | `message_id`(主キー)、`type`、`processed_at` | 受信メッセージの重複除去 |
| RateLimitBucket | `key`(IP アドレスの HMAC)、`window_start`(分単位)、`count` | (`key`, `window_start`) は一意。5 分より古い行は削除する(5.9) |
| OutboxMessage | forms と同じ | 5.2 |

プレビュー用の回答セッションは `Session` に `is_preview=true` で保存する(別の Cookie で保持する。5.6)。

端末種別(`device_type`)の判定規則(User-Agent を上から順に調べ、最初に当てはまったもの):

| 順 | 条件 | 値 |
|---|---|---|
| 1 | `iPad` を含む、`Android` を含み `Mobile` を含まない、または `Tablet` を含む | `tablet` |
| 2 | `iPhone`・`iPod`・`Android`・`Mobile` のいずれかを含む | `mobile` |
| 3 | `Windows`・`Macintosh`・`X11`・`CrOS` のいずれかを含む | `desktop` |
| 4 | 上記以外 | `unknown` |

iPadOS 13 以降の Safari は PC と同じ User-Agent を送るため `desktop` になる(既知の制約。判定のためのライブラリは使わない)。

#### events(`events_db`)

| エンティティ | 主な項目 | 関係・備考 |
|---|---|---|
| Event | `id`(bigserial)、`event_id`(UUID、一意)、`session_id`、`form_id`、`version_id`、`source`(`client`・`server`)、`type`、`page_load_id`・`seq`(クライアントのみ)、`section_id`、`item_id`、`payload`(JSONB)、`client_ts`、`occurred_at`(クライアントは受信時刻、サーバーはメッセージの `occurred_at`)、`received_at` | インデックス:(`form_id`, `session_id`, `occurred_at`, `id`)。サーバーイベントの `event_id` は `message_id` |
| OptedOutSession | `session_id`(主キー)、`form_id`、`opted_out_at` | FR-052 |
| ProcessedMessage | `message_id`(主キー)、`type`、`processed_at` | イベントとして保存しないメッセージ(`form.deleted` など)の重複除去 |

イベントの種類:

| type | 発生元 | 発生するとき | payload |
|---|---|---|---|
| `page_view` | client | セクションを表示した | `section_index` |
| `question_focus` | client | 質問の入力要素にフォーカスした | — |
| `question_blur` | client | 質問からフォーカスが外れた | `duration_ms` |
| `answer_change` | client | 回答を変えた | 選択肢系:`option_ids`(「その他」は `other`)/ 均等目盛・評価:`value` / グリッド:`row_id`、`column_ids` / 記述式・段落:`length` / 日付・時刻・ファイル:`filled`(真偽値) |
| `visibility_change` | client | タブ切り替え・アプリ切り替え | `state`(`hidden`・`visible`) |
| `page_hide` | client | ページを離れた | — |
| `session_started` | server | `session.started` | メッセージの `data` |
| `section_navigated` | server | `section.navigated` | 同上 |
| `validation_failed` | server | `validation.failed` | 同上 |
| `response_submitted` | server | `response.submitted` | 同上 |

セッション要約(FR-054)の項目定義:

| 項目 | 定義 |
|---|---|
| `first_event_at`・`last_event_at` | その回答セッションのイベントの `occurred_at` の最小・最大(クライアントイベントは受信時刻のため、まとめ送信・再送の分だけ遅れうる) |
| `event_count` | イベント数 |
| `last_section_id` | サーバーイベントだけで決める。`occurred_at` が最も新しい `section_navigated` の `to_section_id`。なければ `session_started` の `first_section_id`(サーバーイベントは responses の時刻で記録され、送信順も守られるため、クライアントイベントの到着の遅れに影響されない) |
| `last_item_id` | クライアントイベントの `question_focus` と `answer_change` のうち、(`client_ts`, `seq`) が最大のものの `item_id`。なければ null(同じ端末の時計で比べるため、到着順の乱れに影響されない) |
| `hidden_count` | `state=hidden` の `visibility_change` の数 |
| `submitted` | `response_submitted` があるか |

#### exports(`exports_db`)

| エンティティ | 主な項目 | 備考 |
|---|---|---|
| ExportLog | `id`、`user_id`、`user_email`、`form_id`、`kind`(`responses`・`events`・`sessions`)、`options`(JSONB)、`status`(`started`・`completed`・`failed`)、`row_count`、`requested_at`、`completed_at` | FR-060。フォームを削除しても残す |
