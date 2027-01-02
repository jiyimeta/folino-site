---
layout: ai-apps
locale: ko
kind: ai-apps
title: "AI 앱을 folino에 연결하기"
description: "Claude나 Muse 같은 AI 앱이 folino 계정의 악보를 읽고 편집하도록 설정하는 방법입니다."
permalink: /ai-apps/ko/
---
# AI 앱을 folino에 연결하기

사용 중인 AI 앱에 요청하기만 하면 folino 악보의 내용을 찾아보거나 편집할 수 있습니다. 휴대폰에서도 사용할 수 있습니다. 변경 내용은 모든 기기의 folino에 반영됩니다.

<ul class="ai-examples" aria-label="AI 앱에 요청하는 예">
  <li>클라리넷은 초보자가 불어. 어려운 부분을 찾아서 곡의 느낌은 살린 채 불기 쉽게 바꿔 줘.</li>
  <li>이 멜로디에 어울리는 코드를 붙이고 피아노 반주도 만들어 줘. 후렴에서 분위기를 끌어올려 줘.</li>
  <li>보컬의 최고음은 도야. 무리 없이 부를 수 있는 키로 바꾸고, 악기 음역도 어색하지 않게 조정해 줘.</li>
</ul>

## 필요한 것

folino 계정이 필요합니다. 동기화를 켜 두세요. AI 앱은 동기화된 악보만 사용할 수 있습니다. 동기화되지 않은 악보는 전송되지 않습니다.

## 연결 방법

사용하는 AI 앱을 선택하세요.

<div class="ai-picker" markdown="1">
<details class="ai-app" id="claude" name="ai-app" markdown="1">
<summary>Claude / Duet</summary>

1. [Claude 커넥터 디렉터리의 folino 페이지](https://claude.ai/directory/folino-score-editor)를 엽니다. 디렉터리에서 ‘folino’를 검색해도 됩니다.
2. 연결을 선택합니다. folino의 권한 페이지가 열립니다.

</details>
<details class="ai-app" id="muse" name="ai-app" markdown="1">
<summary>Muse</summary>

1. 다음 문장을 복사하여 Muse 채팅에 보냅니다.

   ```
   folino를 커넥터로 추가해 줘. 주소는 https://agent.folino.app/mcp
   ```

2. Muse가 알려 주는 링크를 엽니다. folino의 권한 페이지가 열립니다.

</details>
<details class="ai-app" id="chatgpt" name="ai-app" markdown="1">
<summary>ChatGPT / dots</summary>

1. ChatGPT 웹에서 플러그인을 엽니다.
2. 다음 URL을 사용자 지정 MCP 서버로 추가합니다. ChatGPT 요금제에 따라 추가하지 못할 수 있습니다.

   ```
   https://agent.folino.app/mcp
   ```

3. 연결을 선택합니다. folino의 권한 페이지가 열립니다.

</details>
<details class="ai-app" id="other" name="ai-app" markdown="1">
<summary>기타 AI 앱</summary>

MCP 서버를 추가할 수 있는 AI 앱에서 다음 URL을 추가합니다.

```
https://agent.folino.app/mcp
```

연결되지 않으면 사용하고 싶은 AI 앱의 이름을 <contact@harmolo.com>으로 알려 주세요.

</details>
</div>

### folino의 권한 페이지에서

1. folino에서 사용하는 계정으로 로그인합니다.
2. 읽기와 편집을 모두 허용할지, 읽기만 허용할지 선택합니다.
3. 연결을 허용합니다.
4. AI 앱에 ‘folino 악보 목록을 보여 줘’라고 요청합니다. 악보가 표시되면 연결이 완료된 것입니다.

직접 연결을 시작한 기억이 없다면 허용하지 말고 페이지를 닫으세요.

## 편집할 수 있는 악보 수

읽기에는 수 제한이 없습니다. AI 앱이 한 달(UTC 기준)에 편집하거나 만들 수 있는 악보 수는 folino 요금제에 따라 다릅니다.

- 무료: 3곡
- folino plus: 15곡
- folino pro: 100곡

같은 악보는 여러 번 편집해도 한 달에 한 곡으로 계산됩니다.

## 변경 취소하기

AI 앱에 ‘방금 한 편집을 취소해 줘’라고 요청하세요. 요청 하나로 이루어진 여러 편집도 한 번에 취소할 수 있습니다. 그 후에 본인이나 다른 사람이 악보를 변경했다면 취소할 수 없습니다. 변경된 내용은 folino의 변경 기록에서 확인할 수 있습니다.

## 연결 해제하기

AI 앱의 설정에서 folino를 삭제하세요. folino의 설정 → AI 앱 연결에서도 연결을 해제할 수 있습니다. 마지막 사용 후 90일 또는 연결 후 1년이 지나도 연결이 끝납니다.

## 전송되는 데이터

AI 앱이 읽은 악보는 folino 서버를 거쳐 AI 앱을 제공하는 회사로 전송됩니다. 자세한 내용은 [개인정보 처리방침](/privacy-policy/ko/)의 6번 항목을 참고하세요.

## AI 앱이 사용할 수 있는 도구

<details class="ai-tools" markdown="1">
<summary>목록 보기</summary>

AI 앱이 사용할 수 있는 도구입니다. ‘편집’ 도구는 읽기만 허용한 경우 사용할 수 없습니다.

- `list_scores` (읽기): 동기화된 악보를 나열합니다.
- `query_score`, `get_state`, `find_pattern` (읽기): 악보의 내용을 읽습니다.
- `select` (읽기): 다음 작업의 대상이 될 위치를 선택합니다. 악보는 바뀌지 않습니다.
- `show_score` (읽기): 지정한 마디를 그림으로 보여 줍니다.
- `read_skill` (읽기): AI 앱을 위한 folino 안내를 읽습니다.
- `create_score` (편집): 새 빈 악보를 만듭니다.
- `write_notes`, `run_command`, `edit_pattern` (편집): 음표와 기호를 쓰고 변경합니다.
- `set_signature` (편집): 조, 박자, 템포를 바꿉니다.
- `write_text` (편집): 가사, 코드 기호, 텍스트를 씁니다.
- `edit_parts` (편집): 파트를 추가하거나 이름을 바꾸거나 이조 악기로 설정합니다. 파트 삭제와 순서 변경은 folino에서 합니다.
- `undo_last_edit` (편집): 마지막 편집을 취소합니다.

악보를 삭제하거나 공유하거나 무언가를 구매할 수 있는 도구는 없습니다.

</details>

## 문제가 있을 때

<contact@harmolo.com>으로 문의하세요.
