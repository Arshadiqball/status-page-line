---
name: status-page-line
description: "The first sentence uses a word from the priority. One question at most. Use when writing this note."
license: MIT
---

# Status page line

The first sentence uses a word from the priority. One question at most.

This is for People writing a status line that leads with the fault. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Name the priority, then write the note.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "priority": "export timeout",
  "note": "Export timeout is the current fault. Invoices still save."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the note. The first sentence is the priority.

Ask: Ship it, or change it?
