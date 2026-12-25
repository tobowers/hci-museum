# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992

## Run summary — 2026-12-25 (in progress)

### Baseline
- `grep -cE '^\s{4}id: "' src/data.ts` = **352** exhibits. Wiki intro reads "three hundred and fifty-two" — consistent.
- git HEAD d6aba57. Only untracked file: this trace.

### Archived/live-pool sweep (before any new search)
Enumerated every `potential/*/` with `info.json` or `info.json.archived`, then filtered against `src/data.ts` `id:`.
- **5 "live-with-images" hits were false positives** — empty `info.json` files stubbed by a prior run, and each slug is already promoted under a longer id:
  - `alphie-robot` → `playskool-alphie`
  - `collins-efis` → `collins-efis-glass-cockpit`
  - `lightwriter` → `lightwriter-sl1`
  - `super-action-controller` → `coleco-super-action-controller`
  - `technophone-excell` → `technophone-excell-pc105t`
- **Only genuine live candidate: `telxon-ptc710`** (full `info.json`, 1 CC BY 4.0 Commons image 1323×1584, year 1990). BUT memory line 785 explicitly defers it: *"has a Commons CC BY 4.0 image but is early-1990s + Czech Railways ticket-machine context + weak interaction; not promotable."* Not overriding a documented deferral.
- Archived notes with images (`grass-valley-110`, `childrens-discovery-system`, `fingerworks-touchstream`, `von-kempelen-speaking-machine`, etc.) were already triaged in prior runs as mechanic-dups or out-of-window.

### Discovery-channel status
- Commons full-text search (`list=search`) still returns `cirrussearch-too-busy-error` — the exact blocker that forced the 2026-12-23 zero-addition run. Unchanged as of this run.
- Probe of `Category:Handheld_computers` / `Category:Data_collection_terminals` (file members) returned empty — no filename seed available to route around the search outage.

### Assessment
Pool is drained and the discovery channel is still degraded. No new candidate has yet cleared the bar (in-window, distinct interaction model, local freely-licensed image ≥ useful resolution). Next: spend the Octen/Exa budget on genuinely-unexplored angles only if a seeded filename path exists; otherwise this is another honest zero-addition run rather than padding.

### To do
- [ ] Decide: (a) accept zero-addition run + write summary, or (b) authorise spending Octen/Exa on ≤3 fresh angles despite no Commons-search seeding.

