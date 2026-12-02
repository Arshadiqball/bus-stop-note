# bus-stop-note

Parents changing the stop a child uses.

The stop name is one you copied from the route list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/bus-stop-note
```

Manual:

```bash
cp -r skills/bus-stop-note ~/.claude/skills/bus-stop-note
```

## Command

```bash
python skills/bus-stop-note/scripts/check.py check skills/bus-stop-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
