# Blog Agent Trace

Topic: write one Field Note if there is a worthwhile story from recent collection activity


## Decision

**No genuine "recent activity" hook.** The two freshest Science Museum additions (2026-12-16 *Robotics Japan*: `panasonic-portrait-drawing-robot`, `komatsu-dancing-lion`) are BOTH already named in `the-portrait-drawn-in-order-of-pressure.md` (which even discusses the lion by way of contrast). The 2026-12-20 addition `langenscheidt-alpha-8` already has `the-dictionary-you-scroll-by-hand.md`. So a "recent" story could only be forced by re-covering something already covered — declined.

**Chose instead the best uncovered interaction claim from the backlog:** the Convolvotron (1988). Systematic sweep — every slug NOT linked via `exhibits/<slug>/` in any note — surfaced ~100 exhibits with no dedicated note. Of those, checked for near-neighbours in saturated channels:
- Spatial-audio/HRTF angle is genuinely unclaimed. Existing audio notes cover breath-controlled whoopee (`the-breath-that-was-the-sound`) and the junked synth; the only `binaural` mentions are incidental (TELESAR telepresence, TALKING SIGNS). No note anywhere discusses HRTF convolution or the *whose-ears-are-these* claim.

**The specific claim (not the gadget):** to make a phantom sound, the machine must borrow a real human's measured ear — so the listener briefly hears through someone else's pinna, and only fails visibly-as-wrongness. This is the distinctive HCI point (head = input, changing stereo field = output) and the small-original-observation spine (the filter you never knew you ran, swappable).

**Avoided:** output-mechanism, physical-token, music-HCI, body-interface, scanning, text-entry, machine-as-other, medium-as-interface families. Convolvotron sits adjacent to body-interface but the claim is *auditory-space-as-interface*, not the body-sensor strand.

**Near-neighbour links** kept to exhibit pages (verified): `convolvotron`, `vpl-datasuit`, `headmaster` — all confirmed against data.ts. Dropped the tempting blog-internal cross-links in favour of exhibit links per the linking convention.

**Image:** reused existing `assets/wiki/convolvotron-1.jpg` (SIGGRAPH 1991 demo). No new asset.

## Checks
- Word count (alt/caption stripped): 853 — in range.
- `bun run typecheck`: clean.
- `bun run build`: 344 exhibits, **509 → 510 pages (+1)** exactly, as expected for one post.
- All exhibit links resolve to data.ts slugs.

## Side-finding for future runs
A mechanically-noted "un-noted" list was NOT pre-supplied this run; I derived it by diffing all `slug:` values against `exhibits/<slug>/` links in `docs/blog/`. That derived list (~100) is a durable map: many are genuinely un-noted but several sit in saturated families (see memory), so still triage per-candidate, not en masse.
