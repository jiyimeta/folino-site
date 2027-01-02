---
layout: ai-apps
locale: en
kind: ai-apps
title: "Connect an AI app to folino"
description: "How to let an AI app such as Claude or Muse read and edit the scores in your folino account."
permalink: /ai-apps/en/
---
# Connect an AI app to folino

Tell an AI app you already use what you want, and it can look things up in your folino scores or edit them. It works from your phone, too. Changes appear in folino on all your devices.

<ul class="ai-examples" aria-label="Examples of what to ask">
  <li>A beginner plays the clarinet part. Find the hard spots and make them easier without losing the feel of the piece.</li>
  <li>Add chords that fit this melody and write a piano accompaniment. Build it up in the chorus.</li>
  <li>The singer’s highest note is C. Move the song to a comfortable key, and adjust the instruments so nothing sits awkwardly in its range.</li>
</ul>

## What you need

You need a folino account with sync turned on. An AI app can use only synced scores. Scores that aren’t synced are never sent.

## How to connect

Choose the AI app you use.

<div class="ai-picker" markdown="1">
<details class="ai-app" id="claude" name="ai-app" markdown="1">
<summary>Claude / Duet</summary>

1. Open [folino's page in Claude's connectors directory](https://claude.ai/directory/folino-score-editor). You can also search the directory for “folino”.
2. Select **Connect**. folino's permission page opens.

</details>
<details class="ai-app" id="muse" name="ai-app" markdown="1">
<summary>Muse</summary>

1. Copy this message and send it in a chat with Muse.

   ```
   Add folino as a connector. Its address is https://agent.folino.app/mcp
   ```

2. Open the link Muse gives you. folino's permission page opens.

</details>
<details class="ai-app" id="chatgpt" name="ai-app" markdown="1">
<summary>ChatGPT / dots</summary>

1. Open **Plugins** in ChatGPT on the web.
2. Add this URL as a custom MCP server. Some ChatGPT plans don’t let you add one.

   ```
   https://agent.folino.app/mcp
   ```

3. Connect it. folino’s permission page opens.

</details>
<details class="ai-app" id="other" name="ai-app" markdown="1">
<summary>Other AI apps</summary>

In an AI app that lets you add MCP servers, add this URL.

```
https://agent.folino.app/mcp
```

If it won’t connect, tell us which AI app you’d like to use at <contact@harmolo.com>.

</details>
</div>

### On folino's permission page

1. Sign in with the account you use in folino.
2. Choose **Read and edit** or **Read only**.
3. Select **Connect**.
4. Ask the AI app to list your folino scores. If they appear, you’re connected.

If you didn't start connecting an app yourself, close the page without allowing it.

## How many scores

An AI app can read as many of your scores as you like. How many different scores it can edit or create in a calendar month (UTC) depends on your folino plan:

- Free: 3 scores
- folino plus: 15 scores
- folino pro: 100 scores

A score counts once a month, however many times it's edited.

## Take back a change

Ask the AI app to undo its last edit. It can take back everything one request changed at once. It cannot once you or somebody else has changed the score since. The score's change history in folino shows what changed.

## Disconnect

Remove folino in the AI app's settings. You can also disconnect in folino, in Settings → Connect AI Apps. A connection also ends 90 days after its last use, or a year after you made it.

## What is sent

The scores the AI app reads pass through folino's server to the company that provides the AI app. See item 6 of the [privacy policy](/privacy-policy/en/).

## Tools the AI app can use

<details class="ai-tools" markdown="1">
<summary>Show the list</summary>

What the AI app can call. Those marked “Edit” are refused when you allowed reading only.

- `list_scores` (Read): lists your synced scores.
- `query_score`, `get_state`, `find_pattern` (Read): read the music of a score.
- `select` (Read): chooses the place a later command acts on. It changes no music.
- `show_score` (Read): draws measures as a picture.
- `read_skill` (Read): folino's own guide for AI apps.
- `create_score` (Edit): makes a new, empty score.
- `write_notes`, `run_command`, `edit_pattern` (Edit): write and change notes and markings.
- `set_signature` (Edit): changes the key, the meter or the tempo.
- `write_text` (Edit): writes lyrics, chord symbols and text.
- `edit_parts` (Edit): adds or renames a part, or sets its transposition. Parts are removed and reordered in folino.
- `undo_last_edit` (Edit): takes back the last edit.

Nothing here can delete a score, share one, or buy anything.

</details>

## Something doesn't work

Write to <contact@harmolo.com>.
