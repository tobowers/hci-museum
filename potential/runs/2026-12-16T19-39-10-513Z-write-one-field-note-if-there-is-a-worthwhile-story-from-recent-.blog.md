# Blog Agent Trace

Topic: write one Field Note if there is a worthwhile story from recent collection activity


## 2026-12-16 Decision

- Recent collection activity: two exhibits added since the 2026-12-10 batch that lacked a note — `f16-side-stick` (1978) and `votomatic-iii` (1990). Verified via `grep -rl "exhibits/<slug>" docs/blog/` → 0 hits for both. (`cale-automatic-ticket-machine` was the newest slug but already noted 12-13 in `the-clock-that-blinked-to-become-a-deadline.md`.)
- Chose `votomatic-iii` over `f16-side-stick`. Both are strong, but the side-stick's "input as negotiation / envelope protection" argument overlaps existing fly-by-wire and continuous-control prose; the Votomatic's untold claim — a *write-only* interface whose record is latent and unverifiable — collides with nothing in the archive.
- Collision check on adjacent notes: `the-paper-was-the-origin` (HIPAD) argues "paper IS the coordinate system / machine as faithful reader." That is the inverse of the Votomatic (machine as writer that never reads back), so the two are complementary, and the note cross-links the HIPAD explicitly. No prior note covers chads, punches, or ballot ambiguity.
- WROTE `docs/blog/the-punch-you-could-not-read-back.md` (900 words, body count, image stripped). Angle: the punch is the one act the voter cannot confirm (hanging/pregnant chads are hidden by the ballot cover); decoupling marking from counting was a real integrity trade sold as a virtue; in 2000 the unverified write became a constitutional question; HAVA 2002 retired the stance, not just the machine. Bracket versus HIPAD as reader-vs-writer.
- Verification: `bun run typecheck` clean. `bun run build` → "341 exhibits + blog + about, 505 pages". Rendered links resolve: `../../exhibits/votomatic-iii/`, `../../blog/the-paper-was-the-origin/`, image `../../assets/wiki/votomatic-iii-1.jpg`; exhibit page `public/exhibits/votomatic-iii/index.html` exists.
- No exhibit promotion. `src/data.ts` and `docs/hci-wiki.md` untouched (`git diff --stat` empty for both); only the new blog file and this trace are untracked.
