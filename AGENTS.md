# event-reactor 運用ガイド（Codex / Spec-Kit）

このファイルは、Codex が本リポジトリで作業する際の実行ルールを定義する。

## 目的

- 仕様駆動（Spec-Kit）を前提に、実装前に仕様と検証計画を揃える。
- セッションが変わっても、同じ開始手順で開発を再現できる状態を保つ。

## 基本方針

- 変更前に `.specify/memory/constitution.md` を確認する。
- 仕様変更を含む作業は、`specify -> clarify -> plan -> tasks -> analyze -> implement` の順で進める。
- 実装を先に進めない。先に不足ドキュメントを作る。

## 開始ゲート（毎回必須）

1. `specify check`
2. `.specify/memory/constitution.md` を確認する。
3. 対象機能の `spec.md / plan.md / tasks.md` が存在し、最新化されていることを確認する。
4. 実装開始前は、フェーズに応じて公式フロー順で `speckit` コマンドを実行する。
   - 仕様作成: `/speckit.specify`
   - 不明点整理（必要時）: `/speckit.clarify`
   - 設計: `/speckit.plan`
   - タスク分解: `/speckit.tasks`
   - 実装前分析（推奨）: `/speckit.analyze`
   - 実装: `/speckit.implement`

公式参照:
- https://github.com/github/spec-kit

## develop ブランチ運用

- 当面は feature ブランチを作らず `develop` で進める。
- 公式フローを維持しつつ、変更単位は `specs/` 配下の成果物で管理する。

## 成果物ルール

- `spec.md`: 要件と受け入れ条件
- `plan.md`: 技術方針と設計判断
- `tasks.md`: 実装順序と検証タスク

軽微変更で省略する場合でも、以下は必ず残す。
- 変更意図
- 影響範囲
- 検証手順と結果

## 実装前チェック

- 対象の `spec.md / plan.md / tasks.md` が存在すること
- 検証コマンドが定義されていること
- 破壊的変更はロールバック方針を記録済みであること

未充足がある場合、実装ではなくドキュメント更新を先に行う。

## コミットメッセージ規約

- コミットメッセージの正本は `commit-message.md` とする。
- コミット作成前に `commit-message.md` を参照し、記載ルールに厳密に従う。
