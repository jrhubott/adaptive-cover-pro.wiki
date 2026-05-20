## Installation

### HACS (Recommended)

In HACS, search for **Adaptive Cover Pro**, download, and restart Home Assistant. Then add the integration from **Settings → Devices & Services → Add Integration**.

> Already installed via custom repository? Follow [Migrating from Custom Repository](Migrating-from-Custom-Repository) to switch to the default-store listing without losing any configuration.

### Manual

Download the `adaptive_cover_pro` folder from this github.
Add the folder to `config/custom_components/`.

Restart Home-Assistant and add the integration.

### Beta releases

Pre-release builds are tagged `vX.Y.Z-beta.N` and published alongside stable releases. They exist to validate fixes and refactors before they roll up into the next stable. Most users should stay on stable — see the pinned [Beta releases discussion](https://github.com/jrhubott/adaptive-cover-pro/discussions) for when to install one.

**Install a beta in HACS:**

1. Open **Adaptive Cover Pro** in HACS.
2. Click the ⋮ menu in the top-right and pick **Redownload**.
3. Toggle **Show beta versions** on.
4. Select the beta tag you want from the version dropdown and click **Download**.
5. Restart Home Assistant.

**Roll back to stable:** repeat the same flow, but leave **Show beta versions** off and pick the most recent `vX.Y.Z` stable tag.

**Browse every available build:** the [Releases page](https://github.com/jrhubott/adaptive-cover-pro/releases) lists every tag — stable and beta — with its release notes. Each beta's notes include a version-specific "Should I install this?" section.
