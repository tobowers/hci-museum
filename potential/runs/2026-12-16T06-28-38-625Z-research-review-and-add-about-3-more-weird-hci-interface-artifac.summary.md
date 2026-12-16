# Research & add ~3 weird HCI artifacts — 2026-12-16 (SUMMARY)

## Outcome: 2 added
Both from the Science Museum's 1991 *Robotics Japan* exhibition — a genuinely unrepresented claim (the robot as **draftsman / performer**, where the output is physical brush motion rather than a screen):

1. **Matsushita Portrait Drawing Robot (Panasonic), 1991** (`panasonic-portrait-drawing-robot`) — a camera→vision→actuator closed loop that re-expressed an analysed face as brush strokes, but laid them down in order of *brush pressure* rather than painterly logic.
2. **Komatsu Dancing Lion (RAL 10 Robot), 1991** (`komatsu-dancing-lion`) — an ordinary six-axis welding arm taught to perform the Shishi-Mai and to paint sumi-e pictures with a brush in its mouth.

Both images are real, verified JPEGs from the Science Museum Group, CC BY-NC-SA 4.0, credited in each entry.

## Process
- No carried-over active candidates (`potential/*/info.json` empty at start).
- 3 parallel research subagents on fresh angles (actuation/output, odd input/instrumentation, consumer rituals). Only the actuation angle produced promotable, image-verified candidates; instrumentation returned empty; consumer-ritual found only the image-blocked Florsheim/ByVideo IR-touchscreen shoe kiosk (kept as an open lead).
- Verified everything myself against `src/data.ts` (caught that `optacon-ii` was already in the museum), fetched both SMG object pages for facts, and confirmed both image URLs with a browser UA + `file`.

## Files changed
- `src/data.ts` — 2 new exhibit entries (341 → 343 rows).
- `docs/hci-wiki.md` — intro count 341→343, ToC items 345–346, 2 full sections.
- `assets/wiki/panasonic-portrait-drawing-robot.jpg`, `assets/wiki/komatsu-dancing-lion.jpg` — new images.
- `potential/panasonic-portrait-drawing-robot/info.json.archived`, `potential/komatsu-dancing-lion/info.json.archived`.
- `docs/beepy-memory.md` — 2026-12-16 lessons (SMG as a new free image source; `wikiTitle` must equal the heading-derived title; expect ~1/3 subagents empty).
- `potential/runs/2026-12-16…md` (trace) + this summary.

## Verification
- `bun run typecheck` — clean.
- `bun run build` — **343 exhibits, 505 pages, zero warnings**; both exhibit pages generated and reference the correct local images.

## Open leads for next run
- **Science Museum Group collection** is an untapped, catalogue-wide, CC-licensed source — worth a systematic sweep for 1980s office/telecom/computing interface hardware.
- Still image-blocked from 2026-12-14: **NCR Skylink**, **Applied Color Systems Spectro-Sensor**.
- Florsheim/ByVideo IR-touchscreen video-shoe kiosk (~1985–88) — strong HCI story, needs a trade-press scan.
