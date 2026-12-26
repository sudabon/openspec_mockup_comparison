# Proposal

## Why

OpenSpec 2.0 で、スキルの置き場所が `.agents/skills/` に一本化され、`/opsx:*` コマンドが廃止された。2.1 からは、新規リポジトリでの `openspec init --tools <tool>` がスキルをグローバル(開発者の HOME)に入れるようになった。
kit は 2.4.2 でもそのまま動くが、1.x の前提で書かれた案内、開発者の HOME に書き込む selftest、本家 `spec-driven` より古い合成スキーマが残っている。

取り込み元の `openspec_e2e_test` は、同じ問題に対応した 0.3.0 を [PR #5](https://github.com/sudabon/openspec_e2e_test/pull/5) で出した。スキルの実体を `.agents/skills/` に移し、CI ゲートの誤った失敗も直している。本 kit も 0.3.0 に追従し、上流との差を「モック比較の追加」だけに保つ。

## What Changes

- selftest が呼ぶ `openspec` を隔離した HOME で動かし、開発者のグローバルなスキルと設定に触れないようにする
- `openspec init` の案内と README を 2.x に合わせる。スキルの入る場所、`--scope project`(2.1 以降)、1.x からの移行手順を書く
- スキル `e2e-conventions` と `mockup-compare-review` の実体を `.agents/skills/` に置き、`.claude/skills/` からは相対リンクで参照する。旧配置は、編集内容を保ったまま `update` が自動で移行する
- 合成スキーマの proposal / specs / design / tasks に、本家 `spec-driven`(2.4.2)の記述を上流 0.3.0 経由で取り込む
- TP / VC の実装タスクを `tasks.md` の末尾に集めず、対象の振る舞いや画面を実装するタスク群の中に置く。1:1 で列挙する規約は変えない
- `check-test-plan.sh` が、change をアーカイブと同時に大きく書き換えた PR で失敗しないようにする
- プリセットがリンクされたプロジェクトでは、合成スキーマが使われない場合があることをインストーラが警告する
- kit のバージョンを 0.2.0 にする

OpenSpec 1.x での動作は維持する。

## Capabilities

### New Capabilities

(なし)

### Modified Capabilities

- `composite-schema`: 本家 `spec-driven` の記述への追従を要件に加える。tasks での TP / VC の実装タスクの置き場所を定める
- `kit-installer`: スキルの配置と旧配置からの移行、`openspec init` の案内、`openspec init` / `update` の後の保持、プリセット併用時の警告を要件に加える
- `ci-gate`: 検証の対象を、PR の先頭コミットに残っている change だけに限る

## Impact

- 本リポジトリ: `install.mjs`、`payload/`(`payload/.claude/skills/` は `payload/.agents/skills/` へ移動)、`test/`、`README.md`、`UPSTREAM.md`、`.gitignore`、`package.json`、`package-lock.json`
- 上流 `openspec_e2e_test`: PR #5 のマージが前提になる。マージされるまで、取り込みの作業(タスク群 3 以降)は始めない
- 導入済みのリポジトリ: スキルの移行は `update` だけで行われる。新しいスキーマとゲートの修正は差分ありとしてスキップされるため、`update --force` が必要になる。`--force` は記入済みの `fixtures/README.md` なども上書きするので、戻す手順を README に書く
- e2e kit からの移行: 0.2.0 までの配置と 0.3.0 の配置の両方を受け付ける
- 進行中の change: スキーマ名、アーティファクト、依存順序は変わらないので、そのまま続けられる。作成済みの `tasks.md` は書き直さなくてよい
