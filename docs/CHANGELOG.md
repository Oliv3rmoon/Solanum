# Changelog

## 1.0.0 — Solanum 1.0: Herbarium (2026-12-04)

Wave 1: Foundation release (`contentVersion` `01.000.000`, `PPSA76526`, `/data/solanum` preserved), shipping together with **NightMount 2.0** (`shadowmountplus.elf` / `NightMount-2.0.0.zip`).

- **PlayStation-Store-grade Project Quicksilver UI & 4K Home/Launch Art.** New default **Herbarium** glass theme (`#0B0B0D` obsidian with dual ruby-crimson & amethyst-violet ambient orbs and drifting micro-motes, `#D4142F` ruby focus, `#8A5CF5` amethyst secondary, `#DCE0EC` liquid-mercury rims, zero yellow/gold accents), **Nightshade Family Live Hero Spotlight Card** + **2×4 Visual Card Grid** with inline progress bars, redesigned **Hero Header Card** on App Detail Pages, 4K BC7 PS5 Home Screen (`pic0.dds`) & Launch Splash (`pic1.dds`) art, **18 offline Living Seasons** (`Auto (all)` / `Holidays only` / `Off`, `Reduce motion`), and a live **DualSense battery % HUD** with Herbarium lightbar colors.
- **Solanum-Exclusive Nightshade Family Delivery & 1-Click Suite Setup (`L2`).** Supports Solanum-exclusive family distribution via `https://nightly-store.nightly-ps5.workers.dev` (with `X-Solanum-Client: 1`, SHA-256 catalog pinning, HTTP `Range`/`206` resumable downloads, and public GPL-3.0 Corresponding Source QR/links) plus **L2 1-click Install Nightshade Suite**.
- **Hardened PS5 install helper & unified self-updater.** Tolerates PS5 nullfs/exFAT mount-root `fsync` and `chmod` quirks while failing closed on real storage faults (`EIO`, `ENOSPC`, `EROFS`, `EDQUOT`), sets `0777` with best-effort `chown(0, 0)`, swaps `sce_module` and `eboot.bin` strictly last with pre-rollback failure capture and bounded rollback, uses atomic `O_APPEND` logging + `/data/solanum/logs/install-last.log`, enforces HTTPS-only redirects, replaces the fixed 25 s timeout with stall detection, and preserves verified ZIPs for zero-redownload retries.
- **NightMount 2.0 integration.** Connects over loopback (`127.0.0.1:10101`, strict `HTTP POST` JSON) for automatic post-install home-screen rescans and lock-free X-Ray telemetry snapshots, falling back cleanly on HTTP `404` for stock ShadowMountPlus.
- **Optional runtime packs & Title ID migration.** Dedicated `install-pack` helper verb strictly confines extraction to `runtimes/<pack_id>` or `/data/<name>/runtimes/<pack_id>`, supporting **Nightshade 2** (`PPSA99008`: `dolphin`, `pcsx2`, `cemu`), **Dulcamara 3.0: Nocturne** (`PPSA75483`: 12 modular packs incl. `gemrb`), and bidirectional **Title ID migration** (`PPSA99010` ↔ `PPSA75483`) while preserving `/data/dulcamara`.
- **Pause/Resume queue & batch family updates.** Queue holds up to 32 jobs with live transfer rate (`MB/s`), ETA, clean **Pause / Resume** preserving `.zip.part` for HTTP `Range` continuation, **Update all**, and **Update all family apps**.
- **Paired LAN Phone Companion & One-Click Diagnostics Export.** Opt-in LAN web companion (port `8788`, off by default, 256-bit QR token → `HttpOnly; SameSite=Strict` cookie, CSP, Host/Origin checks, on-console confirmation for third-party installs/uninstalls) and atomic redacted Diagnostics Export to `/mnt/usb0..7` or `/data/solanum/diagnostics`.
- **Ten languages & Tier 2 verification.** 528 strings across 10 languages with PS5 locale auto-detection; verified on Colab Linux (`clang-18` ASan/UBSan/TSan host suites + PS5 `prospero-clang` cross-compile `exit=0`; physical PS5 hardware confirmation pending).

## 0.5.0 (2026-11-05)

The apps' own icons in the store, and a new icon for Solanum. A test release: a pre-release, which Solanum's own update
check doesn't offer.

- **The apps' icons.** An app the catalog gives an icon (its `icon`: a PNG in Solanum-Catalog's `icons/`, with its
  SHA-256 and size) shows it on its tile in every list and on its page, with the tile's rounded corners; the six
  Nightshade apps have theirs. An icon is fetched only when its tile is on the screen, on a thread of its own, from the
  branch `catalog.json` comes from, and shown only when its size and SHA-256 are the catalog's; it is kept in
  `cache/icons/<sha256>.png`, so a later start shows it without the network, and a kept copy that changed is deleted
  and fetched again. At most 16 icon textures stay in memory (168x168, about 4 MB with their pixels and mips): the
  least recently drawn gives way. An app without an icon, one on its way, or one that failed keeps its letter tile; a
  custom catalog's apps keep theirs. Solanum 0.4.0 and earlier ignore the catalog's new field.
- **A new icon.** Solanum's home-screen icon is a nightshade flower whose cone is a download arrow into a tray.

## 0.4.0

ProsperoStore's catalog's apps, and what Solanum needs to install them all: 154 apps in the catalog, up from 56.

- **98 more apps.** Solanum-Catalog now lists the apps of darkxex/ps5-homebrew-catalog that have a public release,
  except six it leaves out by its rules: PKG Folderizer, Alembic and Prospero Multi Tools (they install or convert
  game dumps and packages), DOOM Native Port (its release carries the shareware WAD), The Simpsons Game (its release
  is a PC builder, with no app in it) and Stremio by Sp9nky (only an `.ffpfsc` image, which the catalog can't open
  to check); and five left out by choice: ProsperoStore, ProsperoEden (Mirror), ProsperoTV, ProsperoLight and
  SwanStationPS5. The eight title IDs reserved there have no release yet. Every new release was pinned by the catalog's workflow and its ZIP looked
  into: one app folder of its title ID, and no game data, ROMs, BIOS or keys. Each one-line summary is the
  catalog's own.
- **The catalog's new line.** Decompilations, recompilations, engine ports and PC-game launchers that run a game
  you own are listed, marked **Needs your own game files** on their page and in the list. An app whose repository
  states no license says **No license**; emulators under non-commercial licenses show theirs. Backup tools (PKG
  installers, backup loaders, dump converters) and releases with game files stay out.
- **Apps that publish only pre-releases.** An app whose catalog entry has the `newest` channel is offered its newest
  release with its file, pre-release or not (GitHub's list, one request, as releases/latest is for the others), and
  its page says **Pre-release**. Versions lists its pre-releases too. 20 apps use it, among them SuperTuxKart,
  Source Port, SudokuZen, Mortalfin and the pre-release-only ports; James Pond 2 and Codex PS5 use it to skip the
  releases they publish for other platforms. Its release, and every release Versions lists, is checked as
  releases/latest's is: the release's checksum file must name the file and agree with GitHub's digest and the pin.
- **Two apps of one title ID.** vkQuake has Dulcamara's title ID. A console holds one app of a title ID, so Solanum
  tells which is installed by the name in its `param.json` (the catalog's workflow records each release's): the only
  app whose pinned release has that name, or else whose own name it is. A name no app has, none, or one two apps
  have is no app's: Solanum can't tell, so neither app is updated, rolled back or uninstalled, and the page says so.
  The app that isn't there shows as not installed, with **Installing it replaces ...**; Install, and Versions too,
  ask before putting it in place of the one there, and never over an app mounted from an image. A ZIP kept for Roll
  back is offered only to the app whose repository it came from, so Roll back never puts the other app back, even
  after it was swapped outside Solanum; holds and skips are each app's own. An older Solanum leaves the second app of
  a title ID out of its lists.
- **No endless updates.** Solanum remembers the release it put in place (`apps.ini`), so a release whose tag names no
  version (`v0.2.0-beta.1`) isn't offered, or installed by itself, again once it is installed.
- **Downloads** names each job's own app, not the first app of its title ID.
- **nightly, the community.** About names the Nightshade apps' Discord server, **nightly**, under its card: its
  address (`discord.gg/pSqgRU3YP9`) and a QR code that opens it, which Triangle shows larger. The first start of this
  version shows the same once, on a card over the catalog; any button closes it, `settings.ini` keeps that
  (`community_seen = 1`), and it isn't shown again. In all ten languages. `tests/test_community.py` reads the code
  back as a phone does and checks that it opens exactly `https://discord.gg/pSqgRU3YP9`.
- About and the Browse hint say what the catalog lists now, in all ten languages. `tests/store_check.c` checks the
  new fields, which app a shared title ID's folder is (and that a name it can't place is no app's), that no install
  replaces another app unasked, Roll back after an outside switch, the checks of GitHub's list, and that the whole
  catalog is read with nothing left out.

## 0.3.0

Background music: your own files, played behind the store.

- **Background music.** Put WAV, MP3 or OGG files in `/data/solanum/music` (Solanum makes the folder) and they play
  one after another behind the store. Settings > Interface has **Background music** (on or off), **Shuffle music** and **Music
  volume** (10 to 100 %). The music fades in, and fades out as an app opens, so the app starts in silence.
- **The order.** Without shuffle, the files play in the order of their names, numbers by value (`2.wav` before
  `10.wav`). Shuffled, every file plays once before any plays again, and a new round never opens with the file
  just played. Changing the setting mid-song keeps that song playing. The folder is read again each time the list
  comes round and when music is switched on, so files copied meanwhile are played; with none, switching it on says so.
- **What it plays.** WAV (16-bit PCM), MP3 and Ogg Vorbis files, mono or stereo, at any sample rate (8 to 192 kHz;
  MP3 up to 48), each converted as it plays to the console's 16-bit stereo at 48 kHz. A file is decoded as it plays,
  not loaded whole, and a file that can't be played is skipped with a line in the log. FLAC, M4A and the like are
  left alone. The decoders are [dr_mp3](https://github.com/mackron/dr_libs) and
  [stb_vorbis](https://github.com/nothings/stb), vendored in `third_party/`; stb_vorbis carries a small patch,
  because a damaged Ogg header could make it write past a block (a bit-flipped file crashed the app), and gets one
  fixed block of memory instead of the heap.
- **A thread of its own** keeps the console's audio queue 64 ms ahead, so a slow frame of the interface never cuts
  the music, and the interface's clicks are mixed into it instead of queued beside it.
- The settings are in all ten languages, and `tests/music_check.c` checks the playlist, the file reader (WAV, MP3
  and OGG, from small samples in `tests/fixtures/music`, and Ogg headers that claim billions of bytes) and the mixer.

## 0.2.0

The store grows up: a catalog of 56 apps, every release pinned by its SHA-256, and everything a store should do with
what it installed.

- **A catalog nine times as big,** and the machinery to keep it big. Solanum-Catalog's workflow now downloads each
  app's newest release every six hours, checks it (GitHub's digest, the release's checksum file, an app folder of
  the right title ID, no game files, the attestation of an attested app) and pins its SHA-256, size and content
  version in the catalog. Solanum checks every download against that pin, so a release with no checksum file
  installs too, and a file replaced after it was pinned is refused. Fifty open-source apps joined the Nightshade
  family: media players and clients for your own servers, emulators, engine ports that need your own game files,
  games with their own assets, and tools; each with an OSI license and no game files, ROMs or keys.
- **A catalog of any size costs GitHub nothing.** Every app's release comes from the catalog's pin; GitHub's API is
  asked only for the apps installed on the console (a release newer than the pin), and no more once its hourly limit
  is reached.
- **Uninstall:** an app's folder and its home-screen entry, and its data folder too when you tick it (the catalog
  names it). **Apps installed by hand** anywhere ShadowMountPlus scans are found, and Solanum looks after them from
  then on.
- **Versions:** install any release of an app, an older one too; **Roll back** puts the version before back in one
  press, from the ZIP Solanum kept, without downloading it; **Skip** an update, or **Hold** an app's updates; and
  **update apps by themselves** after each refresh, if you switch it on. Updates are decided by the content version
  the pin records, whatever the tag says.
- **Any install location ShadowMountPlus scans:** internal storage, an extended drive or a USB drive, chosen for
  each install or in Settings, with a free-space check first.
- **Custom catalogs:** add a GitHub owner/name or an HTTPS catalog.json in Settings > Catalogs. Their apps are marked
  third-party, never attested, ask before they install, and are checked against GitHub alone.
- **Ten languages:** English, French, Portuguese, Spanish, Japanese, German, Dutch, Turkish, Italian and Polish,
  taken from the console's or chosen in Settings.
- **Downloads:** a queue that runs up to three installs, updates and uninstalls at once, with Cancel; **Update
  all**; each drive's free room and what Solanum keeps, with Clear the cache.
- **A USB keyboard** moves, chooses and types; **search by tag** (#emulator); each app's **stars**, author and tags,
  and a **QR code** to its source.
- The install helper puts a new app in the folder chosen for it (install-to) and removes apps (remove); several can
  work at once, each sending its payload from a buffer of its own.

## 0.1.0

The first Solanum, a Nightshade app: a store for open-source PS5 homebrew.

- **The catalog.** The apps of [Oliv3rmoon/Solanum-Catalog](https://github.com/Oliv3rmoon/Solanum-Catalog),
  by category with the Nightshade family first, and a search. An entry the catalog lists badly is left out, the
  rest are shown; a copy of the catalog is kept for starts without a network.
- **Install, update, open.** Nightshade's Settings > Apps for every app of the catalog: the newest release from
  the app's own repository (no drafts or pre-releases), its ZIP checked against the release's checksum file as it
  arrives and again by the install helper before anything is unpacked, the app put beside Solanum in
  `/data/homebrew/<title ID>` or over its own files, and opened by the launch payload once Solanum closes.
- **Downloads that go on where they stopped,** with an HTTP range; a copy that doesn't match is never resumed.
- **Updates** lists the installed apps with a newer release, with their changelogs; **Installed** says where each
  app lives and how big it is; each app has a page with its license, an attested badge, its newest version and
  date, and the release's notes.
- **Tips** from the catalog on the loading screens, and its hidden lines behind two easter eggs.
- **Nightshade's look,** its own icon and home-screen pictures, and its own updates from
  [Oliv3rmoon/Solanum](https://github.com/Oliv3rmoon/Solanum/releases).
- Built on Dulcamara 0.1.0's frontend (Mandrake's), with Nightshade's self-update kit, install helper and launch
  payload.
