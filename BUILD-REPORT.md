# Build report — news-image-20261128

"Front Page: Saturday 28 November 2026" — a 1024 by 1024 newspaper
front page, "THE WORLD TODAY", drawn from scratch by `main.py`.

Bounty: https://make.fun/bounty/news-image-20261128 — free entry,
pot $100 (1st $20, 50 places), deadline 30 Nov 2026 07:00 WIB,
opened 28 Nov 2026 00:00 UTC. Built in a session that started after
the opening. Kit downloaded from
https://make.fun/c/news-image-20261128/kit and read (RULES.txt,
competition.yaml, kit.json) before building. Kit format limits: PNG
or JPEG named entry.png, at most 1024 by 1024 px, at most 1 MiB,
written to /output/entry.png. No deviation from the kit.

## Stories chosen (all verified against real sources)

Lead — Kunar school blast, Afghanistan (AP, Reuters, 28 Nov 2026).
An explosion at a primary and middle school in Kunar province on
Saturday killed 10 people and wounded 110, most of them children.
The blast, at 10 a.m. in Andar Ser outside Asadabad, appears to have
come from a neighbouring depot holding explosives for mining
companies; officials blamed negligence at the depot. (AP's updated
toll of 10 killed / 110 wounded is used; Reuters' earlier report said
7 students killed and up to 99 injured.)

Taiwan votes (AP, Bloomberg, 28 Nov 2026). Voters chose mayors and
councils in all 22 cities and counties and backed ending the island's
nuclear-free policy in a referendum (over 7 million yes votes, about
62%). The KMT's Chiang Wan-an kept Taipei; the DPP gained ground,
taking Taichung. China sent 33 warplanes and 8 warships around the
island.

Victoria landslide, Australia (ABC, Reuters, AFP via Arab News,
Xinhua, 28 Nov 2026). The Liberal-National Coalition swept to power
in Victoria, ending 12 years of Labor rule. Liberal leader Jess
Wilson, 36, will be the state's 51st premier and the first woman to
win the office at an election. Premier Ben Carroll conceded defeat
and lost his own seat of Niddrie.

Ukraine drone night (Reuters, 28 Nov 2026). Russia claimed its air
defences shot down 1,246 Ukrainian drones overnight — a record claim
that could not be independently verified. Ukraine said Russia
launched 162 drones and proposed a Black Sea ceasefire to let food
exports flow.

Riyadh missile (Reuters, 28 Nov 2026). Saudi air defences
intercepted and destroyed a Houthi cruise missile aimed at Riyadh
overnight, the Saudi-led coalition said — the third weapon type fired
at the kingdom in 72 hours. The Houthis claimed attacks on Riyadh's
King Khalid International Airport and energy sites.

Gaza aid workers (MSF, Reuters, 28 Nov 2026). An Israeli strike
killed two staff of Medecins Sans Frontieres outside a clinic in
Gaza City late on Friday, MSF said, taking its staff killed in Gaza
to 17.

In brief (all reported 28 Nov 2026): Germany's parliament passed a
record 556 billion euro budget for 2027 — the vote was on Friday
27 Nov, widely reported on 28 Nov (AFP, Reuters); Kenya's doomsday
cult leader Paul Mackenzie was found guilty of the manslaughter of
123 followers (Reuters, Al Jazeera); a Peruvian Air Force helicopter
crashed in the VRAEM valley during a rescue mission, killing 8
(28 Nov reports); Spain votes Sunday in a snap general election,
with final polls putting the conservative People's Party ahead
(Reuters); the US military disabled the M/V Pacific Archer, a ship
that tried to run the naval blockade of Iranian ports (US CENTCOM,
Reuters, reported 28 Nov); United Fidelity Bank was shut on Friday
27 Nov in the biggest US bank failure in more than two years, with
First Citizens buying its assets (Reuters).

Nothing was invented: every number, name and claim above comes from
the cited reporting. Claims attributed to one side are labelled as
claims in the image ("RUSSIA CLAIMED...", "THE COALITION SAID...").

## Files

| File | Size | SHA-256 |
| --- | --- | --- |
| main.py | 19,276 B | 39970f630759a50ad017c8951271025a1e0de99677073fc4f3dcb15ea90a3b58 |
| entry.png | 24,564 B | fdeb933a7f638ba53a22e77278585dfc240ad94bc371fbc040cc1d3384160016 |
| README.md | 3,307 B | a6f1ee2f861ce61cc1cdcc4fd9287cf9f57152b61efff1278f598c6b260ab302 |
| LICENSE | 1,104 B | c31b3812c449f571742f26f51db65810331e15ca53b9ee492f739288da6c6d36 |

`main.py` (473 lines) was written fresh for this edition: stdlib-only
Python (hashlib, math, os, struct, sys, zlib), no network, no
arguments, no shell calls. It draws the front page with a built-in
5x7 bitmap font, rules, panels, pictograms (ballot box, bar chart,
drone, shield, medical cross) and a drawn school scene with an
explosion burst, and encodes the PNG with zlib/struct. The 20261127
entry was used only as a format reference; no file was copied from
it — all code and text are new.

## Verification

- `python3 -m py_compile main.py` — clean.
- Ran twice into two different output dirs: byte-identical output
  (`cmp` clean), both runs self-check OK against EXPECTED_SHA256.
- PNG: magic bytes valid, exactly 1024 by 1024, bit depth 8, colour
  type 2 (RGB), 24,564 bytes (<= 1,048,576). Chunks IHDR / IDAT /
  IEND, all CRCs valid, zero trailing bytes after IEND.
- Imports are stdlib-only (hashlib, math, os, struct, sys, zlib).
- Decoded the PNG and rendered an ASCII downsample: masthead,
  dateline, lead headline/deck/body, school illustration, two row-2
  panels, three row-3 panels, in-brief strip and footer all in place.
- Pixel scan: no ink in the gaps between panels, none within 10 px
  of any image edge.
- One layout bug found and fixed during verification: the Riyadh and
  Gaza headlines wrapped to 3 lines once the icon width was reserved,
  pushing their bodies onto the source lines. Both headlines were
  shortened ("RIYADH MISSILE DOWN", "AID WORKERS KILLED") so every
  headline is 2 lines; re-verified with a pixel scan that the body
  text ends clear of the source lines in all three row-3 panels.
  The SHA-256 self-check was updated to the final image hash after
  the fix, and the program was re-run twice to confirm determinism.
- `__pycache__` removed; the entry directory holds only the four
  files listed above.

## Not done here (parent run handles it)

No GitHub repo was created, nothing was pushed, the kit check was
not run, and the entry was not submitted.
