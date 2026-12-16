# STATUS.md — deepseek-peak-widget

Updated: 2026-12-16 02:08 Europe/Budapest

## State

**LIVE in the Control UI + published to ClawHub (`@overlordhu/openclaw-deepseek-peak-widget` v1.1.1).**

## v1.1.1 (2026-12-16)

- Re-verified `chinesePublicHolidays` against the official 2027 State Council
  notice (国办发明电〔2026〕10号, published 2026-11-05): **no changes** — the file's
  2027 weekdays match exactly. 2026 official; 2028/2029 remain projected.
- Republished from the npm-package build (`db852216…`, hash-sync vs the git-install
  build `3c85d068…` used for v1.1.0). No functional change.
- Reinstalled with `--accept-capabilities` (gateway now requires capability consent
  on version change).

## v1.1.0 (2026-12-16)

- Fixed the sidebar navigation icon: `icon: "chart"` was an invalid built-in icon
  name (unknown → generic `plug`), changed to `icon: "barChart"`.
- Rebuilt (content-hash `controlUi` bundle regenerated), 15/15 tests pass,
  reinstalled (`openclaw plugins install . --force`), applied in the Gateway,
  committed (`4c11c26`), pushed, and republished to ClawHub.

## Done

- Design spec + README + logo assets (transparent PNGs).
- Standalone git repo (dedicated key, joined remote history).
- Schedule engine (peak windows + Chinese-holiday carve-out) — 15 tests pass.
- Param-file loader with 6h±15min jittered refresh + silent last-good fallback.
- **Final architecture: native feature plugin** (`defineFeaturePlugin` +
  `defineFeatureContract`) with `registerNavigation` + `registerPage` (sidebar
  tab → native page), built via `openclaw plugins build` (content-hash controlUi).
- Widget UI: whale + OneWeb logos (linked to oneweb.hu), labeled h/m countdown,
  status dot, both-model price table, banner, light/dark via theme tokens.
- `params.json` (2026–2029 Chinese holidays + prices + sample banner) deployed to
  `openclaw-deepseek-peak-widget.vigpal.hu` (valid SSL).
- Custom plugin UI lab enabled (`gateway.controlUi.experimental.customPlugins=true`).
- **Installed + activated + rendering** in the live Control UI (OverLord confirmed).

## Key architectural lesson (recorded for future)

- Dashboard widgets need `registerGatewayMethod` + `definePluginEntry`; but the
  `openclaw plugins build` CLI (which produces the loadable content-hash
  `controlUi` bundle) requires `defineFeaturePlugin`/`defineToolPlugin` tool/feature
  metadata. A native **sidebar page** uses `defineFeaturePlugin` + `registerNavigation`
  + `registerPage` + `createFeatureClient` — the fully-supported path.

## Remaining (optional/polish)

- None blocking. Possible follow-ups: refresh the projected 2028/2029 Chinese
  holidays when official calendars publish; banner verification on the live params
  fetch (green dot).

## Notes

- Installed copy lives at `/home/openclaw/.openclaw/extensions/deepseek-peak-widget/`.
- The local `node_modules/openclaw` dev-dependency caused a peer-link conflict the
  installer auto-repaired — keep `openclaw` in devDependencies only.
