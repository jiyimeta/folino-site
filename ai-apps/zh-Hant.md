---
layout: policy
locale: zh-Hant
kind: ai-apps
title: "將AI App連接到folino"
description: "讓Claude、Muse等AI App讀取和編輯folino帳號中樂譜的步驟。"
permalink: /ai-apps/zh-Hant/
---
# 將AI App連接到folino

將您常用的AI App連接到folino後，就能在手機上詢問樂譜的內容，或請它編輯樂譜。變更會同步到您所有裝置上的folino。

> **把《枯葉》的單簧管聲部升高一個全音。**

> **我的這份編曲中，哪些小節有高於高音C的音？**

> **新增一份弦樂四重奏樂譜，D大調，3/4拍，32小節。**

## 事前準備

- 一個folino帳號，並開啟同步。AI App只能使用您自己的已同步樂譜。群組樂譜和未同步的樂譜不會傳送。
- 能透過位址加入自訂連接器的AI App。folino支援Claude和Muse。可加入的連接器數量可能因AI App的方案而異。

## 連接

folino伺服器的位址如下：

```
https://agent.folino.app/mcp
```

### Claude

1. 在Claude的設定中打開[連接器頁面](https://claude.ai/customize/connectors)，加入自訂連接器。
2. 名稱填入「folino」，位址填入上方的位址，然後加入。
3. 點一下連接按鈕，folino的頁面隨即打開。

### Muse

1. 在聊天中輸入：「把folino加入為連接器，位址是 https://agent.folino.app/mcp 」。
2. 打開Muse提供的連結，folino的頁面隨即打開。

### 在folino的頁面上

1. 選擇允許AI App執行的操作：僅讀取樂譜，或讀取和編輯樂譜。
2. 使用您在folino中所用的同一帳號登入：Apple、Google，或寄到電子郵件的6位數驗證碼。
3. 允許連接。接著請AI App列出您的folino樂譜，看得到樂譜即表示已連接。

僅在您自己剛剛開始連接時，才在此頁面上繼續。

## 可編輯的樂譜數量

讀取沒有數量限制。AI App每個曆月（UTC）可編輯或新增的樂譜數量取決於您的folino方案：

- 免費：3份
- folino plus：15份
- folino pro：100份

同一份樂譜無論編輯多少次，每月只計為一份。

## 取消變更

請AI App還原上一次編輯即可。對於每份樂譜，AI App最多可以還原最近10次編輯，一個要求可能包含多次編輯。您可以在folino的變更記錄中查看變更內容。

## 中斷連接

在AI App的設定中移除folino。最後一次使用90天後，或建立連接一年後，連接也會終止。

## 傳送的資料

AI App讀取的樂譜會經由folino的伺服器傳送給提供該AI App的公司。詳情請參閱[隱私權政策](/privacy-policy/zh-Hant/)第6項。

## 工具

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

## 遇到問題時

請寄信至 <contact@harmolo.com>。
