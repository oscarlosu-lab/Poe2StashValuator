# Security & Privacy Policy

## Local-Only Data
- All synced stash items, market caches, net-worth snapshots, OCR scans, and settings are stored locally in `%LocalAppData%\Poe2StashValuator\data.db`.
- No personal telemetry or stash data is sent to any third-party server controlled by the author.
- If you paste a `pobb.in` link as your build, the app downloads that build from `pobb.in`. If you paste the code itself, nothing is requested.

## Official Session Handling
- Authentication with Path of Exile 2 happens directly inside an isolated Microsoft Edge WebView2 window.
- The app does not extract cookies, store passwords, or bypass Cloudflare/CAPTCHAs.

## Integrity Verification
- Every official release includes `SHA256SUMS.txt`. Always verify the ZIP hash before running.

## Diagnostics
- The built-in 1-click diagnostic report is read-only and masks account details, local paths, and personal identifiers.

## Reporting a Vulnerability
- Please report security concerns by opening a GitHub Issue on `oscarlosu-lab/Poe2StashValuator` without posting personal credentials or private logs.
