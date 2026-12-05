# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992

# Run trace — 2026-12-05 scout+curation

Start: collection 337 exhibits. Scanned potential/*/info.json — ZERO active (all archived). No ready backlog.

## Plan
- 3 parallel subagents, fresh angles (memory: well dry at 337; image availability dominant bottleneck).
- Angles: (A) unusual industrial/professional control surfaces; (B) accessibility / assistive embodied computing; (C) weird consumer computation/embodied home devices.
- Manager side: Commons API probes (free), Google Patents meta full URLs (free).

## Execution — 2026-12-05 (continued)

Launched 3 hci-research-subagent tasks with self-authored angles (budget-aware, ≤2 Octen + ≤1 Exa each):
- (A) photographic/darkroom/print-production interfaces — RETURNED EMPTY (hit budget/step ceiling).
- (B) computerized optical/electron/X-ray microscopy & image analysers — returned Magiscan MkII, Kontron SEM-IPS/IBAS, Quantimet 900/970.
- (C) embodied vehicle/rail/outdoor field-work interfaces — returned C-APT (British Rail APT-P) as strongest.

### Verification & triage (manager side, no subagent)
Candidate status against `src/data.ts` (337) + memory deferred lists + image availability:

1. **C-APT Driver Aid System (British Rail APT-P, Plessey, in service 1980-86)** — STRONG.
   - Facts verified against en.wikipedia (Advanced_Passenger_Train) AND primary apt-p.com (R G Latham, "Control - APT").
   - Interaction verified from primary text: transponder hands an 80-bit code to redundant Intel 4004 train-borne units; on approaching a restriction the display changes and "an audible warning sounds which the driver must acknowledge, otherwise the brakes are applied automatically"; fail-safe: if no transponder seen within 1 km, display blanks and an audible warning demands acknowledgement. Two C-APT units per cab as Main/Standby.
   - Image: Commons `File:Driving_cab_of_Advanced_Passenger_Train.jpg` — CC BY 2.0, 4608x3072, Jim (Flickr "APT Cab"), preserved Class 370 at Crewe Heritage Centre. VERIFIED via en.wikipedia API + downloaded & `file`-checked valid JPEG (2.1 MB). Shows the full APT-P driver's desk where the C-APT display + acknowledgement live.
   - Scope note: exhibit is the C-APT *system* framed around the APT-P driver's desk; no free photo of the C-APT display box itself exists (apt-p.com photos are © Latham, not reusable). DECISION: PROMOTE.

2. **Joyce-Loebl Magiscan MkII / Magiscan 2** — REJECT FOR NOW.
   - SMG holds object Y1987.249 (SMG site 403s curl/CloudFront; not fetched). Light-pen mechanism rests on a practitioner memoir (Morris) — NOT in the PubMed abstracts read. No free/CC image found (Commons search: none). DECISION: hold, cannot satisfy image requirement.

3. **Kontron SEM-IPS / IBAS** — REJECT FOR NOW. CANMET 1986 report verified on archive.org, but tablet/stylus claim unverified and no CC image. DECISION: hold.

4. **Quantimet 900/970** — REJECT. Out-of-window nearest artifact is Quantimet 720 (c.1970); Commons has `File:Quantimet720.jpg` (CC BY-SA 4.0) but that artifact is pre-1976 and 900/970 model/year/interface are unverified. DECISION: reject on date/verification.

5. Decca "dodge lever" autopilot, Dickey-John Micro-Trak, Laserplane grade receiver (angle C leads) — unverified, no free images. DECISION: reject.

Net: 1 strong, image-backed, fully-verified candidate (C-APT). To reach ~3 without padding, dispatched ONE more focused subagent (Commons-first, 2 image-backed candidates).

### Second subagent result — DUPLICATES AGAIN
Returned Optacon II and VPL EyePhone/DataGlove — BOTH already full exhibits:
- Optacon II is data.ts line ~1400 + wiki section ~6013 (also assets/wiki/optacon-*.jpg already present; memory line 187 "Promoted 2026-07-20").
- VPL EyePhone/DataGlove is ToC #3; VPL DataSuit is ToC #51.
This is the 4th+ consecutive run of the documented subagent-duplication failure (memory lines 455, 504, 972). Manual verification against src/data.ts saved the day — neither counted.

### Final triage — 2026-12-05
- **C-APT** — verified NEW (grep of src/data.ts/wiki/memory: only the unrelated Ascom QuickFare British Rail ticket machine exists). PROMOTE.
- Optacon II, VPL EyePhone/DataGlove, VPL DataSuit — already in museum. Reject as new.
- Magiscan, Kontron IBAS, Quantimet 900/970, Decca dodge lever, Dickey-John Micro-Trak, Laserplane — insufficient image + unverified. Hold/reject.

Conclusion: Exactly ONE strong, image-backed, fully-verified NEW artifact available this run (C-APT). Agreed not to pad with weak entries. Promote C-APT; report the dry well to the user and ask whether to push harder for a 2nd/3rd with lower-confidence candidates.

### Commons API notes
- 429 rate-limited with default curl UA. Recovers with a descriptive UA + slow requests. Hit rate limits after bursts; throttle ≥4s.
- File-namespace generator search proves which artifacts have FREE images, e.g. `Quantimet720.jpg` (CC BY-SA 4.0).
- SMG collection JSON/HTML 403 via curl (CloudFront) — needs a browser UA / browser tool.
