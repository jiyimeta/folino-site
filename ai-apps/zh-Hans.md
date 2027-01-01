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

<figure class="ai-examples" markdown="0">
  <figcaption>可以这样告诉AI App</figcaption>
  <ul>
    <li>把《枯叶》的单簧管声部升高一个全音</li>
    <li>我的这份编曲中，哪些小节有高于高音C的音？</li>
    <li>新建一份弦乐四重奏乐谱，D大调，3/4拍，32小节</li>
  </ul>
</figure>

## 准备工作

- **folino账户**：请开启同步。AI App只能使用您自己的已同步乐谱。群组乐谱和未同步的乐谱不会被发送。
- **AI App**：可连接的服务数量可能因其方案而受限。

## 连接方法

请选择您使用的AI App。

<div class="ai-picker" markdown="1">
<details class="ai-app" id="claude" name="ai-app" markdown="1">
<summary>Claude</summary>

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
<details class="ai-app" id="other" name="ai-app" markdown="1">
<summary>其他AI App（ChatGPT等）</summary>

**ChatGPT**：我们正在准备以插件形式发布folino。在此之前，如果您的方案支持添加自定义MCP服务器，可以在ChatGPT网页版的插件中添加以下MCP服务器URL进行连接。

```
https://agent.folino.app/mcp
```

**未列出的AI App**：需要folino先行支持，仅添加URL无法连接。请将您想使用的AI App名称发送至 <contact@harmolo.com>。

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

让AI App撤销上一次编辑即可。您也可以在folino的更改历史记录中恢复到较早的版本。

## 断开连接

在AI App的设置中移除folino。最后一次使用90天后，或建立连接一年后，连接也会终止。

## 发送的数据

AI App读取的乐谱会经由folino的服务器发送给提供该AI App的公司。详情请参阅[隐私政策](/privacy-policy/zh-Hans/)第6项。

<details class="ai-tools" markdown="1">
<summary>AI App可以使用的工具</summary>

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
