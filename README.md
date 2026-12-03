# cert-check

People recording when a certificate starts and ends.

The end date is after the start date, and both dates are in the note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/cert-check
```

Manual:

```bash
cp -r skills/cert-check ~/.claude/skills/cert-check
```

## Command

```bash
python skills/cert-check/scripts/check.py check skills/cert-check/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
