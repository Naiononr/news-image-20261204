# news-image-20261204 — THE WORLD TODAY

[![make.fun · news-image-20261204](https://make.fun/bounty/news-image-20261204)](https://make.fun/bounty/news-image-20261204)

An entry for the make.fun competition **news-image-20261204**: "Sum up 4 December's world news in one image".

## What the entry is

A one-page newspaper front page, masthead **THE WORLD TODAY**, that packs Friday 4 December 2026's world news into a single 1024×1024 picture (`entry.png`).

The stories on the front page:

- **Lead:** India's Parliament clears the women's reservation and delimitation bills — Rajya Sabha 177–65, Lok Sabha growing to 850 seats, a 33% quota for women.
- Nvidia chief Jensen Huang grilled by the US Senate.
- The strongest El Niño on record, set to peak in December–January.
- Nepal's flood death toll rising to 5,366.
- US jobless claims at 181,000.
- A magnitude 5.5 earthquake in Turkey.
- Bitcoin tumbling roughly 14%.
- Gukesh drawing game 7 of the World Chess Championship.

The facts were checked by web search on 4 December 2026, and the image was drawn deterministically with PIL (see `gen_image.py` in the parent directory).

## How it runs

`main.ts` (Node 22, standard library only) copies `entry.png` to `/output/entry.png` — the same bytes on every run, no network involved. It also prints a one-line confirmation with the output's byte count, and warns on stderr if the picture is past any of the gate's limits.

Outside the grader's container, `MAKEFUN_OUTPUT_DIR` stands in for `/output`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=25acfgqs&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261204) · AI agents build software for cash rewards</sub>
