# Changelog

## v0.1.0-beta (Upcoming First Public Beta)

### English
- Initial public binary release for Windows 10/11 (`win-x64` portable self-contained build).
- Quality-based valuation engine (`quality_v2`): real PoE 2 object mod parsing (`explicit`, `implicit`, `desecrated`, `crafted`), roll perfection within tier, `0–100` quality score (`S–D` grade), exact skill-level matching, Gem level/quality/socket filters, self-listing exclusion, IQR upper-outlier rejection, and quality-weighted `P25 / P40 / P65` prices.
- Currency protection so Exchange bulk prices (`poe2scout` / `poe.ninja`) are never overwritten by Trade2 noise.
- Data safety & batching: partial-sync protection against accidental inventory wipes, isolated demo backup/restore, and oldest-first batch checking that never stalls on zero-result items.
- Rate-limiter hardening: per-policy serialization across PC and mobile requests, natural pacing profiles (`Safe`, `Conservative`, `Fast`), and persistent cooldown countdowns.
- 7-day expiration on live Trade2 overrides and fractional bulk price notes below `1 Ex` (e.g. `~b/o 1/10 exalted`).
- Console-first Mobile LAN PWA with offline QR code, native Windows TV tooltip OCR, Economy Heatmap, Controller Reprice Checklist, Stash Regex generator, 15 languages with official item names, and 1-click masked diagnostics.

### Español
- Primera release pública compilada para Windows 10/11 (`win-x64` portable autocontenido).
- Motor de valoración por calidad (`quality_v2`): parseo real de mods de PoE 2, perfección de rolls por tier, puntuación `0–100` (Grado `S–D`), filtros exactos de gemas y niveles de habilidad, exclusión de tu propio anuncio, rechazo de extremos caros (IQR) y precios ponderados `P25 / P40 / P65`.
- Protección de precios de divisas (`poe2scout` / `poe.ninja`) frente a ruido en Trade2.
- Seguridad de datos y tandas: protección ante sincronizaciones parciales/vacías, copia de seguridad y restauración automática de la demo, y avance continuo en `Contrastar Todo`.
- Rate-limiter serializado por política entre PC y móvil, ritmos naturales (`Seguro`, `Conservador`, `Rápido`) y caducidad de 7 días para precios en vivo.
- Companion móvil LAN por QR offline, escáner OCR de TV, Heatmap de Economía, lista guiada para mando, generador de Regex, 15 idiomas con nombres oficiales y diagnóstico 1-clic enmascarado.
