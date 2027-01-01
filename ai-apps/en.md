---
layout: policy
locale: en
kind: ai-apps
title: "Connect an AI app to folino"
description: "How to let an AI app such as Claude or Muse read and edit the scores in your folino account."
permalink: /ai-apps/en/
---
# Connect an AI app to folino

Connect an AI app you already use, and you can ask it about your scores or have it edit them, from your phone. The changes appear in folino on all your devices.

> **You: Transpose the clarinet part in “Autumn Leaves” up a whole step.**

> **You: Which measures of my arrangement go above high C?**

> **You: Make a new score for string quartet in D major, 3/4, 32 measures.**

## What you need

- A folino account, with sync turned on. The AI app sees only your own synced scores. Scores in groups and scores that aren't synced are never sent.
- An AI app that can add custom connectors by address. folino works with Claude and Muse. Their own plans may limit how many connectors you can add.

## Connect

The address of folino's server is:

```
https://agent.folino.app/mcp
```

### Claude

1. Open [the connectors page](https://claude.ai/customize/connectors) in Claude's settings and add a custom connector.
2. Enter “folino” as the name and the address above, then add it.
3. Select Connect. folino's page opens.

### Muse

1. In a chat, write: “Add folino as a connector. Its address is https://agent.folino.app/mcp”.
2. Open the link Muse gives you. folino's page opens.

### On folino's page

1. Choose whether the AI app may only read your scores, or read and edit them.
2. Sign in with the same account you use in folino: with Apple, with Google, or with a 6-digit code sent to your email address.
3. Select Allow. Then ask the AI app to list your folino scores to see that it works.

Continue on that page only if you started connecting yourself just now.

## How many scores

An AI app can read as many of your scores as you like. How many different scores it can edit or create in a calendar month (UTC) depends on your folino plan:

- Free: 3 scores
- folino plus: 15 scores
- folino pro: 100 scores

A score counts once a month, however many times it's edited.

## Take back a change

Ask the AI app to undo its last edit. An AI app can take back its 10 most recent edits of a score, and one request can take several edits. The score's change history in folino shows what changed.

## Disconnect

Remove folino in the AI app's settings. A connection also ends 90 days after its last use, or a year after you made it.

## What is sent

The scores the AI app reads pass through folino's server to the company that provides the AI app. See item 6 of the [privacy policy](/privacy-policy/en/).

## Tools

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

## Something doesn't work

Write to <contact@harmolo.com>.
