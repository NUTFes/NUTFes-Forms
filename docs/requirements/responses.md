# 機能要件:responses

### 3.5 回答受付(responses)

#### FR-030 回答セッションの開始(responses / Must)
回答セッションの扱いは 5.6 のとおり。回答セッションの作成時に、User-Agent を 512 文字に切り詰めて保存し、5.4 の規則で端末種別を判定する。

- **AC-030-1** Given 公開版があり受付中のフォームで、有効な回答セッションの Cookie がない / When `GET /f/{slug}` を開く / Then 回答セッション(状態 `in_progress`、最新の公開版、開始時刻 = 現在時刻)が作られ、署名付き Cookie が設定され、最初に表示するセクションが 200 で表示され、`session.started` メッセージが Outbox に積まれる
- **AC-030-2** Given 存在しない、または公開版のないスラッグ / When 開く / Then 404 を返す
- **AC-030-3** Given forms の入口 API がタイムアウトまたは 5xx を返し、そのスラッグの入口キャッシュがある / When 開く / Then キャッシュを使って回答セッションを作る。Given キャッシュもない / Then 503 で「一時的に利用できません」を表示する
- **AC-030-4** Given 公開版の定義がスナップショットとして保存済み / When 同じ版で別の回答セッションを作る / Then forms の公開版 API を呼ばない
- **AC-030-5** Given 進行中の回答セッションの Cookie / When `?new=true` 付きで開く / Then 新しい回答セッションが作られ、元の回答セッションは変わらない
- **AC-030-6** Given 改ざんされた Cookie / When 開く / Then Cookie がないものとして扱い、新しい回答セッションを作る
- **AC-030-7** Given 同じ IP アドレスから 1 分間に 60 回回答セッションを作成済み / When 61 回目を開く / Then 429 を返す(数え方は 5.9 の「回数制限」)
- **AC-030-8** Given 5.4 の端末種別の規則の各パターンの User-Agent(513 文字以上のものを含む) / When 回答セッションを作る / Then `user_agent` は先頭 512 文字で保存され、`device_type` は規則どおりの値になる

#### FR-031 受付停止・受付期間外の表示(responses / Must)
受付中とは、入口 API でフォームが見つかり(アーカイブされていない)、`accepting_responses` がオン、かつ開始日時が未設定か現在時刻以前、かつ終了日時が未設定か現在時刻より後であることをいう。進行中の回答セッションのフォームがアーカイブされた場合は、受付終了として扱う。

- **AC-031-1** Given `accepting_responses` がオフ、開始日時前、または終了日時以降のフォーム / When 開く / Then 200 で最新の公開版の受付終了メッセージを表示し、回答セッションは作らない
- **AC-031-2** Given 進行中の回答セッションがあり、その後に受付が終了した / When 送信する / Then 受付終了メッセージを表示し、回答は保存されない
- **AC-031-3** Given forms で受付をオフにした / When 60 秒経過後に開く / Then 受付終了メッセージが表示される(入口キャッシュの有効期間は 60 秒)

#### FR-032 回答画面の表示(responses / Must)
回答画面は JavaScript なしで動くサーバーレンダリングの HTML フォームとする。各質問形式の HTML 構造は 5.5 のとおり。

- **AC-032-1** Given 各質問形式を 1 つずつ含むセクション / When 表示する / Then 質問形式ごとに 5.5 の入力要素が出力される(ラジオボタンは `fieldset` と `legend` と `input type=radio`、日付は `input type=date` など)
- **AC-032-2** Given 必須の質問 / When 表示する / Then 質問タイトルの横(グループの場合は `legend` の中)に「必須」の文字が表示される。`input type=text`・`textarea`・`select`・`input type=date`・`datetime-local`・`time`・`number` の各入力要素には `aria-required="true"` が付く(年なしの日付や経過時間のように 1 つの質問が複数の入力要素になる場合は、`fieldset` と `legend` で囲み、各入力要素に付ける)。ラジオボタン・チェックボックスには付けない(`legend` の「必須」で示す)
- **AC-032-3** Given グリッドの質問 / When 表示する / Then 行ごとに `fieldset` と行ラベルの `legend` を持ち、列ラベルを `label` に持つ入力要素が出力される
- **AC-032-4** Given `<script>` を含むタイトル・説明・選択肢ラベル / When 表示する / Then エスケープされて文字として表示され、説明の改行は `<br>` で表示される
- **AC-032-5** Given 最初のセクション / When 表示する / Then フォームのタイトルと説明が表示される
- **AC-032-6** Given 下書き回答がある / When セクションを表示する / Then 入力欄に下書き回答の値が入っている

#### FR-033 ページ遷移と表示条件の評価(responses / Must)
表示条件の評価と遷移先の決め方は 5.7 のとおり。

- **AC-033-1** Given 必須を満たしたセクション 1 / When 「次へ」を押す / Then 下書き回答が保存され、次に表示すべきセクションへ 303 で遷移し、`section.navigated`(`direction=next`)が Outbox に積まれる
- **AC-033-2** Given セクション 2 の条件「Q1 equals o1」と、Q1 への回答 `o2` / When セクション 1 で「次へ」を押す / Then セクション 3 が表示される
- **AC-033-3** Given セクション 2 を表示中 / When 「戻る」を押す / Then 入力中の回答を検証せずに下書きに保存し、直前に表示したセクション 1 が表示される
- **AC-033-4** Given 現在のセクションより後に表示すべきセクションがない / When 表示する / Then 「次へ」の代わりに「送信」ボタンが表示される
- **AC-033-5** Given セクションの条件「開始時刻が 10:00 以上 12:00 未満(JST)」 / When 開始時刻 11:59:59 の回答セッションで遷移する / Then 表示される。Given 開始時刻 12:00:00 / Then 表示されない
- **AC-033-6** Given 表示条件を満たさないアイテム / When セクションを表示する / Then そのアイテムは出力されない
- **AC-033-7** Given 送信されたフォームの `section_id` が回答セッションの現在のセクションと異なる(別タブなど) / When POST する / Then 入力を保存せず、現在のセクションへ 303 で遷移する

#### FR-034 必須・値の形式チェック(responses / Must)
「次へ」では現在のセクションの表示中のアイテムを、「送信」では 5.7 の評価で表示されるすべてのセクションのアイテムを検証する(「戻る」では検証しない)。エラー時は 422 でセクションを再表示する(送信時の扱いは AC-036-7)。

- **AC-034-1** Given 必須の質問が未回答 / When 「次へ」を押す / Then 422 で、ページ上部にエラーの一覧(各質問へのリンク付き)、質問の直下に「この質問は必須です」が表示され、入力要素の `aria-describedby` がエラーメッセージを指す
- **AC-034-2** Given 定義にない選択肢 ID・行 ID・列 ID の値(改ざん) / When 送る / Then 422 を返す
- **AC-034-3** Given 「その他」を選んで文字が空 / When 送る / Then 422 で「その他の内容を入力してください」を表示する
- **AC-034-4** Given 必須のグリッドで「各行で回答を必須にする」がオン / When 未回答の行がある / Then 422 を返す
- **AC-034-5** Given 「列ごとに 1 つの回答に制限」がオンのグリッド / When 同じ列を 2 つの行で選ぶ / Then 422 を返す
- **AC-034-6** Given 日付 `2027-02-30`、時刻 `25:00` などの不正な値 / When 送る / Then 422 を返す
- **AC-034-7** Given 記述式で 1,001 文字以上、段落で 10,001 文字以上 / When 送る / Then 422 を返す
- **AC-034-8** Given 均等目盛・評価の範囲外の値 / When 送る / Then 422 を返す
- **AC-034-9** Given 検証エラー / When 422 を返す / Then `validation.failed`(`action`・`section_id`・エラーの質問 ID とコード)が Outbox に積まれる

#### FR-035 検証ルールの適用(responses / Should)

- **AC-035-1** Given 記述式の数値ルール「10 以上 20 以下」 / When `9`・`abc`・`15` を送る / Then `9` と `abc` は 422、`15` は受け付ける
- **AC-035-2** Given テキストルール「メールアドレス」 / When `abc` を送る / Then 422 を返す。`a@example.com` は受け付ける(判定基準は 5.5)
- **AC-035-3** Given 長さルール「最大 5 文字」 / When 6 文字を送る / Then 422 を返す
- **AC-035-4** Given 正規表現ルール「一致する `^[0-9]{3}$`」 / When `12a` を送る / Then 422 を返す
- **AC-035-5** Given チェックボックスの「2 個以上選択」 / When 1 個だけ選ぶ / Then 422 を返す
- **AC-035-6** Given カスタムのエラーメッセージ / When ルールに反する / Then そのメッセージが表示される
- **AC-035-7** Given 未回答の任意の質問 / When 送る / Then 検証ルールは適用されない

#### FR-036 送信と完了画面(responses / Must)

- **AC-036-1** Given すべての表示中セクションの検証を通る回答セッション / When 「送信」を押す / Then 送信時点で表示条件を満たす質問の回答だけを持つ回答が保存され、回答セッションは `submitted` になり、`/f/{slug}/done` へ 303 で遷移し、`response.submitted` が Outbox に積まれる
- **AC-036-2** Given 送信済み / When 完了画面を表示する / Then 確認メッセージ(エスケープ済み、改行は `<br>`)が表示される
- **AC-036-3** Given 「別の回答を送信するためのリンクを表示」がオン / When 完了画面を表示する / Then `/f/{slug}?new=true` への「別の回答を送信」リンクが表示される。オフなら表示されない
- **AC-036-4** Given 送信済みの回答セッション / When 同じ回答セッションでもう一度「送信」の POST を送る / Then 回答は増えず、完了画面へ遷移する
- **AC-036-5** Given 送信済みの回答セッションの Cookie / When `/f/{slug}` を開く / Then 新しい回答セッションが作られる
- **AC-036-6** Given 送信済みでない回答セッション、または Cookie なし / When `/f/{slug}/done` を開く / Then `/f/{slug}` へ 302 でリダイレクトされる
- **AC-036-7** Given 現在のセクションは正しいが、前のセクションの下書き回答が検証に通らない(例:戻って属性を変えたことで新しく表示された必須の質問が未回答) / When 「送信」を押す / Then 回答は保存されず、エラーを含む最初のセクションを現在のセクションにして(`section_history` にも追加する)、422 でエラーとともに表示する。このとき、`validation.failed`(`action=submit`、`section_id` は「送信」を押したセクション)に続けて、`section.navigated`(`from_section_id` は「送信」を押したセクション、`to_section_id` はエラーを含む最初のセクション、`direction=error`)を Outbox に積む

#### FR-037 進行状況バー(responses / Must)
進行率の計算式は 5.7 のとおり。

- **AC-037-1** Given 「進行状況バーを表示」がオンで、表示対象のセクションが 4 つ / When 2 つ目を表示する / Then `<progress max="100" value="25">` と「25%」の文字が表示される
- **AC-037-2** Given 表示対象のセクションが 1 つ、または設定がオフ / When 表示する / Then 進行状況バーは出力されない
- **AC-037-3** Given 属性の回答によって表示対象のセクション数が 4 から 2 に変わった / When 次のセクションを表示する / Then 新しいセクション数で計算される

#### FR-038 事前入力の適用(responses / Must)

- **AC-038-1** Given `p.q1=o2&p.q5=テスト` 付きの URL / When 開く / Then 新しい回答セッションが作られ、下書き回答に q1=`o2`、q5=`テスト` が入り、該当するセクションで入力済みとして表示される
- **AC-038-2** Given 存在しない質問キー、存在しない選択肢 ID、形式に合わない値を含む URL / When 開く / Then その値だけを無視して他の値は適用し、WARNING ログ(質問キーとエラーコードのみ。値は出さない)を出す
- **AC-038-3** Given 進行中の回答セッションの Cookie がある / When `p.` パラメーター付きで開く / Then 新しい回答セッションを作る
- **AC-038-4** Given 事前入力を適用した / When `session.started` を送る / Then 事前入力した質問 ID の一覧が含まれる

#### FR-039 回答セッションの再開(responses / Must)

- **AC-039-1** Given 最終操作から 24 時間以内の進行中の回答セッションの Cookie / When `/f/{slug}` を開く / Then 同じ回答セッションの現在のセクションが、下書き回答を入れた状態で表示される
- **AC-039-2** Given 最終操作から 24 時間を超えた回答セッション / When 開く / Then 新しい回答セッションを作る
- **AC-039-3** Given 回答セッション開始後に新しい版が公開された / When 再開する / Then 開始時の版で表示され、送信時もその版 ID で保存される

#### FR-040 ファイルアップロード回答(responses / Should)
ファイルは「次へ」「送信」「戻る」の POST(multipart)で一緒に送り、そのとき保存する。

- **AC-040-1** Given 許可された種類・サイズのファイル / When 送る / Then ランダムな名前でアップロード用ディレクトリに保存され、下書き回答にファイル ID が入り、画面に元のファイル名とサイズが表示される
- **AC-040-2** Given 許可されていない種類のファイル、または拡張子と中身が合わないファイル(判定方法は 5.5 の「ファイルの種類」) / When 送る / Then 422 を返し、保存しない
- **AC-040-3** Given 最大サイズを超えるファイル、または最大ファイル数を超える個数 / When 送る / Then 422 を返し、保存しない
- **AC-040-4** Given アップロード済みのファイル / When 「削除」にチェックして送る / Then 下書き回答から外れ、ファイルに削除日時が記録される
- **AC-040-5** Given 必須のファイルアップロード質問にファイルがない / When 「次へ」を押す / Then 422 を返す
- **AC-040-6** Given 本文が 105MB を超える POST / When 送る / Then Caddy が 413 を返し、「ファイルが大きすぎます。ブラウザの戻るボタンで戻り、ファイルを減らしてください」という静的な案内ページを表示する

#### FR-041 クライアントイベントの送信(responses / Must)
回答画面に読み込む JavaScript(`logger.js`)が、5.6 で発行したログトークンを付けて events にイベントを送る。イベントの種類と内容は 5.4 の events の表のとおり。

- **AC-041-1** Given 回答画面 / When 表示する / Then `page_view`(セクション ID・セクションの順番)が送られる
- **AC-041-2** Given 質問の入力要素 / When フォーカスして外す / Then `question_focus` と、滞在ミリ秒を含む `question_blur` が送られる
- **AC-041-3** Given ラジオボタンなどの選択肢系 / When 選択を変える / Then 選んだ選択肢 ID を含む `answer_change` が送られる。Given 記述式・段落 / When 入力する / Then 最後の入力から 1 秒後に、文字数だけを含む `answer_change` が送られ、入力内容は送られない
- **AC-041-4** Given イベント / When 20 件たまる、または最初の未送信イベントから 5 秒経つ / Then まとめて送られる。`pagehide` のときは `page_hide` を追加し、`navigator.sendBeacon` で残りを送る
- **AC-041-5** Given 送信の失敗 / When 応答を受け取る / Then 次のとおり扱う。ネットワークエラーと 5xx:未送信イベントを `sessionStorage` に保持し、5・10・20・40・60 秒(以後 60 秒)の間隔で再送する。429:60 秒後に再送する。401(トークンの期限切れ):保持したまま再送をやめ、次のページ表示時に新しいトークンで送る。400・413:そのバッチを破棄する。どの場合も、次のページ表示時に保持分を再送する。保持は最大 500 件で、超えたら古いものから捨てる。再送も含め、1 回の送信は 100 件以内・本文 64KB 以内(AC-050-4)に分け、古い順に送る(`sendBeacon` も同じ)
- **AC-041-6** Given events が応答しない / When 回答者が「送信」を押す / Then 回答の送信は成功する(ログの失敗が回答を妨げない)
- **AC-041-7** Given ページの読み込み / When イベントを送る / Then `logger.js` は読み込みごとに新しい `page_load_id`(UUID)を作り、そのページのイベントすべてに付ける。`seq` は `page_load_id` ごとに 1 から連続して増える。再送するイベントは元の `page_load_id`・`seq` のまま送る
- **AC-041-8** Given 記録停止した回答セッション / When 回答画面を表示する / Then `logger.js` とログトークンは出力されない
- **AC-041-9** Given 回答画面 / When タブやアプリを切り替えて画面が隠れる・再び表示される / Then `state` が `hidden`・`visible` の `visibility_change` が送られる

#### FR-042 サーバーイベントの送信(responses / Must)
状態の変更と同じ DB トランザクションで Outbox にメッセージを書き、ワーカーが events に送る(5.2)。

- **AC-042-1** Given 回答セッションの作成・遷移・検証エラー・送信・記録停止 / When その処理が成功する / Then 同じトランザクションで対応するメッセージが Outbox に書かれる。処理がロールバックしたときは書かれない
- **AC-042-2** Given 未送信のメッセージ / When ワーカーが events に送って 202 を受け取る / Then 送信日時が記録される
- **AC-042-3** Given events が失敗を返す / When 送る / Then 試行回数を増やし、次の試行時刻を指数的に遅らせる(1 秒から倍々、最大 10 分)。20 回失敗したら状態を `failed` にして ERROR ログを出す
- **AC-042-4** Given 記録停止した回答セッション / When 遷移・検証エラー・送信が起きる / Then それらのメッセージは書かない
- **AC-042-5** Given `failed` のメッセージ / When `python manage.py run_outbox_worker --retry-failed` を実行する / Then 状態が `pending`、試行回数が 0 に戻り、再び配信される

#### FR-043 行動ログの説明と記録停止(responses / Must)
【仮定】記録はオプトアウト方式とする(Q-01)。

- **AC-043-1** Given 回答セッションで最初に表示するページ / When 表示する / Then フォーム設定の行動ログ説明文と「記録を停止する」ボタンが表示される。2 ページ目以降は、各ページ下部の「行動ログについて」リンクから説明画面に移動できる
- **AC-043-2** Given 進行中の回答セッション / When 「記録を停止する」を押す / Then 回答セッションに記録停止が記録され、`session.logging_opted_out` が Outbox に積まれ、元のセクションに戻る
- **AC-043-3** Given プライバシーポリシーの URL が設定されている / When 説明を表示する / Then そのリンクが表示される

#### FR-044 シャッフル表示(responses / Could)

- **AC-044-1** Given 「質問の順序をシャッフル」がオン / When セクションを表示する / Then セクション内の質問の順序が回答セッションごとに固定の乱数で並べ替えられる(同じ回答セッションで再表示しても同じ順序)。説明ブロックの位置は変わらない
- **AC-044-2** Given 「選択肢の順序をシャッフル」がオン / When 表示する / Then 選択肢が同様に並べ替えられる。「その他」は常に最後に表示される
- **AC-044-3** Given 「行の順序をシャッフル」がオンのグリッド / When 表示する / Then 行が同様に並べ替えられる。列の順序は変わらない

#### FR-045 プレビュー表示(responses / Should)

- **AC-045-1** Given 編集権限のある作成者 / When `/f/{slug}/preview?new=true` を開く / Then forms からドラフトを取得して新しいプレビュー用の回答セッション(`is_preview=true`、定義は `preview_definition` に固定)を作り、本番の回答セッションとは別の Cookie(5.6)で保持して表示する。画面上部に「プレビュー」と表示され、受付状態に関係なく表示できる。`new` なしで開いたときは、Cookie のプレビュー用の回答セッションを続ける。そのセッションがない、`submitted`、または最終操作から 24 時間を超えている場合は、`new=true` と同じく新しく作る
- **AC-045-2** Given プレビュー用の回答セッション / When 遷移・送信する / Then メッセージは Outbox に書かれず、`logger.js` は出力されない。送信すると Response は作らずに回答セッションを `submitted` にし、`/f/{slug}/preview/done` に移る。この画面には確認メッセージと、もう一度プレビューするためのリンク(`/f/{slug}/preview?new=true`)を表示する。送信していない、または Cookie なしで `/f/{slug}/preview/done` を開くと、`/f/{slug}/preview` へ 302 でリダイレクトする
- **AC-045-3** Given 編集権限のない作成者 / When 開く / Then 403 を返す

#### FR-046 回答データ内部 API(responses / Must)

- **AC-046-1** Given サービストークン(exports) / When `GET /internal/responses/v1/forms/{form_id}/sessions?status=all&order=started_at` を呼ぶ / Then プレビュー以外の回答セッションを開始時刻の昇順に、最大 `limit`(既定 500、上限 1,000)件と `next_cursor` を返す。各要素は 5.3 の項目を持つ
- **AC-046-2** Given `status=submitted&order=submitted_at` / When 呼ぶ / Then 送信済みの回答セッションだけを送信日時の昇順で返す。`status=in_progress` なら進行中のものだけを返す。`order=submitted_at` は `status=submitted` のときだけ指定でき、それ以外は 400
- **AC-046-3** Given `next_cursor` / When 次のページを呼ぶ / Then 重複も欠落もなく続きを返す(呼び出しの間に新しい回答セッションが作られても同じ)

#### FR-047 アップロードファイルのダウンロード(responses / Should)

- **AC-047-1** Given ダウンロード権限(`can_export`)のある作成者 / When `GET /uploads/{file_id}` を開く / Then `Content-Disposition: attachment` と `X-Content-Type-Options: nosniff` を付けてファイルを返す
- **AC-047-2** Given 権限のない作成者 / When 開く / Then 403 を返す。Given 削除済みまたは存在しないファイル / Then 404 を返す

#### FR-048 未送信の回答セッションのファイル削除(responses / Should)

- **AC-048-1** Given 最終操作から 7 日を超えた進行中の回答セッションのファイル / When `python manage.py purge_stale_uploads` を実行する / Then ファイルの実体が削除され、削除日時が記録される。送信済みの回答セッションのファイルは削除されない

#### FR-049 フォーム削除時の回答データ削除(responses / Must)

- **AC-049-1** Given `form.deleted` メッセージ / When 受け取る / Then そのフォームの回答セッション・回答・ファイル・入口キャッシュ・スナップショットが削除され、202 を返す。同じメッセージ ID を再度受け取っても 202 を返す

### 6.2 要件ごとに先に書くテスト(抜粋)

#### responses

| AC | テスト名 | 種類 | 検証の要点 |
|---|---|---|---|
| AC-030-1 | `test_first_visit_creates_session` | I | forms を respx でモック。Cookie の属性と Outbox |
| AC-030-2 | `test_unknown_or_unpublished_slug_returns_404` | I | — |
| AC-030-3 | `test_uses_entry_cache_when_forms_down`、`test_returns_503_without_entry_cache` | I | — |
| AC-030-4 | `test_snapshot_reused_without_fetch` | I | respx の呼び出し回数 |
| AC-030-5 | `test_new_param_starts_new_session` | I | — |
| AC-030-6 | `test_tampered_cookie_starts_new_session` | I | — |
| AC-030-7 | `test_session_creation_rate_limited_per_ip` | I | `X-Forwarded-For` の最後の値で数えること、DB に IP アドレスそのものが残らないこと |
| AC-030-8 | `test_user_agent_truncated_and_device_type_classified` | U・I | 5.4 の規則の各行をパラメーター化 |
| AC-031-1 | `test_closed_form_shows_closed_message` | I | オフ・開始前・終了後をパラメーター化 |
| AC-031-2 | `test_submit_after_close_is_rejected` | I | — |
| AC-031-3 | `test_entry_cache_expires_after_60_seconds` | I | 時刻を固定 |
| AC-032-1 | `test_renders_input_elements_per_type` | I | HTML を解析して要素と属性を確認 |
| AC-032-2 | `test_required_marks` | I | — |
| AC-032-3 | `test_grid_renders_fieldset_per_row` | I | — |
| AC-032-4 | `test_user_text_is_escaped` | I | — |
| AC-032-5 | `test_first_section_shows_form_header` | I | — |
| AC-032-6 | `test_draft_answers_are_filled_in_inputs` | I | — |
| AC-033-1 | `test_next_saves_draft_and_moves` | I | — |
| AC-033-2 | `test_next_skips_section_by_condition` | U・I | 評価ルールは `conditions` の U で網羅 |
| AC-033-3 | `test_back_saves_without_validation` | I | — |
| AC-033-4 | `test_last_section_shows_submit` | I | — |
| AC-033-5 | `test_started_at_time_range_boundaries` | U | — |
| AC-033-6 | `test_hidden_item_not_rendered` | I | — |
| AC-033-7 | `test_stale_section_post_redirects_to_current` | I | — |
| AC-034-1 | `test_required_error_rendering` | I | エラー一覧のリンクと `aria-describedby` |
| AC-034-2 | `test_rejects_unknown_option_row_or_column` | U | — |
| AC-034-3 | `test_other_requires_text` | U | — |
| AC-034-4 | `test_grid_require_each_row` | U | — |
| AC-034-5 | `test_grid_limit_one_per_column` | U | — |
| AC-034-6 | `test_invalid_date_and_time_rejected` | U | 年なし・時刻ありの形式も含める |
| AC-034-7 | `test_text_length_limits` | U | 境界値 |
| AC-034-8 | `test_scale_and_rating_range` | U | — |
| AC-034-9 | `test_validation_failed_message_enqueued` | I | — |
| AC-035-1〜7 | `test_number_rule`、`test_text_rule`、`test_length_rule`、`test_regex_rule`、`test_checkbox_selection_rule`、`test_custom_error_message`、`test_rules_skip_unanswered` | U | 5.5 の演算子と判定基準(全角数字・空白・境界値)を網羅 |
| AC-036-1 | `test_submit_saves_visible_answers_only` | I | 戻って属性を変えたケース |
| AC-036-2 | `test_done_page_shows_confirmation_message` | I | — |
| AC-036-3 | `test_submit_another_link_toggle` | I | — |
| AC-036-4 | `test_double_submit_is_idempotent` | I | — |
| AC-036-5 | `test_visit_after_submit_starts_new_session` | I | — |
| AC-036-6 | `test_done_without_submission_redirects` | I | — |
| AC-036-7 | `test_submit_revalidates_all_visible_sections` | I | 戻って属性を変えたケース。`validation.failed` と `section.navigated`(`direction=error`)がこの順に Outbox に積まれること |
| AC-037-1 | `test_progress_percent` | U・I | — |
| AC-037-2 | `test_progress_hidden_for_single_section_or_disabled` | I | — |
| AC-037-3 | `test_progress_recomputed_after_condition_change` | U | — |
| AC-038-1 | `test_prefill_applies_values` | I | 5.6 の形式ごと |
| AC-038-2 | `test_prefill_ignores_invalid_values_without_logging_values` | I | caplog に値が出ないこと |
| AC-038-3 | `test_prefill_starts_new_session` | I | — |
| AC-038-4 | `test_session_started_includes_prefilled_items` | I | — |
| AC-039-1 | `test_resume_within_24_hours` | I | — |
| AC-039-2 | `test_new_session_after_24_hours` | I | — |
| AC-039-3 | `test_resumed_session_keeps_version` | I | — |
| AC-040-1 | `test_upload_saves_file` | I | 一時ディレクトリを使う |
| AC-040-2 | `test_upload_rejects_disallowed_type_by_content` | I | 拡張子を偽装したファイル |
| AC-040-3 | `test_upload_rejects_too_large_or_too_many` | I | — |
| AC-040-4 | `test_upload_remove_marks_deleted` | I | — |
| AC-040-5 | `test_required_file_question` | I | — |
| AC-040-6 | `test_oversized_body_shows_caddy_413_page` | E | compose の Caddy 経由で送る |
| AC-041-1 | `test_logger_sends_page_view` | E | Playwright でリクエストを横取り |
| AC-041-2 | `test_logger_focus_blur` | E | — |
| AC-041-3 | `test_logger_answer_change_sends_ids_and_text_length_only` | E | 入力文字列が送信本文に含まれないこと |
| AC-041-4 | `test_logger_batches_and_uses_beacon_on_pagehide` | E | — |
| AC-041-5 | `test_logger_retry_policy_by_status` | E | ネットワークエラー・5xx・429・401・400 をパラメーター化。501 件目で最古が捨てられること。101 件以上を保持した状態からの再送が 100 件以内に分かれること |
| AC-041-6 | `test_submit_succeeds_when_events_down` | E | — |
| AC-041-7 | `test_logger_seq_continuous_per_page_load` | E | ページごとに `page_load_id` が変わり、再送で `seq` が変わらないこと |
| AC-041-8 | `test_opted_out_page_has_no_logger` | I | — |
| AC-041-9 | `test_logger_visibility_change` | E | Playwright でページの表示状態を切り替える |
| AC-042-1 | `test_outbox_written_in_same_transaction` | I | 例外でロールバックさせる |
| AC-042-2 | `test_worker_marks_delivered` | I | — |
| AC-042-3 | `test_worker_backoff_and_fails_after_20_attempts` | U・I | — |
| AC-042-4 | `test_no_messages_after_opt_out` | I | — |
| AC-042-5 | `test_retry_failed_requeues_messages` | I | — |
| AC-043-1 | `test_first_page_shows_logging_notice` | I | — |
| AC-043-2 | `test_opt_out_marks_session_and_enqueues` | I | — |
| AC-043-3 | `test_privacy_policy_link` | I | — |
| AC-044-1 | `test_question_shuffle_is_stable_per_session` | U | — |
| AC-044-2 | `test_option_shuffle_keeps_other_last` | U | — |
| AC-044-3 | `test_grid_row_shuffle_is_stable_per_session` | U | — |
| AC-045-1 | `test_preview_uses_draft` | I | — |
| AC-045-2 | `test_preview_has_no_outbox_or_logger` | I | 送信で Response が作られず、`/f/{slug}/preview/done` に移ること |
| AC-045-3 | `test_preview_requires_can_edit` | I | — |
| AC-046-1 | `test_sessions_api_returns_page` | I・C | — |
| AC-046-2 | `test_sessions_api_status_and_order` | I | `order=submitted_at` と `status=all` の組み合わせが 400 になること |
| AC-046-3 | `test_sessions_api_cursor_is_stable` | I | ページ取得の間に回答セッションを追加 |
| AC-047-1 | `test_upload_download_for_exporter` | I | ヘッダーを確認 |
| AC-047-2 | `test_upload_download_forbidden_or_missing` | I | — |
| AC-048-1 | `test_purge_stale_uploads` | I | — |
| AC-049-1 | `test_form_deleted_purges_data_idempotently` | I・C | — |
