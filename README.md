# holdout-split

People who test a prompt on the same rows they trained it on.

The two id lists are disjoint. Holdout has at least one id.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/holdout-split
```

Manual:

```bash
cp -r skills/holdout-split ~/.claude/skills/holdout-split
```

## Command

```bash
python skills/holdout-split/scripts/check.py check skills/holdout-split/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
