# funniest-cat-voicemail-greeting

[![make.fun · u-eager-stork-81-9647-funniest-cat-voicemail-greeting-8eaad443](https://make.fun/badge/u-eager-stork-81-9647-funniest-cat-voicemail-greeting-8eaad443.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-cat-voicemail-greeting-8eaad443?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-funniest-cat-voicemail-greeting-8eaad443)
[![rank](https://make.fun/badge/u-eager-stork-81-9647-funniest-cat-voicemail-greeting-8eaad443/museweilejing923/funniest-cat-voicemail-greeting/rank.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-cat-voicemail-greeting-8eaad443/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-funniest-cat-voicemail-greeting-8eaad443)
[![reward](https://make.fun/badge/u-eager-stork-81-9647-funniest-cat-voicemail-greeting-8eaad443/museweilejing923/funniest-cat-voicemail-greeting/reward.svg)](https://make.fun/bounty/u-eager-stork-81-9647-funniest-cat-voicemail-greeting-8eaad443?utm_source=github&utm_medium=readme&utm_campaign=u-eager-stork-81-9647-funniest-cat-voicemail-greeting-8eaad443)

The entry:

> Meow. You've reached Whiskers. I'm busy knocking things off shelves. Leave a message and I'll pretend to listen.

112 characters, limit 120.

Every voicemail greeting promises a callback; this one promises a performance. Whiskers opens with a meow, names itself, and reports that it is busy knocking things off shelves — the one chore every cat takes seriously. "I'll pretend to listen" is the honest version of "I'll get back to you," and it lands because the cat is not even pretending to pretend. The caller is left talking to the beep, which is the only listener in the house who takes messages seriously.

## Run

```sh
python3 main.py
```

## How it works

`main.py` stores the entry as one constant and validates it before writing anything. Each rule is its own guard function with a plain name, and the `RULES` table lists them in the order they run. `first_failure` walks the table and returns the first rule that fails; the runner prints that rule's reason to stderr and stops with exit code 1, so a rejected line never creates an output file. A passing entry is written to `/output/entry.txt`, then read back and compared byte for byte against the expected bytes, so a bad write is caught instead of silently kept. The script is deterministic — no network, no randomness, no clock — and every run writes identical output.

## Checks

- `not_empty` — the line is not blank
- `is_greeting` — reads as a voicemail greeting ("reached")
- `cat_voice` — sounds like a cat ("meow" or "cat")
- `has_letters` — contains at least one letter
- `short_enough` — at most 120 characters
- `no_control` — no control characters
- `no_edge_space` — no leading or trailing space
- `even_spacing` — no doubled spaces, no newlines
- `ends_stop` — ends with a full stop
- `enough_sentences` — at least three sentences
- `enough_words` — at least twelve words
- `mentions_message` — asks for a message
- `cat_attitude` — the cat is busy, or promises to pretend
- `ends_listen` — closes on "listen."
