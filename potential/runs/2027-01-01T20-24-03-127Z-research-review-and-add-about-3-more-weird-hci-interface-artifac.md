# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992


## 2027-01-01

### Phase 0 — orientation
- HEAD `a914d28` (merge of PR #588). `grep -cE '^\s{4}id: "' src/data.ts` = **357**; wiki ToC head reads 356 + Mettler appended → intro count should be "three hundred and fifty-seven". (Note: `grep -c "id: "` = 358 because of the `id: string;` type field — use the indented-row regex only.)
- **Correction to the previous run's record:** `mettler-ae163` IS in `src/data.ts` (row at ~line 4481, promoted 2026-12-31 as #357). The 12-31 trace's "PROMOTED" step is real. BUT the 12-31 run happened *after* the 12-31 morning run that promoted von Kempelen as #356; the wiki intro sentence was never re-bumped from "three hundred and fifty-six". This run fixes it to "three hundred and fifty-seven" (skill rule: intro = `grep -cE '^\s{4}id: "'`).

### Phase 0b — archived-backlog sweep (free, no budget)
- Enumerated every `potential/*/info.json` and `potential/*/info.json.archived` whose **directory name** is not an id in `data.ts` → 20 hits.
- Triaged all 20: 15 are *slug aliases* of promoted exhibits (`alphie-robot`→`playskool-alphie`, `super-action-controller`→`coleco-super-action-controller`, `technophone-excell`→`technophone-excell-pc105t`, `collins-efis`→`collins-efis-glass-cockpit`, etc.). Of the rest: `grass-valley-110` = dup of `grass-valley-1600` (T-bar); `fingerworks-touchstream` = 2001, OUT OF WINDOW; `childrens-discovery-system` = print-overlay dup; `super-action-controller` already promoted. Nothing new to promote from the archived pool (consistent with 12-30's "archived backlog exhausted").
- Memory line 1169 still says "357 is current, archived pool dead" — it was right about the pool but the very next line's context had `mettler` promoted after it. No action needed beyond the count fix.

### Phase 0c — carried leads re-triage
- The two 10-27/12-31 image-blocked leads with full archived dossiers are the **only** pre-researched, in-window, interactionally-strong candidates left: `quote-coin-op-terminal` (1976) and `kodak-create-a-print` (1987).
- `quote-coin-op-terminal`: the "coin-drop pays for a timed slice of a mainframe" ritual is genuinely odd but is a *payment* ritual, not an interface claim, and 1976 stock-quote terminals (Quotron etc.) are a thin family — parking it, not promoting it.
- `ncr-skylink`, `acs-spectro-sensor`, `qwip` — all 0 Commons hits historically; not retried.

### Phase 1 — search (budget)
- **Octen 3/7 consumed.** All three were *verification* queries against already-carried leads, not discovery:
  1. `Talk TV 1984 Sony-Digital Research ...` → empty (the one solid hit was a generic remote-control history article; Talk TV's set-top-box remote is undocumented in free sources). **Dropped** as a candidate.
  2. `Mettler AE163 ... control bar` → confirmed the AE163 is *part of the AE line* sharing the single aluminum Start-bar + DeltaDisplay design (used as a source citation only; exhibit already promoted).
  3. `Kodak Create-A-Print ...` → **excellent**: Kodak's own milestone page + a *Time* magazine 1987 "INNOVATIONS" piece with primary description ("accepts negatives much the way automated tellers digest bank cards… viewing the film's positive image on a 13-in. colour monitor, consumers can crop the photo, zoom in or out and adjust its angle") + the fact it appeared in US photo shops in summer 1987. Confirmed 1987 (not 1988 — the Kodak photography-history page says 1988 for the *retail rollout*; the Time piece dates the debut to 1987). Used 1987.
- **Exa 0/2.**

### Phase 2 — decision
- Promote **kodak-create-a-print (1987)** as the run's single addition. Rationale: it is the only candidate left that makes an *interaction claim* nobody in the museum makes — the customer, not the lab technician, becomes the operator of the production machinery, and the whole job is one continuous analog crop/zoom/rotate adjustment on a live positive image before committing film to chemistry. Every existing consumer-terminal exhibit (ATM, self-ticket, self-photo-booth, QuickFare) ends at *dispensing*; this one ends at *manufacturing a custom object to spec in five minutes*. No near-neighbour: `polaroid-palette` is colour output from a messianic host computer; `kodak-komstar` is COM microfilm recording; the minilab (Noritsu QSS, 1979) is a behind-the-counter machine the public never touches. Distinct from all three.
- Honest note: I could not surface the 1987 machine's exact control hardware in free sources (the archived dossier says "trackball"; the Time piece says "crop / zoom / adjust angle" on a 13-in monitor but does not name the transducer). I will write the exhibit as *analog crop-and-commit* and not assert "trackball" unless the wiki uses it with the caveat. This is the honest-captioning precedent (Collins EFIS, Amana).

### Phase 3 — promotion plan (manual, per memory)
1. Image: hunt in Commons `list=search` (blocked this session) → fall back to `titles=` exact-name probes for known Kodak kiosk/minilab filenames, or archive.org / Kodak-heritage scans. If no *Create-A-Print* image exists, use a representative **1980s 35mm enlargement/minilab or photo-shop kiosk** photo with an honest caption (the 747-400 PFD precedent).
2. Copy → `assets/wiki/kodak-create-a-print-1.jpg` (~1200px, q86, `file`-verify).
3. Insert `Exhibit` before closing `];` (sortYear 1987, title WITHOUT trailing year).
4. Append wiki `## ... (1987)` section at END; ToC `357.`; intro → "three hundred and fifty-eight".
5. `info.json.archived` stays archived (already is).
6. typecheck + build → expect 358 exhibits, zero warnings.
