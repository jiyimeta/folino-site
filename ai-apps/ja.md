---
layout: ai-apps
locale: ja
kind: ai-apps
title: "AIアプリをfolinoに接続"
description: "ClaudeやMuseなどのAIアプリから、folinoの楽譜を閲覧、編集できるようにする方法です。"
permalink: /ai-apps/ja/
---
# AIアプリをfolinoに接続

お使いのAIアプリに指示するだけで、folinoの楽譜の内容を調べたり、編集したりできます。スマートフォンでも使えます。変更は、お使いのすべてのデバイスのfolinoに反映されます。

<ul class="ai-examples" aria-label="AIアプリへの指示の例">
  <li>クラリネットは初心者が吹く。難しい所を探して、曲の感じを残したまま吹きやすくして。</li>
  <li>このメロディーに合うコードを付け、ピアノ伴奏も作って。サビで盛り上げて。</li>
  <li>ボーカルの最高音はド。無理なく歌えるキーに変えて、楽器の音域も不自然がないように調整して。</li>
</ul>

## 必要なもの

folinoアカウントが必要です。同期をオンにしておきます。AIアプリが使えるのは、同期された楽譜だけです。同期していない楽譜は送信されません。

## 接続方法

お使いのAIアプリを選択してください。

<div class="ai-picker" markdown="1">
<details class="ai-app" id="claude" name="ai-app" markdown="1">
<summary>Claude / Duet</summary>

1. [Claudeのコネクタディレクトリにあるfolinoのページ](https://claude.ai/directory/folino-score-editor)を開きます。ディレクトリで「folino」を検索しても見つかります。
2. 「接続」を選択します。folinoの許可ページが開きます。

</details>
<details class="ai-app" id="muse" name="ai-app" markdown="1">
<summary>Muse</summary>

1. 次の文をコピーして、Museのチャットに送信します。

   ```
   folinoをコネクタとして追加して。アドレスは https://agent.folino.app/mcp
   ```

2. Museから届いたリンクを開きます。folinoの許可ページが開きます。

</details>
<details class="ai-app" id="chatgpt" name="ai-app" markdown="1">
<summary>ChatGPT / dots</summary>

1. ChatGPTのWeb版で「プラグイン」を開きます。
2. カスタムMCPサーバーとして、次のURLを追加します。ChatGPTのプランによっては、追加できないことがあります。

   ```
   https://agent.folino.app/mcp
   ```

3. 接続を選択します。folinoの許可ページが開きます。

</details>
<details class="ai-app" id="other" name="ai-app" markdown="1">
<summary>その他のAIアプリ</summary>

MCPサーバーを追加できるAIアプリで、次のURLを追加します。

```
https://agent.folino.app/mcp
```

接続できないときは、使いたいAIアプリの名前を <contact@harmolo.com> までお知らせください。

</details>
</div>

### folinoの許可ページでの操作

1. folinoで使っているアカウントでサインインします。
2. 「閲覧と編集」または「閲覧のみ」を選択します。
3. 「接続」を選択します。
4. AIアプリに「folinoの楽譜を一覧にして」と指示します。楽譜が表示されたら、接続は完了です。

自分で接続を始めた覚えがない場合は、許可せずにページを閉じてください。

## 編集できる楽譜の数

閲覧できる楽譜の数に上限はありません。1か月に編集または作成できる楽譜の数は、folinoのプランによって異なります。数は毎月1日（協定世界時）にリセットされます。

- 無料: 3曲
- folino plus: 15曲
- folino pro: 100曲

同じ楽譜は、何度編集しても1か月に1曲と数えます。

## 変更を取り消す

AIアプリに「さっきの編集を取り消して」と指示します。1つの指示による複数の編集も、まとめて取り消せます。その後に自分やほかの人が楽譜を変更した場合は、取り消せません。変更した内容は、folinoの変更履歴で確認できます。

## 接続を解除する

AIアプリの設定で、folinoの接続を解除します。folinoの 設定 → AIアプリと接続 からも解除できます。最後に使用してから90日、または接続してから1年が過ぎると、自動的に解除されます。

## 送信されるデータ

AIアプリが閲覧した楽譜の内容は、folinoのサーバーを経由して、AIアプリの提供元に送信されます。詳しくは[プライバシーポリシー](/privacy-policy/ja/)の6をご覧ください。

## AIアプリが使えるツール

<details class="ai-tools" markdown="1">
<summary>一覧を表示</summary>

「閲覧のみ」で接続した場合、（編集）のツールは使えません。

- `list_scores`（閲覧）: 同期された楽譜を一覧にします。
- `query_score`、`get_state`、`find_pattern`（閲覧）: 楽譜の内容を読み取ります。
- `select`（閲覧）: 次の操作の対象になる場所を選びます。楽譜は変わりません。
- `show_score`（閲覧）: 指定した小節を画像にします。
- `read_skill`（閲覧）: AIアプリ向けのfolinoの使い方を読みます。
- `create_score`（編集）: 新しい空の楽譜を作ります。
- `write_notes`、`run_command`、`edit_pattern`（編集）: 音符や記号を書き込み、変更します。
- `set_signature`（編集）: 調、拍子、テンポを変えます。
- `write_text`（編集）: 歌詞、コードネーム、文字を書き込みます。
- `edit_parts`（編集）: パートの追加、名前の変更、移調楽器の設定をします。パートの削除と並べ替えはfolinoで行います。
- `undo_last_edit`（編集）: 直前の編集を取り消します。

楽譜の削除、共有、購入ができるツールはありません。

</details>

## お困りのときは

<contact@harmolo.com> までご連絡ください。
