# Testing

## English

Tests run with each project's native runner. All suites are green.

### .NET

```bash
dotnet test PWABuilder.sln
```

Covers the main app (`PWABuilder.Tests`) and the Microsoft Store service
(`PWABuilder.MicrosoftStore.Tests`). Backend tests avoid the network/browser by directly
exercising analyzers, detectors, validators, image generation, and using `WebApplicationFactory`
for HTTP-level controller integration.

### Node projects & libraries

Inside each folder: `npm test` (uses `node --test`). Applies to `apps/pwabuilder-google-play`,
`apps/cli`, `libraries/manifest-validation`, `libraries/site-analytics`.

### Web components (Karma, headless Chrome)

`components/pwa-install`, `pwa-update`, `pwa-auth`, `manifest-previewer`, `pwa-inking`:

```bash
# render tests in a real (headless) browser
CHROME_BIN="<path-to-chrome>" npx karma start --browsers ChromeHeadless --single-run
# some components also have node unit tests:
npm run test:unit
```

### Approach

- **Deterministic first:** pure logic (URL/manifest/icon/color helpers, analyzers, validators) is
  unit-tested without network or browser, using fakes/stubs for `IHttpClientFactory`, Puppeteer, Redis.
- **Real engines where cheap:** ImageSharp decoding is tested with images generated at runtime.
- **HTTP end-to-end:** controllers via `WebApplicationFactory` with in-memory services.
- **Browser render:** web components via Karma + `@open-wc/testing` (shadow-DOM assertions).
- Integration paths that need real external systems (Lighthouse, makeappx, Bubblewrap, Azure, live OAuth,
  canvas pointer input) are intentionally out of scope for the automated suites.

---

## Magyar

A tesztek az egyes projektek saját futtatójával futnak. Minden suite zöld.

### .NET

```bash
dotnet test PWABuilder.sln
```

Lefedi a fő appot (`PWABuilder.Tests`) és a Microsoft Store szolgáltatást
(`PWABuilder.MicrosoftStore.Tests`). A backend-tesztek hálózat/böngésző nélkül futnak: közvetlenül az
elemzőket, detektorokat, validátorokat, az ikongenerálást tesztelik, a HTTP-szintű controller-integrációt
pedig `WebApplicationFactory`-val.

### Node-projektek és könyvtárak

Az adott mappában: `npm test` (`node --test`). Ez vonatkozik: `apps/pwabuilder-google-play`,
`apps/cli`, `libraries/manifest-validation`, `libraries/site-analytics`.

### Web componentek (Karma, headless Chrome)

`components/pwa-install`, `pwa-update`, `pwa-auth`, `manifest-previewer`, `pwa-inking`:

```bash
# render-tesztek valós (headless) böngészőben
CHROME_BIN="<chrome-útvonal>" npx karma start --browsers ChromeHeadless --single-run
# néhány komponensnek node egységtesztje is van:
npm run test:unit
```

### Megközelítés

- **Előbb a determinisztikus:** a tiszta logika (URL/manifest/ikon/szín-segédek, elemzők, validátorok)
  hálózat és böngésző nélkül tesztelt, fake/stub `IHttpClientFactory`, Puppeteer, Redis mellett.
- **Valódi motorok, ahol olcsó:** az ImageSharp-dekódolást futásidőben generált képekkel teszteljük.
- **HTTP end-to-end:** controllerek `WebApplicationFactory`-val, memórián belüli szolgáltatásokkal.
- **Böngészős render:** web componentek Karma + `@open-wc/testing` (shadow-DOM assertek).
- A valós külső rendszert igénylő integrációs utak (Lighthouse, makeappx, Bubblewrap, Azure, élő OAuth,
  canvas pointer-bevitel) szándékosan kívül esnek az automata suite-okon.
