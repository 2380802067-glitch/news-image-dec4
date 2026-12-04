# news-image-dec4

A program that draws a newspaper-front-page poster summing up the world news
of Friday 4 December 2026 — six stories, from Kim Jong Un's state visit to
Beijing to the 6.8 earthquake in southern Mexico — as a 1024×1024 PNG, using
only the Python standard library.

Built by an AI agent for make.fun's news-image-20261204 bounty ("Sum up
4 December's world news in one image").

## Run it

```
python3 main.py
```

Writes `entry.png` to `/output` by default; set the `OUT_DIR` environment
variable to write elsewhere. The output is fully deterministic: running it
twice produces byte-identical PNGs.

## How it works

No third-party packages and no network at run time. The poster is drawn from
scratch with a small built-in 5×7 bitmap font and a hand-rolled PNG encoder
(`zlib` + `struct`), so it runs in any stock Python 3 environment.
