# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992

# Run trace — 2026-11-28

## Orientation
- HEAD: 23b09ff (skills-only merge). No new promotions since 2026-11-27 batch (SAL-MAR etc.).
- data.ts exhibit count: 334.
- Scanned potential/*/info.json → ONE active: `tandata-td1400` (Tandata TD1400 / Homelink Keypad, 1983).
  - Verified NOT in src/data.ts or docs/hci-wiki.md, so it is a genuine ready candidate (not a stale leftover).
  - Has local `photo.jpg` (needs `file` verification) → image path viable.

## Tandata TD1400 — assessed, NOT promoted
- Facts confirmed (Wikipedia "Online banking"): Homelink launched Sept 1982 restricted, national 1983; Nottingham Building Society + Bank of Scotland + BT Prestel; Tandata Td1400 wireless keypad + TV + phone line; payments initially settled by cheque.
- BLOCKER: only available hero image is 250x333 (below museum norm); Commons `File:Prestel-Terminal.jpg` CC BY-SA 3.0 Wiffy matches device but is tiny.
- Also redundant: Minitel, Bildschirmtext, CAPTAIN/NEC NTX-5000, Northern Telecom Displayphone already cover the videotex-family angle; TD1400's unique hook (detachable infrared keypad) doesn't outweigh low-res hero + family overlap.
- Action: archived as `potential/tandata-td1400/info.json.archived`. Kept photo.jpg.

## Research subagents (3 launched in parallel)
- Clinical/surgical input subagent: returned EMPTY result (no usable output) — spent 0 budget. Do not retry blindly.
- Physical-token/currency subagent: used 1 Octen + 1 Exa. Surfaced Votomatic III (STRONG, CC0 Smithsonian imgs), VingCard hotel lock (image unverified), lever machines (pre-1976), Community Memory (1975 borderline).
- Network-ritual subagent: used 1 Octen. Surfaced NCR WaveLAN (1990, CC BY-SA/PD card imgs but no antenna photo), NTT Netmate D64 (CC BY-SA 4.0, collector photo), Acorn ANE01 Teletext Adapter (~1983, CC BY-SA 3.0), Transit receiver (pre-1976, fails).

## Promotion: Votomatic III (1 of 3 target) — DONE
- Chose Votomatic III: CC0, huge Smithsonian-sourced images (5334x5747 standing, 4835x5747 detail), distinct anti-DRE interaction (stylus + chad = physical document, no electronics in marker), non-redundant vs Microvote MV-464 (push-button DRE already in museum).
- Verified both Commons files: real JPEGs; license CC0 via API.
- Render: standing 4835x6825 -> 1200x1694 q86 -> assets/wiki/votomatic-iii-1.jpg (99 KB).
- data.ts: added `votomatic-iii` entry before `];` (year 1990, honest "ca. 1990 Smithsonian catalog" caveat).
- wiki: new section after Microvote; ToC line 331 added (ToC previously lagged at 330 — left as-is, appended from there); intro count three hundred and thirty-four -> thirty-five.
- potential/votomatic-iii/info.json.archived written with sources + license.
- Validation: `bun run typecheck` clean; `bun run build` -> "335 exhibits + blog + about, 484 pages"; public/exhibits/votomatic-iii + og image + asset all present.

## Backlog / next candidates (not promoted this run)
- WaveLAN (1990): strong museum value but hero image is just the ISA card (no antenna). If we accept an "adapter card" hero, promote later.
- NTT Netmate D64 (1990): unique billing-on-hangup readout; only collector photo (CC BY-SA 4.0) — provenance weaker.
- Acorn ANE01 Teletext Adapter (~1983): thumbwheel-tuning-to-get-data ritual; CC BY-SA 3.0 images available; date inferred.
- VingCard lock (1977/78): needs license-verified image; Commons was rate-limited.
- ToC drift: ToC had 330 entries while collection had 334 — 4 exhibits were added without ToC lines in a prior run. Worth a one-off repair later.
