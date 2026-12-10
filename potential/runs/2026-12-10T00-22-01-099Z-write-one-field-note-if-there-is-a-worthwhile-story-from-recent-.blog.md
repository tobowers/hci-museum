# Blog Agent Trace

Topic: write one Field Note if there is a worthwhile story from recent collection activity

## Run start 2026-12-10
- Repo state: clean except this trace file. `grep -cE '^\s{4}id: "' src/data.ts` = 338 exhibits. `ls docs/blog | wc -l` = 155 files before this run.
- No exhibits added since 2026-12-01. The two most recent research runs (2026-12-09 x2) were aborted partials that only staged `potential/f16-side-stick/info.json.archived` plus an old `potential/ti-touch-tell/info.json.archived`. So "recent collection activity" is nil — decision must be made on the broader backlog instead.

## Stale-list audit
- Derived the real un-noted set mechanically: extract every `id:` from src/data.ts (338), subtract every exhibit slug referenced by `../exhibits/<slug>/` across docs/blog (226 distinct) → **112 exhibits never referenced in any note.**
- This contradicts the memory note's "backlog is effectively exhausted" claim. It is not: most of the 112 hit `info.json.archived` (blocked or deferred), but many are genuine gaps. Treated the memory line as stale, as it warns.
- User-facing "recent" framing has no recent additions, so I selected from genuinely-un-noted exhibits rather than forcing a "recent" hook.

## Candidate scan (un-noted, exhibit exists in data.ts)
- `ti-touch-tell` — validated via wiki section + two verified local images. No blog note mentions it, Vocaid, or the international siblings (`Le Livre Magique`, `Tipp & Sprich`, `Libro Parlante`). Cleanest uncovered angle: same hardware, opposite interaction contract (graded quiz vs. unaided voice aid).
- `quazon-quik-link-100`, `scanset-xl`, `reading-epg`, `databar-oscar`, `nortel-displayphone`, `optel-optical-phonecard`, `easa-phone`, `mcdonalds-brobeck-pos`, `casio-fx-7000g`, `tektronix-11401-touchscreen-oscilloscope`, `nasa-ames-vr-headset`, `vpl`, `grimes-data-glove` — all genuinely un-noted but several crowd existing notes (telephony, POS, HCI-display grammar). Deferred; keep on the open list.

## Selection: TI Touch & Tell
- Collision checks: grepped for touch-tell / Vocaid / siblings (none); for the "paper overlay = buttons" theme (Intellivision `the-paper-that-was-the-buttons` — different point: reconfigurable card, not graded-pointing); for point-at-picture / toddler / speech-toy themes (the Magic Wand and Voyager notes are different interactions). Angle holds: the aid use of the same machine where pointing stops being an answer and becomes a sentence.
- Facts used are all from docs/hci-wiki.md §TI Touch & Tell (1981): TMS1100, TMS5110A, seven libraries, price $17.95, international siblings, Vocaid as same-housing medical aid. No new collection claims.
- Wrote `docs/blog/the-toy-that-asked-and-the-aid-that-didnt.md` — frontmatter complete; links to ti-touch-tell, speak-spell, hp-150-touchscreen, questron, little-professor (all verified present in data.ts); image `../assets/wiki/ti-touch-tell.jpg` (verified JPEG on disk).
- Word count: ~830 (within 500–900).

## Verification
- `bun run typecheck` PASS.
- `bun run build` PASS — 338 exhibits + blog + about, **497 pages** (was 496; +1 for the new note).

## Lessons appended to docs/beepy-memory.md
- "Recent activity" can be empty while the backlog is not; compute the un-noted set mechanically from src/data.ts rather than trusting the memory shortlist.
- Look for opposite-contract reuse stories (toy vs. medical aid on identical hardware) — uncovered and structurally strong.
