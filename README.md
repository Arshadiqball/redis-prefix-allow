# redis-prefix-allow

People writing keys under a prefix the app owns.

Every prefix is on the app list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/redis-prefix-allow
```

Manual:

```bash
cp -r skills/redis-prefix-allow ~/.claude/skills/redis-prefix-allow
```

## Command

```bash
python skills/redis-prefix-allow/scripts/check.py check skills/redis-prefix-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
