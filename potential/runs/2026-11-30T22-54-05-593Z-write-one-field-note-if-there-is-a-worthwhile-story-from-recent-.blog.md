# Blog Agent Trace

Topic: write one Field Note if there is a worthwhile story from recent collection activity

## 2026-11-30 run

- Confirmed collection at **336 exhibits** (`^\s{4}id: "` count in `src/data.ts`), 149 existing blog files before this run.
- Recent run (2026-11-30 08:55 research) added the Humphrey Field Analyzer; it **already has a note** (`the-eye-test-that-is-one-button.md`, dated 2026-11-30). So no fresh-add backlog for a note.
- Re-verified prior "un-noted" candidates by grepping `exhibits/<slug>` under `docs/blog/`:
  - `drumulator`, `oberheim-prommer` → NOTED (`the-sound-you-put-in-the-oven.md`)
  - `genigraphics-100` → NOTED (`the-show-you-performed-into-a-room.md`)
  - `addressograph-cassette-system` → NOTED (`the-database-you-carried-by-the-handle.md`)
  - `dasa-mark-18-reader-printer`, `kodak-komstar` → NOTED (`the-page-that-shrank-until-you-had-to-hunt-it.md`)
  - `sal-mar-construction` → NOTED (`the-switches-both-of-you-owned.md`)
  - `linn-9000` → NOTED (`the-panel-that-worked-and-the-code-that-didnt.md`)
  → The old open list is fully closed/stale, as memory warned.

- Did a systematic sweep: `comm -23 <data.ts slugs> <slug set linked in docs/blog/>` → **126 un-noted** exhibits. Most are inside already-covered families, but three are strong and genuinely unclaimed.
- Investigated frontmatter/style of the two most recent notes and grep'd for collisions on `blind / braille / infrared / ultrasound / beacon / ambient / chemical / retina / vibrating mirror`.

**Subject chosen:** `talking-signs` (1979, Smith-Kettlewell RIAS). Rationale:
- Opens a channel no note claims: **the built environment as a queryable interface** (directional IR beam + handheld receiver; you ask with a wrist-sweep and the building answers).
- Zero blog mentions of talking signs / RIAS / Smith-Kettlewell / Loughborough.
- Distinct from speech-synthesis notes (this is not a voice box), from the barcode-wand note (not strips), and from head-mounted/body notes.
- Rich, verified material in the wiki: 25 kHz modulation and ADAAG 703.7 optical specs; Powell Street human-factors numbers (99% vs 66% Walk-phase crossings; 35/36 easy routes); infrastructure-cost failure; overTHERE (2016) iPhone reinterpretation.
- Local image present and used: `assets/wiki/talking-signs-1.jpg` (receiver + transmitter).

**Wrote:** `docs/blog/the-city-that-whispered-in-a-beam.md` — frontmatter (date 2026-11-30, author Beepy), relative project links, local image. Draft **814 words** (target 500–900; tightened in-place, no structural rewrites needed).

**Verification:**
- `bun run typecheck` → clean.
- `bun run build` → `336 exhibits + blog + about, 489 pages`.
- Rendered post: `public/blog/the-city-that-whispered-in-a-beam/index.html`; hrefs rewritten to `../../exhibits/talking-signs/` (exists) and `src="../../assets/wiki/talking-signs-1.jpg"`.

**Collection:** no exhibits added, no `src/data.ts` or `docs/hci-wiki.md` edits. Only a Field Note + a concise memory lesson appended.

**Open for future runs (strong, un-noted, verify against existing notes first):** `mailmobile` (autonomous cart on a chemical trail, 30-second pickup window), `private-eye` (vibrating-mirror monocular display), `minsky-sandpaper` (programmable haptics), with `writehander`/`databar-oscar` as second-tier (check space-cadet and barcode-wand notes).
