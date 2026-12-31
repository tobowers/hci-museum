# Agent Scout Trace

Topic: research, review, and add about 3 more weird HCI interface artifacts from 1976-1992


## 2026-12-31

- Oriented. `src/data.ts` = **356** ids; wiki intro "three hundred and fifty-six"; consistent. Trace was empty at start.
- Swept `potential/*/` for candidates with on-disk images + active `info.json` not in data.ts → **none** (all info.json archived; scratch dirs `turn-o-matic-m90`, `videoface` have image-but-no-info). telxon-ptc710 already promoted last run.
- Checked memory's "chase once search recovers" leads against data.ts: NCR Skylink, ACS Spectro-Sensor, Datamyte 801, Omnidata Polycorder, Mettler AE163, Kodak Create-A-Print, QWIP, HP 8566A, Game Handler, Johns Hopkins Serial Code Keyboard, Allen-Bradley 1770, Unity Home Manager — NONE present (Telxon/Norand only matches existing `telxon-ptc710`).
- Two leads have existing archived dossiers (research done, NO images): **mettler-ae163** (1983, single sliding control bar + DeltaDisplay stability bar-graph; iF Design Award 1983) and **kodak-create-a-print** (1987 self-service negative-scan + trackball crop kiosk). Free to reuse research; both were likely deferred only for lack of an image.
- Commons text search: found `File:Analytical balance mettler ae-260.jpg` — **1200×1600, Public domain** (US DEA lab photo, 2007). AE260 = same AE series as AE163 with identical control-bar interface → valid representative image. Downloaded + `file`-verified (1200×1600 JPEG). **DECISION: promote mettler-ae163 (candidate #1).**
- NOTE: model cannot view images this run — relying on filename/Commons metadata provenance for identity.
- Hit Wikimedia HTTP **429 rate limit** on repeated `list=search`; pacing requests (~10s) and using direct `titles=`/`imageinfo` where filename known. Commons `list=search` is flaky this session.

- **PROMOTED mettler-ae163 (#1).** Image → `assets/wiki/mettler-ae163-1.jpg` (900×1200, q86 from 1200×1600). data.ts entry (sortYear 1983, tags Control Bar + Analog Indicator). Wiki section + ToC #356 + intro count → "three hundred and fifty-seven". Verified: `bun run build` → 357 exhibits, 526 pages; typecheck clean; `/exhibits/mettler-ae163/` page renders title, image, DeltaDisplay/stability text. 
- Candidate #2 exploration: Kodak Create-A-Print — Commons `minilab`/`photographic enlarger` searches yield no correctly-identified in-window kiosk photo (only modern Noritsu/Fuji minilabs, Arturia Minilab false hits). Other memory leads (NCR Skylink, Spectro-Sensor, QWIP, HP 8566A) all **0 Commons hits** — these are obscure products with no surviving freely-licensed images. Pattern: leads that are *retail/lab products with institutional photography* (like Mettler via US DEA) have images; obscure telecom/field gadgets often don't.
