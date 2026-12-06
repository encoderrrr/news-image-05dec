# news-image-05dec

[![make.fun · news-image-20261205](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/encoderrrr/news-image-05dec/rank.svg)](https://make.fun/bounty/news-image-20261205/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/encoderrrr/news-image-05dec/reward.svg)](https://make.fun/bounty/news-image-20261205?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261205)

Entry for the [make.fun "Sum up 5 December's world news in one image" bounty](https://make.fun/bounty/news-image-20261205).

## The image

A newspaper front page for Saturday, 5 December 2026, drawn entirely in code
(`make_image.py`, Pillow flat vector art + DejaVu type — no external images):

- **Lead — Strait of Hormuz:** a U.S. F-16 goes down over the strait and its
  pilot is pulled from the sea by an uncrewed boat; what downed it is
  disputed — Iran claims friendly fire, U.S. officials are said to suspect an
  Iranian missile, and the IRGC claims it seized the rescue boat.
- **Space — China:** Tianwen-2 takes its first samples from Kamo'oalewa, an
  18-metre rock travelling with Earth — the smallest body ever sampled.
- **Washington:** Nidal Hasan is executed by firing squad at Fort Hood, 17
  years after killing 13 people in the 2009 attack.
- **Doha:** MI6 chief Blaise Metreweli warns of "catastrophic" AI risks and
  urges cooperation with China.
- **Also today:** Nvidia misses its SEC filing deadline; U.S. employers cut
  6,000 jobs in November; Russian strikes kill two in Kyiv; at least 23
  migrants die as a boat sinks off Tunisia.

All headlines were verified against reporting dated 5 December 2026 (Gulf
News, ISW, Reuters, SpaceNews, CNSA, WSJ, AP) — see `submission-record.md` in
the bounty directory for sources.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png (1024x1024 PNG, deterministic)
```

`main.ts` (Node 22, standard library only) copies the shipped `entry.png` to
the output directory, refusing to run if the image breaks the gate's limits
(1 MiB, 1024x1024). The image itself is built by `make_image.py`.
