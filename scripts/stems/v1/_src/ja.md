# ステム分離スクリプト（Mac）

folinoは音源に対してスクリプトを実行し、スクリプトが書き出したステムを新しい音源として追加します。

## 1. 置き場所と名前

スクリプトはfolinoのスクリプトフォルダに置きます。

```
~/Library/Application Scripts/com.KeyNumber.Folino/
```

- ファイル名は`separate-`で始めます（例: `separate-stems.sh`）。同じフォルダに置く採譜スクリプトは`transcribe-`で始まります。
- 実行権限を付けます: `chmod +x ~/Library/Application\ Scripts/com.KeyNumber.Folino/separate-stems.sh`
- 拡張子は何でもかまいません。何で実行するかは1行目（`#!/bin/bash`）で決まります。

## 2. folinoが渡す引数

- `--input <file>`: 音源。16ビットPCMのWAVファイルで、サンプルレートとチャンネル数は元の音源のままです。
- `--output-dir <folder>`: 作成済みの空のフォルダ。出力はすべてここに書きます。

どちらも絶対パスです。作業ディレクトリは出力フォルダではありません。渡されたパスを使ってください。

folinoは`--protocol 1`も渡します。スクリプトでは無視してかまいません。

## 3. スクリプトが書き出すもの

ステムは音声ファイルとして出力フォルダに書き出します。ステムに名前を付けたり、どれが何のステムかを示したりするときは、`stems.json`も書き出します。

```json
{"stems": [
  {"name": "vocals", "file": "vocals.wav", "role": "vocals"},
  {"name": "drums", "file": "drums.wav", "role": "drums"},
  {"name": "accompaniment", "file": "parts/accompaniment.wav"}
]}
```

- `name`: ステムの名前。
- `file`: 音声ファイルの、出力フォルダからの相対パス。絶対パスや`..`を含むパスにすると失敗します。
- `role`（省略可）: `vocals`、`drums`、`bass`、`other`のいずれか。省略すると、folinoが名前から判断します。

`stems.json`があるときは、そこに書かれたファイルを追加します。この形式になっていない`stems.json`は失敗になります。`stems.json`がないときは、出力フォルダ以下の音声ファイル（`wav`、`aif`、`aiff`、`caf`、`flac`、`m4a`、`mp3`）をすべて追加し、ファイル名をステムの名前にします。ステムが1つもなければ失敗です。

## 4. 進捗、キャンセル、終了コード

- **進捗**: `progress <fraction>`という行（0から1の数。例: `progress 0.25`）をstderrに書きます。それ以外の行は、stderrでもstdoutでもログになります。失敗したときは、ログの最後の数行が表示されます。
- **キャンセル**: folinoで実行をキャンセルすると、スクリプトの標準入力が閉じます。folinoはスクリプトそのものを止められません。ツールはバックグラウンドで動かし、標準入力が閉じたら止めるようにします。テンプレートはこの形で書いてあります。
- **終了コード**: `0`は成功です。folinoは出力フォルダを読み込みます。`78`は未設定を表します。テンプレートは、ツールのコマンドを書き込むまで78で終わります。このときfolinoはエラーではなく、スクリプトが未設定であることを表示します。それ以外は失敗です。

## 5. PATH

folinoはスクリプトを、ターミナルではなくlaunchdと同じ方法で実行します。`PATH`は`/usr/bin:/bin:/usr/sbin:/sbin`だけで、シェルの設定ファイルは読み込まれません。そのため、ターミナルで動くコマンドがfolinoでは「見つからない」ことがあります。テンプレートの`export PATH=…`の行には、よく使われるインストール先が入っています。ここにツールのフォルダを追加するか、ツールをフルパスで呼び出してください。フルパスは、ターミナルで`command -v <tool>`を実行すると分かります。ツールを動かす前に環境変数の設定や環境の有効化が必要なら、それもスクリプトの中で行います。スクリプトはfolinoのサンドボックスの外で、ログイン中のユーザの権限で動きます。

## 6. テンプレート

このテンプレートから書き始めます。`your-tool`の行を、使うツールのコマンドに書き換えてください。コマンドはバックグラウンドで動かし（行末の`&`は残します）、`"$output"`に書き出すようにします。書き換えるまでは、その上にある`your-tool`関数が代わりに動き、スクリプトは78で終わります。書き換えたら、この関数は削除してかまいません。複数のコマンドが必要なときは、`{ first …; second …; } &`のようにまとめます。

```bash
#!/bin/bash
# A stem separation script for folino, contract version 1: https://folino.app/scripts/stems/v1/
# folino runs it with --input <file.wav> --output-dir <empty folder> --protocol 1 and adds the audio files it leaves
# in the output folder as stems. Its file name must start with "separate-".

# folino runs scripts with launchd's PATH (/usr/bin:/bin:/usr/sbin:/sbin) and reads no shell profile: add the
# folders your tool is installed in.
export PATH="/opt/homebrew/bin:/usr/local/bin:$HOME/.local/bin:$PATH"

set -euo pipefail

input=""
output=""
while [ $# -gt 0 ]; do
  case "$1" in
    --input) input="$2"; shift 2 ;;
    --output-dir) output="$2"; shift 2 ;;
    *) shift ;;
  esac
done
[ -n "$input" ] && [ -n "$output" ] || { echo "missing --input or --output-dir" >&2; exit 64; }

# Stands in for your tool until you replace the your-tool line below; folino then says it is not set up yet.
your-tool() {
  echo "This script is not set up yet: replace the your-tool line with your tool's command." >&2
  exit 78
}

echo "progress 0" >&2
# bash gives a background job /dev/null as its input, so keep the script's own input on fd 3 for the watcher below.
exec 3<&0

# Your tool, in the background (keep the "&" at the end), writing its stems into "$output":
your-tool "$input" "$output" &
pid=$!

# Cancel in folino closes this script's input: stop the tool, and the commands it started, when that happens.
( cat <&3 > /dev/null && { pkill -P "$pid" 2> /dev/null || true; kill "$pid" 2> /dev/null; } ) > /dev/null 2>&1 &
watcher=$!
status=0
wait "$pid" || status=$?
pkill -P "$watcher" 2> /dev/null || true
kill "$watcher" 2> /dev/null || true
wait "$watcher" 2> /dev/null || true
[ "$status" -eq 0 ] || exit "$status"

# folino adds every audio file under "$output". To name stems or set roles, write "$output/stems.json" here.

echo "progress 1" >&2
```
