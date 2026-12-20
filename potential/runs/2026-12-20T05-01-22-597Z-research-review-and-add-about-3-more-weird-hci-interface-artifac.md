# Run trace — 2026-12-20 research/review/add ~3 weird HCI artifacts

## Orientation
- HEAD: 4c86597 (blog merge). data.ts exhibit count: 343.
- Read docs/beepy-memory.md (durable guidance: image availability is the dominant bottleneck; manual promotion; grep-before-scout).
- Scanned potential/*/info.json → ZERO ACTIVE info.json (nothing pre-researched waiting).
- Scanned archived-but-unpromoted info.json dirs (27) → mostly out-of-window or documented image-blocked.

## Step 1 — Exhaust free channels first (0 search budget)
- Enumerated `potential/*/info.json.archived` (27 dirs) and tested each slug against `src/data.ts`.
- 5 archived dirs had `images/` on disk and were NOT in data.ts:
  alphie-robot, childrens-discovery-system, entex-select-a-game, langenscheidt-alpha-8, grass-valley-110.
  (microvision also archived-with-images but already in data.ts; fingerworks-touchstream is 2001, out of window.)

## Step 2 — Mechanic-overlap triage (rejected 4, kept 1)
- grass-valley-110 → REJECT: duplicate of existing `grass-valley-1600` (same T-bar lever mechanic).
- entex-select-a-game → REJECT: "cartridge contains its own CPU / console has no processor" is the `microvision` mechanic verbatim.
- childrens-discovery-system → REJECT: print-overlay-relabels-membrane-keyboard already owned by Intellivision, IBM 5260, TI Touch-Tell, Vectrex.
- alphie-robot (1978, card-slot-as-software) → HOLD: nearest neighbour is TI Touch-Tell printed panel; plausible but weaker story; not promoted this run.
- langenscheidt-alpha-8 → KEEP: distinct scroll-first retrieval (lock 2 letters → scroll list → reveal); not covered by Craig M100 (typed query) or Lexicon LK-3000 (cartridge swap).

## Step 3 — Verify + promote langenscheidt-alpha-8
- Commons API: File:Langenscheidt_Alpha8.jpg → CC BY-SA 3.0 de, artist GrößterZwergDerWelt, 421×743 native, HTTP 200. Licence confirmed live.
- Copied image → assets/wiki/langenscheidt-alpha-8-1.jpg (file-verified JPEG 421×743).
- data.ts: inserted entry before closing `];` (sortYear 1983, wikiTitle "Langenscheidt alpha 8").
- wiki: ToC line 347 added; intro count "three hundred and forty-three" → "three hundred and forty-four"; section appended.
- Discovered existing Field Note docs/blog/the-dictionary-you-scroll-by-hand.md already linked to exhibits/langenscheidt-alpha-8/ (dangling before this run) — now resolves; all 3 of its exhibit links valid.

## Verification
- data.ts count: 343 → 344.
- `bun run typecheck`: clean.
- `bun run build`: "344 exhibits + blog + about, 509 pages" — 0 warnings.
- public/exhibits/langenscheidt-alpha-8/ page renders title + image; 3/3 blog links resolve.

## Budget
- Octen 0/7, Exa 0/2 (all work free: archived potentials + Commons API). No subagents launched — free sweep yielded a sufficient candidate.

## Outcome: 1 added (langenscheidt-alpha-8). Archived candidate already in place.
