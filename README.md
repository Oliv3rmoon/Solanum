<p align="center">
  <img src="assets/branding/solanum-logo-1024.png" width="160" alt="Solanum 1.0: Herbarium logo">
</p>

<h1 align="center">Solanum</h1>

<p align="center">
  <strong>The open-source PS5 homebrew store. Install, update, roll back, and uninstall apps directly from verified releases, pinned against SHA-256 digests.</strong>
</p>

<p align="center">
  <sub>Title ID <code>PPSA76526</code> · Web Catalog: <a href="https://oliv3rmoon.github.io/Solanum-Catalog/">oliv3rmoon.github.io/Solanum-Catalog</a></sub>
</p>

<p align="center">
  <a href="https://github.com/Oliv3rmoon/Solanum/releases"><img src="https://img.shields.io/github/v/release/Oliv3rmoon/Solanum?include_prereleases&style=for-the-badge&color=e82252&labelColor=12131b&label=PUBLIC%20BUILD" alt="Latest public build"></a>
  <a href="https://discord.gg/pSqgRU3YP9"><img src="https://img.shields.io/badge/NIGHTLY-DISCORD-924eff?style=for-the-badge&logo=discord&logoColor=white&labelColor=12131b" alt="Discord: join nightly"></a>
  <a href="https://nightly-insider.nightly-ps5.workers.dev"><img src="https://img.shields.io/badge/NIGHTLY-INSIDER-e82252?style=for-the-badge&labelColor=12131b" alt="nightly insider"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/LICENSE-GPL--3.0-6b7280?style=for-the-badge&labelColor=12131b" alt="License: GPL-3.0-or-later"></a>
  <a href="https://buymeacoffee.com/oliv3rmoon"><img src="https://img.shields.io/badge/SUPPORT-BUY%20A%20COFFEE-e82252?style=for-the-badge&logo=buymeacoffee&logoColor=white&labelColor=12131b" alt="Buy me a coffee"></a>
</p>

<p align="center">
  <a href="https://github.com/Oliv3rmoon/Solanum/releases/latest"><strong>Download Wave 1 (Solanum 1.0.0 + NightMount 2.0)</strong></a> ·
  <a href="docs/ROADMAP.md"><strong>Release Pace &amp; Roadmap</strong></a> ·
  <a href="https://nightly-store.nightly-ps5.workers.dev">Nightly Store</a> ·
  <a href="https://oliv3rmoon.github.io/Solanum-Catalog/">Browse web catalog (155 apps)</a>
</p>

> [!IMPORTANT]
> **Project Quicksilver Wave 1: Foundation is LIVE PUBLIC — and Waves 2, 3, and 4 are ALL LIVE on Nightly Insider Early Access!**
> **[Solanum 1.0.0: Herbarium](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)** (`PPSA76526`) + **NightMount 2.0** (`shadowmountplus.elf`) are live publicly on GitHub Releases *(Colab Linux ASan/UBSan/TSan + PS5 cross-compile verified; physical PS5 hardware testing in progress)* alongside `SHA256SUMS` and complete matching GPL-3.0 Corresponding Source archives (`Solanum-1.0.0-source.tar.gz` & `NightMount-2.0.0-source.tar.gz`).
> **How Waves 2–4 ship:** Install **Solanum 1.0 + NightMount 2.0** once from GitHub Releases. **Wave 2** (`Datura 2.0`, `Physalis 2.0`, `Petunia 1.0`), **Wave 3** (`Dulcamara 3.0`, `Mandrake 2.0`), and **Wave 4** (`Nightshade 2.0.0 × Belladonna 2.0` + optional packs) are **live right now for verified `nightly` Discord Insiders** at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)** (matching GPL-3.0 source included at delivery), and flip to **1-click public installs inside Solanum** via `https://nightly-store.nightly-ps5.workers.dev` on **~Dec 8 (Waves 2 & 3)** and **~Dec 10 (Wave 4)** (SHA-256 pinned in `Solanum-Catalog`, public GPL-3.0 source at `/v1/source/<app>/<tag>/`).

<p align="center"><sub>If Solanum works for you, a ⭐ on GitHub helps other PS5 owners find it.</sub></p>

---

Solanum, named after the genus at the heart of the nightshade family, is a Nightshade app by **[Oliv3rmoon](https://github.com/Oliv3rmoon)**: a PS5 homebrew store for the **155 apps** of the open catalog at [Oliv3rmoon/Solanum-Catalog](https://github.com/Oliv3rmoon/Solanum-Catalog), also browseable on the web at **<https://oliv3rmoon.github.io/Solanum-Catalog/>**. The current published release is **[1.0.0: Herbarium](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)**; full history is in the [changelog](docs/CHANGELOG.md), and our official shipping schedule lives in the **[Release Pace & Roadmap](docs/ROADMAP.md)**.

## Why Solanum

- **A catalog you can read.** 155 apps, including public-release apps from the PS5 homebrew ecosystem (excluding backup tools, releases with bundled game WADs/data, uncheckable archives, and a few omitted by choice): media players and clients for your own servers, emulators, decompilations, recompilations and engine ports that run your own game files, games with their own assets, AI apps and tools. Browse by category (the Nightshade family first) or search by name, author or tag (`#emulator`, `#recomp`). Each app page shows its summary, author, GitHub stars, license (or **No license**), an **attested** badge when CI attests builds, **Needs your own game files** for ports, **Pre-release** when applicable, version notes, and a QR code to its source.
- **Every release pinned.** The catalog's workflow downloads each app's newest release, verifies it, and records its SHA-256, size and content version. Solanum verifies every download against that pin — and against the release's checksum file or GitHub digest when present — as it arrives and again before unpacking. Mismatches are never unpacked.
- **Install, update, open.** Install places an app in `/data/homebrew/<title ID>` beside Solanum, or on an extended or USB drive. Update replaces an older version's files and preserves your data. Open closes Solanum and launches the app.
- **Undo anything.** **Versions** installs any release, including older ones; **Roll back** restores the previous version in one press without re-downloading; **Skip** an update or **Hold** an app's updates; **Uninstall** removes the app's folder and home-screen entry, and optionally its data folder.
- **Updates in one place.** One tab lists every installed app with a newer release alongside its changelog and **Update all**. Enable *Update apps by themselves* (Settings > Store) to update after each refresh (respecting Hold/Skip). Queued downloads run up to three concurrently and resume cleanly where they stopped.
- **Your catalogs, your music.** Add custom catalogs (a GitHub `owner/name` or HTTPS `catalog.json`) in Settings > Catalogs; their apps are marked third-party and checked against GitHub directly. Drop WAV, MP3 or OGG tracks in `/data/solanum/music` to play behind the store and fade out on app launch.
- **Free, open and quiet.** Ten languages, plus USB keyboard support alongside DualSense. No ads, no account, no tracking, and no proprietary store backend; free software under GPL-3.0-or-later. Solanum never distributes copyrighted game data, ROMs, BIOS, or keys, and lists no backup tools.

## Solanum and ProsperoStore

ProsperoStore is another PS5 homebrew store. Here is where they differ. A dash means the other app's README doesn't list it.

| | Solanum | ProsperoStore |
| --- | --- | --- |
| Catalog | Solanum-Catalog: open on GitHub, 155 apps, also on the web | prosperostore.net, signed |
| Ports that need your own game files | Marked on the app's page and in the list | — |
| Two apps of one title ID | Tells which is installed, asks before replacing it | — |
| What checks a download | A SHA-256 pinned for every release, plus the release's checksum file or GitHub's digest | The signed catalog |
| Install, update, uninstall | Yes | Yes |
| Open an app from the store | Yes | No |
| Older versions, Roll back, Skip or Hold an update | Yes | — |
| Update apps by themselves | Yes (Settings > Store) | — |
| Custom catalogs | Yes, up to eight | Yes, up to eight |
| Likes and comments on each app | No | Yes |
| Background music | Your own WAV, MP3 or OGG files | Its own song, or your own `background.mp3` |
| Title ID | `PPSA76526` | `PPSA99000` |

## Release Pace & Roadmap

<p align="center">
  <img src="docs/images/quicksilver-release-pace.jpg" width="100%" alt="The Nightshade Family — Official PS5 Release Pace and Release Roadmap">
</p>

Project Quicksilver ships in **4 staggered waves (~2 weeks)** and then runs on a steady **Rotating Weekly Drop** cadence so every update gets real-console QA without update fatigue (see **[docs/ROADMAP.md](docs/ROADMAP.md)** for full details and Solanum 1.1 plans):

### Phase 1 — Initial Project Quicksilver Rollout (4 Waves)

| Wave | Apps | Title IDs | Status |
| :--- | :--- | :--- | :--- |
| **Wave 1: Foundation** | **Solanum 1.0: Herbarium** + **NightMount 2.0** | `PPSA76526`, `shadowmountplus.elf` | **LIVE Public + Insiders** ([GitHub 1.0.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)) |
| **Wave 2: Media & Stream** | **Datura 2.0**, **Physalis 2.0**, **Petunia 1.0** | `PPSA99002`, `PPSA99003`, `PPSA99017` | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 3: VNs & Classics** | **Dulcamara 3.0: Nocturne**, **Mandrake 2.0: Sovereign** | `PPSA75483`, `PPSA98510` | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 8** |
| **Wave 4: Flagship Finale** | **Nightshade 2.0.0 × Belladonna 2.0** (+ optional packs) | `PPSA99008` | **LIVE on Nightly Insiders** → Public in Solanum **~Dec 10** |

### Phase 2 — Ongoing Rotating Weekly Drop Cadence

| Cycle Week | Public Drop | Solanum's Lane |
| :--- | :--- | :--- |
| **Week 1** | **Nightshade 2** + **NightMount** | — |
| **Week 2** | **Dulcamara** + **Solanum** | **Bi-weekly Flagship (major)** *(Solanum 1.1 queued: Kraken Mount awareness via `127.0.0.1:10101` + FPKG overwrite guard)* |
| **Week 3** | **Nightshade 2** *(minor)* + **Mandrake** + **Datura** | — |
| **Week 4** | **Dulcamara** *(minor)* + **Physalis** + **Petunia** | **Bi-weekly Flagship (minor / catalog refresh as needed)** |

- **Lanes:** Flagships (**Nightshade 2** Weeks 1 & 3, **Dulcamara** Weeks 2 & 4, **Solanum** Week 2 + Week 4 minor/catalog as needed) ship **bi-weekly**; Utilities & Media (**NightMount**, **Mandrake**, **Datura**, **Physalis**, **Petunia**) ship **monthly**; **24–48h out-of-band hotfixes** cover crashes, Rest Mode, broken mounts, or firmware/`kstuff` shifts; verified `nightly` Discord Insiders receive builds **3–5 days early** at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)**.

## Install

1. Download `PPSA76526.zip` (and optional `NightMount-2.0.0.zip` / `shadowmountplus.elf`) from the [latest release](https://github.com/Oliv3rmoon/Solanum/releases/latest) and unzip it.
2. Copy its `PPSA76526` folder to `/data/homebrew/` on the PS5 over FTP and set its permissions to `777` recursively (in FileZilla: right-click the folder → *File permissions* → `777` → recurse into subdirectories). Without `777`, the PS5 reports *"Can't start the game or app"*.
3. Restart NightMount / ShadowMountPlus (or the console). **Solanum** appears on the home screen.

Its title ID, `PPSA76526`, spells SOLAN on a phone keypad; its data lives in `/data/solanum/`.

Solanum needs what the other Nightshade apps need: a HEN with the payload loader on port 9021 (etaHEN, or another with an ELF loader there) for its install helper and launch payload, and `/data` unlocked so it can inspect installed apps (LegacyJB, etaHEN's *Legacy CMD server*, or the bundled Lapy helper; see [Unlocking /data](https://github.com/Oliv3rmoon/Mandrake/blob/main/docs/GUIDE.md#unlocking-data-so-swanstationps5-can-see-your-games)). Once running, Solanum updates itself from this repository's releases and installs all other public Nightshade Family apps in 1 click.

## Docs

- **[Release Pace & Roadmap](docs/ROADMAP.md):** 4-wave Project Quicksilver rollout, 4-week rotating cadence, Solanum 1.1 Kraken Mount roadmap, and distribution policy.
- **[Guide](docs/GUIDE.md):** [using it](docs/GUIDE.md#using-it) (controls & USB keyboard), [background music](docs/GUIDE.md#background-music), [how an install works](docs/GUIDE.md#how-an-install-works), [custom catalogs](docs/GUIDE.md#custom-catalogs), [updates](docs/GUIDE.md#updates) and [building from source](docs/GUIDE.md#building-from-source) *(complete matching GPL Corresponding Source archives ship alongside every binary release on [GitHub Releases](https://github.com/Oliv3rmoon/Solanum/releases))*.
- **[Changelog](docs/CHANGELOG.md)**, [Privacy policy](PRIVACY.md), [Third-party notices](THIRD_PARTY_NOTICES.md) and [Contributing](CONTRIBUTING.md).
- **Add your app to the catalog:** open a pull request on [Solanum-Catalog](https://github.com/Oliv3rmoon/Solanum-Catalog), or see the website's [Submit your app](https://oliv3rmoon.github.io/Solanum-Catalog/submit/) page. A public repository and a GitHub release whose ZIP holds the app's folder, with no game files in it. [The guide](docs/GUIDE.md#add-an-app-to-the-catalog) has the details.

## Requests, bugs and support

- **Ask for a fix or a feature:** [open an issue](https://github.com/Oliv3rmoon/Solanum/issues/new/choose), or ask in **[nightly on Discord](https://discord.gg/pSqgRU3YP9)**.
- **Bugs:** open an issue with `/data/solanum/logs/solanum.log` (and `updater.log` / `install-last.log` for an install), copied right after the problem.
- **An app that doesn't work:** its own repository is the place; Solanum only installs its releases.
- **If my work helps you,** you can [buy me a coffee](https://buymeacoffee.com/oliv3rmoon).

## The Nightshade family

<p align="center">
  <img src="docs/images/quicksilver-family-rollout.jpg" width="100%" alt="Project Quicksilver — The Nightshade Family Rollout: all seven sculpted obsidian-glass PS5 homebrew apps">
</p>

All eight public repositories and **NightMount 2.0** by **[Oliv3rmoon](https://github.com/Oliv3rmoon)** ship under **Project Quicksilver** — one obsidian visual language, one Discord ([nightly](https://discord.gg/pSqgRU3YP9)):

| App | What it is | Wave / Status | Title ID / Role |
| --- | --- | --- | --- |
| [**Nightshade 2**](https://github.com/Oliv3rmoon/Nightshade) | Multi-system PS5 emulator hub (Switch verified on PS5; 32 in dev, 1 planned) | **Wave 4** · LIVE Insiders (Public ~Dec 10) | `PPSA99008` |
| [**Dulcamara**](https://github.com/Oliv3rmoon/Dulcamara) | 17-engine RPG, visual novel, IF & Infinity Engine hub (**3.0: Nocturne**) | **Wave 3** · LIVE Insiders (Public ~Dec 8) | `PPSA75483` |
| [**Physalis**](https://github.com/Oliv3rmoon/Physalis) | Live TV, IPTV playlists, Xtream, MPEG-2 & Plex (**2.0: Lantern**) | **Wave 2** · LIVE Insiders (Public ~Dec 8) | `PPSA99003` |
| [**Datura**](https://github.com/Oliv3rmoon/Datura) | Moonlight PC-to-PS5 game streaming up to 4K 120 FPS (**2.0: Moonbeam**) | **Wave 2** · LIVE Insiders (Public ~Dec 8) | `PPSA99002` |
| [**Mandrake**](https://github.com/Oliv3rmoon/Mandrake) | PlayStation 1 emulation with SwanStation & Beetle PSX (**2.0: Sovereign**) | **Wave 3** · LIVE Insiders (Public ~Dec 8) | `PPSA98510` |
| **Solanum** *(this repo)* ([catalog](https://oliv3rmoon.github.io/Solanum-Catalog/)) | Open-source PS5 homebrew store backed by 155 SHA-256-pinned apps (**1.0: Herbarium**) | **Wave 1** · **LIVE Public + Insiders** | `PPSA76526` |
| [**Petunia**](https://github.com/Oliv3rmoon/Petunia) | Native PS5 internet radio client powered by Radio Browser (**1.0: Resonance**) | **Wave 2** · LIVE Insiders (Public ~Dec 8) | `PPSA99017` |
| [**Belladonna 2.0**](https://github.com/Oliv3rmoon/Belladonna) | Nightshade 2's PS5 Vulkan/RADV graphics & `60 ↔ 120 Hz` pacing stack | **Wave 4** · LIVE Insiders (Public ~Dec 10) | driver library |
| **NightMount 2.0** *(bundled in Wave 1)* | Drop-in GPL-3.0 upgrade of ShadowMountPlus 1.7 with X-Ray telemetry, bounded fan cooling & auto-rescans | **Wave 1** · **LIVE Public + Insiders** | PS5 ELF daemon |

## Built on

The open [Solanum-Catalog](https://github.com/Oliv3rmoon/Solanum-Catalog) and its [website](https://oliv3rmoon.github.io/Solanum-Catalog/), on the frontend of [Dulcamara](https://github.com/Oliv3rmoon/Dulcamara), which is [Mandrake](https://github.com/Oliv3rmoon/Mandrake)'s. Its installs are those of [Nightshade](https://github.com/Oliv3rmoon/Nightshade)'s Settings > Apps.

## Thanks

Thanks to the testers in the nightly Discord who try every test build and send logs.

- **[Nightshade](https://github.com/Oliv3rmoon/Nightshade)**, whose Settings > Apps, update helper and launch
  payload Solanum's installs and Open button are.
- **Mihawk**, whose [PS5 RetroArch](https://github.com/mihawk-99/PS5_RetroArch) forwarder's launch payload is the
  one Solanum sends, and who ported RADV to the PS5.
- **[Dulcamara](https://github.com/Oliv3rmoon/Dulcamara)** and **[Mandrake (formerly Nightshade Station)](https://github.com/Oliv3rmoon/Mandrake)**,
  and the work they are made of: **[SwanStationPS5](https://github.com/darkxex/SwanStationPS5)** by **darkxex**,
  **[PSXS5](https://github.com/SynoPiia/PSXS5)** by **SynoPiia**, and **BlackBearReloaded**'s
  ps5-native-app-boilerplate, whose self-update kit and helper are under all of it.
- **[ps5-payload-dev](https://github.com/ps5-payload-dev)** for the SDK and PacBrew, and everyone in
  [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
- Every author whose app is in the catalog.

## License

Solanum is free software under the GNU General Public License, version 3 or later ([LICENSE](LICENSE)). Every
component keeps its own licence, listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), and the app folder
carries their texts in `licenses/`. Complete matching Corresponding Source archives ship alongside every binary release on [GitHub Releases](https://github.com/Oliv3rmoon/Solanum/releases). Each app it installs is its authors', under its own license.

## Disclaimer

Solanum is an unofficial project, not endorsed by Sony. It includes and downloads no game, key or system file.

## Help it grow

Like Solanum? **[Star it](https://github.com/Oliv3rmoon/Solanum)** and **[join nightly on Discord](https://discord.gg/pSqgRU3YP9)**.
