# 스템 분리 스크립트(Mac)

folino는 음원에 대해 스크립트를 실행하고, 스크립트가 쓴 스템을 새 음원으로 추가합니다.

## 1. 위치와 이름

스크립트는 folino의 스크립트 폴더에 둡니다.

```
~/Library/Application Scripts/com.KeyNumber.Folino/
```

- 파일 이름은 `separate-`로 시작합니다(예: `separate-stems.sh`). 같은 폴더에 있는 채보 스크립트는 `transcribe-`로 시작합니다.
- 실행 권한을 줍니다: `chmod +x ~/Library/Application\ Scripts/com.KeyNumber.Folino/separate-stems.sh`
- 확장자는 folino와 관계없습니다. 무엇으로 실행할지는 첫 줄(`#!/bin/bash`)이 정합니다.

## 2. folino가 넘기는 인자

- `--input <file>`: 음원. 원래의 샘플 레이트와 채널 수를 유지한 16비트 PCM WAV 파일입니다.
- `--output-dir <folder>`: 이미 만들어진 빈 폴더. 모든 출력을 여기에 씁니다.

두 경로 모두 절대 경로입니다. 작업 디렉터리는 출력 폴더가 아니므로 전달받은 경로를 사용하세요.

folino는 `--protocol 1`도 넘깁니다. 스크립트에서는 무시해도 됩니다.

## 3. 스크립트가 쓰는 것

스템을 오디오 파일로 출력 폴더에 씁니다. 스템에 이름을 붙이거나 어느 것이 무엇인지 알려 주려면 `stems.json`도 씁니다.

```json
{"stems": [
  {"name": "vocals", "file": "vocals.wav", "role": "vocals"},
  {"name": "drums", "file": "drums.wav", "role": "drums"},
  {"name": "accompaniment", "file": "parts/accompaniment.wav"}
]}
```

- `name`: 스템의 이름.
- `file`: 출력 폴더 기준의 오디오 파일 상대 경로. 절대 경로이거나 `..`를 포함하면 실행이 실패합니다.
- `role`(선택): `vocals`, `drums`, `bass`, `other` 중 하나. 생략하면 folino가 이름으로 판단합니다.

`stems.json`이 있으면 거기에 적힌 파일을 추가합니다. 이 형식이 아닌 `stems.json`은 실행을 실패시킵니다. `stems.json`이 없으면 출력 폴더 아래의 모든 오디오 파일(`wav`, `aif`, `aiff`, `caf`, `flac`, `m4a`, `mp3`)을 추가하고, 파일 이름을 스템 이름으로 씁니다. 스템이 하나도 없으면 실패입니다.

## 4. 진행 상황, 취소, 종료 코드

- **진행 상황**: `progress <fraction>` 줄(0부터 1까지의 수, 예: `progress 0.25`)을 stderr에 씁니다. 그 밖의 줄은 stderr든 stdout이든 로그가 되며, 실행이 실패하면 folino가 로그의 마지막 몇 줄을 보여 줍니다.
- **취소**: folino에서 실행을 취소하면 스크립트의 표준 입력이 닫힙니다. folino는 스크립트 자체를 멈출 수 없으므로, 도구를 백그라운드에서 실행하고 표준 입력이 닫히면 멈추게 하세요. 템플릿이 그렇게 되어 있습니다.
- **종료 코드**: `0`은 성공이며, folino가 출력 폴더를 읽습니다. `78`은 아직 설정되지 않았다는 뜻입니다. 템플릿은 도구의 명령을 넣기 전까지 78로 끝나고, folino는 오류 대신 아직 설정되지 않았다고 표시합니다. 그 밖의 값은 실패입니다.

## 5. PATH

folino는 스크립트를 터미널이 아니라 launchd가 프로그램을 실행하는 방식으로 실행합니다. `PATH`는 `/usr/bin:/bin:/usr/sbin:/sbin`뿐이고, 셸 설정 파일은 읽지 않습니다. 그래서 터미널에서 되는 명령이 folino에서는 "찾을 수 없음"이 될 수 있습니다. 템플릿의 `export PATH=…` 줄에 자주 쓰는 설치 폴더가 들어 있습니다. 여기에 도구의 폴더를 추가하거나, 도구를 전체 경로로 호출하세요(터미널에서 `command -v <tool>`을 실행하면 나옵니다). 도구를 실행하기 전에 환경 변수 설정이나 환경 활성화가 필요하면 그것도 스크립트 안에서 합니다. 스크립트는 folino의 샌드박스 밖에서, 로그인한 사용자 권한으로 실행됩니다.

## 6. 템플릿

이 템플릿에서 시작합니다. `your-tool` 줄을 사용할 도구의 명령으로 바꾸세요. 백그라운드에서 실행하고(줄 끝의 `&`는 남겨 둡니다) `"$output"`에 쓰게 합니다. 바꾸기 전까지는 그 위의 `your-tool` 함수가 대신 실행되어 스크립트가 78로 끝납니다. 바꾼 뒤에는 이 함수를 지워도 됩니다. 도구에 여러 명령이 필요하면 `{ first …; second …; } &`처럼 묶습니다.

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
