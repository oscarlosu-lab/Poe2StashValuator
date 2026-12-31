# PoE2 Stash Valuator

[![Ko-fi](https://img.shields.io/badge/Support%20on-Ko--fi-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/oscarlosu)
![Plataforma](https://img.shields.io/badge/Plataforma-Windows%2010%2F11%20%2B%20Android-0078D4)
![Versión](https://img.shields.io/badge/Release-v1.0.0-c8a252)
![Licencia](https://img.shields.io/badge/Licencia-Non--Commercial%20Source--Available-c8a252)

[English](README.md) | **Español** | [Web oficial](https://oscarlosu-lab.github.io/Poe2StashValuator/) | [Manual fácil](https://oscarlosu-lab.github.io/Poe2StashValuator/manual.html#es-que) | [Releases (v1.0.0)](https://github.com/oscarlosu-lab/Poe2StashValuator/releases)

**Tasador de alijo de Path of Exile 2 basado en la calidad real del objeto** para Windows 10/11, Android y **jugadores de consola (PS5 / Xbox)**. Lee tus pestañas públicas y Merchant Tabs vía la API oficial de Trade2, puntúa la calidad de cada objeto (`0–100`, Grado `S–D`), contrasta precios con comparables de calidad similar en el mercado en vivo e incluye **Companion Móvil por QR con escáner OCR de TV**, **Heatmap de Economía**, **lista guiada para mando** y **15 idiomas**.

![Panel principal de PoE2 Stash Valuator](docs/images/hero-dashboard.png)

![Foto real de una tele y el resultado en el móvil](docs/images/scan-gloves.jpg)

**¿Es tu primera vez?** Lee el [manual fácil con vídeos](https://oscarlosu-lab.github.io/Poe2StashValuator/manual.html#es-que): lo explica todo desde cero, con casos prácticos.

[![Ver los primeros pasos](docs/video/start-es.jpg)](https://oscarlosu-lab.github.io/Poe2StashValuator/manual.html#es-empezar)

## Características (v1.0.0)

- **Portable de Windows en un solo `.exe`**: solo `Poe2StashValuator.exe` (y `THIRD-PARTY-NOTICES.txt`), bajando de 652 archivos / 22 carpetas (~256 MB) a 2 archivos (~89 MB, ~83 MB ZIP), con limpieza automática al actualizar desde versiones anteriores.

- **Nota del objeto (0–100), igual en PC y móvil**: nivel, tirada y utilidad de cada modificador, uno a uno, y qué hacer con la pieza: identificar, vender, mirar precio, mejorar, usar o descartar.
- **Para tu build**: pega tu código de Path of Building o un enlace de `pobb.in` en Configuración y mira cuánto daño y aguante te daría un objeto, junto a lo que llevas puesto. Puedes guardar varias builds. Es una estimación, y es opcional.
- **Ctrl+C en el juego, Ctrl+V en la app**: copia un objeto con el ratón encima y pégalo en cualquier parte de la app de Windows para ver su nota.
- **Precios como los de un comprador real**: todo lo que no tiene precio en el Exchange se compara con anuncios reales de compra inmediata en Trade2: los raros por los mods que importan, las bases y tablillas por tipo y usos restantes, y las gemas por nivel y huecos. Da peso a los anuncios tan buenos como el tuyo, ignora la ganga suelta y te avisa si no hay nada con qué comparar. La calidad (`Q0–Q100`, Grado `S/A/B/C/D`) se sigue puntuando con los rolls reales.
- **Precios reales de divisas**: divisas, Destinos, esencias y demás objetos del Exchange se tasan por lo que los jugadores han pagado de verdad, según el historial por horas del Currency Exchange del juego, con `poe2scout` y `poe.ninja` como respaldo.
- **Sesión oficial WebView2 y ritmo natural**: inicio de sesión dentro de la propia app sin extraer cookies. Limitador adaptativo por política con esperas persistentes y perfiles de ritmo (`Seguro`, `Conservador`, `Rápido`).
- **Pensado para consola (PS5 / Xbox)**: servidor LAN PWA integrado (puerto `5282`) con código QR offline. Abre la app en tu móvil o tablet por Wi-Fi para ver tu alijo, re-etiquetar por `(Fila, Columna)` o escanear tooltips de la TV.
- **App para Android**: escanea objetos con la cámara y consulta tu alijo sin PC y sin iniciar sesión.
- **Escáner de objetos en la tele**: procesa fotos de la tele, ajusta contraste, detecta rareza y aplica búsqueda difusa contra `poe2scout` y los stats oficiales de PoE 2. Haz varias fotos seguidas y compáralas; el móvil vibra si alguna destaca.
- **Objetos que no se venden**: a las 48 horas la app te propone pedir un 10 % menos, y a las 96 horas un 20 % menos.
- **Heatmap de Economía y Conversor**: subidas y bajadas (`24h` / `7d`), Top Gainers/Losers y conversor rápido `Divine ↔ Exalted ↔ Chaos`.
- **Mapa de alijo y Regex**: vista `12×12` / `24×24` Quad con mapa de calor y generador de Regex en 1 clic (`≤ 250` caracteres).
- **15 idiomas + nombres oficiales**: detección automática del idioma del sistema con botón `EN ↔ Sistema`, soporte RTL para árabe y nombres oficiales localizados.
- **Privacidad y Diagnóstico 1-clic**: base de datos SQLite 100% local (`%LocalAppData%\Poe2StashValuator\data.db`) e informe de diagnóstico enmascarado de solo lectura.

## Instalación (Windows 10/11)

Este repositorio distribuye **únicamente releases compiladas oficiales y documentación**.

1. Descarga **`Poe2StashValuator-v1.0.0-win-x64.zip`** y **`SHA256SUMS.txt`** desde [Releases](https://github.com/oscarlosu-lab/Poe2StashValuator/releases).
2. Comprueba la integridad en PowerShell:
   ```powershell
   Get-FileHash .\Poe2StashValuator-v1.0.0-win-x64.zip -Algorithm SHA256
   ```
3. Descomprime en cualquier carpeta (2 archivos: `Poe2StashValuator.exe` y `THIRD-PARTY-NOTICES.txt`) y ejecuta **`Poe2StashValuator.exe`**.
4. Asegúrate de tener **Microsoft Edge WebView2 Runtime** (preinstalado en Windows 11).

## Instalación (Android 8 o posterior)

1. En el móvil, descarga **`Poe2StashValuator-v1.0.0-android.apk`** desde [Releases](https://github.com/oscarlosu-lab/Poe2StashValuator/releases).
2. Ábrelo y permite la instalación desde ese origen.
3. Las versiones nuevas se instalan encima de la anterior y conservan tus datos.

## Apoyar el proyecto

Si PoE2 Stash Valuator te resulta útil, puedes apoyar el desarrollo en [Ko-fi](https://ko-fi.com/oscarlosu).

## Licencia

Distribuido bajo **Non-Commercial Source-Available License with Mandatory Attribution (`oscarlosu-lab`)**. Gratuito para uso personal no comercial. Consulta [LICENSE](LICENSE).

Proyecto no afiliado, respaldado ni patrocinado por Grinding Gear Games.
