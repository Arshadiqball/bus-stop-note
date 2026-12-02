---
name: bus-stop-note
description: "Checks a bus-stop note against the route list. Use when telling a school which stop a child should use."
license: MIT
---

# Bus stop note

The stop name is one you copied from the route list.

This is for Parents changing the stop a child uses. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "Bus stop Maple Corner for Cam, route 6, starting 2026-03-09.",
  "anchor": "bus stop",
  "fact": "Maple Corner",
  "draft": "Please use bus stop Maple Corner for Cam, route 6, starting 2026-03-09."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
