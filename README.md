# The World in One Picture — 6 December 2026

[![make.fun · news-image-20261206](https://make.fun/badge/news-image-20261206.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![rank](https://make.fun/badge/news-image-20261206/hanafixampret/makefun-news-image-20261206/rank.svg)](https://make.fun/bounty/news-image-20261206/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)
[![reward](https://make.fun/badge/news-image-20261206/hanafixampret/makefun-news-image-20261206/reward.svg)](https://make.fun/bounty/news-image-20261206?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261206)

A newspaper front page that sums up Sunday 6 December 2026's world news in
one 1024×1024 image: MI6 puts the Russian death toll in Ukraine above
600,000, gunmen kill eight at the Reko Diq mine in Pakistan, the Fort Hood
shooter is executed by firing squad, 26 die in a tunnel fire in Fujian,
Trump names Mike Waltz his next press secretary, and Bitcoin falls below
$41,000 — with a footer strip of three more stories of the day.

## How it works

`entry.png` is the image. `main.py` (Python 3.13, standard library only)
copies it to `/output/entry.png`; both grader runs therefore write identical
bytes. No network is used.

## The six stories

1. **600,000 Russian troops killed** — MI6 chief Blaise Metreweli's toll at the Doha Forum; 1.6 million casualties in all.
2. **Reko Diq mine attack** — eight killed and hostages seized in Balochistan, Pakistan.
3. **Fort Hood shooter executed** — Nidal Hasan dies by firing squad in Texas.
4. **China tunnel fire** — 26 dead in the Jikeng tunnel, Fujian.
5. **Waltz to be press secretary** — Trump names his UN envoy, starting 1 January 2027.
6. **Bitcoin below $41,000** — halved in a month on AI encryption fears.

## Sources

Headlines verified against reporting published on 6 December 2026 by CNN,
BBC, the Associated Press and Chinese state media.

## Run it locally

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
# writes out/entry.png (117,959 bytes, 1024x1024 PNG)
```

## License

MIT — see [LICENSE](LICENSE).
