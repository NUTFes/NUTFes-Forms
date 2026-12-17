---
name: implement-task
description: docs/tasks.md のタスクを 1 つ実装して Draft PR を出すときの作業手順と完了条件(仕様書 9.1)。
disable-model-invocation: true
argument-hint: <タスク ID(例:T-002)>
---

# タスクの実装

対象タスク:`$ARGUMENTS`。`docs/tasks.md` の定義と、担当の GitHub Issue を読んでから始める。

### 9.1 共通の作業手順と完了条件

**作業手順**(Claude Code の 1 タスクの流れ)

1. **情報収集**:`CLAUDE.md` を読む → 対象タスク(`docs/tasks.md`)、対象サービスの要件(`docs/requirements/<サービス>.md`)、タスクが参照する設計(`docs/design/`)を読む → `contracts/` と既存コードを読む
2. **計画**:変更するファイル、書くテスト(AC との対応)、想定行数(数え方は 7.2 のステージ 2 (b))を担当 Issue にコメントで書く。700 行を超えそうなら分割案を書いて人間に確認する
3. **テスト作成(Red)**:9.3 の「先に書くテスト」を書き、失敗することを確認して `test:` でコミットする
4. **実装(Green)**:テストが通る最小の実装をして `feat:` などでコミットする
5. **リファクタリング**:テストを通したまま整理して `refactor:` でコミットする(不要なら省略)
6. **テスト実行**:`make check SERVICE=<サービス>`(Lint・型チェック・テスト・カバレッジ・境界検査)をローカルで通す
7. **PR の提出**:ブランチを push して Draft PR を作る。本文に `Closes #<担当 Issue の番号>` を書く。以後は 8.2(`docs/process.md`)に従う

**共通の完了条件(DoD)**:すべてのタスクは、9.3 に書いた個別の完了条件に加えて次を満たすこと。

- CI の `ci-passed` と `pr-meta` が成功している
- 対応する AC すべてに `@pytest.mark.ac` 付きのテストがあり、成功している
- AI レビューの指摘がすべて解消済み(8.2)で、`ai-reviewed` ラベルが付いている
- 契約・設定・運用に関わる変更は、`contracts/`・`services/<サービス>/README.md`・`deploy/.env.example` に反映されている
- PR が担当 Issue に結び付いていて、`CLAUDE.md` の決定事項・判明した前提が更新されている
- 指示役が承認している
