# 設計:フォーム定義と切り替え

### 5.5 フォーム定義の保存方法

#### 方針

- フォーム定義は 1 つの JSON ドキュメントとして、ドラフトは `FormDraft.definition`、公開版は `FormVersion.definition` に JSONB で保存する。セクション・質問をテーブルに分けない(公開版の不変コピーをそのまま作れ、responses・exports にそのまま渡せるため)
- 定義の形は `libs/form_definition` の Pydantic モデルで決め、そこから `contracts/schemas/form-definition.v1.json` を生成する。CI で生成結果とコミット済みファイルの一致を確認する
- ドラフトの各編集操作は「定義を読み込む → ドメイン関数で変更 → モデルで検証 → `revision` を 1 増やして保存」とする。`revision` は `UPDATE ... WHERE revision = <受け取った値>` で更新し、0 件なら 409
- 保存時の検証:Pydantic による形と値の範囲(以下の表)、保存しようとしている表示条件の参照先(AC-016-2)
- 公開時の検証:定義全体の相互参照。保存後の編集(質問の削除・移動)で参照が壊れることがあるため、公開時にもう一度確認する
- 質問キーと選択肢・行・列の ID は、定義の `next_key_no` と各質問の `next_option_no`・`next_row_no`・`next_column_no` で採番し、一度使った番号・キーは再利用しない(AC-012-1・AC-012-7・AC-013-7)
- 定義の形を変えるときは `schema_version` を上げ、古い版を読み込む変換関数を `libs/form_definition` に追加する。公開版は書き換えない

#### 定義の例

```json
{
  "schema_version": 1,
  "next_key_no": 2,
  "retired_keys": [],
  "title": "技大祭 来場者アンケート",
  "description": "ご来場ありがとうございます。",
  "settings": {
    "show_progress_bar": true,
    "confirmation_message": "回答を記録しました。",
    "show_submit_another_link": true,
    "closed_message": "このフォームは現在回答を受け付けていません。",
    "logging_notice": "このフォームでは、アンケートの改善のために回答中の操作を記録します。…",
    "privacy_policy_url": null,
    "shuffle_questions": false
  },
  "sections": [
    {
      "id": "6f1c2c4e-…",
      "title": "あなたについて",
      "description": "",
      "condition": null,
      "items": [
        {
          "id": "0b7e9a10-…",
          "key": "q1",
          "type": "radio",
          "title": "あなたの立場を教えてください",
          "description": "",
          "required": true,
          "condition": null,
          "config": {
            "options": [{"id": "o1", "label": "一般の来場者"}, {"id": "o2", "label": "学生"}],
            "next_option_no": 3,
            "allow_other": false,
            "shuffle_options": false
          },
          "validation": null
        }
      ]
    },
    {
      "id": "a3d9f2b1-…",
      "title": "学生の方へ",
      "description": "",
      "condition": {
        "match": "all",
        "rules": [{"source": "answer", "item_id": "0b7e9a10-…", "op": "equals", "value": "o2"}]
      },
      "items": []
    }
  ]
}
```

#### フォーム設定(`settings`)

| 項目 | 型・制約 | 既定値 |
|---|---|---|
| `show_progress_bar` | 真偽値 | false |
| `confirmation_message` | 2,000 文字以内 | 「回答を記録しました。」 |
| `show_submit_another_link` | 真偽値 | true |
| `closed_message` | 2,000 文字以内 | 「このフォームは現在回答を受け付けていません。」 |
| `logging_notice` | 1〜4,000 文字 | 記録する内容・目的・記録停止の方法を説明する定型文(T-026 で作成し、G7 で確定) |
| `privacy_policy_url` | `https://` で始まる URL、または null | null |
| `shuffle_questions` | 真偽値(FR-018) | false |

#### 質問形式と設定

| `type` | 名称 | `config` の項目と制約 | 既定値 |
|---|---|---|---|
| `short_text` | 記述式 | なし | — |
| `paragraph` | 段落 | なし | — |
| `radio` | ラジオボタン | `options`(1〜100 個。`id` は `o<n>`、`label` 1〜500 文字・重複不可)、`next_option_no`、`allow_other`、`shuffle_options` | 選択肢「選択肢 1」1 つ、false、false |
| `checkbox` | チェックボックス | `radio` と同じ | 同上 |
| `dropdown` | プルダウン | `options`、`next_option_no`、`shuffle_options` | 選択肢「選択肢 1」1 つ、false |
| `file_upload` | ファイルアップロード | `allowed_kinds`(下表から 1 つ以上)、`max_files`(1・5・10)、`max_file_size_mb`(1・10) | `["image", "pdf"]`、1、10 |
| `linear_scale` | 均等目盛 | `min`(0・1)、`max`(2〜10)、`min_label`・`max_label`(100 文字以内) | 1、5、空、空 |
| `rating` | 評価 | `levels`(3〜10)、`icon`(`star`・`heart`・`thumb_up`) | 5、`star` |
| `radio_grid` | 選択式(グリッド) | `rows`(1〜50 個、`id` は `r<n>`)、`columns`(1〜20 個、`id` は `c<n>`)、ラベルはどちらも 1〜500 文字・重複不可、`next_row_no`、`next_column_no`、`require_each_row`、`limit_one_per_column`、`shuffle_rows` | 行「行 1」・列「列 1」各 1 つ、false、false、false |
| `checkbox_grid` | チェックボックス(グリッド) | `radio_grid` と同じ | 同上 |
| `date` | 日付 | `include_year`、`include_time` | true、false |
| `time` | 時刻 | `kind`(`time`・`duration`) | `time` |
| `text_block` | 説明ブロック | なし(`required`・`validation` を持たない) | — |

ファイルの種類(`allowed_kinds`)と中身の判定方法(AC-040-2):

| 値 | 拡張子 |
|---|---|
| `document` | .doc .docx .odt .txt .rtf |
| `spreadsheet` | .xls .xlsx .ods .csv |
| `presentation` | .ppt .pptx .odp |
| `pdf` | .pdf |
| `image` | .jpg .jpeg .png .gif .webp .heic |
| `video` | .mp4 .mov |
| `audio` | .mp3 .m4a .wav |

| 拡張子 | 中身の判定 |
|---|---|
| .txt .csv | UTF-8 または Shift_JIS としてデコードでき、NUL(0x00)を含まない |
| .rtf | 先頭が `{\rtf` |
| .docx .xlsx .pptx .odt .ods .odp | 先頭が ZIP のシグネチャ(`PK\x03\x04`) |
| .doc .xls .ppt | 先頭が OLE2 のシグネチャ(`D0 CF 11 E0 A1 B1 1A E1`) |
| 上記以外 | filetype が判定した種類の拡張子が、ファイルの拡張子と一致する。filetype は JPEG を `jpg` と判定するため、`.jpeg` は `jpg` とみなす |

#### 回答画面の入力要素・回答値・CSV での表現

回答画面の入力要素の `name` は `q.{key}`(グリッドは `q.{key}.{行ID}`、「その他」の文字は `q.{key}.other`)とする。

| `type` | 入力要素 | 回答値の正規形(`answers` の値) | CSV での表現 |
|---|---|---|---|
| `short_text` | `input type=text`(maxlength 1,000) | 文字列(前後の空白を除く。空文字は未回答) | そのまま |
| `paragraph` | `textarea`(maxlength 10,000) | 文字列(同上) | そのまま(改行を含む) |
| `radio` | `fieldset` + `input type=radio`(+「その他」と `input type=text`) | `{"option_id": "o1"}` または `{"other": "文字"}` | 選択肢ラベル、または「その他」の文字 |
| `checkbox` | `fieldset` + `input type=checkbox`(+「その他」) | `{"option_ids": ["o1", "o3"], "other": null}` | 選択肢の順にラベルを `, ` で連結し、「その他」の文字を最後に付ける |
| `dropdown` | `select`(先頭は空の「選択」) | `{"option_id": "o1"}` | 選択肢ラベル |
| `file_upload` | `input type=file`(`accept` 付き、`max_files` > 1 なら `multiple`) | `["{file_id}", …]` | `https://{host}/uploads/{file_id}` を `, ` で連結 |
| `linear_scale` | `fieldset` + `input type=radio`(両端ラベル付き) | 整数 | 数値 |
| `rating` | `fieldset` + `input type=radio`(アイコン付きラベル) | 整数(1〜`levels`) | 数値 |
| `radio_grid` | 行ごとの `fieldset` + `input type=radio` | `{"r1": "c2", …}` | 行ごとの列 `タイトル [行ラベル]` に列ラベル |
| `checkbox_grid` | 行ごとの `fieldset` + `input type=checkbox` | `{"r1": ["c1", "c3"], …}` | 行ごとの列に、列ラベルを `, ` で連結 |
| `date` | 年あり:`input type=date`(時刻ありは `datetime-local`)/ 年なし:月・日の `select`(時刻ありは + `input type=time`) | `"2027-09-18"`・`"2027-09-18T10:30"`・`"--09-18"`・`"--09-18T10:30"` | `2027/09/18`・`2027/09/18 10:30`・`09/18`・`09/18 10:30` |
| `time` | `time`:`input type=time` / `duration`:時・分・秒の `input type=number` | `"10:30"`・`"01:15:00"` | 同じ文字列 |

#### 検証ルール(`validation`、FR-015・FR-035)

```json
{"kind": "number", "op": "between", "value": 10, "value2": 20, "error_message": null}
```

| 対象 | `kind` | `op` | `value`(・`value2`) |
|---|---|---|---|
| 記述式 | `number` | `gt`・`ge`・`lt`・`le`・`eq`・`ne`・`between`・`not_between`・`is_number`・`is_integer` | 数値(`between` 系は 2 つ。`is_*` はなし) |
| 記述式 | `text` | `contains`・`not_contains`・`email`・`url` | 文字列 500 文字以内(`email`・`url` はなし) |
| 記述式・段落 | `length` | `max_chars`・`min_chars` | 正の整数 |
| 記述式・段落 | `regex` | `contains`・`not_contains`・`matches`・`not_matches` | 正規表現 200 文字以内(RE2 の構文。`matches` は全体一致) |
| チェックボックス | `selection` | `at_least`・`at_most`・`exactly` | 選択肢数以下の正の整数 |

- `error_message` は 200 文字以内。未指定なら既定のメッセージを表示する
- 回答の前後の空白を除いてから判定する
- 数値:半角の `^-?\d+(\.\d+)?$` に一致するものだけを数値とする(全角数字・指数表記・桁区切りは数値としない)。`is_integer` は `^-?\d+$`。比較は `Decimal` で行う。`between` は `value` 以上 `value2` 以下(両端を含む)、`not_between` はその否定
- `email` は Django の `EmailValidator`、`url` は `URLValidator(schemes=["http", "https"])` で判定する
- 正規表現は RE2(`google-re2`)で評価する。RE2 は入力の長さに比例する時間で動くため、回答者の入力(最大 10,000 文字)に対して処理が極端に遅くならない

#### 公開時検証のエラーコード

| コード | 内容 |
|---|---|
| `schema_invalid` | Pydantic による形・値の範囲の検証エラー |
| `no_questions` | 質問(説明ブロック以外)が 1 つもない |
| `duplicate_key` | 質問キーの重複 |
| `condition_forward_reference` | 表示条件が同じ・後ろのセクションの質問を参照している |
| `condition_unknown_item` | 表示条件の参照先の質問がない |
| `condition_unknown_option` | 表示条件の値の選択肢がない |
| `condition_invalid_op` | 参照先の質問形式で使えない演算子 |
| `validation_invalid` | 検証ルールが質問の設定と矛盾する(例:選択数が選択肢数を超える) |
| `upload_limit_exceeded` | 1 つのセクションのファイルアップロード質問の `max_files` × `max_file_size_mb` の合計が 100MB を超える(AC-014-2) |

### 5.7 時間帯・属性によるフォームの切り替え

入口の URL は `/f/{slug}` の 1 つとし、表示するセクション・アイテムを**表示条件**で切り替える。フォームを丸ごと切り替える仕組みは作らない(セクション単位の表示条件で同じことができるため)。

- **属性による切り替え**:冒頭のセクションに属性を聞く質問(例:「あなたの立場」)を置き、後ろのセクション・アイテムにその回答を参照する条件を付ける(確認済みの方針:属性は冒頭の質問の回答のみで判定)
- **時間帯による切り替え**:回答セッションの開始時刻を参照する条件を付ける。開始時刻で判定するため、回答の途中で時刻をまたいでも表示は変わらない
- 受付期間(FR-020)はフォーム全体の受付可否であり、表示条件とは別に扱う

#### 条件の形式

```json
{
  "match": "all",
  "rules": [
    {"source": "answer", "item_id": "<質問のID>", "op": "equals", "value": "o2"},
    {"source": "started_at", "op": "time_range", "from": "2027-09-18T10:00:00+09:00", "to": "2027-09-18T12:00:00+09:00"}
  ]
}
```

- `match` は `all`(すべて満たす)または `any`(いずれかを満たす)。ルールは 1〜10 個。入れ子にはしない
- `answer` のルールは、条件を付けたセクション・アイテムより**前のセクション**にある質問だけを参照できる
- `started_at` の `time_range` は `from` 以上 `to` 未満(両端を含む検証ルールの `between` と区別するため、別の名前にしている)

#### 演算子

| 参照する質問形式 | 演算子 | `value` |
|---|---|---|
| ラジオボタン・プルダウン | `equals`・`not_equals` | 選択肢 ID(「その他」は `other`) |
| チェックボックス | `includes`・`not_includes` | 選択肢 ID(「その他」は `other`) |
| 均等目盛・評価 | `equals`・`not_equals`・`gte`・`lte` | 整数 |
| 説明ブロック以外のすべて | `answered`・`not_answered` | なし |
| (開始時刻) | `time_range` | `from`・`to` |

#### 評価のルール(responses の `conditions` モジュールに実装)

1. 未回答の質問を参照するとき、`equals`・`includes`・`gte`・`lte`・`answered` は偽、`not_equals`・`not_includes`・`not_answered` は真とする
2. 表示されていない質問の回答は、未回答として扱う
3. 評価は先頭のセクションから順に行う。セクションの条件が真ならそのセクションを表示し、その中のアイテムの条件を評価する。表示された質問の回答だけを次の評価に使う
4. 送信時は、このルールで表示される質問の回答だけを `Response.answers` に保存する(戻って属性を変えた場合に、表示されなくなった質問の下書き回答は保存しない)

#### 遷移先と進行率

- 「次へ」:現在のセクションより後ろで、表示条件が真になる最初のセクションへ進む。なければ現在のセクションが最後であり、「送信」ボタンを表示する
- 「戻る」:`section_history` の 1 つ前のセクションへ戻る
- 進行率:表示対象のセクション(現時点の回答で表示条件が真になるもの)の一覧を N 個、その中で現在のセクションの位置を 0 始まりで i とすると、`floor(100 × i ÷ N)`。N が 1 なら進行状況バーを出さない
