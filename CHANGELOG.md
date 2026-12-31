# Changelog

## v1.0.0

First stable version. / Primera versión estable.

### English
- Copy an item in the game with Ctrl+C and paste it anywhere in the Windows app with Ctrl+V to get its score.
- Take several photos in a row: the best item is marked, and the phone vibrates when one stands out.
- See the scanned item next to the one you wear, property by property.
- Save several builds and load them from a `pobb.in` link. Attack weapons, armour, evasion, block and Spirit now count, and the app warns you if you would lose attributes that you need.
- On rare items you can see how many properties can still be added.
- If an item has not sold after 48 hours, the app suggests asking 10% less; after 96 hours, 20% less.
- The build can be saved on Android without entering an account.
- Updating on Windows also removes the files left behind by v0.2.0-beta and earlier. Your own files are kept.
- The photo reader is now tested in English, Spanish, German, French and Portuguese. Only Spanish has been tested with photos of a real TV.

### Español
- Copia un objeto en el juego con Ctrl+C y pégalo en cualquier parte de la app de Windows con Ctrl+V para ver su nota.
- Haz varias fotos seguidas: se marca el mejor objeto y el móvil vibra si alguno destaca.
- Mira el objeto escaneado junto al que llevas puesto, propiedad a propiedad.
- Guarda varias builds y cárgalas con un enlace de `pobb.in`. Ahora cuentan las armas de ataque, la armadura, la evasión, el bloqueo y el Espíritu, y la app avisa si perderías atributos que necesitas.
- En los objetos raros se ve cuántas propiedades se les pueden añadir todavía.
- Si un objeto lleva 48 horas sin venderse, la app propone pedir un 10 % menos; a las 96 horas, un 20 % menos.
- En Android se puede guardar la build sin poner una cuenta.
- Al actualizar en Windows se borran también los archivos que dejaban la v0.2.0-beta y anteriores. Los tuyos se conservan.
- El lector de fotos se prueba ahora en inglés, español, alemán, francés y portugués. Con fotos de una tele real solo se ha probado en español.

## v0.2.1-beta (2026-12-29)

### English
- Compact Windows portable release: reduced from 652 files / 22 folders (~256 MB uncompressed, ~109 MB ZIP) to **2 files** (`Poe2StashValuator.exe` and `THIRD-PARTY-NOTICES.txt`, ~89 MB uncompressed, ~83 MB ZIP).
- Web UI assets and offline OCR models are now embedded inside `Poe2StashValuator.exe` and unpacked automatically to `%LocalAppData%\Poe2StashValuator\runtime\`.
- Replaced the embedded ASP.NET Core server with a lightweight built-in LAN HTTP/1.1 server and removed unused WinRT SDK and satellite language files (~72 MB trimmed).
- Safer 1-click update migration: upgrading from `v0.2.0-beta` or earlier automatically cleans up old DLLs and folders while preserving your own files, with full rollback on error.
- Matching signed Android `v0.2.1-beta` APK (`ApplicationVersion 4`) that installs cleanly over `v0.2.0-beta`.

### Español
- Release portable de Windows compacta: reducida de 652 archivos / 22 carpetas (~256 MB descomprimida, ~109 MB ZIP) a **2 archivos** (`Poe2StashValuator.exe` y `THIRD-PARTY-NOTICES.txt`, ~89 MB descomprimida, ~83 MB ZIP).
- La interfaz web y los modelos OCR sin conexión van ahora dentro de `Poe2StashValuator.exe` y se extraen automáticamente en `%LocalAppData%\Poe2StashValuator\runtime\`.
- Servidor LAN HTTP/1.1 ligero propio en lugar de ASP.NET Core y eliminación de archivos sobrantes del SDK WinRT e idiomas satélite (~72 MB menos).
- Actualización en 1 clic más limpia: al actualizar desde `v0.2.0-beta` o anterior, elimina automáticamente las DLLs y carpetas antiguas respetando tus archivos personales, con reversión completa si falla algo.
- APK de Android `v0.2.1-beta` firmada con la misma clave (`ApplicationVersion 4`), que se instala encima de `v0.2.0-beta`.

## v0.2.0-beta (2026-12-28)

### English
- Item score from 0 to 100, with the tier, the roll and the points of every modifier. A photo and the stash give the same score, on PC and on Android.
- Advice for each item: identify, sell, check its price, craft, use or discard.
- Score for your build: paste your Path of Building code in Settings to see the change in damage and survival. It is an estimate and does not cover the damage of weapons for attacks.
- New photo reader on Windows and Android, which works without internet. Two readings are compared with the official lists of the game.
- Waystones, gems and unidentified items are recognized as such, and uniques with ornaments around their name are found.
- If a number cannot be read, the app says so instead of giving a score.
- Tap an item of your stash on the phone to see its score.
- The downloads are bigger because the reader comes inside.

### Español
- Nota del objeto de 0 a 100, con el nivel, la tirada y los puntos de cada modificador. Una foto y el alijo dan la misma nota, en PC y en Android.
- Consejo para cada objeto: identificar, vender, mirar precio, mejorar, usar o descartar.
- Nota para tu build: pega tu código de Path of Building en Configuración y verás el cambio en daño y aguante. Es una estimación y no calcula el daño de las armas para ataques.
- Lector de fotos nuevo en Windows y Android, que funciona sin internet. Hace dos lecturas y las compara con las listas oficiales del juego.
- Las piedras guía, las gemas y los objetos sin identificar se reconocen como tales, y se encuentran los únicos con adornos alrededor del nombre.
- Si no puede leer un número, la app lo dice en vez de dar una nota.
- Toca un objeto de tu alijo en el móvil para ver su nota.
- Las descargas pesan más porque el lector va dentro.

## v0.1.1-beta (2026-12-27)

### English
- Android app (8.0 or later): it works without a PC and without signing in.
- The photo scanner has been rebuilt. It compares each line with the official list of item names and modifiers, so it no longer mistakes game buttons for items.
- It reads the game in English and in the language of the app (Spanish, German, French or Portuguese). Spanish is the one tested in depth.
- If it does not recognize an item it says so, instead of guessing.
- A scanned rare is priced with the same method as one read from the stash.
- On a new installation, prices are downloaded with the first scan.
- It is a beta: prices are estimates, and the scanner needs a close, sharp photo of the item box.

### Español
- App para Android (8.0 o posterior): funciona sin PC y sin iniciar sesión.
- El escáner de fotos está rehecho. Compara cada línea con la lista oficial de nombres y modificadores, y ya no confunde los botones del juego con objetos.
- Lee el juego en inglés y en el idioma de la app (español, alemán, francés o portugués). El español es el que está probado a fondo.
- Si no reconoce un objeto, lo dice en vez de inventárselo.
- Un raro escaneado se tasa con el mismo método que uno leído del alijo.
- En una instalación nueva, los precios se descargan con el primer escaneo.
- Es una beta: los precios son estimaciones, y el escáner necesita una foto cercana y nítida del cuadro del objeto.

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
