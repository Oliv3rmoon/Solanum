# Solanum & Nightshade Family — Release Pace & Roadmap

[← Back to README](../README.md) · [Changelog](CHANGELOG.md) · [Open issues](https://github.com/Oliv3rmoon/Solanum/issues)

<p align="center">
  <img src="images/quicksilver-release-pace.jpg" width="100%" alt="The Nightshade Family — Official PS5 Release Pace and Release Roadmap">
</p>

This page tracks the official **Project Quicksilver** shipping schedule across the entire Nightshade Family alongside upcoming **Solanum** storefront milestones.

---

## Phase 1 — Initial Project Quicksilver Rollout (4 Waves · ~2 Weeks)

All four waves have passed Linux ASan/UBSan/TSan host verification and PS5 SDK cross-compile/packaging gates. **Physical PS5 hardware verification** runs through **Nightly Insider Early Access** before each wave opens publicly inside Solanum.

- **Single GitHub Bootstrap (`Solanum 1.0` + `NightMount 2.0`):** Only **[Solanum 1.0.0 (`PPSA76526`)](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)** publishes binary ZIPs on GitHub Releases as the PS5 bootstrap installer.
- **Solanum-Exclusive Public Distribution (Waves 2–4):** Public Project Quicksilver family apps and modular runtime packs install **1-click inside Solanum** via `https://nightly-store.nightly-ps5.workers.dev` (SHA-256 pinned in [Solanum-Catalog](https://github.com/Oliv3rmoon/Solanum-Catalog), with public GPL-3.0 Corresponding Source at `https://nightly-store.nightly-ps5.workers.dev/v1/source/<app>/<tag>/`).
- **Nightly Insider Early Access (3–5 Days Early):** Verified `nightly` Discord Insiders receive every wave 3–5 days ahead of public Solanum flips at **[nightly-insider.nightly-ps5.workers.dev](https://nightly-insider.nightly-ps5.workers.dev)** with matching GPL-3.0 Corresponding Source delivered alongside every build.

| Wave | Apps Shipping | Title IDs / Artifacts | Status | Public Solanum Target |
| :--- | :--- | :--- | :--- | :--- |
| **Wave 1: Foundation** | **Solanum 1.0: Herbarium** + **NightMount 2.0** | `PPSA76526.zip`, `shadowmountplus.elf` | **LIVE Public + Insiders** | Live now ([GitHub 1.0.0](https://github.com/Oliv3rmoon/Solanum/releases/tag/1.0.0)) |
| **Wave 2: Media & Stream** | **Datura 2.0: Moonbeam**, **Physalis 2.0: Lantern**, **Petunia 1.0: Resonance** | `PPSA99002.zip`, `PPSA99003.zip`, `PPSA99017.zip` | **LIVE on Nightly Insiders** | **~Dec 8** |
| **Wave 3: VNs & Classics** | **Dulcamara 3.0: Nocturne**, **Mandrake 2.0: Sovereign** | `PPSA75483.zip`, `PPSA98510.zip` (+ DiscDaemon ELF) | **LIVE on Nightly Insiders** | **~Dec 8** |
| **Wave 4: Flagship Finale** | **Nightshade 2.0.0 × Belladonna 2.0** | `Nightshade-v2.000.000.zip` (`PPSA99008`) + packs (`dolphin`, `cemu`, `pcsx2`) | **LIVE on Nightly Insiders** | **~Dec 10** |

---

## Phase 2 — Ongoing Steady-State Cadence (Rotating Weekly Drop)

Once Wave 4 is live publicly in Solanum, every app runs on a predictable lane so the community gets one fresh PS5 homebrew release each week with real-console testing:

- **Flagships (Bi-weekly):** **Nightshade 2** *(Weeks 1 & 3)*, **Dulcamara** *(Weeks 2 & 4)*, and **Solanum** *(scheduled Week 2 release + Week 4 minor/catalog refresh as needed)* — fast cadence for community fixes with time for real-PS5 checks.
- **Utilities & Media (Monthly):** **NightMount**, **Mandrake**, **Datura**, **Physalis**, **Petunia** — steady monthly drops without update fatigue.
- **Emergency Hotfixes (24–48h, out-of-band):** Strictly reserved for crashes, Rest Mode / kernel panics, broken mounts, or firmware/`kstuff` shifts.
- **Nightly Insider Early Access:** 3–5 days ahead of public waves.

| Cycle Week | Public Drop | Focus |
| :--- | :--- | :--- |
| **Week 1** | **Nightshade 2** + **NightMount** | Emulator/runtime milestones & mount/telemetry updates |
| **Week 2** | **Dulcamara** + **Solanum** | VN/RPG engine updates & store/catalog refresh |
| **Week 3** | **Nightshade 2** *(minor)* + **Mandrake** + **Datura** | Emulator polish + PS1 & 4K/120 streaming monthly drop |
| **Week 4** | **Dulcamara** *(minor)* + **Physalis** + **Petunia** *(+ Solanum minor as needed)* | VN/RPG polish + IPTV & internet radio monthly drop |

---

## Solanum Upcoming Milestones

### Solanum 1.1 *(Queued — Week 2 Flagship Slot)*
- **In-app Nightly Insider Early Access (`POST /v1/updates`):** Enter your 8-character Insider code once in **Settings > Store** to unlock 1-click early-access installs and updates across all 8 Nightshade Family apps and runtime packs directly inside Solanum (SHA-256 verified, clean fallback to public `nightly-store`).
- **Kraken Mount awareness & FPKG overwrite guard:** Detect active Kraken Mount daemons via loopback telemetry (`127.0.0.1:10101` `kraken_mount_version`) and refuse unsafe overwrites over image/FPKG-mounted titles before unpack.
- **Physical PS5 verification polish:** Incorporate real-console Insider telemetry from `Solanum 1.0: Herbarium` (install helper edge cases, queue resume on spotty hotspots, and NightMount 2.0 post-install home-screen rescans).
- **Catalog growth & pack management:** Continue expanding the open [Solanum-Catalog](https://github.com/Oliv3rmoon/Solanum-Catalog) (currently **155 SHA-256-pinned apps**) and polish optional runtime pack management for Nightshade 2 (`dolphin`, `cemu`, `pcsx2`) and Dulcamara 3.0's 12 modular engine packs.
