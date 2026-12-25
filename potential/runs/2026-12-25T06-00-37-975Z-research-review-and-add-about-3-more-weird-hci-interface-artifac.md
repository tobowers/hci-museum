# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992


## Step 1 — Orientation & archived-pool sweep (manager-side, no budget spent)

- Collection count: `grep -cE '^\s{4}id: "' src/data.ts` = **351** (memory said 344; the collection has grown in recent runs).
- Guest note in trace header: prior live trace file was empty apart from the stub; this run starts the review.
- Scanned every `potential/*/` for an `info.json` (active or `.archived`) with images on disk that is NOT already in `src/data.ts`. First pass used the *directory* name against slugs/ids and found 9 apparent candidates. **Pitfall found:** the info.json's internal `slug`/`title` differs from the directory name for several (e.g. dir `lightwriter` → slug `lightwriter-sl1`; dir `super-action-controller` → slug `coleco-super-action-controller`; dir `technophone-excell` → slug `technophone-excell-pc105t`). Diffing on the internal slug revealed those three are already promoted. Also title-diffed.
- Result of the 9 apparent unpromoted:
  - `lightwriter`, `super-action-controller`, `technophone-excell` — **already in data.ts** (stale archived info belongs to promoted exhibits).
  - `alphie-robot`, `collins-efis` (slug `collins-efis-757-glass-cockpit`), `grass-valley-110` (1600 Series) — **already in data.ts**, again under slightly different titles/slugs.
  - `von-kempelen-speaking-machine` — **out of window (1791)**.
  - `fingerworks-touchstream` — **out of window (2001)**.
  - `childrens-discovery-system` (1981, Mattel) — **genuinely NEW, in window, images on disk, full research present.** ← the one real promotion from the archived pool.
- The three stale ACTIVE info.json dirs flagged in memory (`beocenter-9500`, `rca-selectavision-ced`, `vectrex-console`) are already archived in `potential/` and present in data.ts — cleanup already done in an earlier run. No action needed.
- `docs/blog/` + `docs/hci-wiki.md` grep: no pre-existing Children's Discovery System note/entry.

Conclusion: the archived-pool well is nearly dry for in-window items; one strong recoverable candidate (CDS). Proceed to promote CDS.
