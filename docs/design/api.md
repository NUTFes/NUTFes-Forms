# 設計:API 契約

### 5.3 API 契約

#### 共通ルール

- 契約の正本:`contracts/openapi/<サービス>.yaml`(OpenAPI 3.1)、`contracts/schemas/messages/*.json`、`contracts/schemas/events/*.json`、`contracts/schemas/form-definition.v1.json`(JSON Schema 2020-12)
- 内部 API のパスは `/internal/{service}/v1/...` とし、互換性のない変更をするときは `v2` を追加する
- JSON API のエラーは次の形式で返す。HTML 画面のエラーは日本語のエラーページを返す

```json
{"error": {"code": "invalid_request", "message": "日本語の説明", "details": []}}
```

| HTTP | code | 用途 |
|---|---|---|
| 400 | `invalid_request` | 入力の形式・値が不正 |
| 401 | `unauthorized` | トークンがない・不正・期限切れ |
| 403 | `forbidden` | 権限がない |
| 404 | `not_found` | 対象がない |
| 409 | `conflict` | 楽観ロックの不一致 |
| 413 | `payload_too_large` | 件数・サイズの上限超過 |
| 422 | `unprocessable` | 公開時検証など、業務ルール違反 |
| 429 | `too_many_requests` | 回数制限 |
| 503 | `upstream_unavailable` | 依存サービスが応答しない |

- 一覧 API はカーソル方式。`cursor` は不透明な文字列で、応答の `next_cursor` が null なら終わり
- 真偽値のクエリパラメーターは `true`・`false` で書く。それ以外の値は 400
- 認証が JWT の行は、表のエラー欄に書いたもののほかに、共通で、未ログインなら `/auth/login?next={元のパス}` への 302、権限がなければ 403、URL の `{form_id}` などの対象がなければ 404 を返す(FR-005、NFR-021)
- 認証の種類:**JWT** は `nf_session` Cookie(5.8)、**サービストークン** は `Authorization: Bearer <token>`(5.8)、**ログトークン** は本文の `token`(5.6)、**CSRF** は Django の CSRF トークン

#### auth

| メソッド | パス | 認証 | 入力 | 成功時 | エラー |
|---|---|---|---|---|---|
| GET | `/auth/login` | なし | `next` | ログイン画面 | — |
| GET | `/auth/google/start` | なし | `next` | 302 Google へ | — |
| GET | `/auth/google/callback` | なし | `code`、`state` | 302 `next` + `nf_session` | 400 state 不一致 / 403 許可リスト外・無効・メール未確認・`sub` 不一致 / 502 Google との通信失敗 |
| GET | `/auth/logout` | JWT | — | ログアウトの確認画面 | — |
| POST | `/auth/logout` | JWT + CSRF | — | 302 `/auth/login` | — |
| GET | `/auth/users` | JWT(system_admin) | — | 許可リスト画面 | 403 |
| POST | `/auth/users` | JWT(system_admin)+ CSRF | `email`、`system_role` | 302 一覧 | 400 / 403 |
| POST | `/auth/users/{user_id}/deactivate`、`/activate` | JWT(system_admin)+ CSRF | — | 302 一覧 | 400 自分自身 / 403 / 404 |
| GET | `/auth/.well-known/jwks.json` | なし | — | JWKS | — |
| GET | `/internal/auth/v1/users/lookup` | サービストークン(forms) | `email` | `user_id`、`email`、`display_name`、`is_active` | 401 / 404 |

#### forms

| メソッド | パス | 認証 | 入力 | 成功時 | エラー |
|---|---|---|---|---|---|
| GET | `/manage/` | JWT | `archived` | フォーム一覧 | — |
| POST | `/manage/forms` | JWT + CSRF | — | 302 作成画面 | — |
| GET | `/manage/forms/{form_id}/edit` | JWT(can_edit) | — | 作成画面 | 403 / 404 |
| POST | `/manage/forms/{form_id}/draft/{op}` | JWT(can_edit)+ CSRF | 操作ごとの項目 + `revision` | 200 部分 HTML(htmx) | 400 部分 HTML / 403 / 409 |
| POST | `/manage/forms/{form_id}/publish` | JWT(can_edit)+ CSRF | — | 302 作成画面 | 422 エラー一覧 |
| POST | `/manage/forms/{form_id}/status` | JWT(can_edit)+ CSRF | `accepting_responses`、`open_at`、`close_at` | 302 | 400 |
| GET・POST | `/manage/forms/{form_id}/prefill` | JWT(can_edit)(POST は + CSRF) | 質問ごとの値 | 事前入力リンク | — |
| GET・POST | `/manage/forms/{form_id}/members`、`/members/{user_id}/remove` | JWT(owner)+ CSRF | `email` | 302 | 400 / 403 |
| POST | `/manage/forms/{form_id}/archive`、`/unarchive` | JWT(owner)+ CSRF | — | 302 一覧 | 403 |
| POST | `/manage/forms/{form_id}/delete` | JWT(owner)+ CSRF | `confirm_slug` | 302 一覧 | 400 / 403 |
| GET | `/internal/forms/v1/entries/{slug}` | サービストークン(responses) | — | AC-025-1 の項目 | 401 / 404 |
| GET | `/internal/forms/v1/forms/{form_id}/versions` | サービストークン(exports) | — | `slug`、`title`、公開版の一覧 | 401 / 404 |
| GET | `/internal/forms/v1/forms/{form_id}/versions/{version_id}` | サービストークン(responses・exports) | — | `version_id`、`version_no`、`published_at`、`definition` | 401 / 404 |
| GET | `/internal/forms/v1/forms/{form_id}/draft` | サービストークン(responses) | — | `revision`、`definition` | 401 / 404 |
| GET | `/internal/forms/v1/forms/{form_id}/permissions` | サービストークン(responses・exports) | `user_id`、`role` | `can_edit`、`can_export` | 401 / 404 |

権限の表記はフォームごとの役割を示す(システム管理者は 5.8 の権限表のとおり)。

ドラフト編集の `{op}`:`add-section`、`update-section`、`delete-section`、`move-section`、`add-item`、`update-item`、`duplicate-item`、`delete-item`、`move-item`、`update-item-config`、`update-condition`、`update-validation`、`update-settings`。成功時は変更した部分の HTML と新しい `revision` を返す。

#### responses

| メソッド | パス | 認証 | 入力 | 成功時 | エラー |
|---|---|---|---|---|---|
| GET | `/f/{slug}` | Cookie(任意) | `p.{key}`、`new` | 現在のセクション、または受付終了画面 | 400 / 404 / 429 / 503 |
| POST | `/f/{slug}` | CSRF | `section_id`、`action`(`next`・`back`・`submit`)、回答(5.5)、ファイル | 303 `/f/{slug}` または `/f/{slug}/done` | 422 エラー付きで再表示 |
| GET | `/f/{slug}/done` | Cookie | — | 完了画面 | 302 `/f/{slug}` |
| GET | `/f/{slug}/logging` | Cookie | — | 行動ログの説明画面 | — |
| POST | `/f/{slug}/logging/opt-out` | CSRF | — | 303 `/f/{slug}` | — |
| GET・POST | `/f/{slug}/preview` | JWT(can_edit)(POST は + CSRF) | `new`(GET)、回答(POST) | プレビュー画面 | 400 / 403 |
| GET | `/f/{slug}/preview/done` | JWT(can_edit)+ Cookie | — | プレビューの完了画面(AC-045-2) | 302 `/f/{slug}/preview` / 403 |
| GET | `/uploads/{file_id}` | JWT(can_export) | — | ファイル(attachment) | 403 / 404 |
| GET | `/internal/responses/v1/forms/{form_id}/sessions` | サービストークン(exports) | `status`(`all`・`submitted`・`in_progress`)、`order`(`started_at`・`submitted_at`)、`cursor`、`limit` | `items`、`next_cursor` | 400 / 401 |
| POST | `/internal/responses/v1/messages` | サービストークン(forms) | メッセージ(5.2) | 202 | 400 / 401 |

`sessions` の各要素:`session_id`、`form_id`、`version_id`、`status`(`in_progress`・`submitted`)、`logging_opted_out`、`started_at`、`last_activity_at`、`submitted_at`、`device_type`、`prefilled_item_ids`、`answers`(送信済みは回答、進行中は下書き回答。`item_id` → 回答値の正規形)。

#### events

| メソッド | パス | 認証 | 入力 | 成功時 | エラー |
|---|---|---|---|---|---|
| POST | `/events/v1/batches` | ログトークン | `token`、`events`(1〜100 件) | 202 `accepted`、`duplicates` | 400 / 401 / 413 / 429 |
| POST | `/internal/events/v1/messages` | サービストークン(responses・forms) | メッセージ(5.2) | 202 | 400 / 401 |
| GET | `/internal/events/v1/forms/{form_id}/events` | サービストークン(exports) | `cursor`、`limit` | `items`、`next_cursor` | 401 |
| GET | `/internal/events/v1/forms/{form_id}/session-summaries` | サービストークン(exports) | `cursor`、`limit` | `items`、`next_cursor` | 401 |

クライアントイベントの形式(`events` の各要素):`event_id`(UUID、クライアントで生成)、`page_load_id`(UUID、ページの読み込みごとにクライアントで生成)、`seq`(`page_load_id` ごとに 1 から連続する整数)、`type`、`client_ts`(ISO 8601、ミリ秒)、`section_id`、`item_id`(任意)、`payload`(種類ごとの JSON Schema に従う)。

#### exports

| メソッド | パス | 認証 | 入力 | 成功時 | エラー |
|---|---|---|---|---|---|
| GET | `/exports/forms/{form_id}` | JWT(can_export) | — | ダウンロード画面 | 403 / 404 |
| GET | `/exports/forms/{form_id}/responses.csv` | JWT(can_export) | `include_unsubmitted` | CSV(attachment) | 400 / 403 / 404 / 503 |
| GET | `/exports/forms/{form_id}/events.csv` | JWT(can_export) | — | CSV(attachment) | 403 / 404 / 503 |
| GET | `/exports/forms/{form_id}/sessions.csv` | JWT(can_export) | — | CSV(attachment) | 403 / 404 / 503 |

CSV のファイル名は `{slug}_{kind}_{YYYYMMDD-HHMMSS}.csv`(`kind` は `responses`・`events`・`sessions`。`slug` は forms の公開版一覧 API から取得する)。
