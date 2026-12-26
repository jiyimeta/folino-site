# 分轨分离脚本（Mac）

folino 对音源运行你的脚本，并把脚本写出的分轨添加为新的音源。

## 1. 存放位置与命名

脚本放在 folino 的脚本文件夹中：

```
~/Library/Application Scripts/com.KeyNumber.Folino/
```

- 文件名以 `separate-` 开头，例如 `separate-stems.sh`。同一文件夹中的扒谱脚本以 `transcribe-` 开头。
- 脚本必须可执行：`chmod +x ~/Library/Application\ Scripts/com.KeyNumber.Folino/separate-stems.sh`
- 扩展名对 folino 没有意义；由第一行（`#!/bin/bash`）决定用什么运行脚本。

## 2. folino 传入的参数

- `--input <file>`：音源，为保持原采样率和声道数的 16 位 PCM WAV 文件。
- `--output-dir <folder>`：一个已存在的空文件夹。所有输出都写在这里。

两个路径都是绝对路径。工作目录不是输出文件夹，请使用传入的路径。

folino 还会传入 `--protocol 1`；脚本可以忽略它。

## 3. 脚本写出的内容

把分轨作为音频文件写入输出文件夹。若要为分轨命名，或说明每个分轨是什么，还要在那里写出 `stems.json`：

```json
{"stems": [
  {"name": "vocals", "file": "vocals.wav", "role": "vocals"},
  {"name": "drums", "file": "drums.wav", "role": "drums"},
  {"name": "accompaniment", "file": "parts/accompaniment.wav"}
]}
```

- `name`：分轨的名称。
- `file`：音频文件相对于输出文件夹的路径。绝对路径或包含 `..` 的路径会使运行失败。
- `role`（可选）：`vocals`、`drums`、`bass` 或 `other`。省略时，folino 根据名称判断。

有 `stems.json` 时，folino 添加其中列出的文件；格式不符的 `stems.json` 会使运行失败。没有 `stems.json` 时，folino 添加输出文件夹下的所有音频文件（`wav`、`aif`、`aiff`、`caf`、`flac`、`m4a`、`mp3`），并以文件名命名。一个分轨也没有留下时，运行失败。

## 4. 进度、取消与退出代码

- **进度**：向 stderr 写一行 `progress <fraction>`，数值在 0 到 1 之间（`progress 0.25`）。其他各行，无论在 stderr 还是 stdout，都是日志；运行失败时，folino 会显示最后几行。
- **取消**：在 folino 中取消运行会关闭脚本的标准输入。folino 无法自行停止脚本，因此请在后台运行工具，并在标准输入关闭时停止它，模板就是这样写的。
- **退出代码**：`0` 表示成功，folino 随后读取输出文件夹。`78` 表示脚本尚未设置：在你填入工具的命令之前，模板会以它退出，folino 会提示尚未设置，而不是报告错误。其他值都表示失败。

## 5. PATH

folino 按 launchd 运行程序的方式运行脚本，而不是按终端的方式：`PATH` 只有 `/usr/bin:/bin:/usr/sbin:/sbin`，也不读取任何 shell 配置文件。因此在终端中能运行的命令，在 folino 中可能会“找不到”。模板的 `export PATH=…` 一行已加入常用的安装文件夹：请在那里加上工具所在的文件夹，或用完整路径调用工具（在终端中运行 `command -v <tool>` 即可看到）。如果工具需要先设置变量或激活环境，也请在脚本中完成。脚本以你的身份在 folino 的沙盒之外运行。

## 6. 模板

从这个模板开始编写。把 `your-tool` 一行替换为工具的命令，在后台运行（保留行尾的 `&`）并写入 `"$output"`。替换之前，上方的 `your-tool` 函数会代替工具运行，脚本以 78 退出；替换之后，可以删除这个函数。如果工具需要多条命令，请把它们组合起来：`{ first …; second …; } &`。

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
