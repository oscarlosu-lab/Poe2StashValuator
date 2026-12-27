# Changelog

## v0.1.0-beta (2026-12-27, first public beta)

### English
- Initial public binary release for Windows 10/11 (`win-x64` portable self-contained build).
- Pricing engine that searches like a buyer: rares by their key mods, bases by type and level, tablets by uses left, gems by level and sockets, only against instant-buyout listings; excludes your own listings, ignores lone bargains, and never invents a price without comparables.
- Prices follow what really sells: the app climbs while listings vanish within a couple of hours and stops where they pile up.
- One-click updates: each beta offers the next one, checks its SHA256 and restarts by itself.
- Currency priced from the official hourly history of the in-game Currency Exchange, with `poe2scout` / `poe.ninja` as backup.
- Data safety & batching: partial-sync protection against accidental inventory wipes, isolated demo backup/restore, and oldest-first batch checking that never stalls on zero-result items.
- Rate-limiter hardening: per-policy serialization across PC and mobile requests, natural pacing profiles (`Safe`, `Conservative`, `Fast`), and persistent cooldown countdowns.
- 7-day expiration on live Trade2 overrides and fractional bulk price notes below `1 Ex` (e.g. `~b/o 1/10 exalted`).
- Console-first Mobile LAN PWA with offline QR code, native Windows TV tooltip OCR, Economy Heatmap, Controller Reprice Checklist, Stash Regex generator, 15 languages with official item names, and 1-click masked diagnostics.

### Español
- Primera release pública compilada para Windows 10/11 (`win-x64` portable autocontenido).
- Motor de precios que busca como un comprador: raros por sus mods clave, bases por tipo y nivel, tablillas por usos restantes y gemas por nivel y huecos, solo frente a anuncios de compra inmediata; excluye tus propios anuncios, ignora la ganga suelta y nunca inventa un precio sin comparables.
- Los precios siguen lo que se vende de verdad: la app sube mientras los anuncios desaparecen en un par de horas y se para donde se acumulan.
- Actualización en un clic: cada beta ofrece la siguiente, comprueba su SHA256 y se reinicia sola.
- Divisas tasadas con el historial oficial por horas del Currency Exchange del juego, con `poe2scout` / `poe.ninja` como respaldo.
- Seguridad de datos y tandas: protección ante sincronizaciones parciales/vacías, copia de seguridad y restauración automática de la demo, y avance continuo en `Contrastar Todo`.
- Rate-limiter serializado por política entre PC y móvil, ritmos naturales (`Seguro`, `Conservador`, `Rápido`) y caducidad de 7 días para precios en vivo.
- Companion móvil LAN por QR offline, escáner OCR de TV, Heatmap de Economía, lista guiada para mando, generador de Regex, 15 idiomas con nombres oficiales y diagnóstico 1-clic enmascarado.
