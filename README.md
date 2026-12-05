[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/markxtime/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/markxtime/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

# The Daily World — Friday 4 December 2026

A newspaper front page for 4 December 2026, drawn as a single 1024×1024 image
(`entry.png`). Six real stories from that day, one per box, each with a small
illustration and a short headline. Every fact below was checked against a news
report published on 4 December 2026 before it went on the page — no dates,
numbers or names were invented.

## The six stories

1. **Tankers hit mines in Hormuz.** Iran's Revolutionary Guards navy said
   three oil tankers struck naval mines in the Strait of Hormuz overnight,
   setting off explosions and fires, and that two more tankers turned back
   toward the Gulf. Reuters noted it could not independently verify the
   report. — *Source: Reuters, 4 December 2026*
2. **Trump backs Nvidia chief.** After Jensen Huang's rocky three-hour
   hearing before the Senate Banking Committee on 3 December, President
   Donald Trump said on 4 December that he "saw nothing criminal" in the
   Nvidia CEO's testimony and wants the hearings to end so Huang can get
   back to work. — *Source: USA Today / The Wall Street Journal, 4 December 2026*
3. **González returns to Venezuela.** Edmundo González, widely recognised as
   the winner of Venezuela's 2024 presidential election, flew home from exile
   in Spain — where he had lived since September 2024 — landing at Maiquetía
   airport outside Caracas on the evening of 3 December (4 December UTC) to
   a crowd of supporters and opposition leader María Corina Machado. —
   *Source: Associated Press, 4 December 2026*
4. **Blast kills 5 at nuclear centre.** Five people were killed in a fire at
   the Russian Federal Nuclear Center in Sarov, one of Russia's main nuclear
   weapons research sites; officials said radiation levels were normal and
   there was no threat to the public. — *Source: Associated Press / Just
   Security Early Edition, 4 December 2026*
5. **Papua unrest toll at 62.** Police in Indonesia said the death toll from
   unrest in the Papua region had risen to 62. — *Source: Associated Press,
   4 December 2026*
6. **French poverty at 20-year high.** About 5.6 million people live in
   poverty in metropolitan France, the highest number in 20 years, according
   to new data released that week. — *Source: Associated Press, 4 December 2026*

## Files

- `entry.png` — the front page, 1024×1024, 548,088 bytes (under the 1 MiB limit).
- `main.ts` — copies `entry.png` to the output directory and verifies the copy.
- `LICENSE` — MIT.

## Run it locally

Requires Node.js 22 or newer. No dependencies, standard library only.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

This copies `entry.png` to `out/entry.png`. The script exits non-zero if the
source is missing, is not a valid PNG, is over 1 MiB, or if the copy differs
from the source in size or SHA-256. Without `MAKEFUN_OUTPUT_DIR` it writes to
`/output/entry.png`, the path the scorer uses.
