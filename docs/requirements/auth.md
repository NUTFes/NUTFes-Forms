# 機能要件:auth・libs

### 3.3 認証(auth・libs)

#### FR-001 Google アカウントでのログイン(auth / Must)
作成者は Google アカウント(OpenID Connect)でログインする。ログインに成功すると、auth が署名した JWT を Cookie `nf_session` に設定する(5.8)。

- **AC-001-1** Given 許可リストに登録済みで有効なアカウント / When Google の認可後に正しい `state` と `code` で `/auth/google/callback` に戻る / Then `nf_session` Cookie(HttpOnly・Secure・SameSite=Lax・Path=/)に JWT が設定され、`next` の相対パス(未指定なら `/manage/`)へ 302 でリダイレクトされる
- **AC-001-2** Given ログイン開始時と異なる `state` / When callback に戻る / Then 400 を返し、Cookie を設定しない
- **AC-001-3** Given `next=https://evil.example/` のような外部 URL や `//` で始まる値 / When ログインに成功する / Then `/manage/` にリダイレクトされる
- **AC-001-4** Given 発行された JWT / When JWKS の公開鍵で検証する / Then `iss`・`aud`・`sub`・`email`・`name`・`role`・`iat`・`exp` を持ち、`exp` は `iat` に 5.8 の有効期間を足した値である
- **AC-001-5** Given ID トークンの `email_verified` が false / When callback に戻る / Then 403 を返す

#### FR-002 許可リストによる利用制限(auth / Must)
auth の User テーブルに登録された有効なアカウントだけがログインできる(【仮定】Q-03)。

- **AC-002-1** Given 許可リストにないメールアドレス / When callback に戻る / Then 403 で「このアカウントは利用できません」を表示し、Cookie を設定しない
- **AC-002-2** Given `is_active=false` のユーザー / When callback に戻る / Then 403 を返す
- **AC-002-3** Given 許可リストに `Taro@Example.com` が登録済み / When `taro@example.com` でログインする / Then ログインできる(メールアドレスは小文字にして比較する)
- **AC-002-4** Given 初回ログイン / When ログインに成功する / Then Google の `sub` を User に保存する。Given 保存済みの `sub` と異なる `sub` / When 同じメールアドレスでログインする / Then 403 を返す

#### FR-003 許可リストの管理(auth / Must)
システム管理者が、作成者として利用できるアカウントを登録・無効化する。

- **AC-003-1** Given システム管理者 / When メールアドレスと役割(`creator` または `system_admin`)を指定して登録する / Then `is_active=true` のユーザーが作られ、一覧に表示される
- **AC-003-2** Given `creator` のユーザー / When `/auth/users` にアクセスする / Then 403 を返す
- **AC-003-3** Given システム管理者 / When 他のユーザーを無効化する / Then `is_active=false` になり、以後そのユーザーはログインできない
- **AC-003-4** Given ユーザーが 1 人もいない / When `python manage.py create_system_admin <email>` を実行する / Then そのメールアドレスのシステム管理者が作られる
- **AC-003-5** Given システム管理者 / When 自分自身を無効化しようとする / Then 400 を返し、状態は変わらない
- **AC-003-6** Given 登録済みのメールアドレス、または形式が不正なメールアドレス / When 登録する / Then 400 とエラーメッセージを返し、ユーザーは作られない

#### FR-004 ログアウト(auth / Must)

- **AC-004-1** Given ログイン中 / When `POST /auth/logout` を送る / Then `nf_session` Cookie が削除(Max-Age=0)され、`/auth/login` にリダイレクトされる
- **AC-004-2** Given ログイン中 / When `GET /auth/logout` を開く / Then ログアウトの確認画面(auth の CSRF トークン付きの POST フォーム)を表示し、ログアウトはしない。他サービスの画面の「ログアウト」は、この確認画面へのリンクにする

#### FR-005 作成者向け画面のアクセス制御(libs / Must)
`libs/nutfes_common` のミドルウェアが `nf_session` の JWT を検証し、auth・forms・responses・exports の作成者向け画面で利用者を識別する。auth は JWKS を取得せず、自分の公開鍵を設定で直接渡す。

- **AC-005-1** Given Cookie なし / When 作成者向け画面にアクセスする / Then `/auth/login?next={元のパス}` に 302 でリダイレクトされる
- **AC-005-2** Given 期限切れ、署名不正、または `aud` が異なる JWT / When アクセスする / Then AC-005-1 と同じ動作になる
- **AC-005-3** Given 有効な JWT / When アクセスする / Then リクエストに利用者情報(`user_id`・`email`・`role`)が設定される
- **AC-005-4** Given JWKS の取得に失敗し、キャッシュもない / When アクセスする / Then 503 を返す(ログイン済みとして扱わない)

#### FR-006 ユーザー照会内部 API(auth / Should)
forms が共同編集者を追加するときに、メールアドレスからユーザーを照会する。

- **AC-006-1** Given 登録済みのユーザー / When `GET /internal/auth/v1/users/lookup?email=` を呼ぶ / Then 200 で `user_id`・`email`・`display_name`・`is_active` を返す
- **AC-006-2** Given 未登録のメールアドレス / When 呼ぶ / Then 404 を返す
- **AC-006-3** Given サービストークンなし、または許可されていない呼び出し元のトークン / When 呼ぶ / Then 401 を返す

### 6.2 要件ごとに先に書くテスト(抜粋)

#### auth・libs

| AC | テスト名 | 種類 | 検証の要点 |
|---|---|---|---|
| AC-001-1 | `test_callback_sets_session_cookie_and_redirects` | I | Google のトークン交換と ID トークンを respx・テスト鍵で用意し、Cookie の属性まで確認 |
| AC-001-2 | `test_callback_rejects_state_mismatch` | I | — |
| AC-001-3 | `test_login_ignores_external_next_url` | U | `https://evil.example/`・`//evil`・`/manage/x` をパラメーター化 |
| AC-001-4 | `test_issued_jwt_has_required_claims` | U | 時刻を固定して `exp` を確認 |
| AC-001-5 | `test_callback_rejects_unverified_email` | I | — |
| AC-002-1 | `test_callback_rejects_unlisted_email` | I | 403 の本文と Cookie なし |
| AC-002-2 | `test_callback_rejects_inactive_user` | I | — |
| AC-002-3 | `test_email_match_is_case_insensitive` | I | — |
| AC-002-4 | `test_first_login_binds_google_sub`、`test_callback_rejects_mismatched_sub` | I | — |
| AC-003-1 | `test_admin_can_add_user` | I | — |
| AC-003-2 | `test_creator_cannot_access_user_admin` | I | — |
| AC-003-3 | `test_deactivated_user_cannot_login` | I | — |
| AC-003-4 | `test_create_system_admin_command` | I | — |
| AC-003-5 | `test_admin_cannot_deactivate_self` | I | — |
| AC-003-6 | `test_add_user_rejects_duplicate_or_invalid_email` | I | — |
| AC-004-1 | `test_logout_clears_cookie` | I | — |
| AC-004-2 | `test_logout_get_shows_confirmation` | I | CSRF トークン付きのフォームがあり、Cookie が残っていること |
| AC-005-1 | `test_redirects_to_login_without_cookie` | U | RequestFactory で検証 |
| AC-005-2 | `test_rejects_expired_bad_signature_or_wrong_aud` | U | 3 パターンをパラメーター化 |
| AC-005-3 | `test_sets_request_user_for_valid_token` | U | — |
| AC-005-4 | `test_returns_503_when_jwks_unavailable` | U | — |
| AC-006-1 | `test_lookup_returns_user` | I・C | — |
| AC-006-2 | `test_lookup_returns_404_for_unknown_email` | I | — |
| AC-006-3 | `test_lookup_requires_allowed_service_token` | I | — |
