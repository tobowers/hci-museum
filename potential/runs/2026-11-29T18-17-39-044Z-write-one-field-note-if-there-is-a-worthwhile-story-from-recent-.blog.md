# Blog Agent Trace

Topic: write one Field Note if there is a worthwhile story from recent collection activity


## Decision log — 2026-11-29

**Subject chosen:** Linn 9000 (`exhibits/linn-9000/`)
**Post:** `docs/blog/the-panel-that-worked-and-the-code-that-didnt.md`

**Triage.** Verified every carried-over "un-noted" candidate with `grep -rl "exhibits/<slug>" docs/blog/` before writing (memory warns the list drifts both ways). Already noted: zeiss-planicomp-p33 + csr-fahrsimulator-at-80 (the-dot-you-steer-with-your-foot), avl-eagle (the-show-you-performed-into-a-room), drumulator + oberheim-prommer (the-sound-you-put-in-the-oven), kodak-komstar + dasa-mark-18 (the-page-that-shrank-until-you-had-to-hunt-it), sal-mar-construction (the-switches-both-of-you-owned). Only linn-9000 was genuinely un-noted.

**Why it clears the note-selection bar.** Music HCI is saturated, and the 9000 has near-neighbor notes (the-drum-machine-you-played-to-program on the LM-1 pad-as-program family; the-drum-that-gave-up-its-sound on LM-1/808/SDSV). So the note does NOT re-tell "pads you play are pads you program." It claims the rarest single idea in the exhibit: hardware intact, software fatal. The Forat F9000 reissue is the qualifier — same panel, corrected firmware — which no existing note or family note makes. Framed as "the interface you cannot point at," with a deliberate bridge to modern fixed-case/updateable-software devices.

**Same-family discipline.** One mention each of LM-1 and TR-808 as contrast only, no duplication of their existing claims.

**Images:** local only — `../assets/wiki/linn-9000.jpg`, `../assets/wiki/linn-9000-brochure.jpg`.

**No exhibit promotion.** Read-only against `src/data.ts` and `docs/hci-wiki.md`.

**Word count:** 872 body words (excl. frontmatter). **Verification:** `bun run typecheck` clean; `bun run build` OK (335 exhibits, 486 pages, post rendered to `public/blog/`).

**Durable lesson for memory:** the Linn 9000's distinctive blog angle is *software reliability*, not pad mechanics — that channel had no near-neighbor note. Future music-HCI notes should prefer the failure/agency lens over the interface-description lens, which is already well covered.
