# Development

## English

### Prerequisites

- **.NET 10 SDK** — backend, and the pwa2pwa CLI. Verify: `dotnet --version` (10.0.x).
- **Node.js** (LTS) + npm — the main app's frontend, the Node services, and the web components.
- **Docker Desktop** (optional) — for container builds.

### Build & run the backend

```bash
dotnet build PWABuilder.sln
cd apps/pwabuilder
dotnet run --launch-profile http     # http://localhost:5777 ; Swagger at /swagger/index.html
```

In Development mode the app uses in-memory stores (no Azure needed). Quick check:

```bash
curl http://localhost:5777/api/Health/check
```

### Frontend (Vite)

```bash
cd apps/pwabuilder/Frontend
npm install
npm run dev        # dev server
npm run build      # production build into ../wwwroot
```

### Node services / libraries / components

Each has its own `package.json`. Typical flow inside the folder:

```bash
npm install
npm run build      # where present (tsc / rollup)
npm test           # runs that project's tests
```

### pwa2pwa

```bash
dotnet run --project apps/pwa-cli -- https://example.com
```

See the [pwa2pwa](pwa2pwa) page for install and packaging.

---

## Magyar

### Előfeltételek

- **.NET 10 SDK** — a backendhez és a pwa2pwa CLI-hez. Ellenőrzés: `dotnet --version` (10.0.x).
- **Node.js** (LTS) + npm — a fő app frontendjéhez, a Node-szolgáltatásokhoz és a web componentekhez.
- **Docker Desktop** (opcionális) — konténer-buildekhez.

### A backend fordítása és futtatása

```bash
dotnet build PWABuilder.sln
cd apps/pwabuilder
dotnet run --launch-profile http     # http://localhost:5777 ; Swagger: /swagger/index.html
```

Development módban az app memórián belüli tárolókat használ (nem kell Azure). Gyors ellenőrzés:

```bash
curl http://localhost:5777/api/Health/check
```

### Frontend (Vite)

```bash
cd apps/pwabuilder/Frontend
npm install
npm run dev        # fejlesztői szerver
npm run build      # éles build a ../wwwroot mappába
```

### Node-szolgáltatások / könyvtárak / komponensek

Mindegyiknek saját `package.json`-ja van. Tipikus folyamat a mappán belül:

```bash
npm install
npm run build      # ahol van (tsc / rollup)
npm test           # az adott projekt tesztjei
```

### pwa2pwa

```bash
dotnet run --project apps/pwa-cli -- https://example.com
```

A telepítésről és csomagolásról lásd a [pwa2pwa](pwa2pwa) oldalt.
