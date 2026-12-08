# 分軌分離指令碼（Mac）

folino 對音源執行你的指令碼，並把指令碼寫出的分軌新增為新的音源。

## 1. 存放位置與命名

指令碼放在 folino 的指令碼檔案夾中：

```
~/Library/Application Scripts/com.KeyNumber.Folino/
```

- 檔案名稱以 `separate-` 開頭，例如 `separate-stems.sh`。同一檔案夾中的扒譜指令碼以 `transcribe-` 開頭。
- 指令碼必須可執行：`chmod +x ~/Library/Application\ Scripts/com.KeyNumber.Folino/separate-stems.sh`
- 副檔名對 folino 沒有意義；由第一行（`#!/bin/bash`）決定用什麼執行指令碼。

## 2. folino 傳入的引數

- `--input <file>`：音源，為保持原取樣率和聲道數的 16 位元 PCM WAV 檔案。
- `--output-dir <folder>`：一個已存在的空檔案夾。所有輸出都寫在這裡。

兩個路徑都是絕對路徑。工作目錄不是輸出檔案夾，請使用傳入的路徑。

folino 還會傳入 `--protocol 1`；指令碼可以忽略它。

## 3. 指令碼寫出的內容

把分軌作為音訊檔案寫入輸出檔案夾。若要為分軌命名，或說明每個分軌是什麼，還要在那裡寫出 `stems.json`：

```json
{"stems": [
  {"name": "vocals", "file": "vocals.wav", "role": "vocals"},
  {"name": "drums", "file": "drums.wav", "role": "drums"},
  {"name": "accompaniment", "file": "parts/accompaniment.wav"}
]}
```

- `name`：分軌的名稱。
- `file`：音訊檔案相對於輸出檔案夾的路徑。絕對路徑或包含 `..` 的路徑會使執行失敗。
- `role`（選用）：`vocals`、`drums`、`bass` 或 `other`。省略時，folino 會根據名稱判斷。

有 `stems.json` 時，folino 新增其中列出的檔案；格式不符的 `stems.json` 會使執行失敗。沒有 `stems.json` 時，folino 新增輸出檔案夾下的所有音訊檔案（`wav`、`aif`、`aiff`、`caf`、`flac`、`m4a`、`mp3`），並以檔案名稱命名。一個分軌也沒有留下時，執行失敗。

## 4. 進度、取消與結束代碼

- **進度**：向 stderr 寫一行 `progress <fraction>`，數值在 0 到 1 之間（`progress 0.25`）。其他各行，無論在 stderr 還是 stdout，都是日誌；執行失敗時，folino 會顯示最後幾行。
- **取消**：在 folino 中取消執行會關閉指令碼的標準輸入。folino 無法自行停止指令碼，因此請在背景執行工具，並在標準輸入關閉時停止它，範本就是這樣寫的。
- **結束代碼**：`0` 表示成功，folino 隨後讀取輸出檔案夾。`78` 表示指令碼尚未設定：在你填入工具的指令之前，範本會以它結束，folino 會提示尚未設定，而不是回報錯誤。其他值都表示失敗。

## 5. PATH

folino 依 launchd 執行程式的方式執行指令碼，而不是依終端機的方式：`PATH` 只有 `/usr/bin:/bin:/usr/sbin:/sbin`，也不讀取任何 shell 設定檔。因此在終端機中能執行的指令，在 folino 中可能會「找不到」。範本的 `export PATH=…` 一行已加入常用的安裝檔案夾：請在那裡加上工具所在的檔案夾，或用完整路徑呼叫工具（在終端機中執行 `command -v <tool>` 即可看到）。如果工具需要先設定變數或啟用環境，也請在指令碼中完成。指令碼以你的身分在 folino 的沙盒之外執行。

## 6. 範本

從這個範本開始撰寫。把 `your-tool` 一行替換為工具的指令，在背景執行（保留行尾的 `&`）並寫入 `"$output"`。替換之前，上方的 `your-tool` 函式會代替工具執行，指令碼以 78 結束；替換之後，可以刪除這個函式。如果工具需要多個指令，請把它們組合起來：`{ first …; second …; } &`。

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
