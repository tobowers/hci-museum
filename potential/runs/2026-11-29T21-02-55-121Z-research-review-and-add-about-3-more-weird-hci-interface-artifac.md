# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992

## Run start
- Repo clean. 335 exhibits in src/data.ts; wiki intro count says 335 (correct). ToC has 331 entries + 3 added (328-330) — ToC drift noted.
- potential/: 351 dirs, 336 archived info.json, ZERO active info.json → no ready backlog.
- No half-promoted leftovers (wiki sections == data.ts count).
- Strategy: 3 fresh angles avoiding known-blocked categories (lab instruments, portable data terminals, security hardware, braille/tactile displays, music-HCI, scanning/OCR, fax, videotex, POS/kiosk).

## Research round 1 (3 parallel subagents)
- Angle A (postal/document-handling machines): subagent hit step limit. Best image-verified find = IBM 3890 Document Processor (CC BY 4.0 Commons, National Australia Bank)... but its reject-keying was OFFLINE, not inline — HCI model collapses to ordinary key-entry. DEFER.
  - Noted lead: Ziptronic Mail Translator (National Data Industries c.1973-76), USPS MPLSM 20-key consoles (60 letters/min, NPM copyright). Both image- or year-blocked.
- Angle B (medical imaging consoles): subagent hit step limit. EMI CT5005 viewing console (1975, image not free), ATL ultrasound panel design patent USD280762 (1982/85, PD drawing — but interaction inferred from product class, not sourced for this model), CT window/level knob pair (no sourced artifact). 0 promotable.
- Angle C (patch-panel / analog computing interfaces): subagent hit step limit but surfaced the strongest lead of the run:
  - **MIT Automatic Switching Matrix (US4215420 / US4326191)** — computer drives a solenoid over a 2,500-aperture pin board, plugs the patch ITSELF; knockout board ejects all pins to reset. INVERTS Synthi AKS (human pushes pins). Non-music. PD patent drawings certain.
  - Telefunken RAT 700/2 (1961) — colour-coded banana-jack board, CHM, CC BY 2.0 image. Year outside window.
  - ARP 2500 (1970-81) — sliding-matrix switches (different grammar from pins), PD image. Music saturated.
- Octen budget: ~6/7 used by subagents. Exa: 0/2.

## Decision
- Verify MIT automatic switching matrix directly (patent text + figures). It is the only non-music, in-window, clearly-non-Synthi patch artifact with guaranteed public-domain documentation.
- Need 2 more candidates from new angles; avoid scouting with subagents again (all three hit step caps). Use direct fetches + Commons API.
