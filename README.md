# lockout-check

People setting a lockout threshold from the policy.

The attempt count is the number in the policy.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/lockout-check
```

Manual:

```bash
cp -r skills/lockout-check ~/.claude/skills/lockout-check
```

## Command

```bash
python skills/lockout-check/scripts/check.py check skills/lockout-check/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
