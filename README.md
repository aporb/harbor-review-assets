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
