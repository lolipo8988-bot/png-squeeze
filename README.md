# png-squeeze

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/lolipo8988-bot/png-squeeze/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/lolipo8988-bot/png-squeeze/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

Lossless PNG minimiser for 1280×720 RGBA screenshots: picks the cheapest exact
form per image (palette / grey / grey+alpha / RGB / RGBA, with a tRNS key when
one fully-transparent value can stand in for the alpha channel), screens every
row filter — fixed None/Sub/Up/Average/Paeth plus per-row minimum-sum, fewest
byte-pairs, and brute-force (each row weighed by a real zlib run) — with one
zlib level-6 pass, then re-encodes the winner under a small zlib level-9 grid
and keeps the smallest file. Only IHDR, PLTE, tRNS, IDAT, IEND chunks, bit
depth 8, never interlaced. Deterministic: two runs on the same set write
identical bytes.

## Run it

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts
```

`main.ts` is the whole entry (Node 22, built-ins only, no install step). It
answers all 8 instances of a set in one run, writing `/output/<id>/image.png`
for each.

## Measured on the practice set (local, 2026-11-27)

| instance | theme | input bytes | output bytes | ratio | scale bytes |
|----------|-------|-------------|--------------|-------|-------------|
| i001 | flat | 3,687,468 | 12,496 | 0.34% | 13,547 |
| i002 | rich | 3,687,468 | 51,852 | 1.41% | 55,063 |
| i003 | alpha | 3,687,468 | 106,644 | 2.89% | 107,892 |
| i004 | grey | 3,687,468 | 105,605 | 2.86% | 110,521 |
| i005 | flat | 3,687,468 | 16,552 | 0.45% | 18,669 |
| i006 | rich | 3,687,468 | 178,840 | 4.85% | 185,295 |
| i007 | alpha | 3,687,468 | 60,890 | 1.65% | 64,285 |
| i008 | grey | 3,687,468 | 24,897 | 0.68% | 26,807 |

Practice score: **705,347 / 1,000,000** (mean 705.3 points per instance; per
instance 718.370 / 705.539 / 674.378 / 696.318 / 742.251 / 689.890 / 701.871 /
714.158), vs the house baseline fixed-paeth's **420,399** on the same set.
Total output 557,776 bytes vs 575,079 scale bytes (0.970× scale) and
29,499,744 input bytes (1.89%). One full-set run takes ~15 s locally (limit
60 s); two runs write byte-identical outputs. Every output byte count above
is from a real local run; see the run log in the build report.

## License

MIT — see [LICENSE](LICENSE).
