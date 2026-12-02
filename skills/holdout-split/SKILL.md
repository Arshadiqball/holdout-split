---
name: holdout-split
description: "Train ids and holdout ids do not overlap, and the holdout is not empty. Use when splitting an eval set, a dataset, or a golden set."
license: MIT
---

# Holdout split

The two id lists are disjoint. Holdout has at least one id.

This is for People who test a prompt on the same rows they trained it on. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Assign every case to train or holdout.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "train_ids": [
    "a",
    "b",
    "c"
  ],
  "holdout_ids": [
    "d"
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

Show both lists.

Ask: Ship it, or change it?
