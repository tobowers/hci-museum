# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992

# Run trace — 2026-12-13 research + promotion

## Orientation
- Repo HEAD 2bdddbc. Collection count (grep -cE '^\s{4}id: "' src/data.ts) = 340 exhibits.
- Blog notes: 158 files in docs/blog/.
- Scanned potential/*/info.json: ZERO active info.json (all 339 archived). No ready unpromoted candidates from aborted prior runs.
- Memory read. Known open un-noted exhibits: addressograph-cassette-system, genigraphics-100 (PowerPoint/service-bureau angle only), dasa-mark-18 (weak). Well reported thin but angle-dependent.

## Plan
- 3 research subagents, fresh angles not yet saturated. Candidates:
  A. Embodied control surfaces / unusual physical-property sensing (magnetostriction, fluid, mechanical linkage) not covered.
  B. Public-transport / fare-collection / turnstile and access-control HCI (check zeng range: fare boxes, automats).
  C. Animal/plant/organic or non-human-in-the-loop computer interfaces.
- Verify every candidate against src/data.ts + memory exclusion list. Commons image check is free.

## Research results
- Subagent A (embodied property sensing): NO novel verified candidate. Confirmed already-in-museum: Spaceball, Atari Mindlink, TrackPoint, Summagraphics. Warned Grok-cited patent numbers were fabricated (verified two were unrelated). Unspent: Exa.
- Subagent B (public self-service): 2 usable leads — Cale Industri automatic ticket machine (US3952850A, 1976) and French coin-operated book dispenser (FR2467449A1, 1979, patent-only/no hardware). Rejected Bibliofoon (1961-65, out of window) and generic ATMs.
- Subagent C (non-human / non-standard users): returned EMPTY.
- Budget: Octen exhausted by subagents (B hit OctenBudgetExceeded on its 2nd). I used ZERO Octen/Exa this session; all verification via free web (Google Patents, Commons API).

## Candidate verification
- Cale ticket machine: PATENT FULL TEXT read. Confirms interface claims: TTL central unit; display unit flashes expiry (vs steady current time); "reconsidering" == refund button returning coins from mechanical escrow; drum printer w/ radially-displaceable rubber types produces DUPLICATE ticket (one on windshield, one kept); programmable read-only "data table" for coin→time conversion. Inventors Carl-Axel Andersson & Bela Farkas; assignee Cale Industri AB; priority 1974-01-21 SE, granted 1976-04-27.
- Image: File:Cale_parkeringsautomat.jpg CC BY-SA 4.0, 605x1200, desc "Parkeringsautomat med myntinkast för 1- och 5-kronor..." (coin-only museum unit). VERIFY-DATE caveat: the photo is a period coin-only production unit; the flashing-display/refund TTL behaviour is documented by the patent, not this specific unit. Will caption honestly.
- Not in museum: grep of src/data.ts + wiki for cale/parking/pay-and-display/ticket machine = no collision. Nearest neighbour = Ascom QuickFare (rail ticket, physical notched token) — distinct (Cale = parking, printed paper ticket + refund escrow + dual-purpose memory display).
- Scope decision: promoting ONE artifact, done well. Book dispenser is a paper proposal with no hardware; rest of well is saturated.
