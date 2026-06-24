# Snorbe Desktop Releases

This repository hosts **release artifacts** for [Snorbe Desktop](https://snorbe.deskrex.ai). The actual source code lives in the private repository at [deskrexai/snorbe-app](https://github.com/deskrexai/snorbe-app).

## Why this exists

Auto-update via [electron-updater](https://www.electron.build/auto-update) requires public download URLs (without baked-in tokens that would leak from `app.asar`). By keeping release artifacts in a public mirror, we get the auto-update benefit without compromising source code privacy.

## Usage

- **Auto-update**: Snorbe Desktop ≥ v0.1.3 automatically checks this repository for updates 5 seconds after launch and every 6 hours thereafter.
- **Manual download**: See the [Releases](https://github.com/deskrexai/snorbe-desktop-releases/releases) page.
- **Cask install** (initial install only):

  ```bash
  brew tap deskrexai/snorbe
  brew install --cask snorbe-desktop
  ```

## Release process

Releases are produced automatically by the GitHub Actions workflow at [`deskrexai/snorbe-app/.github/workflows/desktop-release.yml`](https://github.com/deskrexai/snorbe-app/blob/develop/.github/workflows/desktop-release.yml).

### Tag format

Tags pushed to `deskrexai/snorbe-app` matching `desktop-v*` (e.g. `desktop-v0.1.3`) trigger a macOS build that uploads:

- `Snorbe Desktop-<version>-arm64.dmg`
- `Snorbe Desktop-<version>-arm64.dmg.blockmap`
- `Snorbe Desktop-<version>.dmg` (x64)
- `Snorbe Desktop-<version>.dmg.blockmap`
- `latest-mac.yml` — manifest consumed by electron-updater

### Required secrets (registered in deskrexai/snorbe-app)

- `SNORBE_DESKTOP_RELEASES_TOKEN` — PAT with `public_repo` scope on this repository (allows the workflow to create releases here)

Future, when Apple Developer ID is configured (see [Apple Developer ID Setup Runbook](https://github.com/deskrexai/snorbe-app/blob/develop/docs/runbook/apple-developer-id-setup.md)):

- `APPLE_ID` / `APPLE_APP_SPECIFIC_PASSWORD` / `APPLE_TEAM_ID` — notarize credentials
- `MAC_CERTS` / `MAC_CERTS_PASSWORD` — base64-encoded `.p12` signing certificate

## Related docs

- [Apple Developer ID Setup Runbook](https://github.com/deskrexai/snorbe-app/blob/develop/docs/runbook/apple-developer-id-setup.md)
- [Desktop Release Runbook](https://github.com/deskrexai/snorbe-app/blob/develop/docs/runbook/desktop-release.md)
- Auto-update implementation: [PR #1737](https://github.com/deskrexai/snorbe-app/pull/1737) / [Issue #1666](https://github.com/deskrexai/snorbe-app/issues/1666)
