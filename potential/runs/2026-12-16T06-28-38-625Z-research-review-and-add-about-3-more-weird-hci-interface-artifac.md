# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992

# Run trace — 2026-12-16 — research & add ~3 weird HCI artifacts

## Orientation
- HEAD 519fa7b (merge of curator-scout #538). data.ts = 341 exhibits.
- `ls -d potential/*/info.json` → NONE active. No ready-carried-over candidates this run.
- Recalled memory: at 341 exhibits the well for automated discovery is thin; image availability is the dominant bottleneck. Zero-addition runs are the norm. Candidates from the 2026-12-14 run (NCR Skylink, ACS Spectro-Sensor) were image-blocked with network restrictions.
- Plan: 3 parallel research subagents on fresh angles (not music, not keyboards, not medical, not game pads — all saturated). Try: (a) unusual physical outputs/actuation, (b) tactile/force feedback hardware not yet covered, (c) odd consumer/industrial instrumentation with novel physical input.

## Subagent rounds
### Round 1 (3 parallel)
- **Actuation/output angle** → 2 strong real hits with verified SMG images: Matsushita Portrait Drawing Robot (1991), Komatsu Dancing Lion (1991). Plus borderline Optacon II (1983/85; core is 1971). AARON rejected (CHM copyright).
- **Odd input/instrumentation angle** → returned EMPTY result (subagent produced no output). Lost that angle; budgeted Octen for it likely partially consumed.
- **Consumer ritual angle** → only near-miss: Florsheim/ByVideo Express Shop video kiosk (~1985-88, IR touchscreen shoe catalogue) — strong HCI but NO free image. Rejected PLATO Hotline (no object). Honest zero.
- Budget note: agents consumed most of the 7 shared Octen requests. Assume ≤1-2 Octen remain; no Exa used yet.
- Next: self-verify the two SMG robot-artists' images (browser UA), check they're not already in data.ts, and decide on Optacon II.

### Round 1 verification (self)
- `optacon-ii` already in src/data.ts → candidate 3 (Optacon) REJECTED immediately.
- Both SMG robot-artist images verified real (browser UA, `file`): 404x576 and 512x576 JPEGs.
- Both SMG object pages fetched via webfetch: full label text confirmed (vision→stroke loop + pressure ordering; RAL 10 six-axis welding arm + Shishi-Mai + sumi-e). Both CC BY-NC-SA 4.0.
- Not already in museum (grep matsushita/panasonic/komatsu/robot → only rb5x, novag). Genuine gap: no robot-as-draftsman/performer exhibits.

## Promotion
- Downloaded images to assets/wiki/panasonic-portrait-drawing-robot.jpg, komatsu-dancing-lion.jpg (both verified).
- Wrote potential/<slug>/info.json for both, then archived as info.json.archived after promotion.
- Edited src/data.ts: inserted 2 entries before closing `];`. Count 341→343.
- Edited docs/hci-wiki.md: intro count 341→343; ToC appended items 345,346 (ToC was already stale at 344; numbering tracks sections, intro tracks data.ts rows).
- Edited docs/hci-wiki.md: appended 2 full sections (Overvie w/ Deep dive / Media / Sources).

## Verification
- `bun run typecheck` → clean.
- `bun run build` first run WARNED "No wiki entry found for Komatsu RAL 10 Dancing Lion Robot": wikiTitle must equal parseWiki heading title (trailing "(1991)" stripped). Fixed wikiTitle → "Komatsu Dancing Lion (RAL 10 Robot)". Rebuild clean.
- Final build: 343 exhibits, 505 pages, zero warnings.
- Both public/exhibits/<slug>/index.html generated; images copied to public/assets/wiki/; page HTML references correct relative image path.

## Outcome
- 2 added: panasonic-portrait-drawing-robot (1991), komatsu-dancing-lion (1991). Both from SMG Robotics Japan 1991.
- Lessons → docs/beepy-memory.md: SMG collection as new free/unexploited image source; build wikiTitle==heading-title match rule; expect ~1/3 subagents empty; Optacon already present.
- Budget: Octen ~5-7/7 consumed by subagents (assumed near-exhausted), Exa 0-1. Commons/SMG free throughout.
