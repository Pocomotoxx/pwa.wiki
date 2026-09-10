# Architecture

## English

PWABuilder is a **monorepo** of several tools in the PWA family. Backend services are ASP.NET Core
(.NET 10, C#); the main app's frontend is Lit + TypeScript built with Vite; the web components use
Lit; two Node.js services handle store packaging.

### Projects

| Path | Type | What it does |
|---|---|---|
| `apps/pwabuilder` | .NET 10 + Lit/TS | Main app + API: analyzes a URL (Puppeteer + Lighthouse), detects/creates manifests and service workers, generates icons, stores results. Serves the SPA and the API from one process. |
| `apps/pwa-cli` | .NET 10 console | **pwa2pwa** — the installable CLI that turns a URL into an installable PWA. Reuses `ManifestCreator`. |
| `apps/pwabuilder-microsoft-store` | .NET 10 | Microsoft Store (MSIX) packaging service (makeappx/makepri wrappers). |
| `apps/pwabuilder-google-play` | Node.js/TS | Google Play (Android TWA) packaging service (Bubblewrap). |
| `apps/cli` | Node.js/TS | `@pwabuilder/cli` — scaffolds new PWA projects from templates. |
| `apps/blog`, `apps/pwabuilder-vscode` | — | Blog site; VS Code extension. |
| `components/pwa-install` | Lit | Web component for a great install experience. |
| `components/pwa-auth` | Lit | Sign-in component (Microsoft/Google/Facebook/Apple). |
| `components/pwa-update` | Lit | Service-worker update / offline toast component. |
| `components/pwa-inking` | Lit | Inking canvas + toolbar component. |
| `components/manifest-previewer` | Lit | Previews a PWA from its manifest. |
| `libraries/manifest-validation` | Node/TS | Manifest validation by PWABuilder criteria. |
| `libraries/site-analytics` | Node/TS | Analytics wrapper (OneDS). |

### Key backend services (apps/pwabuilder)

- **ManifestDetector / ManifestCreator** — find an existing manifest, or generate one from HTML.
- **ManifestAnalyzer / ServiceWorkerAnalyzer** — assess PWA capabilities against required/recommended checks.
- **ImageGenerator / StoreImageCreator** — produce icon sets.
- **PuppeteerService / LighthouseService** — headless-browser analysis.
- In **Development** mode, external stores (Cosmos/Redis/Blob/Queue) are replaced with in-memory
  implementations, so the app runs with no Azure subscription.

### How pwa2pwa relates

`pwa2pwa` extracts just the `ManifestCreator` dependency closure (manifest models, helpers, ImageSharp,
HtmlAgilityPack) into a lean, cross-platform console app — no Puppeteer/Skia/Azure — so it can ship as
a small self-contained binary.

---

## Magyar

A PWABuilder egy **monorepo**, több PWA-eszközzel. A backend szolgáltatások ASP.NET Core-ban (.NET 10, C#)
készülnek; a fő app frontendje Lit + TypeScript (Vite); a web componentek Lit-alapúak; két Node.js
szolgáltatás végzi a bolti csomagolást.

### Projektek

| Útvonal | Típus | Mit csinál |
|---|---|---|
| `apps/pwabuilder` | .NET 10 + Lit/TS | Fő app + API: URL-elemzés (Puppeteer + Lighthouse), manifest/SW detektálás és -készítés, ikongenerálás, eredménytárolás. Egy folyamat szolgálja az SPA-t és az API-t. |
| `apps/pwa-cli` | .NET 10 konzol | **pwa2pwa** — a telepíthető CLI, amely URL-ből telepíthető PWA-t készít. A `ManifestCreator`-t használja. |
| `apps/pwabuilder-microsoft-store` | .NET 10 | Microsoft Store (MSIX) csomagoló (makeappx/makepri). |
| `apps/pwabuilder-google-play` | Node.js/TS | Google Play (Android TWA) csomagoló (Bubblewrap). |
| `apps/cli` | Node.js/TS | `@pwabuilder/cli` — új PWA-projekt sablonból. |
| `apps/blog`, `apps/pwabuilder-vscode` | — | Blog; VS Code bővítmény. |
| `components/pwa-install` | Lit | Telepítési élmény web component. |
| `components/pwa-auth` | Lit | Bejelentkezés (Microsoft/Google/Facebook/Apple). |
| `components/pwa-update` | Lit | SW-frissítés / offline toast component. |
| `components/pwa-inking` | Lit | Rajz-vászon + eszköztár. |
| `components/manifest-previewer` | Lit | PWA-előnézet a manifestből. |
| `libraries/manifest-validation` | Node/TS | Manifest-validáció PWABuilder-kritériumok szerint. |
| `libraries/site-analytics` | Node/TS | Analitika-wrapper (OneDS). |

### Fő backend szolgáltatások (apps/pwabuilder)

- **ManifestDetector / ManifestCreator** — meglévő manifest keresése, vagy generálás HTML-ből.
- **ManifestAnalyzer / ServiceWorkerAnalyzer** — PWA-képességek vizsgálata a kötelező/ajánlott ellenőrzések ellen.
- **ImageGenerator / StoreImageCreator** — ikonkészletek.
- **PuppeteerService / LighthouseService** — headless-böngészős elemzés.
- **Development** módban a külső tárolók (Cosmos/Redis/Blob/Queue) memórián belüli megvalósításra
  cserélődnek, így az app Azure-előfizetés nélkül fut.

### Hogyan kapcsolódik a pwa2pwa

A `pwa2pwa` csak a `ManifestCreator` függőségi zárványát emeli ki (manifest-modellek, segédek,
ImageSharp, HtmlAgilityPack) egy lean, platformfüggetlen konzolappba — Puppeteer/Skia/Azure nélkül —,
így kis, self-contained binárisként szállítható.
