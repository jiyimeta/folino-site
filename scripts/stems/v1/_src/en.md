# Stem separation scripts (Mac)

folino runs your script on a recording and adds the stems it writes as recordings.

## 1. Where scripts live and what they are called

Scripts live in folino's Scripts folder:

```
~/Library/Application Scripts/com.KeyNumber.Folino/
```

- A stem separation script's file name starts with `separate-`, for example `separate-stems.sh`. Transcription
  scripts, in the same folder, start with `transcribe-`.
- The script must be executable:
  `chmod +x ~/Library/Application\ Scripts/com.KeyNumber.Folino/separate-stems.sh`
- The extension means nothing to folino; the first line (`#!/bin/bash`) says what runs the script.

## 2. What folino passes

- `--input <file>`: the recording, as a 16-bit PCM WAV file at its own sample rate and channel count.
- `--output-dir <folder>`: an empty folder that exists. Write everything there.

Both paths are absolute. The working directory is not the output folder, so use the paths you are given.

folino also passes `--protocol 1`; a script can ignore it.

## 3. What the script writes

Write the stems into the output folder as audio files. To name them, or to say which is which, also write
`stems.json` there:

```json
{"stems": [
  {"name": "vocals", "file": "vocals.wav", "role": "vocals"},
  {"name": "drums", "file": "drums.wav", "role": "drums"},
  {"name": "accompaniment", "file": "parts/accompaniment.wav"}
]}
```

- `name`: the stem's name.
- `file`: the audio file, relative to the output folder. A path that is absolute or contains `..` makes the run fail.
- `role` (optional): `vocals`, `drums`, `bass` or `other`. Without it, folino takes the role from the name.

With `stems.json`, folino adds the files it lists; a `stems.json` that is not this shape makes the run fail. Without
it, folino adds every audio file under the output folder (`wav`, `aif`, `aiff`, `caf`, `flac`, `m4a`, `mp3`), each
named after its file. A run that leaves no stem fails.

## 4. Progress, cancellation and exit status

- **Progress**: write a line `progress <fraction>` to stderr, with a number from 0 to 1 (`progress 0.25`). Every
  other line, on stderr or stdout, is log; folino shows the last lines when the run fails.
- **Cancellation**: when you cancel the run in folino, the script's standard input closes. folino cannot stop the
  script itself, so run the tool in the background and stop it when standard input closes, as the skeleton does.
- **Exit status**: `0` is success, and folino then reads the output folder. `78` means the script is not set up yet:
  the skeleton exits with it until you put your tool's command in, and folino says so rather than reporting an error.
  Anything else is a failure.

## 5. PATH

folino runs scripts the way launchd runs programs, not the way Terminal does: `PATH` is only
`/usr/bin:/bin:/usr/sbin:/sbin`, and no shell profile is read. A command that works in Terminal can be "not found" in
folino. The skeleton's `export PATH=…` line adds the usual install folders: add your tool's folder there, or call the
tool by its full path (`command -v <tool>` in Terminal prints it). If the tool needs a variable set or an environment
activated first, do that in the script too. The script runs as you, outside folino's sandbox.

## 6. Skeleton

Start from this skeleton. Replace the `your-tool` line with your tool's command, run in the background (keep the `&`
at the end) and writing into `"$output"`. Until you do, the `your-tool` function above it stands in and the script
exits with 78; once you have, you can delete the function. If the tool takes several commands, group them:
`{ first …; second …; } &`.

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
