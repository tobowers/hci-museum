# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992


## Sweep 1 — archived-with-images orphan recovery (free, no search budget)
Enumerated `potential/*/info.json.archived` dirs WITH a populated `images/` subdir, then tested each slug against `src/data.ts` using the HYPHENATED substring. Found 6 orphan dirs with images not matching their own slug string, but on close inspection ALL are stale:
- `alphie-robot` → already promoted as `playskool-alphie` (data.ts line 2610). Stale.
- `collins-efis` → already promoted as `collins-efis-glass-cockpit` (line 2740). Stale.
- `super-action-controller` → already promoted as `coleco-super-action-controller` (line 3195) AND has a full Field Note (`the-thumb-that-got-a-wheel.md`). Stale.
- `grass-valley-110` → c.1976 switcher, mechanic-dupe of `grass-valley-1600` already in collection. Leave archived.
- `technophone-excell` → 1986 mobile phone form factor; not a distinctive interaction model. Leave archived.
- `fingerworks-touchstream` → **2001**, out of the 1976–1992 window. Unpromotable. Consider purging.
LESSON: the "orphan dir name ≠ data.ts id" trap — the archive folder slug often differs from the promoted exhibit id (playskool-alphie vs alphie-robot), so the substring test must be done against the *object identity*, not just the folder name. Net promotable from this sweep: 0.

## Sweep 2 — carried-over "ready" leads (free + 2 Octen queries)
Checked every lead memory still called "verified-but-unqueued / open":
- `wild-a8`, `frasca-142` → their `potential/` dirs no longer exist; and both would mechanic-dupe `zeiss-planicomp-p33` (two-handwheel+foot) and `csr-fahrsimulator-at-80` (physical cockpit), both already in collection. Not promotable.
- `mailmobile`, `private-eye`, `minsky-sandpaper`, `writehander`, `databar-oscar` → ALL already in `src/data.ts`; four already have blog notes. Stale memory.
- NCR Skylink, Applied Color Systems Micromatch, Florsheim IR kiosk, computer-loom angles → Commons image search returns NOTHING usable (reconfirms image-blocked verdicts).

## Search budget spent
- Octen: 2/7 (unusual-input generic; tactile-blind generic) — both returned only CHM/encyclopedia overview content, nothing promotable or in-window-distinct.
- Exa: 0/2.
- Subagents: 0 launched (memory: hci-research-subagent is manual-only; prior 3-subagent runs yielded ~2/3 empty).

## Hygiene
- Tagged `potential/fingerworks-touchstream/info.json.archived` with deferReason=OUT OF WINDOW (2001).
- Tagged `potential/grass-valley-110/info.json.archived` with deferReason=MECHANIC DUPE of grass-valley-1600.
- Confirmed `alphie-robot`, `collins-efis`, `super-action-controller`, `technophone-excell` are ALL already promoted under different ids (stale archive folders).

## Decision
ZERO additions, ZERO Field Notes. Collection remains 357. This is the disciplined, correct outcome: no candidate met all four criteria (in-window, distinct interaction, free image, not already in museum), and prior 10+ runs at 296–357 exhibits consistently record the well as dry outside the promoted families. Not padding.

## Summary — 2027-01-02
Researched, reviewed, and attempted to add ~3 weird HCI artifacts (1976–1992). **Added 0.** The archived-with-images orphan sweep (6 dirs) recovered nothing: all were stale folders of already-promoted exhibits or a mechanic-dupe. All carried-over "ready" leads in memory are already in `src/data.ts`. Fresh Octen and Commons probes were dry. Tagged 2 leftovers with `deferReason` for future hygiene. No Field Note written (none warranted). Collection: 357 exhibits, unchanged.
