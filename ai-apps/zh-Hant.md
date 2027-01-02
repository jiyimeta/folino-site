---
layout: ai-apps
locale: zh-Hant
kind: ai-apps
title: "將AI App連接到folino"
description: "讓Claude、Muse等AI App讀取和編輯folino帳號中樂譜的方法。"
permalink: /ai-apps/zh-Hant/
---
# 將AI App連接到folino

只要向您常用的AI App提出要求，就能查詢或編輯folino中的樂譜。在手機上也能使用。變更會同步到您所有裝置上的folino。

<ul class="ai-examples" aria-label="可以這樣告訴AI App">
  <li>單簧管由初學者吹奏。找出困難的地方，在保留樂曲感覺的同時改得更容易吹。</li>
  <li>為這段旋律配上合適的和弦，再寫一份鋼琴伴奏，副歌要推向高潮。</li>
  <li>主唱的最高音是C。換成唱起來不吃力的調，並調整各樂器的音域，不要有不自然的地方。</li>
</ul>

## 事前準備

您需要一個folino帳號，並開啟同步。AI App只能使用已同步的樂譜。未同步的樂譜不會傳送。

## 連接方法

請選擇您使用的AI App。

<div class="ai-picker" markdown="1">
<details class="ai-app" id="claude" name="ai-app" markdown="1">
<summary>Claude / Duet</summary>

1. 打開[Claude連接器目錄中的folino頁面](https://claude.ai/directory/folino-score-editor)。也可以在目錄中搜尋「folino」。
2. 選擇連接。folino的授權頁面隨即打開。

</details>
<details class="ai-app" id="muse" name="ai-app" markdown="1">
<summary>Muse</summary>

1. 拷貝下面這句話，在Muse的聊天中傳送。

   ```
   把folino加入為連接器，位址是 https://agent.folino.app/mcp
   ```

2. 打開Muse提供的連結。folino的授權頁面隨即打開。

</details>
<details class="ai-app" id="chatgpt" name="ai-app" markdown="1">
<summary>ChatGPT / dots</summary>

1. 在ChatGPT網頁版中打開外掛程式。
2. 將以下URL加入為自訂MCP伺服器。部分ChatGPT方案可能無法加入。

   ```
   https://agent.folino.app/mcp
   ```

3. 選擇連接。folino的授權頁面隨即打開。

</details>
<details class="ai-app" id="other" name="ai-app" markdown="1">
<summary>其他AI App</summary>

在可以加入MCP伺服器的AI App中，加入以下URL。

```
https://agent.folino.app/mcp
```

如果無法連接，請將您想使用的AI App名稱寄至 <contact@harmolo.com>。

</details>
</div>

### 在folino的授權頁面上

1. 使用您在folino中所用的帳號登入。
2. 選擇允許讀取和編輯，或僅允許讀取。
3. 允許連接。
4. 請AI App列出您的folino樂譜。看得到樂譜即表示連接完成。

如果您沒有自己開始連接，請不要允許，直接關閉頁面。

## 可編輯的樂譜數量

讀取沒有數量限制。AI App每個曆月（UTC）可編輯或新增的樂譜數量取決於您的folino方案：

- 免費：3份
- folino plus：15份
- folino pro：100份

同一份樂譜無論編輯多少次，每月只計為一份。

## 取消變更

請AI App還原上一次編輯即可。一個要求帶來的多次編輯也可以一次全部還原。如果之後您或其他人更改了樂譜，則無法還原。您可以在folino的變更記錄中查看變更內容。

## 中斷連接

在AI App的設定中移除folino。也可以在folino的 設定 → 連接AI App 裡中斷連接。最後一次使用90天後，或建立連接一年後，連接也會終止。

## 傳送的資料

AI App讀取的樂譜會經由folino的伺服器傳送給提供該AI App的公司。詳情請參閱[隱私權政策](/privacy-policy/zh-Hant/)第6項。

## AI App可以使用的工具

<details class="ai-tools" markdown="1">
<summary>顯示列表</summary>

AI App可以使用的工具。如果您僅允許讀取，則無法使用標有「編輯」的工具。

- `list_scores`（讀取）：列出已同步的樂譜。
- `query_score`, `get_state`, `find_pattern`（讀取）：讀取樂譜的內容。
- `select`（讀取）：選擇後續操作的位置，不會變更樂譜。
- `show_score`（讀取）：將指定的小節繪製成圖片。
- `read_skill`（讀取）：讀取folino為AI App提供的使用說明。
- `create_score`（編輯）：新增空白樂譜。
- `write_notes`, `run_command`, `edit_pattern`（編輯）：寫入和變更音符與記號。
- `set_signature`（編輯）：變更調號、拍號或速度。
- `write_text`（編輯）：寫入歌詞、和弦記號和文字。
- `edit_parts`（編輯）：加入或重新命名聲部，或設定其移調。刪除聲部和調整順序需在folino中進行。
- `undo_last_edit`（編輯）：還原上一次編輯。

沒有任何工具可以刪除或分享樂譜，也無法進行購買。

</details>

## 遇到問題時

請寄信至 <contact@harmolo.com>。
