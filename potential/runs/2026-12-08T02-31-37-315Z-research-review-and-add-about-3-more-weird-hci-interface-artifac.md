# Run trace — 2026-12-08 — research, review, add ~3 weird HCI artifacts (1976–1992)

## Start
- Collection count: 337 exhibits (`grep -cE '^\s{4}id: "' src/data.ts`).
- Checked `potential/*/info.json` for active ready candidates: NONE (all archived).
- Recent memory tail: last promotions 11-24 (linn-9000, drumulator, oberheim-prommer), 11-25 (zeiss-planicomp-p33, csr-fahrsimulator), 11-27 (sal-mar-construction), 11-28 (kodak-komstar), 11-29 (linn-9000 note), 11-30 (talking-signs note).
- Noted from memory: 126 exhibits unlinked in blog but most in saturated families. Must filter by *new interaction claim*, not count.
- Well known thin. Plan: 3 fresh angles chosen to avoid saturated families (music controllers, game pads, gloves, speech toys, robots, DORs, display mechanisms, tactile/braille, videotex terminals).

## Plan
Three parallel research subagents, each 1–2 Octen searches max:
- A: Industrial / scientific / measurement — non-CAD professional instruments with strange controls (but avoid check-digit things already done: TNC, 7854, Fluke, Rockland, Mettler, HP 8566A).
- B: Odd consumer / retail / public-space terminals not yet covered — kiosk, coin-op information, point-of-sale beyond registers, library/filing systems.
- C: Embodied real-time control / vehicle / aviation / nautical / military-adjacent (still consumer or research if possible) — continuous multi-axis, foot/hand combined, etc. Avoiding stereoplotters and simulators already covered.

Then review, image-verify via Commons API (free), build info.json, promote strongest, verify, write summary.

## Progress — 2026-12-08
- Launched 3 research subagents (A: scientific instruments, B: public/retail terminals, C: embodied controllers). All three hit the Wikimedia 429 wall (they omitted a User-Agent); A and C returned honest "no solid candidate" reports, B returned junk. Lesson: subagents must send a UA; Commons works fine manually with `-A "BeepyCurator/1.0 (contact@...)"`.
- Octen budget then EXHAUSTED (7/7 used by subagents). Switching to free-only: Wikipedia REST/action API, Commons API, file download verification.
- Tested free Commons API manually with UA: WORKS (HTTP 200). Categories + file metadata + imageinfo all good.
- Checked candidate leads from memory (mailmobile, aesthedes, selectavision, beocenter, minsky-sandpaper): ALL already exhibits WITH blog notes — genuinely dry for those.
- Probed new families: gloves/VR (Power Glove/DataGlove/VPL) heavily covered; Sega Activator 1993 out-of-window; Thrustmaster/SpaceBall absent but no Commons category/images.
- RESOLVED on **F-16 side-stick controller (1978)**:
  - Wikipedia F-16 intro: "key features include ... a side-stick ... and the first use of a relaxed static stability/fly-by-wire flight control system"; introduced 1978. Side-stick Wikipedia: "Only one hand is required"; "use of side sticks became possible by mid-1970s with ... fly-by-wire".
  - Image: `File:F16 ohjaamo.jpg` — CC BY 3.0, 1280×960, author Edvard Majakari, own work. Categories include BOTH `F-16 Fighting Falcon cockpits` AND `Side-sticks` → canonically depicts the side-stick. Downloaded + `file`-verified valid JPEG.
  - Absent from data.ts (Airbus/F-16/sidestick/fly-by-wire all 0 hits). Glass-cockpit/EFIS lineage exists but is display-only; the side-stick is the missing INPUT artifact.
  - Fit note: this is a whole-cockpit artifact (photograph), representing the side-stick control channel, not the full aircraft. Precedent allows installation/room-scale artifacts if the interaction is legible.
