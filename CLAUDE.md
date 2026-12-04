# CLAUDE.md

このリポジトリのAI向けの本体は`AGENTS.md`（Claude Code・Codexに共通）。ここで取り込み、その下にClaude Codeだけのことを書く。

@AGENTS.md

## Claude Codeだけのこと

- **ルールは`.claude/rules/`を起動時にすべて読む**（`AGENTS.md`「参照すべきファイル」を開き直さなくてよい）
- **MCPは`.mcp.json`**（mtqg・crube）。`.claude/settings.json`の`enabledMcpjsonServers`に無いと現れない（そのときはCLIで進める）
- **mtqgの記録者**は、`.claude/settings.json`の`env`の`MTQG_AUTHOR_KIND=ai`・`MTQG_AUTHOR_NAME=claude-code`
- **Skill**：`.claude/skills/mutation-check`は、`.agents/skills/mutation-check`への相対のシンボリックリンク。直すときはリンク先を`Edit`する（`Edit`・`Write`はシンボリックリンクを通して書かないため）
- 人間に選んでもらうときは`AskUserQuestion`を使う（`.claude/rules/working-with-human.md`）

### 権限・自動化（`.claude/settings.json`）

`.claude/settings.json`（人間が管理する）により、次の設定になっている。

- **サンドボックス化**（2026-09-30、mtqg本体の`settings.json`を参考に変更）：ネットワークは許可したドメイン（`proxy.golang.org`・`sum.golang.org`・`mirror.gcr.io`・`github.com`・`api.github.com`）だけに制限され、書き込みは`~/.cache/go-build`・`/go`・`~/.cache/trivy`・`~/.cache/golangci-lint`だけに限られる（`~/.ssh`・`~/.aws`・`~/.config/gh`は読み取りも不可）。このおかげで`curl`・`wget`・`go get`は個別の確認なしで動く。このコンテナのGOPATHは`/go`（`go env GOPATH`）
- 拒否（deny）：`git push`、`gh pr merge`、`gh release create`（タグを打つのは人間、という`distribution.md`の方針と揃えた）
- 実行前に確認（ask）：`git reset --hard`、`git clean`、`sudo`、`gh pr create`

確認を求められた場合、無理に実行しようとせず、指示を仰ぐこと。サンドボックスの制限（許可ドメイン外のネットワーク・許可外のファイル書き込み）に引っかかった場合は、`.claude/rules/working-with-human.md` 2章の形（原因と、`.claude/settings.json` のどこに何を足すか）で**短く頼む**（許可を広げるかは人間が判断する）。`.claude/settings.json`を変更したいときは、変更案を差分で示すにとどめること（人間が貼るだけで済む形にする）。落とし穴は`.claude/rules/testing.md`「Bashサンドボックスの落とし穴」参照

ビルドの自動フック（`PostToolUse`）が設定されている。`Edit`・`Write`・`MultiEdit`で`.go`・`go.mod`・`go.sum`を変えると`.claude/hooks/build.sh`が`make build`を実行し（直下の`./qsoku`も作り直す）、失敗すると理由がClaude Codeに返る。複数ファイルにまたがる編集の途中は、まだ書いていないファイルを参照して一時的に失敗することがある。

**crubeの配線**：`.mcp.json`に、crubeのMCPサーバーが1つある（`crube`。`crube mcp --allow-write`）。言語は、道具の引数`lang`（CLIは`--lang`）でいつも明示する。`Write`のあとには`.claude/hooks/crube-untracked.sh`が、説明の無いパスを言語ごとに知らせる（止めはしない）。詳細は`.claude/rules/crube-usage.md`。

**既知の制約（2026-09-30、サンドボックス化に伴って判明）：**

- `sudo`は承認されても実際には失敗する。サンドボックスのuid remapping（アンプリビレッジドなユーザー名前空間）で、本来root所有のファイルがnobody所有に見えてしまい、sudo自身の所有者チェックに落ちるため。`ask`に残しているのは、将来サンドボックスの実装が変わった場合に備えてで、今のところ`sudo`が要る操作（追加のapt installなど）は代わりに人間に依頼すること
- サンドボックスの書き込み許可（`sandbox.filesystem.allowWrite`）は、パスが既に存在する前提の仕組みらしく、存在しないパスを新規に掘ることはできない。新しくキャッシュディレクトリ等が要る場合は、`allowWrite`に足すだけでよい（`.devcontainer/postCreate.sh`が`allowWrite`の全パスをサンドボックス外で`mkdir -p`する。コンテナの再作成後に有効）

This repository records its development with mtqg: run `mtqg context` at the start of a session, and see `.mtqg/SCHEMA.md` for the data format.
