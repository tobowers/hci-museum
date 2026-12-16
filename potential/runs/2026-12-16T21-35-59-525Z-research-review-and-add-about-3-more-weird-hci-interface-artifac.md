# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992


## Run begins 2026-12-16 (evening)

- Collection state: 343 exhibits (`grep -cE '^\s{4}id: "' src/data.ts`). No active `potential/*/info.json` carried over.
- Fresh-start run. Plan: 3 parallel research subagents on angles NOT already saturated in memory.
- Productive source lessons from memory: Science Museum Group collection (CC BY-NC-SA), Wikimedia Commons API, Internet Archive manual scans. Image-blocked angles to avoid: portable data terminals, industrial process control, military input, drafting digitizers (Summagraphics rebadges), marine nav, lab instruments.

Angles chosen (deliberately in fresh territory):
A. Museum/civic/wayfinding installations of the era (public-building interactive hardware, not kiosks-as-PCs).
B. Child-facing / pedagogy hardware with a weird physical interaction (NOT already-in-museum toys).
C. Optical/perspective tricks and physical-illusion interfaces (pepper's ghost, lenticular, moving-mirror, etc.).

## Outcome: 0 added — zero-addition research run

Collection verified at **343 exhibits** at start and end. `bun run typecheck` clean; `bun run build` → "343 exhibits ... 506 pages", exhibit count unchanged.

### What I checked
1. **Carried backlog** — every "open" lead named in memory (`mailmobile`, `private-eye`, `minsky-sandpaper`, `writehander`, `databar-oscar`) is **already promoted** (confirmed by grepping `src/data.ts`). Only the two image-blocked leads remained: `ncr-skylink` and `acs-spectro-sensor`.
2. **Three parallel research subagents** on fresh angles:
   - *Public/civic wayfinding installations* → returned one image-verified lead, **Electrohome Telidon terminal** (CC BY-SA 3.0), BUT I verified the Commons image is only **221×166** and the interaction model is menu-driven weather retrieval — too weak on both counts. Other proposed leads (Teleguide, IBM InfoWindow, Florsheim) had no verified image; several from the model were confabulated.
   - *Child-facing pedagogy hardware* → **returned EMPTY** (step cap; consistent with the recurring ~1/3 empty subagent rate).
   - *Optical/illusion interfaces* → **returned EMPTY** (same failure mode).
3. **Science Museum Group systematic sweep** (memory's "highest-yield untapped source"): searched touchscreen/kiosk, "number balance", "touch screen manager", Words+ switches. Mostly medical/instrumentation/measuring objects; the interactive survivors (Words+ multi-modal AAC switches) overlap the already-rich AAC family (Lightwriter, sip-and-puff, tongue touch). No clean fresh HCI claim surfaced.
4. **Image-blocked leads re-tested** — Commons API returns nothing for NCR Skylink or Applied Color Systems Spectro-Sensor. Still image-blocked, matching 2026-12-14.

### Decision
Nothing met the bar. Memory is explicit: zero-addition runs are the norm at 343 exhibits and padding the collection is forbidden. I did not add weak candidates (Telidon image too small / interaction too thin; AAC switches duplicate an existing claim). This run produced no new exhibits and no field note (research + review only).

### Budget used
Octen 0/7, Exa 0/2 — the two productive-looking channels (SMG webfetch, Commons API) were free. No budget spent; full budget available to the next run.
