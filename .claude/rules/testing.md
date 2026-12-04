# テスト方針

## 開発環境の前提

開発者の手元環境は**Linux（devcontainer）のみ**。実機のWindowsは無いので、Windows固有の挙動（`pwd -W`のパス形式、シグナルの伝わり方など）はCI（`windows-latest`）でしか確かめられない（2026-09-27に対応済み。以前は「Windowsは対象外」としていたが、方針を改めた）。

**CI（`.github/workflows/`）の対象OSはLinux・macOS・Windows**（`check`ジョブのみ。`race`はLinux・macOSのまま、`shellcheck`・`trivy`・`goreleaser`はLinuxのみのまま）。**windows-latestランナーには`make`が無い**（`Makefile`は`sh`前提）ため、`ci.yml`の`check (windows)`・`test (windows)`ステップは、`make check`・`make test`の中身（`go vet`・`golangci-lint run`・`go test`）を直接呼ぶ

| 対象 | 進め方 |
| :--- | :--- |
| `qsokufile`の解析・`//`の置き換え・管理用コマンド | Linux・Goだけで単体テストを書く。字句解析（引用符の状態を追う部分）は、URL・引用符の中・括弧の中・`;`の後を表で押さえる |
| シェル連携・補完（bash・zsh・fish・pwsh） | 4つとも devcontainer に入れてある（`postCreate.sh`。pwshは公式feature`powershell`から）。**本物のシェルで動かして確かめる**（スクリプトを模したものに置き換えない）。`e2e/shell_test.go`（`go test -tags e2e`、`make test`）が実施。手元に無いシェルは`shellPath`ヘルパーで`exec.LookPath`が失敗すればSkipする（例：Windowsではzsh・fishが無いのでSkip） |
| 本物のバイナリを直接実行（終了コード・シグナル・`//`置き換え・`QSOKU_CWD_FILE`） | `e2e/run_test.go`（`make test`）。`internal/cli`の単体テストは`Run`をプロセス内で呼ぶだけなので、ビルドした実バイナリでしか見えない部分をここで押さえる |
| `docs/reference/`・`README.md`・`docs/examples/README.md`の実行例 | 手で書かない。`$ qsoku ...`の直前に`<!-- qsoku:example dir=<fixture> ... -->`を置くと、`e2e/examples_test.go`が実際にビルドしたqsokuで実行し、`make docs-examples`が出力を文書へ書き込む（`docs/reference/README.md`参照）。対象文書は`e2e/examples_test.go`の`documentPairs`。比較だけなら`make test`が実施 |
| `docs/examples/`のqsokufile | 実行はしない（`go`・`npm`など、このリポジトリに無いツールを呼ぶため）。`e2e/run_test.go`の`TestDocsExamplesQsokufilesParse`が、各ディレクトリで`qsoku .list`が成功すること（解析できること）だけを確かめる |
| 依存の脆弱性・ライセンス | `trivy`（`trivy.yaml`） |
| シェルスクリプト | `shellcheck`（追跡中の`*.sh`・`*.bash`のみ） |

## 実装後の動作確認

実装したら、ビルド確認に加えて実際の動作確認を行うこと。ロジック上正しそうに見えても、動かして初めて見つかる不具合はある。

- `make check`（vet・lint・単体テスト。整形の差異は`lint`が報告する）は作業の区切りで必ず通す。シェル連携・実行に関わる変更は`make test`（e2e）も通す
- 並行性・排他制御に関わる変更は`make race`も通す
- 依存を足したら`make trivy`（既知の脆弱性・ライセンス）を通す
- シェルスクリプトを足したら`make shellcheck`を通す（`git add`してから走らせる。追跡中のものだけが対象）
- ビルド確認に加えて、実際に`qsoku`コマンド（`make build`が作る`./qsoku`）を打って確かめること
- `qsokufile`のコマンドを実行するテストは、**本物の`sh`**で動かす（sh実行を模したものに置き換えない）

## Goのテスト

- **期待値は、テストを書く前に決める。** 推測で埋めて、落ちてから直す、をしない
  - **計算で決まる値**（ハッシュ・表示幅・日時の書式など）は、実装とは別の道具（`sha256sum`など）で求めて書く。実装の出力を写すだけでは、実装の誤りを固定してしまう
  - **動かして決まる値**（走査・照合の結果など）は、先に実装を動かして出力を読み、1件ずつ正しいと確かめてから貼る
  - **件数より中身で比べる**（名前の一覧など）。件数は数え間違えても気づきにくく、落ちたときに何が違うか分からない
  - テストが落ちたときは、実装と期待値のどちらが誤りかを先に確かめる
  - 「〇〇と同じ書式・動き」と仕様にあるものは、その本家を道具として使って期待値を求める（gitignore の書式なら`git check-ignore`。パスに末尾の`/`を付けて聞くと、ディレクトリそのものの判定が本来と変わることがある。付けずに聞く）
- **表の形の行（行末のコメント、map の値）を手で桁揃えしない。** gofmt が揃え方を決めるので、`make lint`が`File is not properly formatted (gofmt)`で落ちる。書いたら`make fmt`で整形してから`make check`する
- **gitを使うテストは、開発者の設定の影響を受けないようにする。** `HOME`と`GIT_CONFIG_GLOBAL`を一時ディレクトリに向け、`user.name`・`user.email`はテストの中で決める（`t.Setenv`）
- **Goのソースに、見えない文字（ゼロ幅、U+2028・U+2029、結合文字、文字の向きを変える制御文字、そのほかの制御文字）をそのまま書かない。** 書き込みの途中で本物の文字に置き換わると、見た目では気づけない不具合になる
  - **UTF-8 のバイトのエスケープで書く**（U+2028 なら`\xe2\x80\xa8`）。何の文字かは、コメントかテストの名前に残す。バイトのエスケープは文字列リテラルの中でだけ使える（rune リテラルには使えない）
  - **バックスラッシュと`u`で始まる、コードポイントのエスケープは使わない。** ファイルを書く道具の引数はJSONで渡るので、そう書くと引数の段階で本物の文字になって届く（srwrの`edit`・`new`で、U+2028・U+2029・U+0301・U+200Dで実測。`Edit`・`Write`の引数もJSON）
  - 書いたあとに`grep -P '[\x{2028}\x{2029}\x{200D}\x{0301}]'`で、本物の文字が無いことを確かめる。`make lint`（staticcheckのST1018）が見つけるのは書式文字だけ

## 壊して確かめる（mutation-check）

通るだけのテストは、効いているとは限らない。実装を1か所ずつ壊して、テストが落ちるかを見る。手順・道具（`mutants/`）・仕様の変異の一覧（`spec.txt`）は、Skill`mutation-check`（`.agents/skills/mutation-check/`。Claude Codeは`.claude/skills/`のリンクから使う）にある。生き残った変異は、握りつぶさずに読み、テストを足すか、同じ意味だと理由を書いて残す。

- **作業ツリーではなく、写しで壊す。** `$TMPDIR`に写しを作り（書き方は Skill の手順1）、その中で変異を入れる。作業ツリーをBashで書き換えると、戻し忘れの心配がある。足したテストは、写しへコピーしてから同じ変異をもう一度入れ、落ちることを確かめる
- **パッケージ自身のテストで生き残ったものは、全テスト（`go test ./...`。e2eがあれば、それも含む）でもう一度回す。** CLIの出力の変異は、e2eが捕まえることが多い
- **見落としやすい形**：整える処理（書き出しの整形など）を通して比べるテストは、手前の誤り（読み込みで空白を残す、など）を隠す。整える処理がもう一度直すため。読み込んだ結果そのものを比べる。期待値が偶然一致することもある（境目ちょうどの例を足す）
- **意味が同じなので残した変異**（2026-10-23に回したもの）：
  - エラーを返すときに添える値：`internal/qsokufile/write.go`の`readFile`の`return nil, 0, err`の`0`、`internal/run/run.go`の`return 0, err`の`0`（呼び出し側はエラーのとき値を見ない）
  - ありえない入力の境界：`write.go`の`appendLine`の`len(lines) > 0`（`strings.Split`は空のスライスを返さないので、`>= 0`と同じ）
  - `internal/qsokufile/subst.go`の、引用符の外の`\`のあとの`atWordStart = false`（次の文字は必ずエスケープの枝が読み、そこで`false`に戻す）
  - Linuxでは同じになるもの：`run.go`の`runtime.GOOS == "windows"`の反転（Windows向けの`{ pwd -W 2>/dev/null || pwd; }`はLinuxのshでも`pwd`に落ちる）、`find.go`の`filepath.ToSlash`を外す変異（spec.txtでコメントにした）。どちらもCIのWindowsのe2eが見る
  - `os.WriteFile`に渡す権限（spec.txtでコメントにした）：すでにあるファイルの権限は変えないので、`SetEntry`・`RemoveEntry`では効かない
- **テストが届かないまま残した変異**（2026-10-23に回したもの）：`tools/licenses/main.go`の、エラーのときだけ通る4つの枝（前の出力先を消す失敗、依存モジュールのライセンスのファイルを写す失敗、`go list`の失敗、モジュールの場所が空＝ダウンロードされていない）。`main()`の引数の検査・終了コード、ライセンスのファイルが無いときの失敗、モジュールのライセンスを写すこと、3つのOSを調べること、出力先を作り直すこと（落とした依存のライセンスを残さない）は、共通ルールで足された`TestRunDependencies`・`TestRunNoLicense`・`TestRunRemovesEarlierOutput`・`TestCommand`が捕まえる（構文の変異は33件中31件killed・生き残り0、2件は変異として成り立たない。出力先を消さない変異は、`TestRunRemovesEarlierOutput`が足されるまで生き残っていた）。この道具とテストはテンプレート共通のもの（`TestRun`のほかは、どのプロジェクトでも同じ）なので、テストを足すならテンプレート側で足す

## mtqg固有の検証項目（qsokuに置き換えたもの）

- **常に`sh`で実行すること**：`()`がサブシェルとして扱われ、外の居場所を変えないこと。`cd`を含むコマンドが、成功でも失敗でも実行後の居場所を正しく持ち帰ること
- **`//`の置き換え**：単語の先頭で引用符の外にあるときだけ置き換わり、URL（`http://`）・引用符の中（シングル・ダブル）では置き換わらないこと
- **居場所の受け渡し**：`QSOKU_CWD_FILE`に書き出す1行が、コマンド自身の標準出力（`make build`のログなど）と混ざらないこと。qsoku自身のエラー（名前がない、`sh`が起動できない）では一時ファイルに何も書かれず、シェル関数側で`cd`が起きないこと
- **終了コード**：コマンドを実行した後は`sh`の終了コードをそのまま返すこと（qsoku自身の決まりで上書きしない）。コマンドを実行する前のqsoku自身のエラーは0/1/2（`docs/reference/cli.md`「Exit codes」）を表テストで押さえる
- **シェル補完**：登録されている名前を補完する。bash・zsh・fish・pwshで確認する（mtqgの`e2e/completion_test.go`のやり方が参考になる）。**fishは同じ候補にならない**：`.`で始まる候補（管理用コマンド）は、打っている語自体が`.`で始まるまでfishが隠すため（ドットファイルの扱いと同じ規則）。`qsoku <TAB>`は定義済みの名前だけ、`qsoku .<TAB>`で管理用コマンドが出ることを別々に確かめる（`docs/reference/cli.md`「Shell completion」に明記）。pwshは`Register-ArgumentCompleter`（bash・zshと同じく`.`の隠し規則は無い）を`TabExpansion2`で呼び出して確かめる

## Windows対応（2026-09-27）

- **qsokufileのコマンドはWindowsでも常に`sh`で実行する**（AGENTS.md「実行は常にsh」を維持。Git for Windowsの`sh.exe`が`PATH`にある前提）。PowerShellは呼び出し元シェルとしてのみ対応する（`qsoku .shell pwsh`、`pwsh`＝PowerShell 7+を全OS共通で対応。Windows標準の旧PowerShell 5.1は検証しない）
- 手元（Linux devcontainer）ではWindows実機の検証はできない。**Windows固有の変更はクロスコンパイル（`GOOS=windows go build ./...`）で構文・型チェックを行い、実際の動作確認はCIの`windows-latest`で行う**——手元での確認とCIでの確認は別物と考える

### Windowsでの落とし穴（実機CIで反復修正して分かったこと）

- **パスの比較は、生の文字列ではなく`filepath.EvalSymlinks`（`os.SameFile`でもよい）を通してから行う。** 同じディレクトリでも、macOSの`/tmp`→`/private/tmp`のようなシンボリックリンクのエイリアスや、Windowsの8.3短縮名（`RUNNER~1`）と実際の長い名前（`runneradmin`）など、表記の違うパスが混在する
- **pwshは物理パス（シンボリックリンクを解決した実体）を返し、bash・zsh・fishは論理パス（`cd`した通りの文字列）を保つ。** 同じ操作でも、どのシェルで確かめるかによって期待値の作り方を変える必要がある
- **Windowsのbash・zshの`pwd`はMSYS形式（`/c/Users/...`）を返す。** これは`internal/run`が使う`pwd -W`（Windows形式`C:/Users/...`）とは別物なので、テストで比較する際は変換が要る（`e2e/shell_test.go`の`toMsysPath`）
- **ネイティブなWindowsパス（バックスラッシュ）を、引用符なしで`sh`のスクリプト文字列に直接埋め込まない。** `sh`は引用符の外のバックスラッシュを次の1文字へのエスケープとして読むため、`C:\Users\...`が`C:Users...`のように文字化けする
- **パスの区切り文字にまつわる変更は、`internal/*/*_test.go`も含めて横断的にgrepして洗い出す。** Windows以外ではバックスラッシュとフォワードスラッシュが一致してしまうため、`e2e/`だけ直して安心すると、Linux・macOSでは何度実行しても検知できない見落としが残る
- **pwshの出力には、DECCKMなどの端末制御シーケンス（`\x1b[?1h`等）や行末の`\r`が混ざることがある。** 標準出力がパイプでも起きる。`e2e/shell_test.go`の`cleanPwshOutput`で除去してからパースする
- **Git Bash（MSYS）は、ネイティブ（MSYS非対応）プログラムに渡す前に、`/`で始まる引数を書き換えることがある。** `docs/reference/`の実行例をGit Bash経由で動かすテストには`MSYS_NO_PATHCONV=1`が要る（`e2e/examples_test.go`）
- **WindowsにはPOSIXパーミッションビットが無い。** `os.Chmod`は読み取り専用属性の切り替えにしかならないため、パーミッションを検証するテストはWindowsで`t.Skip`にする
- **シグナル系のテストはWindowsで一旦Skip**：`kill -TERM $$`がGit Bashの`sh.exe`経由でGoの`syscall.WaitStatus`にどう見えるか、実機Windowsで未確認のため（`internal/run/run_test.go`・`e2e/run_test.go`）。確認・Skip解除はtodo `6fa5476e`

## Trivy・ShellCheckの運用

- `trivy fs`で、依存モジュールの既知の脆弱性（CVE）とライセンスを検査する（`make trivy`）
- 何を失敗とみなすか（深刻度、禁止するライセンスの種類）は`trivy.yaml`で固定する
- **Trivy自身の版は固定しない**（`mtqg rule` `8c5d88cf`）。手元は`postCreate.sh`がaptの最新を入れ、CIは`aquasecurity/setup-trivy`の`version: latest`。手元とCIで版が食い違わないようにするため。落ちたら更新する
- Trivyは脆弱性データベースの取得に通信が要る（devcontainerのBashサンドボックスを使う場合は下記「Bashサンドボックスの落とし穴」参照）
- シェルスクリプトは最小限にする。込み入った処理はGoで書く
- `make shellcheck`は`git ls-files '*.sh' '*.bash'`で追跡中のものを列挙してShellCheckにかける
- `go get`で依存を足したら、必ずTrivyを通す。依存は原則Go標準ライブラリと`golang.org/x/`だけ（`AGENTS.md`）
- シェルスクリプトのコメント行を、行頭が小文字の`# shellcheck`で始まる文にしない（ShellCheckがインラインディレクティブとして誤解釈し、SC1072/SC1073でパースが止まる）
- **`postCreate.sh`の中で`. /etc/os-release`をsourceしない。** ShellCheckのSC1091（追えない形で指定されたファイル）が情報の水準で報告され、終了コードが0でなくなる。ディストリビューションの版は`lsb_release -rs`で取る
- `# shellcheck disable=…`は、`case`の枝の前には置けない（SC1124 のパースエラー）。`case`の文の前に置くと、全部の枝に効く

## シェル向けのもの：補完のスクリプト・シェルとの連携

- devcontainer のシェルは、`postCreate.sh`の`shells`で決める。テンプレートの初めは`(bash)`だけで、**このリポジトリは4つ**（qsoku のシェル連携と補完を配るため。下の行の形）
- 補完のスクリプトなど、自分のシェル向けのものを配るプロジェクトは、**本物のシェルで動かして確かめる**。`shells`を`(bash zsh fish pwsh)`にし、`devcontainer.json`の`features`に`"ghcr.io/devcontainers/features/powershell:2.0.3": {}`を足して、コンテナを作り直す（bash・zsh はベースイメージ、fish は`postCreate.sh`の apt、pwsh は feature）。`pwsh`を挙げて feature が無いと、`postCreate.sh`が止まる
- テストは、入っていないシェルを飛ばす（CI のランナーにあるのは bash と`pwsh`）。飛んだときは、コンテナを作り直したかを確かめる。何を候補にするかは単体テストで見て、本物のシェルのテストは「スクリプトがシェルとつながること」だけを見る

## `-race`の運用

- devcontainerは`CGO_ENABLED=0`。`-race`が要るときは`make race`（`CGO_ENABLED=1`にして走らせる）で分けている。CIの`race`ジョブはLinux・macOSのみ（Windowsはcgoにmingwが要るため対象外。`windows-latest`には標準でCコンパイラがない）

## Bashサンドボックスの落とし穴

> devcontainer内でClaude Codeが実行するBashコマンドは、既定でOSレベルのサンドボックス（Linux bubblewrap）にかかる。`.claude/settings.json`の`sandbox`でファイルシステムの書き込み先とネットワーク接続先を許可リストで絞っている（2026-09-30導入）。**設定の経緯・判断は人間が持つ**（`CLAUDE.md`「権限・自動化（`.claude/settings.json`）」、`AGENTS.md`「権限と設定」）。Codexは`.codex/config.toml`の`permissions.project`で、同じ範囲を許可している。ここは、その設定の下で`make check`・`make test`・`make trivy`・`make shellcheck`・`make goreleaser-check`を実際に動かして見つかった落とし穴の記録（一部はmtqg本体の同種の記録を参考にした。2026-10-01）。

- **Trivyの脆弱性DBの取得先は`ghcr.io`ではなく`mirror.gcr.io`（`mirror.gcr.io/aquasec/trivy-db:2`）。** 名前から`ghcr.io`（GitHub Container Registry）を許可すればよいと思い込むと`make trivy`が`sandbox_violations`で失敗する。`trivy --debug`の`--db-repository`既定値で実際の取得先を確認できる
- **Trivyの脆弱性DBは`~/.cache/trivy`に書き込む。** `sandbox.filesystem.allowWrite`にこれが無いと、ネットワークを許可してもダウンロード後の書き込みで`read-only file system`になる（`make trivy`の初回失敗として実際に発生。`.devcontainer/postCreate.sh`が`settings.json`の`allowWrite`の全パスを事前に`mkdir -p`するので対策済み——サンドボックスの書き込み許可は、既存パスへのbindマウント式らしく、存在しないパスを新しく掘れないため）
- **`allowWrite`に書いたパスは、ディレクトリが既に存在しないと効かない。** 新しいコンテナには`~/.cache/golangci-lint`・`~/.cache/trivy`が無く、`~/.cache`自体は読み取り専用なので、`make lint`・`make check`は`failed to initialize build cache ... read-only file system`で**失敗**し、`make trivy`もDBを保存できず終了コード1になる。`postCreate.sh`が`.claude/settings.json`の`allowWrite`を`jq`で読み、`~/`と絶対パス（`/go`など。`/dev`・`/proc`・`/sys`と相対パスは除く。作れなければ警告だけ）を`mkdir -p`して先に作る（`allowWrite`を変えても`postCreate.sh`は直さなくてよい）。**すでにあるコンテナを直すには、サンドボックスの外で該当のディレクトリを`mkdir -p`する**
- **Linuxでは`bubblewrap`（`bwrap`）と`socat`が無いと、`sandbox.enabled: true`でも黙って無効のままになる。** エラーも出ないので、サンドボックスが効いているつもりで効いていない状態になる。`postCreate.sh`が、無いものだけ`apt`で入れる（ベースイメージが持っていれば何もしない）
- **golangci-lintは、Goより古いと標準ライブラリを読めず、`typecheck`で落ちる**（`could not load export data … export data version 5 is greater than maximum supported version 4`）。golangci-lintは、自分が抱えるx/toolsの版までのexport dataしか読めない。コンテナのGoが新しいパッチ・版に上がると、固定した版（ビルド済みの`install.sh`の版も）が突然落ちる。**同じ版をコンテナのGoで作り直しても直らない**（実測）。そのため、版を固定せず`go install …/golangci-lint/v2/cmd/golangci-lint@latest`で入れる（`.devcontainer/postCreate.sh`、CIの`version: latest`）。Goが上がった直後で、対応するlintがまだ無いときは落ちたままになる。`make lint`が、このエラーを見つけたら更新のしかたを案内する（`Makefile`）。直し方は、`go install github.com/golangci/golangci-lint/v2/cmd/golangci-lint@latest`を動かす（`proxy.golang.org`と`storage.googleapis.com`への接続が要る）。固定しない代わりに、新しいlintの指摘で赤くなることがある（そのときは設定か指摘を直す）
- **道具のリリースのタグが打たれた直後にコンテナを作り直すと、前の版が入ることがある**（srwr の v0.3.0 で起きた）。Go のモジュールプロキシは`@latest`の答えをしばらく覚えているので、`postCreate.sh`の`go install …@latest`が前の版を入れ、その版に無い補完も警告を出して飛ばす。作り直したら、新しく出た道具の`--version`を見る。古ければ`go install github.com/amisonnet8/<道具>/cmd/<道具>@<新しい版>`で入れ直し（`proxy.golang.org`・`sum.golang.org`・`storage.googleapis.com`への接続が要る）、補完は人間のターミナルで入れ直す（書き先がサンドボックスの外）
- **golangci-lintのキャッシュは`~/.cache/golangci-lint`に書き込む。** `filesystem.allowWrite`にこれが無いと、`make lint`・`make check`が`Failed to persist facts to cache ... read-only file system`の警告を出す。結果（`0 issues`）と終了コードには影響せず、キャッシュが効かなくなるだけ
- **Trivyは、版の確認と利用状況の送信のため`check.trivy.dev`へつなぐ。`Makefile`・`qsokufile`の`trivy`は`--skip-version-check`・`--disable-telemetry`で、これを止めている。** Claude Codeのサンドボックスでは拒否されても警告だけでスキャンは終わるが、Codexのサンドボックスではそこで止まる（mtqg-vscodeで分かった。2026-12-04）。許可リストには足さない。`trivy`を直接打つときも、この2つを付ける
- **許可リストに無いものに当たったら、自分で回り道を探し続けない。** `.claude/rules/working-with-human.md` 2章の形で、何をどこに足すかを短く頼む
- **`git fetch`・`git pull`と`gh pr create`には`github.com`・`api.github.com`への許可が要る**
- **`sudo`は、サンドボックスの中では承認しても失敗する。** サンドボックスのuidの付け替え（特権の無いユーザー名前空間）で、本来rootが持つファイルがnobodyの持ち物に見え、`sudo`自身の所有者の確認に落ちる。`sudo`が要るときは、人間のターミナルで動かすよう頼む（`.claude/rules/working-with-human.md` 2章）
- **作業ディレクトリ直下に`.bashrc`・`.gitconfig`・`.claude/agents`などのダミーファイルが`git status`の未追跡ファイルとして現れることがある。** `ls -la`で見ると`/dev/null`相当のキャラクタデバイス（`crw-rw-rw-`）で、本来ホームディレクトリ側を指すはずのサンドボックスの書き込み保護パスが、作業ディレクトリ基準で解決されてしまったものと見られる。中身は空。`.gitignore`のドットエントリのホワイトリスト（`/.*`を無視して追跡中のものだけ`!`で戻す、2026-10-01）で`git status`には出なくなった。**新しく追跡するドットファイル・ドットディレクトリを足すときは、`.gitignore`に`!`行を足すこと**（足し忘れると`git add`が無視される）。qsoku・mtqgの実装のどちらにも起因しない、サンドボックス機構側の挙動
- **Codexは、`.codex/config.toml`を起動したときにだけ読む。** 設定に書き込み先を足しても、それより前から起動していたCodexには効かず、`read-only file system`になる（mtqgで、`~/.cache/go-build`に書けず`qsoku check`が止まった。2026-12-04）。設定やフックの信頼を変えたら、Codexを起動し直す
- **Codexのサンドボックスは、本物の`/tmp`に空のディレクトリ`.git`・`.agents`・`.codex`・`.aws`を作り、Codexを止めても残る**（mtqgで分かった。2026-12-04）。**git自身は、空の`.git`をリポジトリと認めない**（`/tmp`の下で`git rev-parse --show-toplevel`は`not a git repository`）。**困るのは、`.git`があるかだけを見るもの**で、`/tmp`の下の一時ディレクトリ（`t.TempDir()`）を「gitのリポジトリの中」とみなし、**Claude Codeでも**単体テストが落ちる。Goのビルドは`.git`を見つけるとgitの情報を入れようとしてgitを呼び、gitに断られて`error obtaining VCS status: exit status 128`で失敗する（`tools/licenses`のテスト。Codexのシェルは`GOFLAGS=-buildvcs=false`なので、Codexでは起きない。2026-12-04に手元で再現）。`.git`があるかを見てリポジトリのルートを決めるコードの、リポジトリの外を想定したテストも落ちる（`git rev-parse`に聞くコードは落ちない）。Claude Codeのサンドボックスは`/tmp`に書けないので消せない。**単体テストがこの形で落ちたら`ls -d /tmp/.git`で確かめ、人間に`rmdir /tmp/.git /tmp/.agents /tmp/.codex /tmp/.aws`を頼む**（空のディレクトリだけを消す）。Codexを動かすと、またできる

## GitHub Actions CIの落とし穴

- **`windows-latest`で`qsoku`を`go install`しても、内部で呼ぶ`sh`がそのままPATHに乗るとは限らない。** このリポジトリのCIは`qsoku`を使わない（`make`。Windowsでは中身を直接呼ぶ）が、qsokuの利用者向けの注意として残す
- **`/dev/stderr`等のUnix固有のパスはWindows（Git Bash）で壊れる。** `tee /dev/stderr`などを使わず、標準のリダイレクトだけで書く
- **Windowsのcheckoutで改行がCRLFになると、`gofmt -l`が全ファイルを未整形と誤検知する。** ルートの`.gitattributes`（`* text=auto eol=lf`）で防ぐ
- **`uses: owner/repo@TAG`はタグ名と厳密に一致しないと失敗する。** `v`の有無を見落としやすい。書く前に実際のタグ名を確かめる
- **Windowsには実行ビットの概念がない。** `os.Chmod`後に実行ビットを確かめるテストは、`runtime.GOOS != "windows"`でガードする
- **実行権限の無いファイルで「起動できない（126）」を作るテストは、Windowsでは「見つからない（127）」になる。** 拡張子の無い名前（`script`・`build.sh`）は`PATHEXT`に合わず、コマンドとして探されないため。Windowsでは`.exe`の名前で、中身が実行形式でないファイルにすると、起動に失敗して126になる
- **テストの中で`go build -o`して起動するバイナリは、Windowsでは名前に`.exe`を付ける**（付けないと`executable file not found in %PATH%`。拡張子の無い名前は`PATHEXT`に合わない。`tools/licenses`の`TestCommand`で、CI の Windows でだけ落ちた）
- **出力に出るパスと比べるテストは、一時ディレクトリを`filepath.EvalSymlinks`で解決してから比べる。** 同じディレクトリでも、macOSは`/var`→`/private/var`のシンボリックリンク、Windowsは8.3の短縮名（`RUNNER~1`）と長い名前が食い違う。`t.TempDir()`の値のまま比べると、macOS・WindowsのCIだけで落ちる
- **Windowsでは、開いたままのファイルを置き換え（`rename`）られないことがあり、開いたハンドルのあるディレクトリは消せない。** 一時ファイル経由の置き換えや、失敗したときの後片付け（`os.RemoveAll`）の前に、先に`Close`する。Windowsのランナーでだけ落ちる
- **Windowsの`os.Symlink`は、リンクの宛先の`/`を`\`にして保存する。** `os.Readlink`は`releases\v2`を返す。宛先を見せる・比べるときは`filepath.ToSlash`で`/`にそろえる。テストの宛先は、区切りを含むもの（`src/auth`）にする。区切りの無い宛先（`src`）では、この食い違いを捕まえられない（crube の`show`の`link`で、CI の Windows でだけ落ちた）
- **OSで分かれる動き（区切りの`\`など）は、手元のLinuxのテストからも確かめる。** `filepath.Separator`のようなOSの値を、パッケージの変数（例：crube の`internal/core`の`osSeparator`）に入れて使い、テストでWindowsの値に差し替える（`t.Cleanup`で戻す。`t.Parallel`にしない）。CIのWindowsまで待たずに、手元で落ちる
