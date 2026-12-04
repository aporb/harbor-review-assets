# HARBOR review assets

Screenshots and measurement records for HARBOR public-surface reviews.

**Scope:** public pages only — `www.harborgovcon.com`, `harborinitiative.com`, `helm.harborgovcon.com`,
`port.harborgovcon.com`. No client data, no dashboards, no authenticated surface, no secrets.

**Why this repo exists:** GitHub has no API for attaching images to an issue, and images served from a
private repository do not render in an issue body. A public repository of public-page screenshots is the
one path that renders inline everywhere, including in a phone browser.

## 2026-12-02 — baseline

Captured from production at `harbor-website@9ea2a4c`, `harbor-helm@b2978b0`, `harbor-port@b95f082`.

| File | Surface | Viewport | Theme |
|---|---|---|---|
| `hgc-1440.png` | www.harborgovcon.com | 1440×900 | light |
| `hgc-1440-dark.png` | www.harborgovcon.com | 1440×900 | dark |
| `hgc-390.png` | www.harborgovcon.com | 390×844 | light |
| `hini-1440.png` | harborinitiative.com | 1440×900 | light |
| `hini-390.png` | harborinitiative.com | 390×844 | light |
| `helm-1440.png` | helm.harborgovcon.com | 1440×900 | light |
| `helm-390.png` | helm.harborgovcon.com | 390×844 | light |
| `port-1440.png` | port.harborgovcon.com | 1440×900 | light |
| `port-390.png` | port.harborgovcon.com | 390×844 | light |

`hini-390.png` is byte-identical to `hgc-390.png` (sha256 `a6df9fd6…`): harborinitiative.com serves the
same deployment, which is decision DOMAIN-02 (#248) — the cutover is scheduled, not done.

Measurements are in `MEASUREMENTS.md`. Method: headless Chrome via CDP, `Emulation.setDeviceMetricsOverride`
at the real viewport, `Page.captureScreenshot` with `captureBeyondViewport: false`; contrast computed from
resolved `color` and the nearest opaque ancestor background.

## 2026-12-03 — #283 display rule at 390

Full-page renders of `/` from the local `fix/283-display-rule` branch at `1707b25` (base `9ea2a4c`),
built and served locally with `next start`. They show the phone display step at 32px with
`text-wrap: balance`. Post-fix line maps (`Range`-based, `scripts/audit-ui.mjs`): **390 → 4 lines,
no single-word line; 1440 → 2 lines.**

| File | Surface | Viewport | Theme |
|---|---|---|---|
| `hgc-390-light-283.png` | www home | 390×844 | light |
| `hgc-390-dark-283.png` | www home | 390×844 | dark |
| `hgc-1440-light-283.png` | www home | 1440×900 | light |
| `hgc-1440-dark-283.png` | www home | 1440×900 | dark |

The pre-fix baseline at 390 is `shots/2026-12-02/hgc-390.png` (40px, five lines, `WORK` orphaned).

## 2026-12-03 — #285 two-column hero

Renders of `/` from the local `feat/285-hero-grid` branch at `271349e` (base `9ea2a4c`, sheet
cherry-picked as `eacfe2c`), built with `npm run build` and served with `next start`. The signed grid
(`docs/design/ART-DIRECTION-2026-12.md` §Hero grid, PR #291) puts the eyebrow and two-line H1 above a
row: the lead column at the 655 px measure and the approval figure in the rest of the row, bleeding to
the viewport's right edge and sitting on the section seam at ≥1400.

Production probe at 1440 × 780 with a 1425 px client width (classic scrollbar): `leadTop` = `figureTop`
= **353.14** (< 780); tracks **655.00 : 617.50** with a **48 px** gutter; figure right gap **0**; stage
bottom gap **0**; stage height **550**. At 1400 × 780: **655.00 : 597.50**. At 1399 the row is
`display: block`. At 390 × 844 (390 client): eyebrow 144.00 → H1 178.89 → lead 382.89 → actions 614.06
→ figure 739.56, figure **358 px** wide, no horizontal scroll. SPEC-24: **0 HIGH**, taste **8.0**.

| File | Surface | Viewport | Theme |
|---|---|---|---|
| `hgc-1440-first-screen-285.png` | www home, first screen | 1440×780 | light |
| `hgc-390-first-screen-285.png` | www home, first screen | 390×844 | light |
| `hgc-figure-600-285.png` | the approval figure, 600 px crop | — | light |
| `hgc-seam-1440-285.png` | the section seam under the stage | 1440 | light |
| `hgc-approve-focus-285.png` | Approve, `:focus-visible` ring | — | light |
| `hgc-375-light-285.png` / `hgc-375-dark-285.png` | www home, full page | 375×812 | light / dark |
| `hgc-768-light-285.png` / `hgc-768-dark-285.png` | www home, full page | 768×1024 | light / dark |
| `hgc-1440-light-285.png` / `hgc-1440-dark-285.png` | www home, full page | 1440×900 | light / dark |

## 2026-12-04 — SD6 numerals (halloran, card `t_5112f899`)

Renders of the two edited lists from the local `wt/t_5112f899` branch at `245768a` (base `d9a715a`),
production build served with `next start`. Five crops per the SD6 ruling on `t_14020014`: `/engagements`
with the `01–06` markers deleted, `/framework` with its numeral moved onto the name's line at 390, and
the home ladder unchanged (the only change to `sections.tsx` is a comment).

Measured: `/engagements` list `765.34 → 604px` at 390 and rows unchanged at `61.5px` at 1440;
`/framework` list `765.34 → 656.5px` at 390 with the numeral `5px` below its name's top (was `26.89px`
above, on a row of its own); `scrollWidth − clientWidth = 0` at 375/390/1440 in both themes.

| File | Surface | Viewport | Theme |
|---|---|---|---|
| `sd6-engagements-1440-light.png` / `sd6-engagements-1440-dark.png` | `/engagements` scopes list | 1440×900 | light / dark |
| `sd6-engagements-390-light.png` / `sd6-engagements-390-dark.png` | `/engagements` scopes list | 390×844 | light / dark |
| `sd6-framework-1440-light.png` / `sd6-framework-1440-dark.png` | `/framework` six steps | 1440×900 | light / dark |
| `sd6-framework-390-light.png` / `sd6-framework-390-dark.png` | `/framework` six steps | 390×844 | light / dark |
| `sd6-home-ladder-1440-light.png` | home `LadderBand`, unchanged | 1440×900 | light |
