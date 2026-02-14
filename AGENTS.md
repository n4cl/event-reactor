# event-reactor 運用ガイド（Codex / Spec-Kit）

このファイルは、Codex が本リポジトリで作業する際の実行ルールを定義する。

## 目的

- 仕様駆動（Spec-Kit）を前提に、実装前に仕様と検証計画を揃える。
- セッションが変わっても、同じ開始手順で開発を再現できる状態を保つ。

## 基本方針

- 変更前に `.specify/memory/constitution.md` を確認する。
- 仕様変更を含む作業は、`spec -> plan -> tasks` の成果物を先に用意する。
- 実装を先に進めない。先に不足ドキュメントを作る。

## 開始ゲート（毎回必須）

1. `specify check`
2. `SPECIFY_FEATURE=001-<feature> .specify/scripts/bash/check-prerequisites.sh --paths-only`
3. `SPECIFY_FEATURE=001-<feature> .specify/scripts/bash/check-prerequisites.sh --json`

`--json` が失敗した場合は、欠けている成果物を作成してから実装に進む。

## develop ブランチ運用

- 当面は feature ブランチを作らず `develop` で進める。
- そのため、Spec-Kit の参照先は `SPECIFY_FEATURE` 環境変数で明示する。
- 例:
  - `SPECIFY_FEATURE=001-core-workflow`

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
