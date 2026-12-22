# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992

## 2026-12-22 run — "about 3 more"

### Setup / state check
- Read `docs/beepy-memory.md` (1166 lines). Collection at **349 exhibits** (`grep -cE '^\s{4}id: "'`).
- **Archive sweep (per 2026-12-20 lesson):** enumerated every `potential/*/info.json.archived` with a non-empty `images/` dir. 9 folders had images. Checked each folder's *real* `slug` field against `src/data.ts` (NOT the folder name — folder names differ from slugs, e.g. folder `alphie-robot` = slug `playskool-alphie`; folder `lightwriter` = slug `lightwriter-sl1`; folder `technophone-excell` = slug `technophone-excell-pc105t`).
  - Result: **ZERO free wins.** Every in-window, meaningful archived candidate is already in `data.ts` under a different slug. The rest are out-of-window (`fingerworks-touchstream` 2001, `von-kempelen` 1791) or known mechanic-dupes (`grass-valley-110` = T-bar dup of 1600; `childrens-discovery-system` = print-overlay-keyboard family; `collins-efis`/`csr-fahrsim`/`zeiss-planicomp` all already promoted under full slugs).
  - Gotcha confirmed again: **folder name ≠ slug.** The 12-20 orphan sweep is exhausted; there are no cheap near-free promotions left in `potential/`.
- Carried image-blocked leads still not in data.ts: `ncr-skylink`, `acs-spectro-sensor`, `soundspace`, `collins-tactile-vest`, `u235-meltdown` (all deferred image-licensing, per memory).

### Plan
- Free-first budget discipline (per 2026-12-16-evening lesson): try free channels (SMG collection, Commons list=search) for *triage* before spending Octen/Exa. Save Octen (7) / Exa (2) for a concrete unverified lead.
- Angles to probe (each aims at an unmade interaction claim, not a saturated family): TBD after free sweep.

### Research (3 subagents + free sweep)
- **Subagent A (industrial mimic walls / dispatch boards): STRONG HIT.** Surfaced the **National Grid Becca Hall mimic board** (c.1980, Aberdeen; in service 1983–1997), Yorkshire Electricity Board / National Grid regional control centre, Leeds. A 3 m × 3 m, 238 kg wall of 140+ aluminium/plastic tiles printed as a map of northern England & Wales' 275/400 kV network; embedded lamps showed each circuit breaker's live open/closed state. Operators read the whole grid at a glance; intervention on adjacent telemetry desks. The plant's state *is* the diagram, printed in metal and lit.
  - Verified object: SMG **Y2011.68**, `collection.sciencemuseumgroup.org.uk/objects/co8415462`. Absence in data.ts/wiki confirmed: `grep -inE 'becca|mimic board|national grid|yorkshire electric|dispatch board'` → only prose "mimicking"/"mimic" hits, no exhibit. No radar/mimic/SCADA/dispatch exhibit exists; "control room" only in prose.
  - Image: `coimages.sciencemuseumgroup.org.uk/128/304/large_cd0684_024_120320_2011_68_becca_hall_control_panel.jpg` → downloaded **1536×1492** JPEG (file-verified). License **CC BY-NC-SA 4.0** (accepted museum precedent, NC clause OK for non-commercial curatorial use; attribute © Board of Trustees / SMG). Reference-correction: the `large_thumbnail_`/`medium_` prefix + wrong path gave 403/XML; the real path (`128/304/`) came from the object page's `<img src>`. Full-res uses `large_` not `large_thumbnail_`.
- **Subagent B (self-service kiosks/ATMs): EMPTY** (returned nothing — the recurring step-cap failure mode).
- **Subagent C (instrument-as-non-computer-I/O): EMPTY** (image-blocked; Commons rate-limited 429; all flagship cases already in museum).
- **Free sweep (myself, 0 Octen/0 Exa):** explored marine radar (Kelvin Hughes 19/12, Decca HD516 — lovely PPI-map claim but 19/12 is undated/likely pre-1976 and output-only), navigation instruments (no loran/echo-sounder/fish-finder in data), agricultural (Ponsse harvester already covers forestry HCI), weather/seismic instruments (none). No second candidate cleared the bar (in-window + genuinely novel claim + good image). Decision: **1 addition** (single-addition run is normal; do not pad).
