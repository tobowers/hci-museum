# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992

## 2026-12-28

- Oriented: `src/data.ts` has 354 `id:` entries; wiki intro reads "three hundred and fifty-four"; ToC has 354 numbered entries. Consistent.
- Swept `potential/*/` for candidate folders with local `images/` and slugs not in `src/data.ts`. Hits:
  - **telxon-ptc710** — active `info.json`, 1 image. Not in data.ts, not in blog. READY.
  - jpl-force-reflecting-hand-controller, microvision-1979, turn-o-matic-m90 — image-only scratch dirs, **no info.json** (not researched, ignore/leftover).
  - alphie-robot, collins-efis, fingerworks-touchstream, grass-valley-110, super-action-controller, technophone-excell, von-kempelen-speaking-machine — already resolved per prior summary (promoted/dup/out-of-window).
- Verified Telxon image against Wikimedia Commons API: `File:Telxon PTC-710 with MP 830-42.jpg`, **1323×1584**, **CC BY 4.0** — usable, identity confirmed by filename. Local file is 1323×1584 JPEG (matches).
- Decision: promote **telxon-ptc710** (free completion of a staged candidate — capture/print/dock industrial handheld genre, new to collection). Then assess whether search budget is worth spending for 1–2 more; the well is known-thin.

- **PROMOTED telxon-ptc710.** Copied image → `assets/wiki/telxon-ptc710-1.jpg` (resized 1200×1437, q86). Added data.ts entry (sortYear 1990), appended wiki `## Telxon PTC-710 Handheld Data Terminal (1990)` section, ToC entry 355, intro count → "three hundred and fifty-five". Verified: `parseWiki` matches all 355 wikiTitles (0 missing); `bun run build` → 355 exhibits, 523 pages, page+image+og render OK. Archived candidate → `info.json.archived`.
- Re-swept archived pool: all image-bearing un-promoted dirs are resolved or scratch (no info.json): jpl-force-reflecting-hand-controller, microvision-1979, turn-o-matic-m90.
- **JPL force-reflecting hand controller** looks like the strongest second lead: in-window (~late-80s master-slave teleoperated haptic hand controller), 3 real images already staged (patent figs 2320×3408 + gallery photo 2325×768), distinct from existing haptics (Minsky sandpaper, Grope docking, AR exoskeleton) as a *teleoperation master controller*. Launching ONE focused subagent to research + confirm image provenance / Commons identity. Budget: Octen 2, Exa 1.
