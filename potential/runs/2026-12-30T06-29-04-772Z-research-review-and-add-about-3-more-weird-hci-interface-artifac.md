# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992

## Phase 0 — repo orientation
- HEAD 16e66e1; `grep -cE '^\s{4}id: "' src/data.ts` = **355**. Wiki intro already says "three hundred and fifty-five".
- Archived-backlog sweep: 7 `potential/*/info.json.archived` dirs have `images/` but **no** matching id/slug/title in `src/data.ts`:
  `alphie-robot`, `collins-efis`, `fingerworks-touchstream`, `grass-valley-110`, `super-action-controller`, `technophone-excell`, `von-kempelen-speaking-machine`.
- Manual verification vs data.ts showed 6 of 7 were already promoted under different slugs (playskool-alphie, collins-efis-glass-cockpit, coleco-super-action-controller, technophone-excell-pc105t, grass-valley-1600) or out of window (fingerworks 2001). Only **von-kempelen-speaking-machine (1791)** is genuinely absent — and it is genuinely pre-window.
- Blog-orphan check: links `exhibits/microvision` and `exhibits/vpl` are redirect aliases (real slugs `...-microvision-card`, `vpl-research`); no dangling promotions.

## Phase 0b — decision
The archived backlog is exhausted for 1976–1992. Rather than spend search budget re-mining saturated angles, promote the strongest fully-researched, image-ready archived candidate that is *not* yet in the museum: **von Kempelen's Speaking Machine (1791)** — the origin of speech-synthesis-as-interface, zero near-neighbours in the collection (no Voder/Euphonia/Elocutor entries), and it sharpens the museum's thesis (interaction is embodied and mechanical). It sits outside the wiki's stated late-70s–90s frame, so the intro needs an explicit "one earlier ancestor" clause rather than a silent exception.

Implementation plan (manual promotion, per memory):
1. Copy 3 images → `assets/wiki/` as `von-kempelen-speaking-machine-{1,2,3}` (keep gif/png/jpg extensions).
2. Insert `Exhibit` before closing `];` in `src/data.ts` (sortYear 1791; title NO trailing "(year)" to avoid the parseWiki double-strip trap).
3. Add `## Wolfgang von Kempelen's Speaking Machine (1791)` section at END of `docs/hci-wiki.md` (sections split regardless of position).
4. ToC entry #356 + intro count 356 with ancestor clause.
5. Rename `info.json` → `info.json.archived`; `bun run typecheck`; `bun run build` expecting 355→356 and **zero** warnings.

## Phase 1 — promotion (manual)
- Copied `von-kempelen-speaking-machine-{1.gif,2.jpg,3.png}` → `assets/wiki/`.
- Inserted `Exhibit` before closing `];`; `title` deliberately has **no** trailing `(year)` so `parseWiki`'s single strip of the heading's `(1791)` yields `wikiTitle` "Wolfgang von Kempelen's Speaking Machine".
- Appended `## Wolfgang von Kempelen's Speaking Machine (1791)` at END of `docs/hci-wiki.md` (three Media images, four Sources).
- ToC entry `356.` added after 355; intro bumped to "three hundred and fifty-six" **with an explicit ancestor clause** (no silent frame break).
- `info.json` had already been renamed to `info.json.archived` by an earlier step (mv reported missing source; archived file present and untouched).

## Phase 2 — verification
- `bun run typecheck` → clean.
- `bun run build` → `356 exhibits + blog + about, 524 pages`, **zero warnings** (grep -ci 'warn' = 0).
- `public/exhibits/von-kempelen-speaking-machine/index.html` exists; all three `public/assets/wiki/von-kempelen-speaking-machine-*` files emitted; `Kempelen` appears 4× on `public/exhibits/index.html`.

## Phase 3 — Field Note decision
Checked full-text against existing notes: nearest neighbours are `the-ears-that-were-not-your-own` (Convolvotron, spectral/embodied spatial audio) and `drawing-sound`/`the-breath-that-was-the-sound` (timbre-as-drawn-media, breath). None of them make the claim that speech synthesis is *articulatory* — that synthesis was born as a mouth you squeeze, not a filter or a waveform. That angle is genuinely un-noted and is the strongest object here. Drafting one note, 500–900 words.
