# Run summary — 2026-12-23 (zero additions)

Topic: research, review, and add ~3 more weird HCI interface artifacts (1976–1992).

## Result: 0 added. Well dry. Budget spent: Octen 4/7, Exa 2/2 (via subagents), free Commons/`titles=` probes unlimited.

## What was tried
1. **Archived-pool sweep** (`potential/*/info.json.archived` with local `images/`, not in `src/data.ts`): 9 hits, all dead ends —
   - `alphie-robot` → promoted as `playskool-alphie`; `collins-efis` → in data.ts; `lightwriter` → `lightwriter-sl1`; `super-action-controller`, `technophone-excell` → in data.ts; `grass-valley-110` → mechanic dup of `grass-valley-1600`.
   - `fingerworks-touchstream` → **2001, out of window**. `von-kempelen-speaking-machine` → **1791, out of window**.
   - `childrens-discovery-system` → known mechanic dup (print-overlay-relabels-a-keyboard family).
2. **Blog-orphan sweep**: 10 `exhibits/<slug>` links not literally matching a data.ts `id:` — all alias false positives (`ascom-quickfare`→`ascom-quickfare-b8050`, `buick-riviera-graphic-control-center`→`buick-gcc`, `grafbar`→`grafbar-sonic-digitizer`, `sharp-wizard-oz-7000`→`sharp-wizard`, `vpl-research`→`vpl`, `xerox-parc-gyricon-electronic-paper`→`xerox-liveboard`; `intellivision-controller`/`jacquard-loom`/`milton-bradley-microvision` subsumed). No dangling promotions.
3. **Three parallel research subagents** on fresh angles — all EMPTY/near-empty:
   - **Queue/service-counter/turn-ritual**: only real candidate image (`File:Take a Number, (14495402297).jpg`, CC BY 2.0, 2592×1936) is a **2014 deli dispenser** — wrong era. `Category:Waiting queue serial number tickets` is all 2004–2024. No in-window artifact + image.
   - **Trade/field instruments**: surfaced real lineage (Datamyte 801 belt-worn event logger, Omnidata Polycorder folding-probe, Telxon/Norand wand-off-route-card terminals) but **Commons search API was globally `cirrussearch-too-busy`** the whole session, so no filename/200/resolution could be verified. Direct `titles=` guesses all MISSING.
   - **Novel media substrate**: every strong candidate overlaps existing exhibits (`optel-optical-phonecard` = burn-medium; `cauzin-softstrip`, `ti-59` card, `gyricon`, `dasa-mark-18`, `mufax-courier`); remaining (LaserCard/Drexler/Drexon optical cards) are patent/prototype-only with no image.
4. **Quick-win re-check**: `wild-a8`/NZAM stereoplotter and `frasca-142` were left "verified-but-unqueued" in memory but only for mechanic overlap (A8 = same two-handwheel+foot as `zeiss-planicomp-p33`; Frasca = same physical-cockpit as `csr-fahrsimulator-at-80`). Re-respected the dup triage; not padded in.

## Build state
- `grep -cE '^\s{4}id: "' src/data.ts` = **351**; wiki intro reads "three hundred and fifty-one" — consistent. No files changed.

## Reusable lessons (for memory)
- When **Commons search (`list=search`) is globally `cirrussearch-too-busy`**, `titles=` direct `imageinfo` still works (different backend) but is useless without a known filename; Wikipedia `prop=categorymembers` on the parent article's categories is the only reliable filename-finder left. Don't burn subagent budget on a field-instrument angle until Commons search recovers.
- The **queue/turn-machine angle has no in-window image** on Commons (the whole category is 2004+); do not re-scout it as an image-rich channel.
- The "verified-but-unqueued quick wins" in memory are *mechanic-dups by design*; they remain correctly unpromoted, not overlooked re-triaged.
