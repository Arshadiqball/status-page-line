# status-page-line

People writing a status line that leads with the fault.

The first sentence uses a word from the priority. One question at most.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/status-page-line
```

Manual:

```bash
cp -r skills/status-page-line ~/.claude/skills/status-page-line
```

## Command

```bash
python skills/status-page-line/scripts/check.py check skills/status-page-line/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
