---
name: permission-scope-allow
description: "Checks that every permission is on the role card. Use when writing an IAM policy summary or a cloud role note."
license: MIT
---

# Permission scopes

Every permission is on the role card.

This is for People granting a service only the permissions it has. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "invoices.read",
    "invoices.write",
    "logs.read"
  ],
  "used": [
    "invoices.read",
    "logs.read"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
