# pwa2pwa

## English

### What it is

`pwa2pwa` is a console tool that makes an existing website **installable as a PWA**. Given a URL,
it produces the files a site needs to become a Progressive Web App and hands them to you to drop
into your site. It does **not** host anything and does **not** modify your live site.

It reuses PWABuilder's real `ManifestCreator` engine (the same code the main product uses to build a
manifest from a page's HTML), but packaged as a small, dependency-light, cross-platform CLI.

### What it generates

Running `pwa2pwa <url>` writes into an output folder:

| File | Purpose |
|---|---|
| `manifest.json` | A valid web app manifest (correct spec keys: `name`, `short_name`, `start_url`, `theme_color`, `icons`, …). |
| `service-worker.js` | A standalone, offline-first service worker (no build step, no workbox). |
| `icons/icon-192.png`, `icons/icon-512.png` | App icons resized (ImageSharp) from the site's best icon. |
| `INSTRUCTIONS.md` | How to wire the manifest link and service-worker registration into your site. |

### How it works (pipeline)

1. **Fetch + parse:** downloads the page and reads its `<head>` metadata with HtmlAgilityPack.
2. **Manifest:** `ManifestCreator` derives `name`, `short_name`, `description`, `theme_color`,
   `display`, `dir`, icons, etc. If the page can't be read as HTML, it falls back to a URL-derived manifest.
3. **Icons:** picks the best candidate icon (manifest icons, then `/favicon.ico`), decodes it with
   ImageSharp and writes 192×192 and 512×512 PNGs. If none is decodable, it keeps the site's original icons.
4. **Service worker:** writes a self-contained offline-first SW (cache-first with network fallback).
5. **Instructions:** writes a short guide for wiring it up.

### Install & usage

Full guide (all platforms): see the repo's `apps/pwa-cli/TELEPITES.md` (HU) / `README.md` (EN).

```bash
# From source (no install), needs .NET 10 SDK:
dotnet run --project apps/pwa-cli -- https://example.com

# As a .NET global tool (Windows/macOS/Linux, needs .NET 10):
cd apps/pwa-cli && ./install.ps1
pwa2pwa https://example.com

# Self-contained single-file binary (no .NET needed on the target):
dotnet publish apps/pwa-cli/PwaCli.csproj -c Release -r osx-arm64 \
  --self-contained -p:PublishSingleFile=true -p:PackAsTool=false -p:EnableCompressionInSingleFile=true
```

Usage: `pwa2pwa <url> [--out <folder>]` (default output: `./pwa-output/<host>`).

### Design notes

- **Lean & cross-platform:** the CLI does not reference the heavy web app (no Skia/Puppeteer/Azure),
  only `ManifestCreator` + its models + ImageSharp + HtmlAgilityPack. This keeps self-contained
  single-file builds small and portable across Windows/macOS/Linux.
- `InvariantGlobalization=true` avoids an ICU dependency, improving portability.

### Limitations

- The manifest is built from HTML metadata; a manifest injected purely by JavaScript is not seen
  (that requires the main product's Puppeteer-based analysis).
- The generated service worker is a simple offline cache; complex apps may want a tailored strategy.
- A PWA must be served over HTTPS (localhost is exempt) for the service worker to register.
- This covers "website → PWA" (manifest+SW+icons); app-store packaging (MSIX/Android) is a separate step.

---

## Magyar

### Mi ez

A `pwa2pwa` egy konzolos eszköz, amely egy meglévő weboldalt **telepíthető PWA-vá** tesz. Egy URL-ből
előállítja a PWA-vá váláshoz szükséges fájlokat, és átadja őket, hogy az oldaladra helyezd. Nem hostol
semmit, és nem módosítja az élő oldaladat.

A PWABuilder valódi `ManifestCreator` motorját használja újra (ugyanaz a kód, amivel a fő termék is
manifestet készít egy oldal HTML-jéből), de kicsi, kevés függőségű, platformfüggetlen CLI-ként.

### Mit állít elő

A `pwa2pwa <url>` egy kimeneti mappába írja:

| Fájl | Szerep |
|---|---|
| `manifest.json` | Érvényes web app manifest (helyes kulcsokkal: `name`, `short_name`, `start_url`, `theme_color`, `icons`, …). |
| `service-worker.js` | Önálló, offline-first service worker (nincs build-lépés, nincs workbox). |
| `icons/icon-192.png`, `icons/icon-512.png` | App-ikonok az oldal legjobb ikonjából átméretezve (ImageSharp). |
| `INSTRUCTIONS.md` | Hogyan kösd be a manifest-linket és a service worker regisztrációját. |

### Hogyan működik (folyamat)

1. **Letöltés + elemzés:** letölti az oldalt, és a `<head>` metaadatait HtmlAgilityPack-kel olvassa.
2. **Manifest:** a `ManifestCreator` levezeti a `name`, `short_name`, `description`, `theme_color`,
   `display`, `dir`, ikonok stb. értékeket. Ha az oldal nem olvasható HTML-ként, URL-alapú manifestre esik vissza.
3. **Ikonok:** kiválasztja a legjobb jelölt ikont (manifest-ikonok, majd `/favicon.ico`), ImageSharp-pal
   dekódolja, és 192×192 + 512×512 PNG-t ír. Ha nincs dekódolható, megtartja az oldal eredeti ikonjait.
4. **Service worker:** önálló, offline-first SW-t ír (cache-first, hálózati tartalékkal).
5. **Útmutató:** rövid bekötési útmutatót ír.

### Telepítés és használat

Teljes útmutató (minden platform): a repó `apps/pwa-cli/TELEPITES.md` (HU) / `README.md` (EN).

```bash
# Forrásból (telepítés nélkül), kell .NET 10 SDK:
dotnet run --project apps/pwa-cli -- https://example.com

# .NET global toolként (Windows/macOS/Linux, kell .NET 10):
cd apps/pwa-cli && ./install.ps1
pwa2pwa https://example.com

# Self-contained egyfájlos bináris (a célgépen nem kell .NET):
dotnet publish apps/pwa-cli/PwaCli.csproj -c Release -r osx-arm64 \
  --self-contained -p:PublishSingleFile=true -p:PackAsTool=false -p:EnableCompressionInSingleFile=true
```

Használat: `pwa2pwa <url> [--out <mappa>]` (alapból: `./pwa-output/<host>`).

### Tervezési megjegyzések

- **Lean és platformfüggetlen:** a CLI nem hivatkozik a nehéz web-appra (nincs Skia/Puppeteer/Azure),
  csak a `ManifestCreator` + modellek + ImageSharp + HtmlAgilityPack. Így a self-contained egyfájlos
  buildek kicsik és hordozhatók Windows/macOS/Linux között.
- Az `InvariantGlobalization=true` kizárja az ICU-függőséget, ami javítja a hordozhatóságot.

### Korlátok

- A manifest az oldal HTML-metaadataiból készül; a kizárólag JavaScriptből injektált manifestet nem látja
  (ahhoz a fő termék Puppeteer-alapú elemzése kell).
- A generált service worker egyszerű offline-cache; összetett app testreszabott stratégiát igényelhet.
- A PWA-nak HTTPS-en kell futnia (a `localhost` kivétel), hogy a service worker regisztrálódjon.
- Ez a „weboldal → PWA" (manifest+SW+ikon) irányt fedi; a bolti csomagolás (MSIX/Android) külön lépés.
