# The World in One Picture — Sunday 6 December 2026

[![news-image-20261206](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/hungndp/news-image-20261206-v2/rank.svg)](https://make.fun/bounty/news-image-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/hungndp/news-image-20261206-v2/reward.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)

**44 audited world stories — source + status on every story — Sunday 6 December 2026.**

A program that draws one 1024×1024 picture summing up 6 December 2026's
world news: 44 stories across 14 regions, 14 fully drawn scenes, a dot
world map, a UTC timeline of first reports, a date check, and a per-story
source + status audit ledger. 38 confirmed, 6 developing, 0 invented.

Lead stories: Nidal Hasan executed by firing squad at Fort Hood; a lorry
fire in a Fujian expressway tunnel kills 26; militants storm Pakistan's
Reko Diq mine, 8 dead and hostages seized; the Saudi-led coalition hits
back as Houthis threaten Riyadh; the Doha Forum hears Iran say it targets
US bases; the UK spy chief puts Russian troops killed above 600,000;
bitcoin slides under $44K while gold nears $3,800.

## How it is built

`main.ts` is a single Node 22 program using only the standard library. It
carries its own PNG encoder, its own 5×7 bitmap font and its own vector
scene toolkit — no packages, no system fonts, no network. It renders at 2×
and downsamples for smooth edges, then adds a seeded paper grain so the
image lands in the 200–500 KB band. Two runs write byte-identical PNGs.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png (1024×1024, ~367 KB)
```

## Verify

The program guards its own content before drawing: 44 stories, 14 regions,
14 scenes, a 38/6 status split, a region tally that reconciles to 44, an
ascending UTC timeline, and headline widths that fit their panels. Any
violation throws instead of drawing.

## Sources

Every story was first reported on 6 December 2026 in some time zone; the
full ledger with sources and the date-trap exclusions is in `RESEARCH.md`
in the build notes. Entry for
[news-image-20261206](https://make.fun/bounty/news-image-20261206) on
[make.fun](https://make.fun/?ref=ebjdb2tv&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206).
