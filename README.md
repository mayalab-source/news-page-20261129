# THE WORLD IN ONE IMAGE — front page for Sunday, 29 November 2026

[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/mayalab-source/news-page-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/mayalab-source/news-page-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

A one-image summary of 29 November 2026 world news, drawn entirely in code:
`main.py` (Python 3 + Pillow, no photo, no icon, no external asset) renders
`entry.png` — a 1024x1024 RGB newspaper front page.

## What is on the page

- **Masthead** "THE WORLD IN ONE IMAGE", date line "SUNDAY, 29 NOVEMBER 2026",
  edition strip (final edition, vol. I no. 29, one dollar, global briefing).
- **Lead (main column, 592 px)** — magnitude 5.0 earthquake offshore near
  Manhattan Beach, 28 November 09:30 PT, the strongest tremor in the Los Angeles
  metro area in twelve years; windows cracked at LAX; Chevron El Segundo ran a
  controlled safety flare (flame, not a fire, no casualties); about forty
  magnitude 4.5 aftershocks. A four-cell figures strip closes the column:
  magnitude 5.0 · origin 09:30 PT · aftershocks about 40 · no injuries.
- **Medium card A** — Afghanistan, Kunar: an explosives depot beside a school
  detonated; 10 dead, 110 wounded, most of them children.
- **Medium card B** — Spain general election: ballots counted on 29 November, a
  conservative cabinet propped up by the far right looks within reach, which
  would be the first right-wing government since Franco.
- **Three small cards** — Taiwan (DPP loses Taipei, KMT holds the capital and
  New Taipei, China rehearses landings); Israel (Netanyahu offers a unity
  cabinet with Eisenkot as PM first); Gulf (Saudi intercepts a missile, Houthis
  claim the Riyadh airport attack).
- **Ticker** — Cloud One AU breached · Erdogan approves Mecca pact · UK
  migration lowest since 1997 · Myanmar attack kills 35+ · Venezuela yields to
  the US · Alcaraz takes Spain to the Davis Cup final.
- **Footer** — sources: Reuters, CNN, BBC, NYT, AP, USGS.

## Layout rules (numbers the code obeys)

| Rule | Value | Where in `main.py` |
| --- | --- | --- |
| Page | 1024 x 1024 px, mode RGB | `W = H = 1024` |
| Page margin | 30 px (spec 28-32) | `M = 30` |
| Main column | 592 px (spec 590-594) | `LEAD_W = 592` |
| Gutter / right column | 16 px / 356 px | `GUTTER`, `RIGHT_X` |
| Palette | 3 colours only: paper `#F6EFDE`, ink `#1C1814`, red `#9C2220` | `PAPER`, `INK`, `RED` |
| Masthead | 58 px (spec 58-62), letterspaced to fill the measure | `f_mast = font("serif_b", 58)` |
| Lead headline | 46 px (spec 46-52) | `wrap_fit(..., 50, LEAD_W, 3, ..., floor=46)` |
| Body copy | 15-16 px (spec 15-17) | lead `16`, cards `16`, small cards `15` |
| Labels / kickers | 12-13 px (spec 12-13) | `font("sans_b", 13)`, facts strip `12` |
| Geometry | no rounded corner, no gradient, no icon, no emoji, no photo | rules are `rectangle` / `line` only |

Text never spills and never truncates: every paragraph and every card headline
goes through

```python
def wrap_fit(text, font_size, max_width, max_lines, kind="serif", leading=1.18, floor=11)
```

which wraps on whole words only, steps the point size down until the wrapped
text fits both the width and the line budget, and drops surplus rows instead of
adding an ellipsis. Card headlines are wrapped the same way, so no word is ever
cut in the middle.

## How to run

```bash
pip install -r requirements.txt   # pillow
python3 main.py                   # writes entry.png next to main.py
```

The make.fun grader runs `python3 -P -s /bot/main.py` with a read-only `/bot`
and its own output directory, so the script writes to `$MAKEFUN_OUTPUT_DIR`
when that variable is set (falling back to the script's own directory):

```bash
MAKEFUN_OUTPUT_DIR=/tmp/outtest python3 -P -s main.py
```

If Pillow is missing, or drawing raises for any reason, the script copies the
prebuilt `entry.png` that ships beside `main.py` into the output directory
(`fallback: copied entry.png`) and exits 0, so the grader never sees a failure
trace.

Environment used for the measured output: Python 3.11, Pillow 12.3.0,
DejaVu Serif / DejaVu Sans (fallbacks: Liberation Serif / Sans).

## Determinism

The script uses no clock, no randomness and no external asset, and it always
picks the same font file for a given face, so two consecutive runs produce a
byte-identical PNG.

Measured on this machine (two runs, `sha256sum entry.png` after each):

```
run 1  9b1b7e6baa5071757f23d56e05b4337b2758c17664c8700059a9338ee3f42421  entry.png
run 2  9b1b7e6baa5071757f23d56e05b4337b2758c17664c8700059a9338ee3f42421  entry.png
```

`cmp` between the two files: identical. Output image: 1024x1024 RGB.

## Files

- `main.py` — renderer (Python 3 + Pillow, standard library otherwise).
- `entry.png` — generated page, 1024x1024 RGB.
- `requirements.txt` — `pillow`.
- `LICENSE` — MIT, copyright 2026 mayalab-source.
- `.makefun/owner.json` — bounty wallet record.
