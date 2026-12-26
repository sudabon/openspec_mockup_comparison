# Tasks

## 1. selftest の隔離

- [x] 1.1 `test/selftest.sh` に、隔離した HOME で実体の CLI を呼ぶ `openspec` 関数を追加する。CLI があるときだけ定義する(design の D1)。検証: 2.4.2 で `npm test` を実行し、前後で `ls -lR ~/.agents/skills ~/.claude/skills` の出力が変わらない
- [x] 1.2 隔離した状態の `openspec --version` が失敗したときに、理由を表示して selftest を失敗にする。検証: 常に exit 1 を返す偽の `openspec` を PATH の先頭に置いて実行すると FAIL になり、CLI が無い PATH では従来どおり SKIP になる

## 2. インストーラの案内と OpenSpec 2.x の README

- [x] 2.1 `install.mjs` の未初期化時の案内に、2.1 以降はスキルがグローバルに入ることと `--scope project` の説明を加える。selftest の (m) に、案内の文言と、初期化済みの導入先では案内が出ないことの検証を加える。検証: `npm test` の (m) が PASS する
- [x] 2.2 selftest に「スキルをリポジトリに置く導入先」のシナリオを加える。`--scope` を受け付けない CLI では skip する。検証: 2.4.2 で PASS、1.14.3 で SKIP になる
- [x] 2.3 README の冒頭の生成物の説明と「導入」の例を 2.x に合わせる。1.x では `--scope` を付けないことも書く。検証: README の 2 通りの導入手順を空のサンドボックスで実行し、どちらも `openspec status` でスキーマ `spec-driven-e2e-mockup` が表示される
- [x] 2.4 README の「OpenSpec をアップグレードしたとき」に、1.x からの移行を加える。内容は、CLI の更新、`openspec update`、`/opsx:propose` から `/openspec-propose` への読み替え、`.gitignore` が `.agents/` や `.claude/` を除外していると新しいスキルがコミットされないこと。検証: 1.14.3 で初期化したサンドボックスで手順どおりに実行し、kit のスキルと config が残る

## 3. スキル配置の移行

- [x] 3.1 上流 PR #5 が main にマージされていることを確認する。マージされていなければ、ここで止めて利用者に知らせる。検証: マージ後の main と、計画で前提にしたコミット `46ebb74` の diff を読み、design と食い違う変更が無い(あれば design を先に直す)
- [x] 3.2 `payload/.claude/skills/` の 2 つのスキルを `payload/.agents/skills/` へ移し、payload 内の参照パス(fixtures README、`mockup-report.mjs`、mockup-compare のテンプレート)と、`install.mjs` の置換対象の一覧を直す。`.gitignore` の `!payload/.claude/` を `!payload/.agents/` に替える。検証: payload のファイルが 1 つも git の除外対象にならないことを確かめる項目を selftest に加え、PASS する
- [x] 3.3 `install.mjs` に、上流の状態判定・リンク作成・コピーへの切り替えを、スキル名を引数に取る形で取り込み、2 つのスキルに適用する(design の D4)。selftest に、新規導入、2 回目の無変更、リンクを作れない環境、`.claude/skills` 自体がリンク、別の場所を指すリンクの 5 通りを加える。検証: 5 通りが PASS する
- [x] 3.4 旧配置からの移行を、ファイル配置の前段として取り込む。selftest に、未編集、編集済み、両方に異なる実体(`--force` の有無)、kit 以外のファイルがある場合、`--dry-run`、2 つのスキルの状態が異なる場合を加える。検証: すべて PASS する
- [x] 3.5 context の E2E の行を新しいパスにし、旧い行を kit の行として認識する(design の D5)。検証: 0.1.0 の config を更新する selftest で、kit の行が重複せず、利用者の行が残る。旧形式の移行 (l) も PASS する
- [x] 3.6 selftest の (p) を、e2e kit 0.2.0 の配置と 0.3.0 の配置の 2 通りにする。検証: どちらからの移行でも、2 つのスキルが新しい配置になり、e2e kit のマーカーと旧い行が残らない
- [x] 3.7 selftest の (v) に、リンクが残ることの確認と、`--scope global` に切り替えるシナリオを加える。検証: 2.4.2 で PASS、1.14.3 で SKIP になる
- [x] 3.8 README のスキルの配置・参照パス・context の例・e2e kit からの移行の節を直し、リンクになる条件と Windows での注意を加える。検証: README と payload に残る `.claude/skills/` の記述が、リンク、移行、OpenSpec 自身の配置の説明だけであることを grep で確認する

## 4. スキーマの追従

- [x] 4.1 `test/upstream/spec-driven-e2e/` を上流の内容で更新し、上流の変更を合成スキーマの schema.yaml と proposal / spec / design / tasks のテンプレートに反映する。検証: selftest の (q) が PASS し、`openspec schema validate spec-driven-e2e-mockup` が成功する
- [x] 4.2 tasks の instruction に VC の実装タスクの段落を足し、テンプレートの独立した見出しを VC の記入例に置き換える(design の D6)。検証: selftest の (c) と (q) が PASS し、テンプレートに E2E やモック比較だけの見出しが無い
- [x] 4.3 selftest の (i) に、composite-schema の delta spec にある指示のシナリオ(WHEN/THEN の必須、500 字、`openspec list --specs`、タスクの置き場所、テンプレート)の検証を加える。検証: 2.4.2 で `npm test` の (i) が PASS する
- [x] 4.4 README の「導入後の開発フロー」にタスクの置き場所を書き、「OpenSpec をアップグレードしたとき」に、本家への追従は上流の更新を取り込んで行うことを書く。検証: README の記述と `openspec instructions tasks` の出力が食い違わない

## 5. CI ゲートの修正

- [x] 5.1 selftest の (s) に、アーカイブのみ、アーカイブと同時の書き換え、アーカイブと進行中の混在、存在しない ref の 4 通りを加える。検証: 修正前のスクリプトでは「アーカイブと同時の書き換え」だけが失敗し、残りの 3 通りは PASS することを確認する
- [x] 5.2 `payload/scripts/check-test-plan.sh` の change の選択を上流の実装に置き換え、`test/upstream/scripts/` と `test/upstream/openspec-e2e-gate.yml` を上流の内容で更新する(design の D7)。検証: 5.1 の 4 通りと、既存の VC の検証がすべて PASS する
- [x] 5.3 README の「CI ゲート」に、アーカイブするだけの PR と、ref が見つからない場合の動作を書く。検証: 5.1 の selftest の期待値と一致する

## 6. プリセット併用時の警告

- [x] 6.1 `install.mjs` に `presets:` の検出と警告を取り込み、文面を合成スキーマに合わせる(design の D8)。selftest に、プリセットあり、字下げの無いリスト、`presets:` なし、空の `presets: []` を加える。検証: すべて PASS し、`presets:` の内容が変わらない
- [x] 6.2 README にプリセットとの併用の節を加える。検証: 書いたコマンドをプリセット付きのサンドボックスで実行し、`openspec status` に mockup-compare と test-plan が表示される

## 7. 統合確認とバージョン

- [x] 7.1 `UPSTREAM.md` のコミット・上流バージョン(0.3.0)・取り込み日・パスの表を直し、基準とする本家のバージョン(2.4.2)の項目を加える。検証: 「上流と同一に保つ」ファイルと `test/upstream/` が、記録したコミットの内容と一致する
- [x] 7.2 `package.json` と `package-lock.json` のバージョンを 0.2.0 にし、README に 0.1.0 からの更新手順(design の Migration Plan)を加える。検証: 0.1.0 を導入して `fixtures/README.md` に記入したサンドボックスで手順どおりに実行し、記入内容が残り、新しいスキーマとゲートが入り、`.openspec-e2e-mockup-kit.json` に 0.2.0 が記録される
- [x] 7.3 devDependencies と chromium がある環境で、OpenSpec 1.14.3 と 2.4.2 のそれぞれで selftest を実行する。検証: どちらも FAIL が 0 件で、比較ヘルパーの検証も SKIP されずに PASS する
- [x] 7.4 1.14.3 で初期化して kit 0.1.0 を導入したサンドボックスで、`openspec update`(2.4.2)、kit の `update --force`、change の作成を順に行う。検証: `openspec status` で mockup-compare / test-plan / tasks の依存が従来どおり表示される

## Workflow follow-up

- main にマージした後、この change をアーカイブする
