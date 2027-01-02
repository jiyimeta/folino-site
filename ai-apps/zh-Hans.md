---
layout: ai-apps
locale: zh-Hans
kind: ai-apps
title: "将AI App连接到folino"
description: "让Claude、Muse等AI App读取和编辑folino账户中的乐谱的方法。"
permalink: /ai-apps/zh-Hans/
---
# 将AI App连接到folino

只需向您常用的AI App提出要求，即可查询或编辑folino中的乐谱。在手机上也可以使用。更改会同步到您所有设备上的folino。

<ul class="ai-examples" aria-label="可以这样告诉AI App">
  <li>单簧管由初学者演奏。找出难的地方，在保留乐曲感觉的同时改得更容易吹。</li>
  <li>给这段旋律配上合适的和弦，再写一份钢琴伴奏，副歌部分要推向高潮。</li>
  <li>主唱的最高音是C。换成唱起来不吃力的调，并调整各乐器的音域，不要有不自然的地方。</li>
</ul>

## 准备工作

您需要一个folino账户，并开启同步。AI App只能使用已同步的乐谱。未同步的乐谱不会被发送。

## 连接方法

请选择您使用的AI App。

<div class="ai-picker" markdown="1">
<details class="ai-app" id="claude" name="ai-app" markdown="1">
<summary>Claude / Duet</summary>

1. 打开[Claude连接器目录中的folino页面](https://claude.ai/directory/folino-score-editor)。也可以在目录中搜索“folino”。
2. 选择连接。folino的授权页面随即打开。

</details>
<details class="ai-app" id="muse" name="ai-app" markdown="1">
<summary>Muse</summary>

1. 拷贝下面这句话，在Muse的聊天中发送。

   ```
   把folino添加为连接器，地址是 https://agent.folino.app/mcp
   ```

2. 打开Muse给出的链接。folino的授权页面随即打开。

</details>
<details class="ai-app" id="chatgpt" name="ai-app" markdown="1">
<summary>ChatGPT / dots</summary>

1. 在ChatGPT网页版中打开插件。
2. 将以下URL添加为自定义MCP服务器。部分ChatGPT方案可能无法添加。

   ```
   https://agent.folino.app/mcp
   ```

3. 选择连接。folino的授权页面随即打开。

</details>
<details class="ai-app" id="other" name="ai-app" markdown="1">
<summary>其他AI App</summary>

在可以添加MCP服务器的AI App中，添加以下URL。

```
https://agent.folino.app/mcp
```

如果无法连接，请将您想使用的AI App名称发送至 <contact@harmolo.com>。

</details>
</div>

### 在folino的授权页面上

1. 使用您在folino中所用的账户登录。
2. 选择允许读取和编辑，或仅允许读取。
3. 允许连接。
4. 让AI App列出您的folino乐谱。看到乐谱即表示连接完成。

如果您没有自己发起连接，请不要允许，直接关闭页面。

## 可编辑的乐谱数量

读取没有数量限制。AI App每个自然月（UTC）可编辑或新建的乐谱数量取决于您的folino方案：

- 免费：3份
- folino plus：15份
- folino pro：100份

同一份乐谱无论编辑多少次，每月只计为一份。

## 撤销更改

让AI App撤销上一次编辑即可。一个请求带来的多次编辑也可以一次全部撤销。如果之后您或其他人更改了乐谱，则无法撤销。您可以在folino的更改历史记录中查看更改内容。

## 断开连接

在AI App的设置中移除folino。也可以在folino的 设置 → 连接AI App 中断开连接。最后一次使用90天后，或建立连接一年后，连接也会终止。

## 发送的数据

AI App读取的乐谱会经由folino的服务器发送给提供该AI App的公司。详情请参阅[隐私政策](/privacy-policy/zh-Hans/)第6项。

## AI App可以使用的工具

<details class="ai-tools" markdown="1">
<summary>显示列表</summary>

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

</details>

## 遇到问题时

请发送邮件至 <contact@harmolo.com>。
