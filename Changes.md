# Changes

## English

Summary of the work done on this fork: getting the monorepo building and tested on current
toolchains, fixing real bugs surfaced by the new tests, and adding the `pwa2pwa` tool.

### Build & housekeeping

- **.NET 10:** the projects target `net10.0`; building requires the .NET 10 SDK. Build is green
  (0 warnings, 0 errors) and the app runs end-to-end.
- **npm vulnerabilities:** reduced from 44 (10 high) to **0** in the main frontend — non-breaking
  `npm audit fix`, removal of the unused `accessibility-insights-scan` dependency, and an `nyc` bump.
- **Dead code:** removed an unreferenced `TargetDeviceFamilies` class.
- **Docs:** README updated from .NET 9 to .NET 10; Hungarian README + install guide added.

### Tests (all green)

Suites were added or repaired across the repo: backend (.NET), Microsoft Store, Google Play, CLI,
manifest-validation, site-analytics, and all five web components (unit + Karma render). Where a
project had no test infrastructure, a lightweight one was introduced.

### Real bugs fixed (found via the new tests)

1. **manifest-validation `isInstallReady`** always returned `false` even for valid manifests — it
   checked result count instead of validity.
2. **manifest-validation** rejected invalid JSON with a bare string in one path and an `Error` in
   another — made consistent (`Error`).
3. **pwa-update `swpath`** attribute was ignored (always overwritten in `firstUpdated`).
4. **pwa-update** produced a double slash (`//pwabuilder-sw.js`) at the site root.
5. **manifest-previewer** parsed sizes and rgb() channels with radix 16 (should be base 10).
6. **pwa-inking** `setHorizontalAlignment` threw on an empty toolbar (unguarded `this.tools.forEach`).

Also fixed environment-caused breakages: a Node 24 import-attribute syntax (`assert` → `with`) in a
manifest-validation test, and a TypeScript lockfile drift in pwa-update (4.6.3 → 7.0.2).

### New: pwa2pwa

A lean, cross-platform console tool that turns a URL into an installable PWA (manifest + service
worker + icons), reusing PWABuilder's `ManifestCreator`. See the [pwa2pwa](pwa2pwa) page.

---

## Magyar

A forkon végzett munka összefoglalója: a monorepo fordíthatóvá és tesztelté tétele a jelenlegi
eszköztárakon, a tesztek által felszínre hozott valódi hibák javítása, és a `pwa2pwa` eszköz hozzáadása.

### Build és karbantartás

- **.NET 10:** a projektek `net10.0`-t céloznak; a fordításhoz .NET 10 SDK kell. A build zöld
  (0 figyelmeztetés, 0 hiba), és az app végponttól végpontig fut.
- **npm sérülékenységek:** a fő frontendben 44-ről (10 magas) **0-ra** csökkentve — törésmentes
  `npm audit fix`, a használatlan `accessibility-insights-scan` törlése, és `nyc` frissítés.
- **Halott kód:** eltávolítottunk egy nem hivatkozott `TargetDeviceFamilies` osztályt.
- **Dokumentáció:** README frissítve .NET 9-ről 10-re; magyar README + telepítési útmutató hozzáadva.

### Tesztek (mind zöld)

A repóban több helyen adtunk hozzá vagy javítottunk tesztkészletet: backend (.NET), Microsoft Store,
Google Play, CLI, manifest-validation, site-analytics, és mind az öt web component (egység + Karma render).
Ahol nem volt teszt-infrastruktúra, ott egy pehelysúlyút vezettünk be.

### Javított valódi hibák (a tesztek találták meg)

1. **manifest-validation `isInstallReady`** érvényes manifesten is mindig `false`-t adott — a darabszámot
   nézte a validitás helyett.
2. **manifest-validation** érvénytelen JSON-t az egyik ágon sima stringgel, a másikon `Error`-ral utasított
   el — egységesítve (`Error`).
3. **pwa-update `swpath`** attribútum figyelmen kívül maradt (a `firstUpdated` mindig felülírta).
4. **pwa-update** dupla perjelet gyártott (`//pwabuilder-sw.js`) a site gyökerén.
5. **manifest-previewer** a méreteket és az rgb() csatornákat 16-os számrendszerben olvasta (10-es kell).
6. **pwa-inking** `setHorizontalAlignment` üres eszköztáron dobott (őrizetlen `this.tools.forEach`).

Környezet okozta törések is javítva: egy Node 24-es import-attribútum szintaxis (`assert` → `with`) egy
manifest-validation tesztben, és egy TypeScript lockfile-drift a pwa-update-ben (4.6.3 → 7.0.2).

### Új: pwa2pwa

Egy lean, platformfüggetlen konzolos eszköz, amely URL-ből telepíthető PWA-t készít (manifest + service
worker + ikonok), a PWABuilder `ManifestCreator`-át használva. Lásd a [pwa2pwa](pwa2pwa) oldalt.
