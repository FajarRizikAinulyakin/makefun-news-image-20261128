# Front Page: Saturday 28 November 2026

[![make.fun · news-image-20261128](https://make.fun/badge/news-image-20261128.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![rank](https://make.fun/badge/news-image-20261128/FajarRizikAinulyakin/makefun-news-image-20261128/rank.svg)](https://make.fun/bounty/news-image-20261128/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)
[![reward](https://make.fun/badge/news-image-20261128/FajarRizikAinulyakin/makefun-news-image-20261128/reward.svg)](https://make.fun/bounty/news-image-20261128?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261128)

This repository holds a single image: a 1024 by 1024 newspaper front
page for Saturday 28 November 2026, published under the MIT license.

The front page, "THE WORLD TODAY", sums up the day's world news:

- **Lead:** An explosion at a primary and middle school in Kunar
  province, Afghanistan, killed 10 people and wounded 110, most of
  them children. Officials blamed negligence at a neighbouring depot
  holding explosives for mining companies (AP, Reuters).
- **Taiwan:** Voters chose mayors and councils in all 22 cities and
  counties and backed ending the island's nuclear-free policy in a
  referendum. The KMT kept Taipei; the DPP took Taichung, as China
  sent 33 warplanes and 8 warships around the island (AP, Bloomberg).
- **Australia:** The Liberal-National Coalition swept to power in
  Victoria in a landslide, ending 12 years of Labor rule. Liberal
  leader Jess Wilson, 36, will be the state's 51st premier; Premier
  Ben Carroll conceded and lost his own seat (ABC, Reuters, AFP).
- **Ukraine:** Russia claimed a record 1,246 Ukrainian drones shot
  down overnight; Ukraine said Russia launched 162 and offered a
  Black Sea ceasefire for food exports (Reuters).
- **Saudi Arabia:** Saudi air defences stopped a Houthi cruise
  missile aimed at Riyadh, the third weapon type fired at the kingdom
  in 72 hours (Reuters).
- **Gaza:** An Israeli strike killed two staff of Medecins Sans
  Frontieres outside a clinic in Gaza; the charity's staff killed in
  Gaza now stand at 17 (MSF, Reuters).

In brief: Germany's parliament passed a record 556 billion euro
budget for 2027; Kenya's doomsday cult leader Paul Mackenzie was
found guilty over 123 starvation deaths; a Peruvian Air Force
helicopter crashed in the VRAEM valley, killing 8; Spain votes
Sunday in a snap election; the US disabled a ship that tried to run
the Iran blockade; United Fidelity Bank was shut in the biggest US
bank failure in more than two years.

## The program

`main.py` is a standard-library-only Python program. Run it and it
draws the front page from scratch — text with a built-in 5x7 bitmap
font, rules, panels, pictograms and a drawn school scene on a raster
canvas, encoded as a PNG with `zlib` and `struct` — and writes it to
the output directory (`$MAKEFUN_OUTPUT_DIR`, or `/output` by
default). It takes no arguments, uses no network, and produces
identical bytes on every run; the output is checked against the
SHA-256 digest recorded in the program.

## Files

- `entry.png` — the 1024 by 1024 front page (24,564 bytes)
- `main.py` — the drawing program
- `LICENSE` — MIT license
