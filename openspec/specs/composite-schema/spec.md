# composite-schema Specification

## Purpose
E2E テスト観点とモックアップ比較観点の両方を、1 つの OpenSpec カスタムスキーマ `spec-driven-e2e-mockup` で扱えるようにする。仕様シナリオから E2E テストとモック比較テストまでを追跡できる状態にする。

## Requirements

### Requirement: アーティファクト構成と依存順序
スキーマ `spec-driven-e2e-mockup` は、アーティファクト proposal, specs, design, mockup-compare, test-plan, tasks を SHALL 定義する。依存関係は次のとおりとする。
- specs と design は proposal に依存する
- mockup-compare は specs に依存する
- test-plan は specs と mockup-compare に依存する
- tasks は specs, design, test-plan に依存する
- apply は tasks を要求する

#### Scenario: 新規 change の初期状態
- **WHEN** `schema: spec-driven-e2e-mockup` のプロジェクトで `openspec new change <name>` を実行し、続けて `openspec status --change <name>` を実行する
- **THEN** proposal が ready になる
- **AND** mockup-compare は specs 待ち、test-plan は specs と mockup-compare 待ち、tasks は specs, design, test-plan 待ちとして blocked に表示される

#### Scenario: スキーマの構造検証
- **WHEN** 導入先で `openspec schema validate spec-driven-e2e-mockup` を実行する
- **THEN** エラー無しで終了する

### Requirement: spec-driven-e2e との互換
proposal, specs, design, test-plan, tasks の instruction とテンプレートは、取り込み元の `spec-driven-e2e` と同じ内容を SHALL 維持する。差分は、モック比較に関する追記に限る。

#### Scenario: e2e 由来アーティファクトの内容
- **WHEN** 取り込み元 `spec-driven-e2e` と本スキーマの test-plan の instruction を比較する
- **THEN** 差分は mockup-compare への参照と VC-ID の扱いに関する追記だけである

### Requirement: mockup-compare アーティファクト
mockup-compare アーティファクトは `mockup-compare.md` を SHALL 生成する。仕様シナリオのうち見た目に関わるものを、モックとの比較観点に翻訳する。各観点には VC-001 からの連番 ID を振り、次の項目を記録する。
- 対応シナリオ
- 対応モックファイル（モックルート相対のパス）
- 比較状態（操作で到達する状態の意図）
- ビューポート
- 比較範囲（ページ全体または領域の意図）
- マスク・非表示の対象とその理由
- 許容差分率

モックと比較しないシナリオは、理由とともに「比較対象外」に SHALL 列挙する。

#### Scenario: 見た目に関わるシナリオの網羅
- **WHEN** specs に画面表示に関わるシナリオが 3 件あり、そのうち 1 件に対応するモックが無い状態で mockup-compare を作成する
- **THEN** 2 件は VC-001, VC-002 として観点一覧に載る
- **AND** 残り 1 件は「対応モックなし」という理由とともに比較対象外の表に載る

#### Scenario: セレクタを書かない
- **WHEN** mockup-compare の instruction を参照する
- **THEN** セレクタや URL といった実装詳細を書かないこと、そして新しい仕様を定義しないことが明記されている

#### Scenario: 画面変更が無い change
- **WHEN** specs に画面表示に関わるシナリオが無い
- **THEN** mockup-compare.md は「比較対象なし」とその理由だけを記載したファイルとして作成される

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

### Requirement: config の context への規約の注入
導入後の `openspec instructions <artifact>` の `<project_context>` には、E2E 規約とモック比較規約の参照行が SHALL 含まれる。モック比較規約の参照行は、モックルートと `mockup-compare-review` スキルを指す。

#### Scenario: context の受け渡し
- **WHEN** 導入済みのプロジェクトで `openspec instructions mockup-compare --change <name>` を実行する
- **THEN** 出力の project_context に、モックルートのパスとモック比較タグ（`@VC-NNN`）の規約行が含まれる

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
