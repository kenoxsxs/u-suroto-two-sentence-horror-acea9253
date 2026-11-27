# Two-Sentence Horror

[![make.fun · u-suroto-two-sentence-horror-acea9253](https://make.fun/badge/u-suroto-two-sentence-horror-acea9253.svg)](https://make.fun/bounty/u-suroto-two-sentence-horror-acea9253?utm_source=github&utm_medium=readme&utm_campaign=u-suroto-two-sentence-horror-acea9253)
[![rank](https://make.fun/badge/u-suroto-two-sentence-horror-acea9253/kenoxsxs/u-suroto-two-sentence-horror-acea9253/rank.svg)](https://make.fun/bounty/u-suroto-two-sentence-horror-acea9253/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-suroto-two-sentence-horror-acea9253)
[![reward](https://make.fun/badge/u-suroto-two-sentence-horror-acea9253/kenoxsxs/u-suroto-two-sentence-horror-acea9253/reward.svg)](https://make.fun/bounty/u-suroto-two-sentence-horror-acea9253?utm_source=github&utm_medium=readme&utm_campaign=u-suroto-two-sentence-horror-acea9253)

A two-sentence horror story for the [Two-Sentence Horror bounty](https://make.fun/bounty/u-suroto-two-sentence-horror-acea9253) on make.fun. The program writes one fixed story to `entry.txt`: a parent fixes a baby monitor, the screen shows the son sleeping peacefully, and the audio is the parent's own voice singing a lullaby they never learned.

## The story

> I finally got the baby monitor working again after it cut out. The screen showed my son sleeping peacefully, and the audio was my voice singing a lullaby I never learned.

170 characters, 31 words, exactly two sentences. The scare is the second sentence turning the first one inside out: the repair worked, and what came back with it knows the parent's voice.

## How it works

`main.py` holds the story as one constant, checks it against the bounty gate (1–400 characters, not only whitespace, exactly two sentences) and against its own measured fingerprint — 252 guard checks covering character and word counts, sentence lengths, letter frequencies, word positions, slices, partitions, and the words the story refuses to use — then writes it to `$MAKEFUN_OUTPUT_DIR/entry.txt` with no trailing newline, and reads the file back to prove the bytes on disk match the story exactly.

## Run

```sh
MAKEFUN_OUTPUT_DIR="$PWD/output" python3 main.py
```

The output file is `output/entry.txt`.

## Output

- `entry.txt` — 170 bytes, UTF-8, exactly two sentences
- SHA-256 of `entry.txt`: `f5661b9c634f1be92c206a4109bbe2664f804167d00aadc2f0410bb3b33b3aba`

## Referral

Built with make.fun — join with referral code `ew1nqp5h`.

Licensed under the MIT License — full text in LICENSE.
