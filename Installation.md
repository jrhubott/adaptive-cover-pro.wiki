## Installation

### HACS (Recommended)

In HACS, search for **Adaptive Cover Pro**, download, and restart Home Assistant. Then add the integration from **Settings → Devices & Services → Add Integration**.

> Already installed via custom repository? Follow [Migrating from Custom Repository](Migrating-from-Custom-Repository) to switch to the default-store listing without losing any configuration.

### Manual

Download the `adaptive_cover_pro` folder from this github.
Add the folder to `config/custom_components/`.

Restart Home-Assistant and add the integration.

### Release cadence

Adaptive Cover Pro uses **CalVer** versioning (`Year.Month.Patch`, like Home Assistant itself — e.g. `2026.7.0`). A stable release ships on the **first Tuesday of each month**, with in-month patch releases as needed for bug fixes. New features land in the following month's release.

### Beta releases

Pre-release builds are tagged `vYYYY.M.PATCH-beta.N` and published alongside stable releases. They exist to validate fixes and refactors before they roll up into the next stable. Most users should stay on stable — see the pinned [Beta releases discussion](https://github.com/jrhubott/adaptive-cover-pro/discussions) for when to install one.

**Install a beta in HACS:**

1. Open **Adaptive Cover Pro** in HACS.
2. Click the ⋮ menu in the top-right and pick **Redownload**.
3. Toggle **Show beta versions** on.
4. Select the beta tag you want from the version dropdown and click **Download**.
5. Restart Home Assistant.

**Roll back to stable:** repeat the same flow, but leave **Show beta versions** off and pick the most recent `vX.Y.Z` stable tag.

**Browse every available build:** the [Releases page](https://github.com/jrhubott/adaptive-cover-pro/releases) lists every tag — stable, beta, and dev — with its release notes. Each beta's notes include a version-specific "Should I install this?" section.

### Nightly builds

A scheduled workflow builds a pre-release from the tip of the `develop` branch every morning (~07:00 UTC), tagged `vYYYY.M.PATCH.dev<timestamp>` (a PEP 440 dev release, e.g. `v2026.7.1.dev202607080700`). The full test suite must pass before the nightly is published, and the build is skipped entirely on days when nothing new has landed on `develop`. Only the three most recent dev builds are kept; older ones are pruned automatically.

A nightly carries everything merged to `develop` — including work that hasn't been bundled into a beta yet. That makes it the least-validated build available: handy for confirming a fix the moment it merges, but not something to leave a production blind sitting on. If you're not chasing a specific change, stay on a beta or stable.

Dev builds appear in the same place as betas. With **Show beta versions** toggled on in HACS Redownload, pick the `.dev` tag from the version dropdown. The `.dev` version deliberately sorts *below* stable and beta, so HACS never surfaces a nightly as an available update — you have to select the exact `.dev` tag yourself. Roll back the same way you would from a beta — toggle **Show beta versions** off and reselect the latest `vX.Y.Z` stable.
