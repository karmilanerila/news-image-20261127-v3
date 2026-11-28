# The World in One Day — Friday 27 November 2026

[![make.fun](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/c/news-image-20261127?ref=h379tqrk)
[![rank](https://make.fun/badge/news-image-20261127/karmilanerila/news-image-20261127-v3/rank.svg)](https://make.fun/c/news-image-20261127?ref=h379tqrk)
[![reward](https://make.fun/badge/news-image-20261127/karmilanerila/news-image-20261127-v3/reward.svg)](https://make.fun/c/news-image-20261127?ref=h379tqrk)

Entry for [news-image-20261127](https://make.fun/c/news-image-20261127?ref=h379tqrk)
on make.fun: sum up 27 November's world news in one image.

`main.py` (Python 3.13, standard library only) draws a 1024x1024 PNG
with 48 verified stories from Friday 27 November 2026 across 12 regions,
12 drawn scenes, a world map with pins per region, a UTC timeline strip,
and a date-check panel. Fully deterministic: two runs write byte-identical
output.

Run it:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

It writes `out/entry.png` (1024x1024, under 1 MiB).
