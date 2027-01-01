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

<figure class="ai-examples" markdown="0">
  <figcaption>可以這樣告訴AI App</figcaption>
  <ul>
    <li>把《枯葉》的單簧管聲部升高一個全音</li>
    <li>我的這份編曲中，哪些小節有高於高音C的音？</li>
    <li>新增一份弦樂四重奏樂譜，D大調，3/4拍，32小節</li>
  </ul>
</figure>

## 事前準備

- **folino帳號**：請開啟同步。AI App只能使用您自己的已同步樂譜。群組樂譜和未同步的樂譜不會傳送。
- **AI App**：可連接的服務數量可能因其方案而受限。

## 連接方法

請選擇您使用的AI App。

<div class="ai-picker" markdown="1">
<details class="ai-app" id="claude" name="ai-app" markdown="1">
<summary>Claude</summary>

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
<details class="ai-app" id="other" name="ai-app" markdown="1">
<summary>其他AI App（ChatGPT等）</summary>

**ChatGPT**：我們正在準備以外掛程式形式發佈folino。在此之前，如果您的方案支援加入自訂MCP伺服器，可以在ChatGPT網頁版的外掛程式中加入以下MCP伺服器URL進行連接。

```
https://agent.folino.app/mcp
```

**未列出的AI App**：需要folino先行支援，僅加入URL無法連接。請將您想使用的AI App名稱寄至 <contact@harmolo.com>。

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

請AI App還原上一次編輯即可。您也可以在folino的變更記錄中回復到較早的版本。

## 中斷連接

在AI App的設定中移除folino。最後一次使用90天後，或建立連接一年後，連接也會終止。

## 傳送的資料

AI App讀取的樂譜會經由folino的伺服器傳送給提供該AI App的公司。詳情請參閱[隱私權政策](/privacy-policy/zh-Hant/)第6項。

<details class="ai-tools" markdown="1">
<summary>AI App可以使用的工具</summary>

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
