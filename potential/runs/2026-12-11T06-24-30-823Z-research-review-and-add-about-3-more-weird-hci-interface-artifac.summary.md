Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992

Trace: potential/runs/2026-12-11T06-24-30-823Z-research-review-and-add-about-3-more-weird-hci-interface-artifac.md

## Result

Shipped **1** new exhibit (341 total, up from 340):

- **StereoGraphics CrystalEyes (1988)** — the first successful active-shutter stereo eyewear for workstations/VR. Weird/embodied angle: the on-switch is unfolding the temple arms; coin cells sit in a swing-out hinge holder; a small LED above the right lens reports battery; the shutters are synchronised to the video field rate by an infrared beam from the monitor's top edge.

The other two research subagents returned empty reports. The manager's own follow-up angles (Macbeth color-viewe booth / print densitometer; Videk MegaGrab) were all **image-blocked** — no freely-licensed period-sourced image exists on Wikimedia Commons. Crucially, the shared Octen budget was exhausted (7/7) during this verification, so no further scouting was possible this run. Shipping one well-sourced artifact rather than fabricating a second was the right call.

## Changed Files

```text
M docs/hci-wiki.md
M src/data.ts
?? assets/wiki/stereographics-crystaleyes-1.jpg
?? potential/runs/2026-12-11T06-24-30-823Z-research-review-and-add-about-3-more-weird-hci-interface-artifac.md
?? potential/runs/2026-12-11T06-24-30-823Z-research-review-and-add-about-3-more-weird-hci-interface-artifac.summary.md
```

## Verification

- PASS: `bun run typecheck`

```text
$ tsc --noEmit
```
- PASS: `bun run build`

```text
Built static site to /home/runner/work/hci-museum/hci-museum/public (341 exhibits + blog + about, 500 pages)
$ bun scripts/build-site.ts
```
