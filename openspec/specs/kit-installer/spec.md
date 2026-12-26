# kit-installer Specification

## Purpose
合成スキーマと、それに付随するスキル・スクリプト・テスト補助を、1 コマンドで OpenSpec プロジェクトへ冪等に導入・更新する。既存の設定や利用者の変更を壊さないことを最優先にする。

## Requirements

### Requirement: 導入と更新のコマンド
インストーラは `npx github:sudabon/openspec_mockup_comparison [install|update] [--force] [--dry-run] [--target <dir>] [--e2e-root <path>] [--mockup-root <path>] [--language <lang>]` を SHALL 受け付ける。未知の引数を受け取った場合は、usage を表示して 0 以外の終了コードで終了する。

#### Scenario: 初回導入
- **WHEN** `openspec init` 済みのリポジトリのルートで install を実行する
- **THEN** スキーマ、スキル、スクリプト、テスト補助が配置される
- **AND** 導入した kit のバージョン・モックルート・E2E ルート・導入時刻を記録したファイル `.openspec-e2e-mockup-kit.json` が作成される

#### Scenario: dry-run
- **WHEN** `--dry-run` を付けて実行する
- **THEN** ファイルは 1 つも書き込まれず、配置予定・判別したルート・config の変更予定が表示される

#### Scenario: 不明な引数
- **WHEN** `--unknown` を付けて実行する
- **THEN** usage が表示され、終了コードは 0 以外になる

### Requirement: 冪等性と利用者変更の保護
update は、内容が同じファイルを黙ってスキップする。導入先で内容が変わっているファイルは上書きせず、unified diff を表示してスキップする。スキップしたファイルは最後に一覧で SHALL 表示する。`--force` を付けた場合だけ、kit 側の内容で上書きする。上書きするファイルがリンクの場合は、リンクを通常のファイルに置き換え、リンク先のファイルは変更しない。

#### Scenario: 2 回目の導入
- **WHEN** install を 2 回続けて実行する
- **THEN** 2 回目では、配置ファイル、スキルのリンク、config.yaml のいずれにも変更が生じない

#### Scenario: 利用者が編集したファイル
- **WHEN** 導入先で `.agents/skills/mockup-compare-review/SKILL.md` を編集した後に update を実行する
- **THEN** そのファイルは上書きされず、diff と「スキップ」の一覧が表示される

#### Scenario: リンクになっているファイルの上書き
- **WHEN** `.agents/skills/e2e-conventions/SKILL.md` が、利用者のファイルへのリンクになっているリポジトリで `update --force` を実行する
- **THEN** `SKILL.md` は kit の内容の通常のファイルになり、リンク先のファイルは変更されない

### Requirement: ルートの自動判別
インストーラは E2E ルートを、取り込み元 kit と同じ優先順で SHALL 判別する（明示指定、記録値、Playwright の testDir、既存ディレクトリ、既定値 `tests/e2e`）。

モックルートは次の優先順で SHALL 判別する。
1. `--mockup-root` の明示指定
2. `.openspec-e2e-mockup-kit.json` の記録値
3. 深さ 3 までで、HTML ファイルを含む `mockup` / `mockups` / `mock` という名前のディレクトリのうち、最も浅いもの
4. 既定値 `mockup`

判別したルートは、配置先パスと配布ファイルの内容の両方に反映する。

#### Scenario: 深い位置のモック
- **WHEN** 導入先に `requirements/mockup/index.html` があり、ほかに候補が無い状態で install を実行する
- **THEN** モックルートは `requirements/mockup` と判別・表示され、スキーマの instruction と config の context に反映される

#### Scenario: 候補が複数ある
- **WHEN** `mockup/` と `docs/mockups/` の両方に HTML がある
- **THEN** 最も浅い `mockup` が採用され、対象外にした候補が表示される

#### Scenario: ルートの変更
- **WHEN** 前回と異なるモックルートを `--mockup-root` で指定して update を実行する
- **THEN** 古い配置は削除されず、警告が表示される

### Requirement: config.yaml のマージ
インストーラは `openspec/config.yaml` を冪等に SHALL マージする。
- `schema:` が無い場合、または値が `spec-driven` か `spec-driven-e2e` の場合は、`spec-driven-e2e-mockup` に設定する
- それ以外の値の場合は変更せず、警告と、change 単位で指定する方法を表示する
- kit の context 行は `context: |` の内側に置き、マーカー `# --- openspec-e2e-mockup-kit ---` で囲む。update ではマーカーの間だけを書き換える
- config.yaml が無い場合は新規に作成し、`--language` が指定されていれば context に言語行を加える

#### Scenario: e2e kit からの移行
- **WHEN** `schema: spec-driven-e2e` と、`openspec-e2e-kit` のマーカーブロックを持つ config.yaml がある状態で install を実行する
- **THEN** schema は `spec-driven-e2e-mockup` になり、`openspec-e2e-kit` のマーカーブロックは本 kit のマーカーブロックへ置き換わる
- **AND** マーカーの外にある行は保持される

#### Scenario: 別スキーマが設定済み
- **WHEN** `schema: quality-driven` の config.yaml がある
- **THEN** schema は変更されず、手動で変更する方法と `--schema spec-driven-e2e-mockup` の案内が表示される

### Requirement: e2e kit との共存の扱い
導入先に `.openspec-e2e-kit.json` がある場合、インストーラは移行として扱う。e2e kit が配置したファイルと同じパスのファイルは本 kit の管理下に置き、今後は e2e kit の update を実行しないよう SHALL 案内する。

#### Scenario: e2e kit 導入済みのリポジトリ
- **WHEN** e2e kit 導入済みのリポジトリで install を実行する
- **THEN** 内容が同じ e2e 由来のファイルはスキップされる
- **AND** 「以後は openspec_e2e_test の update を実行しないこと」が表示される

### Requirement: 依存パッケージの案内
インストーラは導入先の package.json を書き換えない。モック比較に必要な devDependencies（`@playwright/test`、`pngjs`、`pixelmatch`）のうち、package.json に無いものについて、インストールコマンドを SHALL 表示する。

#### Scenario: pixelmatch が無い
- **WHEN** package.json に `pixelmatch` が無い状態で install を実行する
- **THEN** package.json は変更されず、`npm i -D pngjs pixelmatch` を含む案内が表示される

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
