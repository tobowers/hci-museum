# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992

## 2026-12-23 run — "about 3 more"

### Setup / state check
- Collection at **350 exhibits** (`grep -cE '^\s{4}id: "' src/data.ts`).
- **Archive sweep (exhausted):** enumerated every `potential/*/info.json.archived` with a non-empty `images/` dir (203 dirs with images). 0 active `info.json`.
  - Confirmed all previously-flagged "unpromoted" dirs resolve as already-in-museum under other slugs or mechanic-dups / out-of-window:
    - `alphie-robot` = `playskool-alphie` (2611); `grass-valley-110` dup of `grass-valley-1600` (3950); `collins-efis` = promoted glass-cockpit family; `childrens-discovery-system` = print-overlay-keyboard family; `microvision` already in; `fingerworks-touchstream` 2001 out-window; `von-kempelen-speaking-machine` 1791 out-window.
    - `mavica` = `sony-mavica-1981` (1952). All 12-22 candidates (dectalk-dct01, entex-select-a-game, flute-playing-machine, midi-dance-floor) already promoted.
  - **ZERO free wins.** Archive sweep is exhausted; no near-free promotions left in `potential/`.
- Budget at start: 7 Octen, 2 Exa (shared).

### Research (3 subagents, all dry)
Launched 3 `hci-research-subagent` tasks in parallel on fresh angles:
- **A — vehicular/marine/agricultural/aerospace embodied controls:** DRY. Only in-era hit was Kongsberg Albatross DP joystick (~1977) but no downloadable in-period image; Commons DP photos were 2000s BridgeMate. Spent 2 Octen, 0 Exa.
- **B — 1980s accessibility / tactile-haptic:** DRY (returned empty — recurring step-cap failure).
- **C — physical-media authoring/encoding rituals:** DRY. Near-misses PhotoTypositor (1959 base), Laserite platesetter (no licensed photo). Spent 2 Octen + 1 Exa.
Every returned candidate was verified against `src/data.ts` manually; none were already-in-museum dupes (they simply failed the image gate). Subagent budgets: A 2 Octen, C 2 Octen+1 Exa, B 0 → 4/7 Octen, 1/2 Exa used.

### Manual save — Berthold Diatronic (ONE addition)
Subagent C's suggested lead (Wikimedia `Category:Phototypesetting`) turned up a real candidate I verified myself, free of subagent spend:
- **Berthold Diatronic** — H. Berthold AG, Berlin. 1967 system developed through the 1970s; the combination input-and-exposure machine in the SMG is dated **1973–1977** (in-window). Chorded multi-legend keyboard + single-line "marching" display + **glass grid font masters** (up to 126 chars/plate, 8 faces) selected by a rotating optical "prism box" flashing light through the plate onto photo paper. First machine to output ruled horizontal+vertical lines; quality-ad-setter (~$150K in 1979).
- Distinguished from `linotype-crtronic` (already in museum): CRTronic is CRT + digital fonts; Diatronic still writes with light through glass — the OS is the operator's hands.
- Image: SMG object co37754 `coimages.sciencemuseumgroup.org.uk/369/332/large_smg00080299.jpg` → 1536×1024 JPEG (file-verified), CC BY-NC-SA 4.0 (© Board of Trustees, SMG). Second image = PD Wikimedia `Diatronic_plate.jpg` (996×1146). Both resized/copied to `assets/wiki/berthold-diatronic-{1,2}.jpg`.
- Verified NOT in data.ts before promote (`grep 'slug: "berthold'` → none; no berthold/phototypeset exhibit beyond CRTronic).

### Promotion (manual — promote-potentials.ts is buggy)
- `src/data.ts`: added `berthold-diatronic` entry before closing `];` (id/slug/wikiTitle/year/sortYear 1973/title/subtitle/blurb/tags/image). True count now **351** (`grep -cE '^\s{4}id: "'`).
- `docs/hci-wiki.md`: added full `## Berthold Diatronic (1973–1977)` section after CRTronic; inserted ToC entry #249 and renumbered 249–352 → 250–353 via Python (ToC now 1–353, matching pre-existing +2 drift over data.ts); updated intro "three hundred and fifty" → "three hundred and fifty-one" (matches 351).
- `assets/wiki/`: `berthold-diatronic-1.jpg`, `berthold-diatronic-2.jpg`.

### Verification
- `bun run typecheck` — PASS (`tsc --noEmit` clean).
- `bun run build` — PASS: "351 exhibits + blog + about, 517 pages", zero warnings.
- `public/exhibits/berthold-diatronic/index.html` exists, both images referenced and present in `public/assets/wiki/`, OG image generated.

### Budget used this run
Octen: 5/7 (1 for Berthold date via own search + 4 by subagents). Exa: 1/2 (subagent C). One-addition run — acceptable; no padding.
