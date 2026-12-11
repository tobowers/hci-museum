# Blog Agent Trace

Topic: write one Field Note if there is a worthwhile story from recent collection activity


## Notes — 2026-12-11

- Recent activity = the 2026-12-10 batch (`ibm-office-system-6`, `philips-videowriter-450`, etc.). Both lagging candidates verified UN-NOTED: `grep -rl "exhibits/<slug>" docs/blog/` returned zero for each, and theme greps ("magnetic card", "mag card", "typing pool", "letterhead", "stationery") found no coverage.
- Nearest-note collision check: the only mag-card prose in the blog is `the-computer-that-woke-up-to-run-your-code.md` (HP-75D *software-on-a-card* token family) — a different claim. No note makes the "medium carried between generations of machine" or "printer drawers named for stationery" arguments. Chose `ibm-office-system-6` over the VideoWriter because its `Magnetic Card`/`Typing Pool` themes are wholly unrepresented and the VideoWriter's edit-before-print overlaps the Typewriter-Saved-to-Tape family.
- Wrote `docs/blog/the-card-she-brought-from-the-other-machine.md` (864 words, body-only count). Angle: an upgrade *sold into a running organization* cannot strand prior work — the interchangeable Mag Card is that obligation made physical; the "letterhead"/"second sheet" drawers are the same instinct (organizational custom given physical route and name). Bracket with the VideoWriter as the consumer-appliance mirror: same edit-before-print trick, but sold to a single user instead of a typing pool.
- Verification: `bun run typecheck` clean; `bun run build` 340 exhibits, 500 pages (+2: note page + blog index). Rendered page shows rewritten `../../exhibits/ibm-office-system-6/`, `../../exhibits/philips-videowriter-450/`, and `../../assets/wiki/ibm-os6-1.jpg` (all resolve to built files).
- No exhibit promotion, no edits to `docs/hci-wiki.md` or `src/data.ts`.
