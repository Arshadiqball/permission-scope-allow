# permission-scope-allow

People granting a service only the permissions it has.

Every permission is on the role card.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/permission-scope-allow
```

Manual:

```bash
cp -r skills/permission-scope-allow ~/.claude/skills/permission-scope-allow
```

## Command

```bash
python skills/permission-scope-allow/scripts/check.py check skills/permission-scope-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
