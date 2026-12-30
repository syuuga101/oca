<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.png">
    <img src="assets/banner-light.png" alt="o!ca" width="420">
  </picture>
</p>

<p align="center">
  <a href="README.md">日本語</a> · <b>English</b> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <b>Bulk-install an osu!Collector collection into osu!.</b><br>
  An unofficial Windows tool that fetches the beatmaps you're missing and sets up the collection in one go.
</p>

<p align="center">
  <img alt="Release" src="https://img.shields.io/github/v/release/syuuga101/oca?style=flat-square&color=2dd4bf">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2011%20x64-0078D6?style=flat-square&logo=windows11&logoColor=white">
  <img alt="Unofficial" src="https://img.shields.io/badge/osu!-unofficial-ff66ab?style=flat-square">
</p>

> [!WARNING]
> This is an early-stage tool. Some behaviors have not yet been verified on real hardware. Please read "Unverified items" below before using it.

## Features

- **Reads a collection.db you already saved** — just use the file you exported from osu!Collector. No login or API access required.
- **Fetches only what you're missing** — skips beatmaps you already have, previews the download size, then fetches everything in one batch.
- **Works with both stable and lazer** — adds directly to collection.db for stable, and prepares an import folder for lazer's setup wizard.
- **Build a collection from nearby ranks** — gathers the best plays of players just above and below your own rank.
- **Repair a collection** — finds and restores only the beatmaps that are in a collection but missing locally.
- **Read-only input** — your collection.db is never modified.

## Download

[**Go to Releases →**](../../releases)

| Type | File | Notes |
| --- | --- | --- |
| Installer | `o-ca-setup-<version>.exe` | Creates Start Menu / Desktop shortcuts. Per-user or all-users install |
| Portable | `o-ca-portable-v<version>.zip` | Extract and run `o-ca.exe`. Settings and cache are stored in a `data` folder alongside the exe |

> [!NOTE]
> Both are unsigned, so Windows SmartScreen may warn on first launch. Click "More info" → "Run anyway" to continue.

Uninstalling does not remove `Documents\o!ca` or the cache. Beatmap/image files are never kept on disk — only a computed-value cache remains, which can be cleared from the gear menu's "Cache" option.

## Usage

Common flow: launch → "Open DB" to pick your collection.db (drag & drop works too) → choose which collections and client to import → preview the count and download size → "Install all".

<details>
<summary><b>stable</b></summary>

1. **Quit** osu! first (collection.db is not touched while osu! is running).
2. In settings, confirm your osu! folder and Songs folder.
3. Running the import places verified .osz files into Songs and adds only the missing entries to collection.db (existing order, names and entries are kept; a `collection.db.bak-<timestamp>` backup is made first).
4. The beatmaps appear next time you launch osu!. To undo, use "Restore from backup" on the results screen.

</details>

<details>
<summary><b>lazer</b></summary>

lazer's internal data is never written to directly. Running the import prepares material under `Documents\o!ca\import` (same layout as stable: extracted .osz files under `Songs\<set>\...`, empty `Skins` and `Data\r`, a `collection.db`, and an empty `osu!.name.cfg`).

1. In lazer, go to Settings → Setup Wizard → "Import from stable".
2. Point the import source at `Documents\o!ca\import` (you can use "Copy path" on the results screen).
3. Check "Beatmaps" and "Collections" (Scores / Skins aren't needed). Songs and the collection import together.
4. If any sets couldn't be extracted, an `osz` folder is created — drag those .osz files onto the lazer window.

Ownership checks and repair read lazer's collections by opening its `client.realm` **read-only**, via the bundled `o-ca-realm.exe`. If it can't be read (file in use, `o-ca-realm.exe` missing, format too new, etc.), it automatically falls back to a read-only scan of the `files` folder — in which case repair cannot read lazer collections.

</details>

<details>
<summary><b>Build from nearby ranks</b></summary>

Gathers the best plays from players ranked just above and below you into a collection (requires a one-time osu! login/authorization in your browser). Since the osu! API only returns the top 10,000 for both global and country rankings, if you're ranked below global #10,000 it searches your country ranking instead (you can choose Auto / Global / Country for "Ranking").

</details>

<details>
<summary><b>Repair</b></summary>

"Repair collection" looks for beatmaps that are in your current collection but missing locally, and restores just those. It never changes the collection's name, order or contents.

</details>

## Sources and attribution

| Purpose | Source |
| --- | --- |
| MD5 → set ID lookup | Hinamizawa mirror, Mino (catboy.best), Datenshi (osu.datenshi.pw) |
| Beatmap (.osz) download | Hinamizawa mirror, Mino. BeatConnect only if you supply your own API key (stored in the OS credential store) |

If a source is unavailable, it automatically switches to the next one. 429/503 responses respect `Retry-After`.

osu! is a trademark of ppy Pty Ltd. This app is unofficial and is not affiliated with ppy, any mirror, or osu!Collector. Copyright in beatmaps belongs to their respective creators and rights holders.

## Note (when using an osu!Collector DB)

Please only open a file you exported yourself from osu!Collector. Do not use someone else's file, or one whose terms don't allow redistribution. Files that aren't in collection.db format (e.g. .osdb) cannot be read — renaming the extension won't work.

<details>
<summary>Unverified items (click to expand)</summary>

These have not yet been confirmed on real hardware.

1. **The `version` value when creating a new collection.db** (currently `20250107`). An existing DB's value is always preserved as-is.
2. **Each mirror's response format**: the MD5 lookup URLs and JSON shapes for Hinamizawa / Mino / Datenshi, and BeatConnect's URL and auth header. Parsing is written to be lenient, but hasn't been confirmed against real responses.
3. **lazer ownership detection** (read-only scan of the `files` folder) has not been confirmed on real hardware. Reading lazer's Realm database (via `o-ca-realm.exe`) is also unconfirmed on real hardware.
4. **The minimal structure for lazer's setup-wizard import**: whether collection.db plus an empty `osu!.name.cfg` alone is recognized on a PC with no stable install.
5. **stable's .osz import**: the behavior of .osz files placed in Songs being picked up on next launch hasn't been confirmed on real hardware.
6. **windows-sys API calls** (e.g. setting the AppUserModelID) have not been built or tested on a real Windows machine.
7. Whether the installer's **automatic removal of a previous version** (e.g. under `Program Files\osu!ca`) is actually wired into the current installer configuration.
8. **Real-machine verification of both the portable zip and the installer** (actually installing/extracting and running them) has not been done.
9. Overall GUI look and behavior, and Japanese text rendering (which relies on system fonts), have not been confirmed on real hardware.

</details>

## Roadmap

- [ ] Better taste-matching accuracy (improved recommendations via the shared database)
- [ ] "Similar beatmap" suggestions, including beatmaps you don't own yet
- [ ] Beatmap tag voting and aggregated tag display
- [ ] Syncing settings and taste-judging data across devices
- [ ] A more polished light theme
- [ ] A paid plan covering some of the features above

## License notices

- Bundles the icon font `MSym.ttf` (a subset of Material Symbols, Apache License 2.0).
- Uses [Realm .NET](https://github.com/realm/realm-dotnet) (Apache License 2.0) to read lazer's `client.realm`, bundled as `o-ca-realm.exe`.
- Uses [rosu-pp](https://github.com/MaxOhn/rosu-pp) (MIT) for pp and star-rating calculations.

## Bug reports / issues

Please attach the log you can export from the in-app settings screen (`o-ca.log`) and open an [Issue](../../issues) on this repository.

---

<p align="center">
  <a href="../../releases">Releases</a> · <a href="../../issues">Issues</a>
</p>
