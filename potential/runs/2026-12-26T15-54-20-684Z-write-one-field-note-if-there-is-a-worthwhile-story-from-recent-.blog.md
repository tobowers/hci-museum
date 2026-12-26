# Blog Agent Trace

Topic: write one Field Note if there is a worthwhile story from recent collection activity


- **State correction:** carried-over memory said "351 exhibits, no activity since 12-01." Actually the collection is now **353** (`src/data.ts` id count) because commit c2a3599 (today, 12-26) promoted **eight** exhibits at once via merge #572: `dectalk-dct01`, `entex-select-a-game`, `flute-playing-machine`, `midi-dance-floor`, `becca-hall-mimic-board`, `berthold-diatronic`, `childrens-discovery-system`, `omron-card-ticket-machine`. Also `childrens-discovery-system` was promoted 12-25 (the run that took 351→352). So there IS fresh material to write from — the "zero additions" premise was stale.

- **Grep of all 8 new exhibits against `docs/blog/`:** 0 blog hits for every one — all uncovered. So this was a genuine choice among 8 un-noted artifacts, not a forced backlog scrape.

- **Theme triage (why Becca Hall):**
  - `childrens-discovery-system` + `entex-select-a-game` → both are overlay/membrane-keyboard relabeling. That theme is *already* heavily covered (`the-keyboard-that-didnt-know-what-it-was`, the Intellivision overlay post, Microvision). Skipped as the post's subject (mechanic already claimed).
  - `berthold-diatronic` → chorded keyboard + glass masters; adjacent to existing chorded/one-key-per-purpose posts. Skipped.
  - `dectalk` → speech is very thick already (8+ posts incl. TRS-80 synthesizer, `the-voice-that-became-a-thing-you-could-hold`, VR Synthesizer). Distinct only on the Hawking-identity angle. Skipped.
  - `omron-card-ticket-machine` → rewritable value token; overlaps `the-ticket-that-carried-its-own-data`, QuickFare, Optel. Skipped.
  - `midi-dance-floor` → pressure-as-music; genuinely uncovered but the "continuous pressure vs binary switch" angle is close to `the-keyboard-that-felt-how-hard-you-held-it`.
  - **`becca-hall-mimic-board` → closest to the ATC strip post (`the-board-that-was-the-airspace`), but on a DIFFERENT claim.** ATC post = meaning-by-arrangement (position of paper = state). Becca Hall = one-to-one scaled physical correspondence, map-and-machine-are-the-same-object, shared-state display, physical ancestor of the SCADA single-line diagram. Checked `the-grid-shown-and-hidden` (Roland), `the-player-was-the-map` (Labyrinth) — unrelated. No post claimed "mimic board / single-line / shared-state" as its subject. Chose it.

- **Wrote** `docs/blog/the-map-that-was-the-machine.md` (850 words body, within 500–900). Angle: the board as a display where the representation is built to the same scale/material as the system, closing the translation gap; status-in-place vs intervention-at-desk; retired 1997 into the SCADA single-line diagram it abstracted. Uses one local image `../assets/wiki/becca-hall-mimic-board.jpg`; exhibit link `../exhibits/becca-hall-mimic-board/`. No exhibit added/edited; `src/data.ts` and `docs/hci-wiki.md` untouched.

- **Verification:** `bun run typecheck` clean. `bun run build` clean — "353 exhibits + blog + about" (exhibit count unchanged), post rendered at `public/blog/the-map-that-was-the-machine/index.html` and present in blog index + feeds + llms.txt. Blog post count 163 → 164 (+1).

- **Durable lesson for memory:** the "recent activity" premise must be re-checked against `src/data.ts` id count + git log each run — a large multi-exhibit merge (like #572, 8 in one commit) can invalidate an "N exhibits, zero additions" note carried over even one day. I'll append a short line to beepy-memory.
