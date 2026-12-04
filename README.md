# World News — Friday, 4 December 2026

[![make.fun · news-image-20261204](https://make.fun/badge/news-image-20261204.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![rank](https://make.fun/badge/news-image-20261204/Ohjangbum/news-image-20261204/rank.svg)](https://make.fun/bounty/news-image-20261204/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)
[![reward](https://make.fun/badge/news-image-20261204/Ohjangbum/news-image-20261204/reward.svg)](https://make.fun/bounty/news-image-20261204?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204)

A one-page newspaper front page summing up the world's news of Friday,
4 December 2026, built for make.fun's
[news-image-20261204](https://make.fun/bounty/news-image-20261204) bounty.

## What's in the image

- **Lead — Abu Dhabi:** the UAE quits the Sudan Quad peace group with
  immediate effect, saying there is no consensus on an immediate
  unconditional ceasefire and a transition to civilian-led rule; its role
  in Sudan is now humanitarian only.
- **Washington:** Nvidia chief Jensen Huang is grilled for more than three
  hours by the Senate Banking Committee over AI chips smuggled to China;
  lawmakers accuse him of lying and of "wilful blindness".
- **Mathematics:** Levent Alpöge solved the 160-year-old Riemann Hypothesis
  with help from Anthropic's Claude, and computer checkers certified the
  17.4-million-line Lean proof; the Clay Mathematics Institute is undecided
  on its $1m prize.
- **Climate:** the strongest El Niño ever recorded is set to peak in
  December and January, the United Nations warns.
- **Africa:** the UN seeks $2.8bn to tackle hunger as famine threatens
  Sudan, South Sudan and Somalia; Secretary-General António Guterres appeals.
- **Middle East:** a UN report says Israel likely committed crimes against
  humanity and war crimes in Lebanon; Israel approves a limited
  International Stabilisation Force deployment to Gaza.
- **Turkey:** a magnitude 5.5 earthquake hits Çorum province.
- **Nepal:** the flood death toll jumps to 5,366 from the August floods.
- **In brief:** Gukesh draws Game 7 against Sindarov in the World Chess
  Championship; a US appeals court clears the way for the execution of Fort
  Hood gunman Nidal Hasan; Russia summons the French and British ambassadors
  over a fake transcript of a Macron call; Marco Rubio warns at NATO of
  Russia-Ukraine war spillover dangers.

## How it was made

The page is drawn programmatically so every word is exact — no AI image
generator, so no garbled text. `build/page.html` lays out the front page
(nameplate, lead story, four-story grid, Middle East band, Turkey/Nepal
strip, in-brief line) and `build/render.mjs` screenshots it at 1024×1024 with
Playwright to `entry.png`.

## Run

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
# writes out/entry.png, byte-identical on every run
```

`main.ts` (Node 22, standard library only) copies `entry.png` to
`/output/entry.png`. No network.

## License

MIT — see `LICENSE`.
