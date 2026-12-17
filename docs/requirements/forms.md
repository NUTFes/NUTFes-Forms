# 機能要件:forms

### 3.4 フォーム管理(forms)

#### FR-010 フォームの作成・一覧・アーカイブ(forms / Must)

- **AC-010-1** Given 作成者 / When 「新しいフォーム」を押す / Then フォームが作られる。スラッグは英数字 10 文字のランダム値、ドラフトのタイトルは「無題のフォーム」、セクションは 1 つ、作成者はオーナーになり、作成画面へリダイレクトされる
- **AC-010-2** Given フォーム A のメンバーで B のメンバーではない作成者 / When `/manage/` を開く / Then A が表示され、B は表示されない。システム管理者にはすべてのフォームが表示される
- **AC-010-3** Given オーナー / When フォームをアーカイブする / Then 状態が `archived` になり、一覧の既定表示から消え、FR-025 の入口 API は 404 を返す
- **AC-010-4** Given オーナーでない共同編集者 / When アーカイブする / Then 403 を返す
- **AC-010-5** Given アーカイブ済みのフォーム / When オーナーがアーカイブを解除する / Then 状態が `active` に戻る

#### FR-011 セクションの編集(forms / Must)
すべての編集操作はドラフトの `revision` を受け取り、不一致なら変更しない(楽観ロック)。

- **AC-011-1** Given ドラフト / When 指定したセクションの後にセクションを追加する / Then 新しい UUID を持つ空のセクションがその位置に入り、`revision` が 1 増える
- **AC-011-2** Given セクション / When タイトル(200 文字以内)と説明(2,000 文字以内)を更新する / Then 保存される。上限を超えると 400 を返す
- **AC-011-3** Given アイテムを含むセクション / When 削除する / Then セクションとそのアイテムが削除される。Given セクションが 1 つだけ / When 削除する / Then 400 を返す
- **AC-011-4** Given 3 つのセクション / When 3 番目を先頭に移動する / Then 並び順が変わる
- **AC-011-5** Given ドラフトの現在の `revision` と異なる `revision` / When 任意の編集操作を送る / Then 409 を返し、ドラフトは変わらない

#### FR-012 アイテムの編集(forms / Must)

- **AC-012-1** Given セクション / When 質問形式を指定してアイテムを追加する / Then 新しい UUID、質問キー `q<n>`(n は定義の `next_key_no`。採番後に 1 増やす)、質問形式ごとの既定設定(5.5)を持つアイテムが指定位置に入る
- **AC-012-2** Given アイテム / When タイトル(500 文字以内)・説明(2,000 文字以内)・必須を更新する / Then 保存される。説明ブロックには必須を設定できない(400)
- **AC-012-3** Given アイテム / When 複製する / Then 直後に、新しい UUID と新しい質問キーを持ち、それ以外が同じアイテムが入る
- **AC-012-4** Given アイテム / When 削除する / Then ドラフトから消える
- **AC-012-5** Given アイテム / When 同じセクション内の別の位置、または別のセクションへ移動する / Then 指定位置に移る
- **AC-012-6** Given ラジオボタン・チェックボックス・プルダウンのいずれかの質問 / When この 3 種の間で形式を変える / Then 選択肢が引き継がれる(プルダウンに変えたときは「その他」が解除される)。Given それ以外の組み合わせ / When 形式を変える / Then 設定は新しい形式の既定値になる
- **AC-012-7** Given アイテム / When 質問キーを `^[a-z][a-z0-9_]{0,31}$` に合い、現在も過去も使われていない値に変える / Then 保存され、元のキーは定義の `retired_keys` に加わる。合わない値、他の質問が使っている値、`retired_keys` にある値は 400 を返す。質問を削除したときも、そのキーを `retired_keys` に加える(配布済みの事前入力リンクが別の質問を指さないようにするため)

#### FR-013 質問形式の定義(ファイルアップロード以外)(forms / Must)
11 種類の質問形式と説明ブロックの設定項目を、5.5 の制約どおりに保存・検証する。定義のモデルは `libs/form_definition` に実装し、forms・responses・exports が共有する。

- **AC-013-1** Given ラジオボタン・チェックボックス・プルダウン / When 選択肢を 1〜100 個、各ラベル 1〜500 文字、ラベル重複なしで保存する / Then 受け付ける。範囲外・重複は 400。「その他」はラジオボタンとチェックボックスでのみ有効にできる
- **AC-013-2** Given 均等目盛 / When 最小値 0 または 1、最大値 2〜10、両端ラベル各 100 文字以内で保存する / Then 受け付ける。範囲外は 400
- **AC-013-3** Given 評価 / When 段階数 3〜10、アイコン `star`・`heart`・`thumb_up` のいずれかで保存する / Then 受け付ける。範囲外は 400
- **AC-013-4** Given 選択式(グリッド)・チェックボックス(グリッド) / When 行 1〜50 個、列 1〜20 個、各ラベル 1〜500 文字、それぞれラベル重複なしで保存する / Then 受け付ける。範囲外・重複は 400
- **AC-013-5** Given 日付 / When 「年を含める」「時刻を含める」を真偽値で保存する / Then 受け付ける。Given 時刻 / When 種別 `time`(時刻)または `duration`(経過時間)で保存する / Then 受け付ける
- **AC-013-6** Given 記述式・段落・説明ブロック / When 保存する / Then 受け付ける(記述式・段落の検証ルールは FR-015)
- **AC-013-7** Given 選択肢・行・列を追加する / When 保存する / Then ID は `config` の `next_option_no`・`next_row_no`・`next_column_no` を使って `o<n>`・`r<n>`・`c<n>` で採番され、既存の ID は変わらない。削除した番号は再利用しない

#### FR-014 ファイルアップロード質問の定義(forms / Should)

- **AC-014-1** Given ファイルアップロード / When 許可する種類(5.5 の 7 分類から 1 つ以上)、最大ファイル数 1・5・10、最大サイズ 1MB・10MB で保存する / Then 受け付ける。それ以外の値は 400
- **AC-014-2** Given 1 つのセクションにあるファイルアップロード質問の `max_files` × `max_file_size_mb` の合計が 100MB を超えるドラフト / When 公開する / Then 422(`upload_limit_exceeded`)を返す

#### FR-015 回答の検証ルールの定義(forms / Should)
Google Form の「回答の検証」と同等のルールを定義する。種類と演算子は 5.5 の表のとおり。

- **AC-015-1** Given 記述式 / When 数値・テキスト・長さ・正規表現のいずれかのルールと、任意のエラーメッセージ(200 文字以内)を保存する / Then 受け付ける
- **AC-015-2** Given 段落 / When 長さまたは正規表現のルールを保存する / Then 受け付ける。数値・テキストのルールは 400
- **AC-015-3** Given チェックボックス / When 選択数のルール(以上・以下・ちょうど)を、選択肢数以下の正の整数で保存する / Then 受け付ける。選択肢数を超える値は 400
- **AC-015-4** Given 正規表現のルール / When RE2(`google-re2`)でコンパイルできないパターン、または 200 文字を超えるパターンを保存する / Then 400 を返す

#### FR-016 表示条件の定義(forms / Must)
セクションとアイテムに表示条件を設定できる。条件の参照元は「前のセクションにある質問の回答」と「回答セッションの開始時刻」の 2 種類(5.7)。

- **AC-016-1** Given セクション 2 / When セクション 1 の質問を参照する条件を保存する / Then 受け付ける
- **AC-016-2** Given アイテム / When 同じセクションまたは後ろのセクションの質問を参照する条件を保存する / Then 400(`condition_forward_reference`)を返す
- **AC-016-3** Given 質問形式と演算子の組み合わせが 5.7 の表にない条件(例:記述式に `equals`) / When 保存する / Then 400 を返す
- **AC-016-4** Given 開始時刻の条件 / When `from` が `to` 以上、またはタイムゾーン付き ISO 8601 でない値を保存する / Then 400 を返す
- **AC-016-5** Given 条件 / When ルール数が 0 または 11 以上 / Then 400 を返す。`match` は `all` または `any` のみ受け付ける

#### FR-017 フォーム設定(forms / Must)
設定項目と既定値は 5.5 の `settings` のとおり。

- **AC-017-1** Given ドラフト / When フォームのタイトル(200 文字以内)・説明(4,000 文字以内)を更新する / Then 保存される
- **AC-017-2** Given ドラフト / When 進行状況バーの表示、確認メッセージ(2,000 文字以内)、別の回答を送信するためのリンクの表示、受付終了メッセージ(2,000 文字以内)、行動ログ説明文(1〜4,000 文字)を更新する / Then 保存される。範囲外は 400
- **AC-017-3** Given プライバシーポリシーの URL / When `https://` で始まらない値を保存する / Then 400 を返す

#### FR-018 シャッフル設定(forms / Could)

- **AC-018-1** Given ドラフト / When フォーム設定の「質問の順序をシャッフル」と、選択肢系質問の「選択肢の順序をシャッフル」、グリッドの「行の順序をシャッフル」を保存する / Then 保存される

#### FR-019 公開(forms / Must)

- **AC-019-1** Given 検証エラーのないドラフト / When 公開する / Then 版番号が直前の公開版 + 1(初回は 1)の公開版が作られ、その定義はドラフトと一致する
- **AC-019-2** Given 参照先のない表示条件、質問キーの重複など 5.5 の公開時検証に反するドラフト / When 公開する / Then 422 でエラー一覧(コードと場所)を表示し、公開版は作られない
- **AC-019-3** Given 質問(説明ブロック以外)が 1 つもないドラフト / When 公開する / Then 422(`no_questions`)を返す
- **AC-019-4** Given 公開後にドラフトを編集した / When 公開版を取得する / Then 公開版は変わっていない
- **AC-019-5** Given ドラフトが最新の公開版と異なる / When 作成画面を開く / Then 「未公開の変更があります」と表示される

#### FR-020 受付状態と受付期間(forms / Must)

- **AC-020-1** Given フォーム / When 「回答を受け付ける」をオン・オフする / Then `accepting_responses` が保存される(既定はオン)
- **AC-020-2** Given フォーム / When 受付開始日時・受付終了日時(どちらも任意、JST で入力)を保存する / Then UTC で保存される。開始が終了以上なら 400

#### FR-021 共同編集者の管理(forms / Should)

- **AC-021-1** Given オーナー / When 許可リストに登録済みで有効なユーザーのメールアドレスを共同編集者として追加する / Then 役割 `editor` のメンバーになる
- **AC-021-2** Given 未登録・無効なユーザーのメールアドレス / When 追加する / Then 400 で「許可リストに登録されていません」を表示する
- **AC-021-3** Given オーナー / When 共同編集者を外す / Then メンバーから消える。オーナー自身は外せない(400)
- **AC-021-4** Given 共同編集者 / When メンバー管理の操作をする / Then 403 を返す

#### FR-022 事前入力リンクの作成(forms / Must)
事前入力リンクは最新の公開版にもとづいて作る。対応する質問形式と値の形式は 5.6 のとおり。

- **AC-022-1** Given 公開版があるフォーム / When 事前入力画面で値を入力して「リンクを作成」を押す / Then `https://{host}/f/{slug}?p.{key}={value}` 形式の、値を URL エンコードしたリンクが表示される
- **AC-022-2** Given チェックボックスで 2 つの選択肢を選ぶ / When リンクを作る / Then 同じパラメーターが 2 回並ぶ(`p.q3=o1&p.q3=o2`)
- **AC-022-3** Given 公開版のないフォーム / When 事前入力画面を開く / Then 「公開するとリンクを作成できます」と表示し、入力欄を表示しない

#### FR-023 プレビューの導線と下書き API(forms / Should)

- **AC-023-1** Given 作成画面 / When 「プレビュー」を押す / Then `/f/{slug}/preview?new=true` が新しいタブで開く
- **AC-023-2** Given サービストークン(responses) / When `GET /internal/forms/v1/forms/{form_id}/draft` を呼ぶ / Then ドラフトの `revision` と定義を返す

#### FR-024 フォームの完全削除(forms / Must)

保管期間後のデータ削除(10.3)に使うため、FR-049・FR-055 とあわせて Must とする。

- **AC-024-1** Given オーナーとアーカイブ済みのフォーム / When 確認欄にスラッグを入力して削除する / Then フォーム・ドラフト・公開版・メンバーが削除され、`form.deleted` メッセージが Outbox に積まれる
- **AC-024-2** Given アーカイブされていないフォーム、または確認欄の値がスラッグと異なる / When 削除する / Then 400 を返し、何も削除しない

#### FR-025 フォーム情報の内部 API(forms / Must)

- **AC-025-1** Given 公開版のある `active` なフォーム / When `GET /internal/forms/v1/entries/{slug}` を呼ぶ / Then 200 で `form_id`・`slug`・`accepting_responses`・`open_at`・`close_at`・`latest_version`(`version_id`・`version_no`)を返す
- **AC-025-2** Given 公開版のないフォーム / When 入口 API を呼ぶ / Then `latest_version` が null になる。Given 存在しない、またはアーカイブ済みのスラッグ / Then 404 を返す
- **AC-025-3** Given 公開版 / When `GET /internal/forms/v1/forms/{form_id}/versions/{version_id}` を呼ぶ / Then 定義を含む公開版を返す。存在しなければ 404
- **AC-025-4** Given フォーム / When `GET /internal/forms/v1/forms/{form_id}/versions` を呼ぶ / Then フォームの `slug`・現在のタイトル(`title`)と、すべての公開版の `version_id`・`version_no`・`published_at` を版番号順に返す
- **AC-025-5** Given オーナー・共同編集者・メンバー外のユーザー・システム管理者 / When `GET /internal/forms/v1/forms/{form_id}/permissions?user_id=&role=` を呼ぶ / Then `can_edit`・`can_export` がそれぞれ true/true・true/true・false/false・true/true になる
- **AC-025-6** Given サービストークンなし、または許可されていない呼び出し元のトークン / When いずれかの内部 API を呼ぶ / Then 401 を返す

### 6.2 要件ごとに先に書くテスト(抜粋)

#### forms・libs/form_definition

| AC | テスト名 | 種類 | 検証の要点 |
|---|---|---|---|
| AC-010-1 | `test_create_form_initializes_draft_and_owner` | I | スラッグの形式も確認 |
| AC-010-2 | `test_form_list_shows_only_member_forms`、`test_system_admin_sees_all_forms` | I | — |
| AC-010-3 | `test_owner_can_archive_form` | I | 入口 API の 404 まで確認 |
| AC-010-4 | `test_editor_cannot_archive_form` | I | — |
| AC-010-5 | `test_owner_can_unarchive_form` | I | — |
| AC-011-1 | `test_add_section_inserts_after_target` | U | `revision` の増加 |
| AC-011-2 | `test_update_section_enforces_length_limits` | U | 境界値(200・201 文字) |
| AC-011-3 | `test_delete_section_removes_items`、`test_cannot_delete_last_section` | U | — |
| AC-011-4 | `test_move_section` | U | — |
| AC-011-5 | `test_stale_revision_returns_409` | I | 同時更新を 2 リクエストで再現 |
| AC-012-1 | `test_add_item_assigns_id_key_and_defaults` | U | 12 形式 + 説明ブロックをパラメーター化。`next_key_no` の増加 |
| AC-012-2 | `test_update_item_fields`、`test_text_block_cannot_be_required` | U | — |
| AC-012-3 | `test_duplicate_item_gets_new_id_and_key` | U | — |
| AC-012-4 | `test_delete_item` | U | — |
| AC-012-5 | `test_move_item_within_and_across_sections` | U | — |
| AC-012-6 | `test_change_between_choice_types_keeps_options`、`test_change_type_resets_config` | U | — |
| AC-012-7 | `test_update_key_validates_format_and_uniqueness`、`test_retired_keys_are_not_reused` | U | 改名・削除したキーが `retired_keys` に入り、再利用できないこと |
| AC-013-1 | `test_choice_config_limits` | U | 選択肢 0・1・100・101 個、ラベル重複 |
| AC-013-2 | `test_linear_scale_config_limits` | U | — |
| AC-013-3 | `test_rating_config_limits` | U | — |
| AC-013-4 | `test_grid_config_limits` | U | — |
| AC-013-5 | `test_date_and_time_config` | U | — |
| AC-013-6 | `test_text_types_and_text_block_accept_minimal_config` | U | — |
| AC-013-7 | `test_option_row_column_ids_are_sequential_and_stable` | U | 最大の番号を削除したあとに追加しても ID を再利用しない |
| AC-014-1 | `test_file_upload_config_limits` | U | — |
| AC-014-2 | `test_publish_rejects_section_upload_total_over_100mb` | U | 100MB ちょうどは受け付ける |
| AC-015-1 | `test_short_text_validation_rules_accepted` | U | 4 種類をパラメーター化 |
| AC-015-2 | `test_paragraph_rejects_number_and_text_rules` | U | — |
| AC-015-3 | `test_checkbox_selection_rule_bounds` | U | — |
| AC-015-4 | `test_invalid_or_too_long_regex_rejected` | U | 後方参照など RE2 にない構文、201 文字 |
| AC-016-1 | `test_condition_referencing_earlier_section_accepted` | U | — |
| AC-016-2 | `test_condition_forward_reference_rejected` | U | 同じセクション・後ろのセクションの両方 |
| AC-016-3 | `test_condition_op_must_match_question_type` | U | 5.7 の表を網羅 |
| AC-016-4 | `test_started_at_rule_requires_valid_range` | U | — |
| AC-016-5 | `test_condition_rule_count_and_match` | U | — |
| AC-017-1 | `test_update_title_and_description` | I | — |
| AC-017-2 | `test_update_settings_validates_limits` | I | — |
| AC-017-3 | `test_privacy_policy_url_requires_https` | U | — |
| AC-018-1 | `test_shuffle_settings_saved` | I | — |
| AC-019-1 | `test_publish_creates_next_version` | I | — |
| AC-019-2 | `test_publish_rejects_invalid_draft_with_errors` | U・I | 5.5 のエラーコードごとに U、画面表示を I |
| AC-019-3 | `test_publish_requires_question` | U | — |
| AC-019-4 | `test_published_version_is_immutable` | I | — |
| AC-019-5 | `test_editor_shows_unpublished_changes_notice` | I | — |
| AC-020-1 | `test_toggle_accepting_responses` | I | — |
| AC-020-2 | `test_open_close_must_be_ordered` | I | JST 入力 → UTC 保存 |
| AC-021-1 | `test_owner_adds_editor_by_email` | I | auth の照会 API を respx でモック |
| AC-021-2 | `test_add_member_rejects_unknown_user` | I | — |
| AC-021-3 | `test_owner_removes_editor_but_not_self` | I | — |
| AC-021-4 | `test_editor_cannot_manage_members` | I | — |
| AC-022-1 | `test_prefill_link_encodes_values` | U | 日本語・記号の URL エンコード |
| AC-022-2 | `test_prefill_link_repeats_checkbox_params` | U | — |
| AC-022-3 | `test_prefill_page_without_published_version` | I | — |
| AC-023-1 | `test_editor_has_preview_link` | I | — |
| AC-023-2 | `test_internal_draft_api` | I・C | — |
| AC-024-1 | `test_delete_archived_form_enqueues_form_deleted` | I | Outbox の内容を JSON Schema で検証 |
| AC-024-2 | `test_delete_requires_archived_and_matching_slug` | I | — |
| AC-025-1 | `test_entry_api_returns_latest_version` | I・C | — |
| AC-025-2 | `test_entry_api_unpublished_and_archived` | I | — |
| AC-025-3 | `test_version_api` | I・C | — |
| AC-025-4 | `test_versions_list_api` | I・C | — |
| AC-025-5 | `test_permissions_api_matrix` | I | 5.8 の権限表をパラメーター化 |
| AC-025-6 | `test_internal_api_requires_allowed_service_token` | I | すべての内部 API をパラメーター化 |
