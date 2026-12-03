# Measurements — 2026-12-02

All values read from the live pages or from source at the deployed commit. Nothing here is estimated.

## Cross-surface

| Fact | Value | Source |
|---|---|---|
| Homepage h1 at 1440 | **60.48px** | `getComputedStyle(h1).fontSize` |
| Helm h1 at 1440 | **74.88px** | same |
| Kit display step | **74.88px** | `brand-tokens.json` |
| Homepage h1 at 390 | **40px**, 5 rendered lines, `WORK` orphaned on line 3 | screenshot `hgc-390.png` |
| Helm h1 at 390 | **42.9px**, 2 lines | same |
| Ground (light) | `rgb(166,179,188)` `#A6B3BC` | computed body background, all three surfaces |
| Ground (dark) | `rgb(20,24,26)` `#14181A` | hgc dark, port dark |
| Lowest text contrast on www | **4.79** (`#38424A` on slate, 14px) — passes | computed walk of every text node |
| Lowest text contrast on helm | **4.79** — passes | same |
| Lowest text contrast on port | **3.53** (`#475569` on slate, 14px) — **fails 4.5** | same |
| Motif polygon, website | `--link-shape-button: polygon(14px 0, 100% 0, 100% 100%, 14px 100%, 14px 64%, 0 64%, 0 36%, 14px 36%)` | `globals.css:222` at `9ea2a4c` |
| Motif polygon, helm | identical polygon | `door.css:668`, `site.css:874` |
| Motif polygon, port | no `clip-path` button; tab is a separate element/rule | `app.css` grep, no `polygon(` in button rules |
| Stage clip | `polygon(0 96px, 96px 96px, 96px 0, 100% 0, 100% 100%, 0 100%)` — a 96×96 corner cut | `globals.css:242` |
| Mark mask | `x=8 y=43 w=7 h=34` — a slot **into** the left stem | `logos/harbor/mark-light.svg` |

## Homepage geometry at 1440×900

| Element | Box | Consequence |
|---|---|---|
| h1 | x 105, y 212, w 1028, h 109 | two lines, 60.48px |
| Lead paragraph | x 105, w 462 | 462px column inside a 1216px content width |
| Primary CTA "See Helm" | 148 × 44 | the only control at the 44px floor |
| Hero stage | x 105, **y 970**, 1216 × 598 | starts **70px below a 900px fold**; no product in the first screen |
| "Take the free 8-minute check" | 247 × **29** | under 44 |
| "Approve" controls in the figure | 85 × **32** | under 44 |
| Footer lockups | 24 high | under 44 |

## Helm at 390

| Element | Box |
|---|---|
| "Talk to the engineer" | 116 × **26** |
| "Workspace sign in" | 110 × **26** |
| Footer links | 24–26 high |
| Contrast, lowest | 4.79 — passes |

## Port at 390

| Element | Box / value |
|---|---|
| "Free tier, no card required…" | `#475569` on `#A6B3BC` = **3.53:1**, 14px |
| "Browse the sources →" | 132 × 27 |
| "See the Helm page →" | 132 × 27 |
| Tool identifier in the code block | wraps mid-token: `…_opportunities_i` / `n_naics_window` |

## Brand kit gate

`node build_brandkit.mjs --check` → **exit 1, 5 FAIL**:

1. manifest missing 4 files (email signature, two square logos, document chassis v2)
2. manifest lists 40 files that are gone
3. stale Geist claim in `REVIEW-2026-12-02-voss.md:137`
4. stale Geist claim in `DOCUMENT-BRAND-SPEC-2026-11-30.md:143`
5. stale Geist claim in `capability-v1-SPEC-2026-11-30.md:21`

Site gate `npm run brand:check` → PASS, but reports kit `2026-12.6` against kit `2026-12.8`. The gate never
compares versions, so the drift is silent.
