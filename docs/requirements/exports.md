# 機能要件:exports

### 3.7 エクスポート(exports)

CSV の共通形式:UTF-8(BOM 付き)、改行 CRLF、RFC 4180 のクォート、日時は JST の `YYYY/MM/DD HH:MM:SS`。

#### FR-060 エクスポート画面・権限・記録(exports / Must)

- **AC-060-1** Given ダウンロード権限のある作成者 / When `/exports/forms/{form_id}` を開く / Then 3 種類の CSV のダウンロードボタンが表示される
- **AC-060-2** Given 権限のない作成者 / When エクスポート画面または CSV を開く / Then 403 を返す。存在しないフォームは 404 を返す
- **AC-060-3** Given CSV のダウンロード / When 完了する / Then ユーザー ID、メールアドレス、フォーム ID、種類、オプション、件数、日時、状態がエクスポート記録に保存される
- **AC-060-4** Given responses・events・forms のいずれかが応答しない / When CSV を要求する / Then 最初のデータ取得の時点で失敗した場合は 503 で「時間をおいて再度お試しください」を表示する。出力の途中で失敗した場合は接続を中断し、エクスポート記録を `failed` にする
- **AC-060-5** Given セル値が `=`・`+`・`-`・`@`・タブ・CR で始まる / When CSV に出力する / Then 先頭に `'` を付ける(CSV インジェクション対策)

#### FR-061 回答CSV(exports / Must)

- **AC-061-1** Given 送信済みの回答 / When 回答CSV をダウンロードする / Then 1 行目は見出し、以降は送信日時の昇順で 1 回答 1 行になる(FR-046 の `status=submitted&order=submitted_at` で取得し、並べ替えずにそのまま出力する)。列は `回答セッションID`・`状態`・`送信日時`・`版番号`(回答した公開版の `version_no`)と、各質問の列である
- **AC-061-2** Given 質問の列 / When 出力する / Then 最新の公開版の質問順に並び、最新版にない質問はその後ろに、最後に登場した版の順に並ぶ。見出しは質問タイトルで、同じタイトルが複数あるときは `タイトル (質問キー)` にする。説明ブロックは列にしない
- **AC-061-3** Given 値の出力 / When 質問形式ごとに出力する / Then 5.5 の「CSV での表現」のとおりになる(グリッドは行ごとの列 `タイトル [行ラベル]`、チェックボックスは選択肢の順に `, ` で連結など)。ラベルはその回答の版のものを使う
- **AC-061-4** Given 表示条件を満たさず回答していない質問 / When 出力する / Then 空欄になる

#### FR-062 未送信の回答セッションを含む回答CSV(exports / Should)

- **AC-062-1** Given `include_unsubmitted=true` / When 回答CSV をダウンロードする / Then 送信済みの行に続けて、未送信の回答セッションの下書き回答が開始時刻順に出力され(FR-046 の `status=in_progress&order=started_at`)、`状態` は「未送信」、`送信日時` は空欄になる

#### FR-063 行動ログCSV(exports / Must)

- **AC-063-1** Given イベント / When 行動ログCSV をダウンロードする / Then 1 イベント 1 行で、AC-053-1 の順に出力する。列は `回答セッションID`・`イベントID`・`発生元`・`種別`・`ページ読み込みID`・`連番`・`セクションID`・`セクションタイトル`・`質問キー`・`質問タイトル`・`クライアント時刻`・`記録時刻`・`サーバー受信時刻`・`詳細`(JSON)になる。`ページ読み込みID` は `page_load_id`、`連番` は `seq`(ページ読み込みごとの連番)、`クライアント時刻` は `client_ts`、`記録時刻` は `occurred_at`、`サーバー受信時刻` は `received_at` を出す。サーバーイベントでは `ページ読み込みID`・`連番`・`クライアント時刻` を空欄にする
- **AC-063-2** Given 版によってタイトルが違う質問 / When 出力する / Then そのイベントの版のタイトルとキーを使う

#### FR-064 セッション要約CSV(exports / Must)
各列の値は次のとおり求める(responses は FR-046 の回答セッション、events は FR-054 のセッション要約)。

| 列 | 求め方 |
|---|---|
| `版番号` | responses の `version_id` に対応する `version_no` |
| `開始日時` | responses の `started_at` |
| `最終操作日時` | responses の `last_activity_at` と events の `last_event_at` のうち新しい方(記録停止は `last_activity_at` のみ) |
| `所要秒数` | `status=submitted` なら `submitted_at` − `started_at`、それ以外は `最終操作日時` − `started_at`(秒、切り捨て) |
| `状態` | `logging_opted_out` が真なら「記録停止」、そうでなく `status=submitted` なら「送信済み」、それ以外は「未送信」 |
| `最後に表示したセクション` | events の `last_section_id` のセクションのタイトル(回答した公開版のもの) |
| `最後に操作した質問キー`・`最後に操作した質問タイトル` | events の `last_item_id` の質問のキーとタイトル(同上) |
| `イベント数`・`画面非表示回数` | events の `event_count`・`hidden_count` |
| `事前入力あり` | responses の `prefilled_item_ids` が空でなければ「あり」、空なら「なし」 |
| `端末種別` | responses の `device_type` |


- **AC-064-1** Given 回答セッション / When セッション要約CSV をダウンロードする / Then 1 回答セッション 1 行で、列は `回答セッションID`・`版番号`・`開始日時`・`最終操作日時`・`所要秒数`・`状態`・`最後に表示したセクション`・`最後に操作した質問キー`・`最後に操作した質問タイトル`・`イベント数`・`画面非表示回数`・`事前入力あり`・`端末種別` になる
- **AC-064-2** Given 状態の異なる回答セッション / When 出力する / Then 各列が上表の求め方どおりになる。記録停止の回答セッションは events 由来の列を空欄にする
- **AC-064-3** Given プレビューの回答セッション / When 出力する / Then 含まれない

### 6.2 要件ごとに先に書くテスト(抜粋)

| AC | テスト名 | 種類 | 検証の要点 |
|---|---|---|---|

| AC-060-1 | `test_export_page_for_permitted_user` | I | forms の権限 API を respx でモック |
| AC-060-2 | `test_export_forbidden_and_not_found` | I | — |
| AC-060-3 | `test_export_log_recorded` | I | — |
| AC-060-4 | `test_export_upstream_unavailable` | I | 最初の取得での失敗と途中での失敗 |
| AC-060-5 | `test_csv_injection_is_escaped` | U | — |
| AC-061-1 | `test_responses_csv_rows_and_fixed_columns` | I | BOM・CRLF・JST |
| AC-061-2 | `test_question_columns_across_versions` | U | 削除・並べ替え・タイトル重複 |
| AC-061-3 | `test_value_formatting_per_type` | U | 5.5 の表を網羅 |
| AC-061-4 | `test_hidden_question_is_blank` | U | — |
| AC-062-1 | `test_include_unsubmitted_rows` | I | — |
| AC-063-1 | `test_events_csv_columns` | I | サーバーイベントで `ページ読み込みID`・`連番`・`クライアント時刻` が空欄になること |
| AC-063-2 | `test_events_csv_uses_version_titles` | U | — |
| AC-064-1 | `test_sessions_csv_columns` | I | — |
| AC-064-2 | `test_sessions_csv_column_rules` | U | FR-064 の表の行ごと |
| AC-064-3 | `test_sessions_csv_excludes_preview` | I | — |
