# PoE2 Stash Valuator

[![Ko-fi](https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/oscarlosu)
![Platform](https://img.shields.io/badge/Platform-Windows%2010%2F11%20%2B%20Android-0078D4)
![Release](https://img.shields.io/badge/Release-v1.0.0-c8a252)
![License](https://img.shields.io/badge/License-Non--Commercial%20Source--Available-c8a252)

**English** | [Español](README_ES.md) | [Website](https://oscarlosu-lab.github.io/Poe2StashValuator/) | [Easy guide](https://oscarlosu-lab.github.io/Poe2StashValuator/manual.html#en-que) | [Releases (v1.0.0)](https://github.com/oscarlosu-lab/Poe2StashValuator/releases)

A **quality-based Path of Exile 2 stash valuator** for Windows 10/11, Android **and console players (PS5 / Xbox)**. It reads your public and Merchant stash tabs through the official Trade2 API, scores item quality (`0–100`, Grade `S–D`), contrasts prices against live market listings weighted by comparable quality, and includes a **Wi-Fi QR Mobile Companion with TV Tooltip OCR**, **Economy Heatmap**, **Controller Reprice Checklist**, and **15 languages**.

![PoE2 Stash Valuator Dashboard](docs/images/hero-dashboard.png)

![Real photo of a TV and the result on the phone](docs/images/scan-gloves.jpg)

**New here?** Read the [easy guide with videos](https://oscarlosu-lab.github.io/Poe2StashValuator/manual.html#en-que): it explains everything from scratch, with practical cases.

[![Watch the first steps](docs/video/start-en.jpg)](https://oscarlosu-lab.github.io/Poe2StashValuator/manual.html#en-empezar)

## Features (v1.0.0)

- **Single-file Windows portable**: just `Poe2StashValuator.exe` (and `THIRD-PARTY-NOTICES.txt`), down from 652 files / 22 folders (~256 MB) to 2 files (~89 MB, ~83 MB ZIP), with automatic cleanup when updating from older versions.

- **Item score (0–100), the same on PC and phone**: tier, roll and usefulness of every modifier, one by one, and what to do with the item: identify, sell, check its price, craft, use or discard.
- **For your build**: paste your Path of Building code or a `pobb.in` link in Settings and see how much damage and survival an item would give you, next to what you wear now. You can save several builds. It is an estimate, and optional.
- **Ctrl+C in the game, Ctrl+V in the app**: copy an item with the mouse over it and paste it anywhere in the Windows app to get its score.
- **Prices Like a Real Buyer**: Every item without an Exchange price is compared with real instant-buyout listings on Trade2: rares by the mods that matter, bases and tablets by type and uses left, gems by level and sockets. It weighs the listings as good as yours, skips lone bargains, and says so when there is nothing to compare. Item quality (`Q0–Q100`, Grade `S/A/B/C/D`) is still scored from actual rolls.
- **Real Currency Prices**: Currency, Fates, essences and other Exchange goods are priced by what players actually paid, from the hourly history of the in-game Currency Exchange, with `poe2scout` and `poe.ninja` as backup.
- **Official WebView2 Session & Natural Pacing**: Sign in directly inside an isolated WebView2 drawer with no cookie extraction. Adaptive per-policy rate limiting with persistent cooldowns and human-like pacing (`Safe`, `Conservative`, `Fast`).
- **Console-First Companion (PS5 / Xbox)**: Built-in LAN PWA server (port `5282`) with an offline QR code. Open it on any phone or tablet over Wi-Fi to browse your stash, track controller repricing by `(Row, Column)`, or snap a photo of your TV.
- **Android App**: Scan items with the camera and browse your stash without a PC and without signing in.
- **TV Tooltip Scanner**: Captures dark TV tooltips, inverts/enhances contrast, detects rarity headers, and fuzzy-matches names and mods against live market data and official PoE 2 stats. Take several photos in a row and compare them; the phone vibrates when one stands out.
- **Items that do not sell**: after 48 hours the app suggests asking 10% less, and after 96 hours 20% less.
- **Economy Heatmap & Converter**: Track `24h` / `7d` movers, Top Gainers/Losers, and convert `Divine ↔ Exalted ↔ Chaos` instantly.
- **Stash Grid & Regex Generator**: Interactive `12×12` / `24×24` Quad stash map with heat overlay and 1-click search regex (`≤ 250` chars).
- **15 Languages + Official Item Names**: Automatic OS language detection with instant `EN ↔ System` toggle, RTL support for Arabic, and official localized item names.
- **Privacy & One-Click Diagnostics**: All data stays in local SQLite (`%LocalAppData%\Poe2StashValuator\data.db`), with a read-only masked diagnostic report.

## Installation (Windows 10/11)

This repository distributes **official compiled releases and documentation only**.

1. Download **`Poe2StashValuator-v1.0.0-win-x64.zip`** and **`SHA256SUMS.txt`** from [Releases](https://github.com/oscarlosu-lab/Poe2StashValuator/releases).
2. Verify the download integrity in PowerShell:
   ```powershell
   Get-FileHash .\Poe2StashValuator-v1.0.0-win-x64.zip -Algorithm SHA256
   ```
3. Extract to any folder (2 files: `Poe2StashValuator.exe` and `THIRD-PARTY-NOTICES.txt`) and run **`Poe2StashValuator.exe`**.
4. Ensure **Microsoft Edge WebView2 Runtime** is installed (preinstalled on Windows 11).

## Installation (Android 8 or later)

1. On the phone, download **`Poe2StashValuator-v1.0.0-android.apk`** from [Releases](https://github.com/oscarlosu-lab/Poe2StashValuator/releases).
2. Open it and allow the installation from that source.
3. Newer versions install over the previous one and keep your data.

## Support the Project

If PoE2 Stash Valuator helps you trade faster, consider supporting development on [Ko-fi](https://ko-fi.com/oscarlosu).

## License

Licensed under the **Non-Commercial Source-Available License with Mandatory Attribution (`oscarlosu-lab`)**. Free for personal, non-commercial use. See [LICENSE](LICENSE).

Not affiliated with, endorsed by, or sponsored by Grinding Gear Games.
