# 設計:回答セッションとログイン

### 5.6 回答セッションID(回答と行動ログを結び付けるID)

#### 発行

- 発行者は responses だけとする。`GET /f/{slug}` で新しい回答セッションが必要なとき(FR-030・FR-036・FR-038・FR-039 の条件)に `uuid.uuid4()` で生成する
- 回答セッションは開始時点の最新の公開版と開始時刻に固定され、途中で新しい版が公開されても変わらない

#### ブラウザでの保持

| 項目 | 値 |
|---|---|
| Cookie 名 | `nf_sid_{slug}` |
| 値 | Django の `signing` で署名した回答セッションID(salt `responses.session`) |
| 属性 | Path=`/f/{slug}`、Max-Age=86400(24 時間)、HttpOnly、Secure、SameSite=Lax |

有効な回答セッションとは、Cookie の署名が正しく、状態が `in_progress` で、最終操作から 24 時間以内のものをいう。`GET`・`POST /f/{slug}` のたびに Cookie を設定し直して Max-Age を延ばす(最終操作から 24 時間で切れるようにする)。

プレビュー用の回答セッション(FR-045)は、別の Cookie `nf_pid_{slug}`(Path=`/f/{slug}/preview`、その他の属性は同じ)で保持し、本番の回答セッションの Cookie には触れない。

#### ログトークン

クライアントイベントの送り主を確かめるため、responses がページを表示するたびにログトークンを発行し、`<meta name="nf-log-token">` に埋め込む。

| 項目 | 値 |
|---|---|
| 形式 | JWT(RS256)。responses が秘密鍵で署名し、events が公開鍵(環境変数)で検証する |
| クレーム | `iss`=`nutfes-forms-responses`、`aud`=`nutfes-forms-events`、`sid`(回答セッションID)、`fid`(フォーム ID)、`vid`(版 ID)、`iat`、`exp`=`iat` + 86,400 秒 |
| 発行しない場合 | 記録停止した回答セッション、プレビュー |

events は保存するイベントの `session_id`・`form_id`・`version_id` をトークンから取り、クライアントが送る値を信用しない。

#### 結び付けの全体像

| データ | 保存先 | 回答セッションIDの持ち方 |
|---|---|---|
| 回答セッション・下書き回答 | responses `Session.id` | 主キー |
| 回答 | responses `Response.session_id` | 主キー兼外部キー |
| アップロードファイル | responses `UploadedFile.session_id` | 外部キー |
| クライアントイベント | events `Event.session_id` | ログトークンの `sid` |
| サーバーイベント | events `Event.session_id` | メッセージの `data.session_id` |
| CSV | 3 種類すべて | 先頭列 `回答セッションID` |

#### 事前入力の値の形式(FR-022・FR-038)

| 質問形式 | パラメーター | 例 |
|---|---|---|
| 記述式・段落 | `p.{key}={文字列}` | `p.q1=%E5%A4%AA%E9%83%8E` |
| ラジオボタン・プルダウン | `p.{key}={選択肢ID}`、「その他」は `p.{key}.other={文字列}` | `p.q2=o1` |
| チェックボックス | 選択肢ごとに `p.{key}={選択肢ID}`、「その他」は `p.{key}.other={文字列}` | `p.q3=o1&p.q3=o2` |
| 均等目盛・評価 | `p.{key}={整数}` | `p.q4=3` |
| 日付・時刻 | 回答値の正規形(5.5) | `p.q5=2027-09-18`、`p.q6=10:30` |
| グリッド・ファイルアップロード | 対応しない(無視する) | — |

### 5.8 Google アカウントによるログインと権限管理

#### ログインの流れ

1. `/auth/google/start`:`state`・`nonce`・PKCE の値を生成し、署名付き Cookie(10 分)に入れて Google の認可画面へリダイレクトする(scope `openid email profile`)
2. `/auth/google/callback`:`state` を照合し、Authlib で code を交換し、ID トークンの署名・`iss`・`aud`・`exp`・`nonce` を検証する
3. `email_verified`、許可リスト(FR-002)、`sub` の一致を確認する
4. auth の秘密鍵で JWT を署名して `nf_session` Cookie に入れる

#### JWT

| 項目 | 値 |
|---|---|
| 署名 | RS256。ヘッダーに `kid` |
| クレーム | `iss`=`nutfes-forms-auth`、`aud`=`nutfes-forms`、`sub`(User.id)、`email`、`name`、`role`(`system_admin`・`creator`)、`iat`、`exp` |
| 有効期間 | 2 時間。リフレッシュはしない。期限切れなら再ログイン(Google 側のログインが残っていれば 1 クリック) |
| 公開鍵の配布 | `/auth/.well-known/jwks.json`。各サービスは起動時と 1 時間ごとに取得し、未知の `kid` を受け取ったら 1 分に 1 回まで再取得する |
| 鍵の交換 | 新しい鍵を JWKS に追加 → 2 時間後に署名鍵を切り替え → さらに 2 時間後に古い鍵を JWKS から外す |

無効化したユーザーの JWT は、上記の有効期間が切れるまで有効なままになる。【仮定】この猶予は許容する(Q-03)。

#### 権限

システムの役割は auth が、フォームごとの役割は forms が持つ。

| 操作 | system_admin | オーナー | 共同編集者 | その他の creator |
|---|---|---|---|---|
| フォームの作成 | ○ | — | — | ○ |
| フォーム一覧の表示 | すべて | 自分がメンバーのもの | 自分がメンバーのもの | 自分がメンバーのもの |
| ドラフト編集・公開・受付状態・事前入力・プレビュー(`can_edit`) | ○ | ○ | ○ | × |
| CSV・アップロードファイルのダウンロード(`can_export`) | ○ | ○ | ○ | × |
| メンバー管理・アーカイブ・完全削除 | ○ | ○ | × | × |
| 許可リストの管理 | ○ | × | × | × |

【仮定】CSV をダウンロードできるのはオーナー・共同編集者・システム管理者とする(Q-04)。

#### サービストークン

呼び出される側は、許可した呼び出し元のトークンだけを受け付ける(環境変数 `INTERNAL_ALLOWED_TOKENS="responses:<token>,exports:<token>"` の形式)。

| 呼び出される側 | 許可する呼び出し元 |
|---|---|
| auth | forms |
| forms | responses、exports |
| responses | exports、forms(メッセージ) |
| events | responses(メッセージ)、forms(メッセージ)、exports |
