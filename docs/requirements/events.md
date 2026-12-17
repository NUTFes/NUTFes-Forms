# 機能要件:events

### 3.6 行動ログ(events)

#### FR-050 クライアントイベント受付 API(events / Must)

- **AC-050-1** Given 有効なログトークンと 1〜100 件の正しいイベント / When `POST /events/v1/batches` を送る / Then 202 で `accepted` と `duplicates` を返し、トークンの `form_id`・`version_id`・`session_id` と受信時刻を付けて保存する
- **AC-050-2** Given 保存済みの `event_id` を含むバッチ / When 送る / Then そのイベントは保存せず `duplicates` に数える
- **AC-050-3** Given トークンがない、署名が不正、期限切れ / When 送る / Then 401 を返す
- **AC-050-4** Given 101 件以上のイベント、または 64KB を超える本文 / When 送る / Then 413 を返す
- **AC-050-5** Given 未知の `type` やスキーマに合わないイベントを含む / When 送る / Then 400 を返し、バッチ全体を保存しない
- **AC-050-6** Given 記録停止済みの回答セッション / When 送る / Then 202(`accepted=0`)を返し、保存しない
- **AC-050-7** Given 回答セッションの保存済みイベントが 2,000 件 / When さらに送る / Then 429 を返す

#### FR-051 メッセージ受付(events / Must)

- **AC-051-1** Given サービストークン(responses または forms)と 5.2 の形式のメッセージ / When `POST /internal/events/v1/messages` を送る / Then 202 を返す。responses からのイベント系メッセージは `source=server` のイベントとして保存する
- **AC-051-2** Given 処理済みの `message_id` / When もう一度送る / Then 202 を返し、二重に保存しない
- **AC-051-3** Given 未知の `type` / When 送る / Then 400 を返す。Given トークンなし / Then 401 を返す

#### FR-052 記録停止時のイベント削除(events / Must)

- **AC-052-1** Given `session.logging_opted_out` / When 受け取る / Then その回答セッションのイベントをすべて削除し、記録停止済みとして記録する(以後のクライアントイベントは AC-050-6 のとおり保存しない)

#### FR-053 イベント取得 API(events / Must)

- **AC-053-1** Given サービストークン(exports) / When `GET /internal/events/v1/forms/{form_id}/events` を呼ぶ / Then そのフォームのイベントを(回答セッションID、`occurred_at`、内部連番)の順に最大 `limit`(既定 2,000、上限 5,000)件と `next_cursor` を返す
- **AC-053-2** Given `next_cursor` / When 次のページを呼ぶ / Then 重複も欠落もなく続きを返す

#### FR-054 セッション要約 API(events / Must)
要約項目の定義と、「最後」を決める順序は 5.4 の events の表のとおり。

- **AC-054-1** Given イベントのある回答セッション / When `GET /internal/events/v1/forms/{form_id}/session-summaries` を呼ぶ / Then 回答セッションごとに、最初と最後のイベント時刻、イベント数、最後に表示したセクション ID、最後に操作した質問 ID、画面非表示の回数、送信済みかどうかを返す
- **AC-054-2** Given 質問を操作しないまま離脱した回答セッション / When 呼ぶ / Then 最後に操作した質問 ID は null になる

#### FR-055 フォーム削除時のイベント削除(events / Must)

- **AC-055-1** Given `form.deleted` / When 受け取る / Then そのフォームのイベントと記録停止の記録を削除し、202 を返す

### 6.2 要件ごとに先に書くテスト(抜粋)

#### events・exports

| AC | テスト名 | 種類 | 検証の要点 |
|---|---|---|---|
| AC-050-1 | `test_batch_accepted_with_token_claims` | I・C | 本文の `form_id` を偽っても無視されること |
| AC-050-2 | `test_batch_deduplicates_event_ids` | I | — |
| AC-050-3 | `test_batch_rejects_missing_invalid_or_expired_token` | I | — |
| AC-050-4 | `test_batch_size_limits` | I | 100・101 件、64KB 境界 |
| AC-050-5 | `test_batch_rejects_invalid_event_schema` | I | — |
| AC-050-6 | `test_batch_dropped_for_opted_out_session` | I | — |
| AC-050-7 | `test_batch_session_cap` | I | — |
| AC-051-1 | `test_messages_stored_as_server_events` | I・C | 5.2 の全種類をパラメーター化 |
| AC-051-2 | `test_messages_are_idempotent` | I | — |
| AC-051-3 | `test_messages_reject_unknown_type_or_missing_token` | I | — |
| AC-052-1 | `test_opt_out_deletes_events` | I | — |
| AC-053-1 | `test_events_api_order_and_limit` | I・C | — |
| AC-053-2 | `test_events_api_cursor_is_stable` | I | — |
| AC-054-1 | `test_session_summary_fields` | U・I | 5.4 の定義ごとに U |
| AC-054-2 | `test_session_summary_without_question` | U | — |
| AC-055-1 | `test_form_deleted_purges_events` | I | — |
