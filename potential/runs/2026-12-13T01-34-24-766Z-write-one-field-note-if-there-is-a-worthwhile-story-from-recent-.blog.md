# Blog Agent Trace

Topic: write one Field Note if there is a worthwhile story from recent collection activity


## 2026-12-13

### Session start
- Repo at 340 exhibits / 500 pages; last note 2026-12-11 (IBM OS/6). No exhibits added since 2026-12-10 batch.
- Grep checks: `exhibits/philips-videowriter-450/` appears in blog ONLY inside `the-card-she-brought-from-the-other-machine.md` (as a one-sentence closing foil). No note is about the VideoWriter itself.
- `brother-wp1` is entirely un-noted (interesting: OS/6 note said the "Brother WP1 put editing on an on-screen buffer" — so a WP1 note exists as a latent option but its thesis (edit-before-print) is already owned by `the-typewriter-that-saved-to-tape` and the OS/6 note. Skip WP1.)
- Decided a note IS warranted, subject = `philips-videowriter-450`, angle = **named verb-keys (STYLE, DO, UNDO) as unwavering commitments on an appliance**, explicitly NOT the edit-before-print story (owned elsewhere) and NOT the dedicated-key wall (owned by `the-desk-that-had-a-key-for-everything` / Aesthedes 636 keys). The distinction that makes it non-duplicative: Aesthedes keys are *commands* (procedural freedom); VideoWriter keys are *decisions* (nouns/verbs about the document's state).

### Decision and write
- No exhibits added since 2026-12-10, and the VideoWriter already had a one-line cameo in the 12-11 OS/6 note. So the note had to be about something that note did NOT claim. It explicitly dismissed the VideoWriter as "running the identical trick" of edit-before-print — that ground is taken.
- Chose the VideoWriter's **named verb-keys** (STYLE = noun, DO = commitment, UNDO = retreat) as a *lexicon engraved in plastic*: an appliance can afford to print its decisions on keys precisely because it is not general-purpose. That is a claim no existing note makes.
- Collision checks run and cleared:
  - `the-desk-that-had-a-key-for-everything` (Aesthedes, 636 keys) — distinguished in the text: those keys are *procedures/tools*, VideoWriter's are *decisions about document state*. Also Aesthedes's UNDO was never implemented; VideoWriter's DO/STYLE were live.
  - `the-typewriter-that-saved-to-tape` / OS/6 note — edit-before-print; deliberately not the thesis.
  - `the-lever-that-had-no-undo` — irreversibility in live broadcast; the VideoWriter is the *opposite* (it exists to let you undo), used only as contrast via the DO key's commitment moment.
  - GO-button parallel (Strand Light Palette) mentioned once as kin, not elaborated (that note already owns the command-line story).

### Verification
- Word count (body, image lines stripped): **872** — within 500–900.
- `bun run typecheck` — clean.
- `bun run build` — clean; **340 exhibits + blog + about, 501 pages** (+1 vs. 500, i.e. exactly one new note).
- Rendered link check: `public/blog/the-machine-with-a-key-that-meant-do-it/index.html` contains rewritten hrefs `../../exhibits/philips-videowriter-450/`, `../../exhibits/ibm-office-system-6/`, `../../exhibits/sony-typecorder/`, and one `assets/wiki/philips-videowriter-450-1.jpg`.
- No exhibits added, removed, or edited; `src/data.ts`, `docs/hci-wiki.md` untouched.

### Deliberately not written
- `brother-wp1` is confirmed entirely un-noted, but its natural thesis (decoupling typing from printing / edit-before-print) is already owned by the Typecorder and OS/6 notes, and would need a *new* angle to earn a note. Noted as a future candidate only.
- `genigraphics-100`, `addressograph-cassette-system`, `dasa-mark-18` — verdicts unchanged from prior runs (thin/paired/PowerPoint-only).
- `mailmobile`, `private-eye`, `minsky-sandpaper`, `writehander`, `databar-oscar` — not re-examined this run; no need, one strong note was found.

### Self-critique
- Draft started at 979 words; three mechanical passes to 872. Body is a touch listy in the "verbs with bodies" section but the three-word structure is the thesis, so it earns its space.
- Fixed two goofs before build: an ungrammatical Saramago/Clifton line, and a false closing claim that the machine "had nothing to power down" (it is electronic — replaced with a quieter, accurate line about the screen holding still between keystrokes).
