# 機能要件

## 3. 機能要件

### 3.1 記述ルール

- 担当サービスは 5.1 のサービス名で書く。`libs/` は共通ライブラリを指す
- 優先度は 2027 年 9 月の技大祭での本番利用を基準にする
  - **Must**:本番に必須。2027-03-12 までに完成させる
  - **Should**:本番であると良い。2027-03-31 までに完成させる。遅れた場合は G5 で扱いを決める
  - **Could**:余裕があれば作る。スケジュールが遅れたら最初に削る
- 受け入れ条件の ID は `AC-<要件番号>-<連番>` とし、テストに `@pytest.mark.ac("AC-001-1")` の形で付ける(6.2)
- 画面のパスや API は 5.3 を、フォーム定義の項目は 5.5 を参照する

### 3.2 要件一覧

| ID | 要件 | 担当 | 優先度 |
|---|---|---|---|
| FR-001 | Google アカウントでのログイン | auth | Must |
| FR-002 | 許可リストによる利用制限 | auth | Must |
| FR-003 | 許可リストの管理 | auth | Must |
| FR-004 | ログアウト | auth | Must |
| FR-005 | 作成者向け画面のアクセス制御 | libs(auth・forms・responses・exports が使用) | Must |
| FR-006 | ユーザー照会内部 API | auth | Should |
| FR-010 | フォームの作成・一覧・アーカイブ | forms | Must |
| FR-011 | セクションの編集 | forms | Must |
| FR-012 | アイテムの編集 | forms | Must |
| FR-013 | 質問形式の定義(ファイルアップロード以外) | forms | Must |
| FR-014 | ファイルアップロード質問の定義 | forms | Should |
| FR-015 | 回答の検証ルールの定義 | forms | Should |
| FR-016 | 表示条件の定義 | forms | Must |
| FR-017 | フォーム設定 | forms | Must |
| FR-018 | シャッフル設定 | forms | Could |
| FR-019 | 公開 | forms | Must |
| FR-020 | 受付状態と受付期間 | forms | Must |
| FR-021 | 共同編集者の管理 | forms | Should |
| FR-022 | 事前入力リンクの作成 | forms | Must |
| FR-023 | プレビューの導線と下書き API | forms | Should |
| FR-024 | フォームの完全削除 | forms | Must |
| FR-025 | フォーム情報の内部 API | forms | Must |
| FR-030 | 回答セッションの開始 | responses | Must |
| FR-031 | 受付停止・受付期間外の表示 | responses | Must |
| FR-032 | 回答画面の表示 | responses | Must |
| FR-033 | ページ遷移と表示条件の評価 | responses | Must |
| FR-034 | 必須・値の形式チェック | responses | Must |
| FR-035 | 検証ルールの適用 | responses | Should |
| FR-036 | 送信と完了画面 | responses | Must |
| FR-037 | 進行状況バー | responses | Must |
| FR-038 | 事前入力の適用 | responses | Must |
| FR-039 | 回答セッションの再開 | responses | Must |
| FR-040 | ファイルアップロード回答 | responses | Should |
| FR-041 | クライアントイベントの送信 | responses | Must |
| FR-042 | サーバーイベントの送信 | responses | Must |
| FR-043 | 行動ログの説明と記録停止 | responses | Must |
| FR-044 | シャッフル表示 | responses | Could |
| FR-045 | プレビュー表示 | responses | Should |
| FR-046 | 回答データ内部 API | responses | Must |
| FR-047 | アップロードファイルのダウンロード | responses | Should |
| FR-048 | 未送信の回答セッションのファイル削除 | responses | Should |
| FR-049 | フォーム削除時の回答データ削除 | responses | Must |
| FR-050 | クライアントイベント受付 API | events | Must |
| FR-051 | メッセージ受付 | events | Must |
| FR-052 | 記録停止時のイベント削除 | events | Must |
| FR-053 | イベント取得 API | events | Must |
| FR-054 | セッション要約 API | events | Must |
| FR-055 | フォーム削除時のイベント削除 | events | Must |
| FR-060 | エクスポート画面・権限・記録 | exports | Must |
| FR-061 | 回答CSV | exports | Must |
| FR-062 | 未送信の回答セッションを含む回答CSV | exports | Should |
| FR-063 | 行動ログCSV | exports | Must |
| FR-064 | セッション要約CSV | exports | Must |
