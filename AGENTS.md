# AGENTS.md

このファイルは、このリポジトリ（qsoku）で作業するAI（Claude Code・Codexなど）が常に踏まえるべき前提を示す。Claude Codeは`CLAUDE.md`からこのファイルを取り込み、Claude Codeだけの配線は`CLAUDE.md`に書く。Codexだけの配線は、下の「Codexで作業するとき」に書く。

**AIは任意。** このリポジトリの開発は、人間だけでもできる。AI用のファイル（`AGENTS.md`・`CLAUDE.md`・`.claude/`・`.codex/`・`.agents/`）は、AIを使うときだけ効く。必ず通す検査は、AIのフックではなくCI（`.github/workflows/`）に置く。AIの拡張は`.devcontainer/devcontainer.json`に入れず、使う人が手元のVS Codeの設定（`dev.containers.defaultExtensions`）で入れる。

## 作業を始めるとき

1. **`mtqg context`を読む。** このリポジトリの今の状態・開いているtodo・決まり事（rule）が出る。Claude Code・Codexでは、セッションの開始時にmtqgのフックが出す（Codexはフックを信頼したときだけ。下の「Codexで作業するとき」）
2. **これからする作業に当たるルールファイルを読む**（下の「参照すべきファイル」）。Claude Codeは`.claude/rules/`を起動時にすべて読む。**Codexなど`.claude/rules/`を自動で読まないAIは、作業の前に、当たるファイルを自分で開いて読む**

## qsokuとは

**リポジトリ固有のコマンドの近道**を`qsokufile`に書いておき、リポジトリのどこにいても`qsoku <名前>`で呼べるCLIツール。makeの`make build`から着想を得たが、依存関係やターゲットの仕組みは持たず、「短い名前 → コマンド」の対応表だけに徹する。

- `alias`との違い：`alias`は自分の環境全体に効き、リポジトリごとに変えられず、共有もできない。qsokuは`qsokufile`をコミットすれば、チーム全員が同じ近道を使える
- makeとの違い：makeはビルドの道具で、タブの決まりや`.PHONY`などの作法があり、`cd`のような移動は苦手。qsokuは近道の一覧に割り切り、`cd`も効く
- AIエージェントにも効く：`qsokufile`がそのリポジトリのコマンドの一覧になり、人間とAIが同じ名前で呼べる
- 独自の決まりは3つだけ（`qsokufile`の探し方、`//`、居場所の持ち帰り）。残りはすべて`sh`の知識で書ける

**位置づけ：** mtqg（`github.com/amisonnet8/mtqg`）の段階2のサンプルPJとして始まったが、本当に便利な道具になりそうなので、記録は使い捨てにせず残す方向（詳細は`docs/design/note.md`）。

## 参照すべきファイル

ルールの本文は`.claude/rules/`にある（Claude Codeが自動で読む場所だが、どのAIにも共通のルール）。**Claude Codeは`.claude/rules/`を起動時にすべて読む。Codexなど自動で読まないAIは、作業の前に、下の一覧のうち、これからする作業に当たるファイル（「〜のときに読む」とあるもの）を自分で開いて読む。** ルールの中の「Claude Code」は、このリポジトリで作業するAIと読み替える。ただし、`.claude/settings.json`・Claude Codeのフック・`Edit`・`Write`・`AskUserQuestion`など、Claude Codeの道具そのものの話はClaude Codeだけに当てはまる（Codexでの対応は「Codexで作業するとき」）。

- **`docs/design/`** — 設計判断と、その理由の記録（日本語）。`note.md`が出発点（設計メモの原文）、`README.md`に位置づけと索引がある。経緯（日付ごとの流れ）は置かず、mtqgに記録する（`.claude/rules/documentation.md`）
- **`docs/reference/`** — データ形式・コマンドの仕様（英語が正、日本語版`*_ja.md`と2本立て）。実行例は`e2e/examples_test.go`（`make docs-examples`）が実測して書き込む。新しい仕様を書くときも、実装に入る前にまずここへ書くこと
- **`.claude/rules/mtqg-usage.md`** — このリポジトリでのmtqgの使い方（記録者、種類の使い分け、こまめに記録する。下の「記録の使い分け」の詳細）
- **`.claude/rules/qsoku-usage.md`** — このリポジトリの開発は`make`（`Makefile`が正。名前の一覧、`qsokufile`は見本）。**ビルド・テスト・lintは`go`などを直接打たず、`make <名前>`で実行する**
- **`.claude/rules/crube-usage.md`** — crubeの使い方（MCPの`crube`とCLI、言語の渡し方、場所の探し方、英語と日本語の説明の保ち方）。**場所を探す前、ファイルを足す・動かす・消す前に読む**
- **`.claude/rules/directory-structure.md`** — ディレクトリ構成（今あるものと、まだ無いもの）と、ファイルの置き場所の判断基準。**新しいファイルを追加するときに読む**
- **`.claude/rules/testing.md`** — テスト方針（開発環境の前提、動作確認の粒度、期待値の決め方、壊して確かめる（Skill`mutation-check`）、Trivy、ShellCheck、`-race`、Windows、Bashサンドボックス・CIの落とし穴）
- **`.claude/rules/datetime.md`** — 日時の扱い（データは UTC で持ち、表示だけ利用者のタイムゾーンに直す。瞬間で比べる、時計を差し替える）。**日時を保存・表示・比較するコードを書くときに読む**
- **`.claude/rules/working-with-human.md`** — 人間とのやり取り（頼み方の3種類、小さなつまずきの頼み方、確認の自動化、見え方を変えるときの了承）。**人間に何かを頼む前に読む**
- **`.claude/rules/naming.md`** — 命名規則（未記入。決まったら書く）
- **`.claude/rules/distribution.md`** — 配布方法（`go install`、goreleaserでの配布物の作り方とリリースの流れ）
- **`.claude/rules/documentation.md`** — ドキュメントの書き方（例の値は道具で求める、`docs/design/`に書く経緯の線引き。そのほかは未記入で、決まったら書く）

これらのルールファイルは、実装中に得た細かい気づき・教訓を AI自身が育てていくものである。新しく気づいたルール・踏んだ落とし穴があれば、該当するファイルに追記すること。どのファイルにも当てはまらない新しい種類の気づきであれば、新しいルールファイルを作ってよい（作ったらこの一覧にも足すこと）。

繰り返す手順はSkillにある：**`mutation-check`**（実装を1か所ずつ壊して、テストが効いているかを確かめる。`.agents/skills/mutation-check/SKILL.md`。Claude Codeは`.claude/skills/`のリンクから使う）。

## 記録の使い分け（mtqgの運用）

このリポジトリは、**mtqgを使ってCLIだけで作業の過程を記録しながら**開発する（`.claude/rules/mtqg-usage.md`に詳細）。

- **進捗管理の文書（PLAN.md相当）は作らない。** 現在地・次にやること・保留事項は**mtqgのtodoとmemo**に入れる
- **作業を始める前に、必ず`mtqg context`を読むこと。** 今の状態はここから拾う
- 作業中に生まれた気づき→`m add`（memo）、やること→`t add`（todo）、迷って人間に判断を仰いだこと→`q add`（question）、不具合→`b add`（bug）、言葉の合意→`g add`（glossary）、チームの決まり事→`r add`（rule）
- **少なくとも一度は、ブランチか別の端末で並行して記録すること。** mtqgのunionマージと「並行した状態変更」の表示を実地で試すため（サンプルPJとしての目的の一つ）
- 記録者は、AIごとの設定で決まっている（`MTQG_AUTHOR_KIND=ai`と、Claude Codeは`MTQG_AUTHOR_NAME=claude-code`、Codexは`codex`。`.claude/rules/mtqg-usage.md`）
- `.mtqg/`には決まり事（rule）を8件登録済み——`mtqg context`で確認できる
- **記録は日本語で書く**（2026-09-27、mtqg rule。詳細は`.claude/rules/mtqg-usage.md`）
- **mtqgの使い勝手について気づいたことは、その場でmemoかbugに残すこと。** コマンドが分かりにくい、表示が足りない、データ形式が足りない、逆にAIが記録を忘れる・`context`を読まない・引数を間違える、といった気づきが、mtqg本体への報告（「CLIで直すもの」「MCP・フックで解くもの」の2分類）の材料になる

## 文書と今のコードが食い違うとき

- **文書（`AGENTS.md`・`CLAUDE.md`・`.claude/rules/`・`docs/`・コメント）の書き方と、すでにあるコードの書き方が食い違うときは、コードの書き方に従う。** 命名・構成・エラーの扱い・テストの形などは、文書の例より、今のコードで実際に使われている形に合わせて書く
- **見つけた食い違いは、その作業の最後の返答で全部挙げる。** 文書のどこと、コードのどこが、どう違うかを1件ずつ書く。どちらに合わせて直すかは人間が決めるので、文書もコードも、その場では直さない（`.claude/rules/working-with-human.md` 1章「別の作業の流れで見つけた問題は、先に直さず提案する」）

## 開発の進め方

- **設計判断を先に決め、`docs/reference/`（仕様）を実装より先に書く。** 実装が先行して仕様が後追いになると、どちらが正なのか分からなくなる
- **ファイルの変更は、AIの組み込みのファイル編集の道具で行う**（Claude Codeは`Edit`・`Write`、Codexは`apply_patch`）。Bashでの書き換え（`sed -i`・リダイレクト）はしない（ビルドとcrubeのフックが動かない。下の「権限と設定」）
- **このリポジトリの中の場所は、まずcrubeで引く**（MCPの`find`・`tree`・`show`、または`crube find …`）。ファイル・ディレクトリを足す・動かす・消すときは、同じ変更の中で英語と日本語の説明を直し、コミットの前に両方の言語で`crube status --require all --lang en`・`--lang ja`を通す（`.claude/rules/crube-usage.md`）
- 実装後は`.claude/rules/testing.md`に従い、ビルド確認に加えて実際の動作確認（`make check`、必要に応じて`make test`・`make race`・`make trivy`・`make shellcheck`）を行うこと。判断に迷ったら実行する側に倒すこと
- **依存ライブラリは、Goの標準ライブラリと`golang.org/x/`だけを使う。** それ以外は「どうしても必要な場合」の例外とし、理由を説明して確認を取り、mtqgに記録すること。追加したらTrivyでライセンスと脆弱性を確認する
- **看板としてのREADME（`README.md`・`README_ja.md`）は実装完了後に作った。** v0.1.0のリリース後、人間の判断で冒頭の「開発初期」の注意書きは外した

## 守ること（設計の芯）

実装の細部より優先する。これを崩す変更は、実装する前に必ず相談すること。

- **`qsokufile`の解釈はバイナリの1か所に集める。** シェルごとにコマンドの文法を焼き直さない（`//`の置き換え、`qsokufile`の探索、居場所の持ち帰りは、対応する各シェルのスクリプトではなくGoのコードで行う）
- **実行は常に`sh`。** どのシェルから呼ばれても、`qsokufile`のコマンドは`sh`で実行する（利用者のシェルによって意味が変わらないように）
- **独自の決まりを増やさない。** `//`の逃がし方は引用符（新しい記号を作らない）。管理用コマンドは`.`で始まるものに閉じる
- **`qsokufile`は確認なしで実行する。** 利用者が`qsoku`と打ったときだけ動くため（direnvのような自動フックとは違う）
- **makeの真似をしない。** 依存関係・ターゲット・`.PHONY`のような仕組みは持たない

## ドキュメントの言語

- **`CLAUDE.md`・`.claude/rules/`・`docs/design/`は日本語のみ。** 英語版は作らない
  - 例外：本ファイル末尾の`mtqg init --agent claude-code`が挿入した1行（mtqgの配線コマンドが冪等性の判定に使う定型文で、書き換えると再実行のたびに重複追記されうるため、英語のまま残す。2026-09-25）
- **`docs/reference/`は英語版（`*.md`）と日本語版（`*_ja.md`）の2本立て。** 英語版が正。同じ変更の中で両方直す
- **コード・コメント・コミットメッセージ・CLI出力は英語。** 対話は日本語で行うが、これらは英語で書くこと

## gitの扱い（AIの作業として）

- **pushは人間が行う。** AIはコミットまでで止めること。`git push`はAIの設定（`.claude/settings.json`・`.codex/rules/`）で禁止されている
- 作業の区切りでこまめにコミットしてよい（消してしまったときに戻せるように）
- `git reset --hard`・`git clean`は、コミットしていない作業を消すので、使う前に必ず理由を説明すること
- **コミットの前に`git config user.email`／`user.name`を確かめる。** 正しい値は`65074207+amisonnet8@users.noreply.github.com`／`amisonnet8`（GitHubのプライバシー用noreplyアドレス）。違う値なら、`.git/config`の`[user]`（ローカルの上書き）を疑う。ローカルに設定が無いと、コンテナのglobalの設定（noreplyでないことがある）が使われる

## 権限と設定

**AIの権限と配線は、人間が管理する。** Claude Codeは`.claude/settings.json`（詳しくは`CLAUDE.md`）、Codexは`.codex/config.toml`・`.codex/hooks.json`・`.codex/rules/`。AIはこれらを書き換えない。変えたいときは、変更案を`.claude/rules/working-with-human.md` 2章の形で示す（人間が貼るだけで済む形にする）。

- 禁止：`git push`、`gh pr merge`、`gh release create`
- 実行前に確認：`git reset --hard`、`git clean`、`sudo`、`gh pr create`
- **シェルのコマンドはサンドボックスの中で動く。** 書き込み先とネットワーク接続先が絞られている（どちらのAIも同じ範囲）。拒否されたら、自分で回り道を探し続けず、原因と、設定のどこに何を足すかを短く頼む（許可を広げるかは人間が判断する）。落とし穴は`.claude/rules/testing.md`「Bashサンドボックスの落とし穴」
- 確認を求められた場合、無理に実行しようとしない
- **フック**（どちらのAIでも同じ働き）：セッションの開始時に`mtqg context`を出し、記録していない作業があれば終わる前に促す（mtqg）。Goのファイル（`.go`・`go.mod`・`go.sum`）を編集の道具で変えると`make build`（直下の`./qsoku`も作り直す）が動き、失敗すると理由が返る（複数ファイルにまたがる編集の途中は、一時的に失敗することがある）。ファイルを作ると、説明の無いパスを言語ごとに知らせる（止めはしない。crube）。スクリプトは`.claude/hooks/`にあり、どちらのAIの入力も読む
- **MCP**：mtqgとcrube。crubeの言語は、道具の引数`lang`（CLIは`--lang`）でいつも明示する（`.claude/rules/crube-usage.md`）

## Codexで作業するとき

- 配線は`.codex/`にある（人間が管理する）：`config.toml`（mtqg・crubeのMCPサーバー、シェルでのmtqgの記録者`MTQG_AUTHOR_KIND=ai`・`MTQG_AUTHOR_NAME=codex`（MCP経由の記録者は`ai`/`codex-mcp-client`。`.claude/rules/mtqg-usage.md`「記録者」）、サンドボックスの書き込み先と接続先）、`hooks.json`（上の「フック」）、`rules/`（禁止・確認するコマンド）。**Codexは、人間がこのプロジェクトを信頼したときだけ`.codex/`を読む**
- **フックは、人間がターミナルのCodexの`/hooks`で中身を信頼するまで動かない**（拡張からは信頼できない。信頼したフックはサンドボックスの外で動く）。コンテナを作るたび、または`.codex/hooks.json`を変えたら、人間がリポジトリのルートで`"$(ls ~/.vscode-server/extensions/openai.chatgpt-*/bin/linux-x86_64/codex | tail -1)" --no-daemon`を起動し、`/hooks`で中身を確かめて信頼する。**設定やフックの信頼を変えたら、Codexを起動し直す**（設定は起動したときにだけ読まれる）。フックが動いているかは、次で見分ける（ビルドのフックは、成功すると何も返さない）。新しいファイルを作ってもcrubeの知らせが返らないときは、編集のあとのフック（`PostToolUse`）が動いていない。開始時のフック（`SessionStart`）が動けば、セッションの初めに`mtqg context`が届く。動いていなければ、原因と、人間にしてほしいこと（信頼、起動し直し、Codexやmtqgの版の確認など）を伝える
- 古いmtqg（`mtqg version`がv1.3.0より前）では動かないので、`go install github.com/amisonnet8/mtqg/cmd/mtqg@latest`で入れ直すよう人間に頼む
- Codexのシェルでは`GOFLAGS=-buildvcs=false`にしてある（Codexのサンドボックスでは`/tmp/.git`が空の読み取り専用に見える。Goは`.git`があるだけで一時ディレクトリをgitのリポジトリと思い込み、gitの情報を取ろうとしてgitに断られ、失敗するため）
- **Codexのサンドボックスは、本物の`/tmp`に空の`.git`などを作り、Codexを止めても残る。** git自身は空の`.git`をリポジトリと認めないが、`.git`があるかだけを見るもの（Goのビルド、そう書いたコード）は、`/tmp`の下の一時ディレクトリをgitのリポジトリの中とみなす。そのため、Claude Code（や人間）の側でも単体テストが落ちることがある。見分け方と頼み方は`.claude/rules/testing.md`「Bashサンドボックスの落とし穴」
- **`.agents/`と`.codex/`は、Codexのサンドボックスでは書き込めない。** Skillや設定を直す必要があるときは、案を示して人間（またはClaude Code）に頼む
- ルールの中の`AskUserQuestion`（推奨を先頭にした選択肢で聞く）は、同じ形の選択肢を会話で示すことと読み替える

## まだ無いもの

初期構成にわざと入れていない。作業の中で必要になった時点で作る。各項目が何のためのものかは`.claude/rules/directory-structure.md`（ツリー全体と`docs/`の4つの違い）を見ること。

- `go.sum`（依存ができたら足す。依存が無いためまだ無い）

## ルール・スキルの提案

作業を進める中で、以下に気づいたら、都度こちらから提案すること（提案するだけで、勝手に作成・適用はしない。判断はこちらが行う）。

- **新しいルールにした方がよさそうな知見**: 同じ種類の判断や落とし穴に複数回遭遇した、既存の`.claude/rules/`のどれにも当てはまらない、といった場合。どのファイルに追記すべきか、あるいは新規ファイルが必要かも合わせて提案する
- **Skill化した方が効率的そうな作業**: 「同じ手順を3回目繰り返している」など、パターン化できそうな一連の作業に気づいた場合。まだ実装が薄い段階では無理に提案する必要はない。パターンが実際に繰り返されてから提案すること

提案は気づいたタイミングで随時行ってよく、まとめて報告するために貯めておく必要はない。
