# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992


## Run start 2026-12-11
- Repo at HEAD 51ff757 (single squashed commit, no prior history). `grep -cE '^\s{4}id: "' src/data.ts` = **340 exhibits**. Build from 12-10 run: 340 exhibits, 498 pages.
- `ls potential/*/info.json` → **NONE active** (no ready half-promoted candidates).
- Note: 12-10 run partially aborted (Actions timeout) but its 2 adds (IBM Office System/6, Philips VideoWriter 450) ARE in data.ts + wiki + assets. No uncommitted content work pending.
- Plan: 3 parallel research subagents (fresh angles), 2 Octen each max. Then free Commons verification, pick strongest, promote manually (script known-buggy: no image copy, no data.ts, no ToC).

## Research subagents (3 launched in parallel)
- Subagent A (calibration/inspection/measurement): returned ONE solid candidate — StereoGraphics CrystalEyes (1988), with 3 verified freely-licensed Commons images. Also flagged Videk MegaGrab (image-blocked, year unconfirmed) and a Macbeth color-viewing-booth / print-densitometer gap.
- Subagent B (physical program state — pinboards/peg timers): returned EMPTY report (budget/it returned no text).
- Subagent C (A/V production hardware): returned EMPTY report.

## Manager verification (free Commons)
- CrystalEyes confirmed NOT in museum (only head-worn stereo entry is VPL EyePhone/DataGlove). Three Commons files verified via API: `CrystalEyes_shutter_glasses.jpg` (PD), `Crystal_eyes_stereographics_IMG_4201.jpg` / `_4202.jpg` (CC BY-SA 2.0 FR, Rama & Musée Bolo).
- Octen budget: 6/7 on first probe (Macbeth Spectralight), 7/7 after the one remaining probe (Macbeth RD-918 densitometer). Hard-capped.
- Macbeth densitometer / color booth: NO free period-1990s-or-earlier image on Commons (`Densitometer 01.jpg` is a modern GretagMacbeth D19C, CC BY-SA 2.5 — out of period). => image-blocked, do not promote.
- Videk MegaGrab: image-blocked + year unconfirmed => research TODO, not shipped.

## Outcome
Shipped 1 exhibit: **StereoGraphics CrystalEyes (1988)**. Weird/embodied angle: the glasses' on-switch is unfolding the temples; batteries in a swing-out hinge holder; an IR beam syncs LCD shutters to the field rate. Image `assets/wiki/stereographics-crystaleyes-1.jpg` (5616x3744, verified JPEG).
Manual promotion (script known-buggy): data.ts entry + wiki ToC line 344 + intro count 340→341 + new wiki section after VideoWriter. No active info.json for this slug (research came from subagent, not a potential/ folder).
