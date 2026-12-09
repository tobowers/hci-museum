# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992


## Run start

- Collection: 338 exhibits (src/data.ts `id:` count). Wiki intro says "three hundred and thirty-eight" — consistent.
- potential/*/info.json scan: exactly one ACTIVE info.json, `f16-side-stick` — verified ALREADY fully promoted (data.ts:4248, wiki:14661, ToC:347, both images in assets/wiki, referenced). Archived to `info.json.archived` (recurring stale-leftover trap).
- Enumerated orphan images in assets/wiki (used vs. present) — large list, checked later against candidate slugs.
- Launching 3 fresh research angles in parallel (Octen budget 7; 2 max per subagent).

## Fatal Error

```json
{
  "name": "Error",
  "message": "opencode model error: {\"name\":\"MessageAbortedError\",\"data\":{\"message\":\"Aborted\"}}",
  "stack": "Error: opencode model error: {\"name\":\"MessageAbortedError\",\"data\":{\"message\":\"Aborted\"}}\n    at opencodeText (/home/runner/work/hci-museum/hci-museum/scripts/opencode-runner.ts:453:38)\n    at async main (unknown)"
}
```

## Recovery Check: bun run typecheck

Result: PASS

```text
$ tsc --noEmit
```

## Recovery Check: bun run build

Result: PASS

```text
Built static site to /home/runner/work/hci-museum/hci-museum/public (338 exhibits + blog + about, 496 pages)
$ bun scripts/build-site.ts
```
