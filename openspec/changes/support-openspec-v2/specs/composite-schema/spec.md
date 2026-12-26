# Spec Delta

## ADDED Requirements

### Requirement: 本家 spec-driven の記述への追従
proposal, specs, design, tasks の instruction とテンプレートは、基準とする本家 `spec-driven` の記述をすべて SHALL 含む。kit 独自の規約は、本家の記述を書き換えずに追記する。例外は、スキーマの name と description、および tasks の依存関係とする。基準とする OpenSpec のバージョンは `UPSTREAM.md` に記録する。

#### Scenario: 本家スキーマとの比較
- **WHEN** `UPSTREAM.md` に記録されたバージョンの OpenSpec で、`spec-driven` と `spec-driven-e2e-mockup` の change の指示をアーティファクトごとに取得する
- **THEN** proposal, specs, design の指示とテンプレートは両者で一致する
- **AND** tasks の指示は、本家の指示の後ろに kit の規約が続く形になる

#### Scenario: strict 検証の基準が specs の指示に届く
- **WHEN** 導入済みのプロジェクトで `openspec instructions specs --change <name>` を実行する
- **THEN** 各シナリオに WHEN または GIVEN と THEN が必要であることが出力に含まれる
- **AND** 要件の説明を 500 字以内にすることが出力に含まれる

#### Scenario: 既存 spec の調べ方が proposal の指示に届く
- **WHEN** 導入済みのプロジェクトで `openspec instructions proposal --change <name>` を実行する
- **THEN** `openspec list --specs` で既存の capability を確認する手順が出力に含まれる

## MODIFIED Requirements

### Requirement: test-plan と tasks での VC の扱い
test-plan は mockup-compare の VC-ID を参照し、E2E 観点（TP-ID）との重複を避ける。tasks は、TP-ID ごとと VC-ID ごとに、1:1 の実装タスクを SHALL 列挙する。各タスクには `@<change-id>` と、`@TP-NNN` または `@VC-NNN` のタグ名を明記する。各タスクは、対象の振る舞いや画面を実装するタスク群の中に置く。複数のタスク群にまたがるものは、振る舞いや画面が完成する最後のタスク群に置く。

#### Scenario: tasks のトレーサビリティ
- **WHEN** test-plan に TP-001〜TP-003、mockup-compare に VC-001〜VC-002 がある change で tasks を作成する
- **THEN** tasks.md には、TP 3 件と VC 2 件それぞれに対応する実装タスクが 1 件ずつ含まれ、タグ名が明記されている

#### Scenario: テストの実装タスクの置き場所
- **WHEN** 導入済みのプロジェクトで `openspec instructions tasks --change <name>` を実行する
- **THEN** TP と VC の実装タスクを、対象の振る舞いや画面を実装するタスク群の中に置く指示が出力に含まれる
- **AND** 複数のタスク群にまたがるものを、振る舞いや画面が完成する最後のタスク群に置く指示が出力に含まれる

#### Scenario: tasks のテンプレート
- **WHEN** 導入済みのプロジェクトで tasks のテンプレートを取得する
- **THEN** E2E テストやモック比較テストの実装タスクだけを集めた独立した見出しは含まれない
