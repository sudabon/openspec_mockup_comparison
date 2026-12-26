# Spec Delta

## ADDED Requirements

### Requirement: openspec init の案内
導入先が `openspec init` されていない場合、インストーラは次の手順として `openspec init --tools <tool>` を SHALL 表示する。あわせて、OpenSpec 2.1 以降ではスキルがグローバルに入ること、リポジトリに置く場合は `--scope project` を付けること、`--language` は付けないことを表示する。

#### Scenario: 未初期化のリポジトリ
- **WHEN** `openspec/specs/` が無いリポジトリで install を実行する
- **THEN** `openspec init --tools` の案内が表示される
- **AND** `--scope project` を付ける場合の説明と、それが OpenSpec 2.1 以降のオプションであることが表示される

#### Scenario: 初期化済みのリポジトリ
- **WHEN** `openspec init` 済みのリポジトリで install を実行する
- **THEN** `openspec init` の案内は表示されない

### Requirement: openspec init と openspec update の後の保持
kit が配置したファイルとリンク、および config.yaml の kit の行は、導入後に `openspec init` や `openspec update` を実行しても SHALL 保たれる。OpenSpec が config.yaml に追加した行を、kit の update は変更しない。

#### Scenario: スキルをリポジトリに置く導入先
- **WHEN** kit を導入したリポジトリで、`openspec init --tools claude --scope project` と `openspec update` を順に実行する
- **THEN** `.agents/skills/` の kit のスキルと、`.claude/skills/` からのリンクが変更されずに残る
- **AND** 続けて kit の update を実行すると「変更はありません」と表示され、config.yaml の `skillsScope` の行が残る

#### Scenario: スキルをグローバルに切り替える導入先
- **WHEN** スキルをリポジトリに置いた導入先で `openspec init --tools claude --scope global` を実行する
- **THEN** OpenSpec のスキルはリポジトリから消え、kit のスキルとリンクは残る

### Requirement: スキルの配置
インストーラは、`e2e-conventions` と `mockup-compare-review` の実体を `.agents/skills/<skill>/` に配置し、`.claude/skills/<skill>` からも同じ内容を読めるように SHALL する。

#### Scenario: 新規に導入する
- **WHEN** どちらの場所にも kit のスキルが無いリポジトリで install を実行する
- **THEN** 2 つのスキルの実体が `.agents/skills/` に作られる
- **AND** `.claude/skills/` の同名のパスは、それぞれの実体への相対リンクになる

#### Scenario: リンクを作れない環境
- **WHEN** シンボリックリンクの作成が拒否される環境で install を実行する
- **THEN** `.claude/skills/<skill>/` に同じ内容の通常ファイルが作られ、終了コードは 0 になる

#### Scenario: コピーで導入した環境で更新する
- **WHEN** リンクを作れない環境で、同じ内容のコピーが置かれたリポジトリに対して、`.agents/skills/<skill>/` の内容が変わる `update --force` を実行する
- **THEN** `.claude/skills/<skill>/` の内容も同じになり、内容が異なるという警告は表示されない

#### Scenario: 似た名前のファイルがある
- **WHEN** 利用者が `.claude/skills/` に kit のスキル名で始まる別のファイルを置いたリポジトリで install を実行する
- **THEN** そのファイルは変更も削除もされない

#### Scenario: 2 つのスキルディレクトリが同じ場所を指している
- **WHEN** `.claude/skills` 自体が `.agents/skills` へのリンクになっているリポジトリで install を実行する
- **THEN** スキルは `.agents/skills/` に 1 つずつだけ置かれ、自分自身を指すリンクは作られない

#### Scenario: 別の場所を指すリンクがある
- **WHEN** `.claude/skills/mockup-compare-review` が利用者の別のディレクトリを指すリンクになっている状態で install を実行する
- **THEN** そのリンクもリンク先も変更されず、警告が表示される

### Requirement: 旧配置のスキルの移行
`.claude/skills/<skill>/` に kit のスキルの実体がある導入先では、インストーラはその内容を失わずに `.agents/skills/<skill>/` へ移し、元の場所をリンクに SHALL 置き換える。移行はスキルごとに判定する。

#### Scenario: 編集されていないスキル
- **WHEN** 0.1.0 で導入し、スキルを編集していないリポジトリで update を実行する
- **THEN** 2 つのスキルの実体が `.agents/skills/` に移り、`.claude/skills/` はリンクになる
- **AND** 移行したことが表示される

#### Scenario: 編集されたスキル
- **WHEN** `.claude/skills/mockup-compare-review/SKILL.md` を編集したリポジトリで、`--force` なしの update を実行する
- **THEN** 編集後の内容が `.agents/skills/mockup-compare-review/SKILL.md` に残る
- **AND** kit の内容との差分が表示され、スキップの一覧に載る

#### Scenario: 両方に内容の異なる実体がある
- **WHEN** `.claude/skills/` と `.agents/skills/` の両方に、内容の異なる同名のスキルがあるリポジトリで、`--force` なしの update を実行する
- **THEN** どちらのファイルも変更されず、内容が異なることが警告される

#### Scenario: スキルの外を指す相対リンクがある
- **WHEN** `.claude/skills/e2e-conventions/SKILL.md` が `../custom.md` への相対リンクになっている旧配置のリポジトリで、`--force` なしの update を実行する
- **THEN** 移行後の `SKILL.md` も `.claude/skills/custom.md` を指し、その内容は変わらない
- **AND** `.agents/skills/custom.md` は作られない

#### Scenario: 書き換えるリンクを作れない環境
- **WHEN** 上のリポジトリで、シンボリックリンクの作成が拒否される環境の update を実行する
- **THEN** `.claude/skills/e2e-conventions/` は変更されず、移行しなかった理由が警告される

#### Scenario: dry-run で --force の結果を確認する
- **WHEN** 両方に内容の異なる `SKILL.md` だけがあるリポジトリで `update --dry-run --force` を実行する
- **THEN** 上書きで食い違いが解消するため、リンクの作成予定が表示され、内容が異なるという警告は表示されない

#### Scenario: dry-run で移行を確認する
- **WHEN** 旧配置のリポジトリで `update --dry-run` を実行する
- **THEN** 移行の予定が表示され、ファイルは変更されない

### Requirement: config.yaml の旧いスキル参照の更新
インストーラは、config.yaml の kit のマーカー内にある旧パス `.claude/skills/` の行を、`.agents/skills/` を指す行に SHALL 置き換える。過去の版が書いた kit の行を、利用者の行として残さない。

#### Scenario: 0.1.0 の config を更新する
- **WHEN** 0.1.0 が書いた kit の行と、利用者が書いた行を context に持つ config.yaml がある状態で update を実行する
- **THEN** スキルを参照する kit の行は、新しいパスを指す行だけになり、重複しない
- **AND** 利用者が書いた行は残る

### Requirement: プリセット併用時の警告
config.yaml にプリセットがリンクされている場合、インストーラは、新しい change がプリセットのスキーマを使うため `test-plan` と `mockup-compare` が作られない場合があることを SHALL 警告する。`presets:` の内容は変更しない。

#### Scenario: プリセットがリンクされている
- **WHEN** `presets:` に 1 つ以上のプリセットがある config.yaml に対して install または update を実行する
- **THEN** `--schema spec-driven-e2e-mockup` を指定して change を作る方法を含む警告が表示される
- **AND** 導入は完了し、終了コードは 0 になる

#### Scenario: プリセットがリンクされていない
- **WHEN** `presets:` が無い、または空の config.yaml に対して install を実行する
- **THEN** プリセットについての警告は表示されない

## MODIFIED Requirements

### Requirement: 冪等性と利用者変更の保護
update は、内容が同じファイルを黙ってスキップする。導入先で内容が変わっているファイルは上書きせず、unified diff を表示してスキップする。スキップしたファイルは最後に一覧で SHALL 表示する。`--force` を付けた場合だけ、kit 側の内容で上書きする。

#### Scenario: 2 回目の導入
- **WHEN** install を 2 回続けて実行する
- **THEN** 2 回目では、配置ファイル、スキルのリンク、config.yaml のいずれにも変更が生じない

#### Scenario: 利用者が編集したファイル
- **WHEN** 導入先で `.agents/skills/mockup-compare-review/SKILL.md` を編集した後に update を実行する
- **THEN** そのファイルは上書きされず、diff と「スキップ」の一覧が表示される
