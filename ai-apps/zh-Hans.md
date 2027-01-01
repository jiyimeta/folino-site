---
layout: policy
locale: zh-Hans
kind: ai-apps
title: "将AI App连接到folino"
description: "让Claude、Muse等AI App读取和编辑folino账户中的乐谱的步骤。"
permalink: /ai-apps/zh-Hans/
---
# 将AI App连接到folino

将您常用的AI App连接到folino后，就可以在手机上询问乐谱的内容，或让它编辑乐谱。更改会同步到您所有设备上的folino。

> **把《枯叶》的单簧管声部升高一个全音。**

> **我的这份编曲中，哪些小节有高于高音C的音？**

> **新建一份弦乐四重奏乐谱，D大调，3/4拍，32小节。**

## 准备工作

- 一个folino账户，并开启同步。AI App只能使用您自己的已同步乐谱。群组乐谱和未同步的乐谱不会被发送。
- 能够通过地址添加自定义连接器的AI App。folino支持Claude和Muse。可添加的连接器数量可能因AI App的方案而异。

## 连接

folino服务器的地址如下：

```
https://agent.folino.app/mcp
```

### Claude

1. 在Claude的设置中打开[连接器页面](https://claude.ai/customize/connectors)，添加自定义连接器。
2. 名称填写“folino”，地址填写上方的地址，然后添加。
3. 点按连接按钮，folino的页面随即打开。

### Muse

1. 在聊天中输入：“把folino添加为连接器，地址是 https://agent.folino.app/mcp ”。
2. 打开Muse给出的链接，folino的页面随即打开。

### 在folino的页面上

1. 选择允许AI App执行的操作：仅读取乐谱，或读取和编辑乐谱。
2. 使用您在folino中所用的同一账户登录：Apple、Google，或发送到邮箱的6位验证码。
3. 允许连接。然后让AI App列出您的folino乐谱，能看到乐谱即表示已连接。

仅当您自己刚刚发起连接时，才在此页面上继续。

## 可编辑的乐谱数量

读取没有数量限制。AI App每个自然月（UTC）可编辑或新建的乐谱数量取决于您的folino方案：

- 免费：3份
- folino plus：15份
- folino pro：100份

同一份乐谱无论编辑多少次，每月只计为一份。

## 撤销更改

让AI App撤销上一次编辑即可。对于每份乐谱，AI App最多可以撤销最近10次编辑，一个请求可能包含多次编辑。您可以在folino的更改历史记录中查看更改内容。

## 断开连接

在AI App的设置中移除folino。最后一次使用90天后，或建立连接一年后，连接也会终止。

## 发送的数据

AI App读取的乐谱会经由folino的服务器发送给提供该AI App的公司。详情请参阅[隐私政策](/privacy-policy/zh-Hans/)第6项。

## 工具

AI App可以使用的工具。如果您仅允许读取，则无法使用标有“编辑”的工具。

- `list_scores`（读取）：列出已同步的乐谱。
- `query_score`, `get_state`, `find_pattern`（读取）：读取乐谱的内容。
- `select`（读取）：选择后续操作的位置，不会更改乐谱。
- `show_score`（读取）：将指定的小节绘制成图片。
- `read_skill`（读取）：读取folino为AI App提供的使用说明。
- `create_score`（编辑）：新建空白乐谱。
- `write_notes`, `run_command`, `edit_pattern`（编辑）：写入和更改音符与记号。
- `set_signature`（编辑）：更改调号、拍号或速度。
- `write_text`（编辑）：写入歌词、和弦记号和文本。
- `edit_parts`（编辑）：添加或重命名声部，或设置其移调。删除声部和调整顺序需在folino中进行。
- `undo_last_edit`（编辑）：撤销上一次编辑。

没有任何工具可以删除或共享乐谱，也不能进行购买。

## 遇到问题时

请发送邮件至 <contact@harmolo.com>。
