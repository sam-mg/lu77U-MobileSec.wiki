# Web UI

## What ships

The Python package ships the built dashboard in `lu77U_MobileSec/web/static/`: an `index.html` entry point plus hashed JS and CSS under `assets/`. `MANIFEST.in` includes `web/static/*` in the distribution and prunes the frontend source, so an installed copy serves the dashboard without Node present.

FastAPI mounts `web/static/assets` at `/assets`, and serves everything else through the SPA fallback route.

## Source layout

TypeScript throughout.

```
lu77U_MobileSec/frontend/
├── index.html
├── vite.config.js          builds into ../web/static, dev proxy to :8000
├── package.json            React 18, react-router-dom 6, recharts, lucide-react, Tailwind
├── package-lock.json       pinned tree, used by npm ci
├── tailwind.config.js, postcss.config.js
├── tsconfig.json           strict, react-jsx, noEmit
└── src/
    ├── main.tsx            root render
    ├── App.tsx             routes
    ├── api.ts              typed API client, ApiError, scanWsUrl
    ├── index.css           Tailwind entry
    ├── lib/
    │   ├── format.ts       severity metadata and formatting helpers
    │   └── useScanStream.ts  WebSocket hook: status, progress, logs
    ├── components/
    │   ├── Layout.tsx      shell and navigation
    │   ├── UploadCard.tsx  APK upload and local-path entry
    │   ├── ScanTable.tsx   scan list
    │   ├── VulnList.tsx    findings with code context
    │   └── ui.tsx          Card, SectionTitle, EmptyState, Spinner
    └── pages/
        ├── Dashboard.tsx   totals, severity chart, recent scans
        ├── Scans.tsx       full scan list
        ├── ScanDetail.tsx  live progress, logs, findings, report downloads
        └── Settings.tsx    providers, keys, models, paths, prompts, skills
```

## Routes

| Path | Page |
|---|---|
| `/` | Dashboard |
| `/scans` | Scan list |
| `/scans/:id` | Scan detail |
| `/settings` | Settings |
| anything else | Dashboard |

Client-side routing works on a hard reload because the server's catch-all returns `index.html` with `Cache-Control: no-store` for any path that does not match a real static file.

## Live scan updates

`useScanStream(id, enabled, onTerminal)` opens `ws://<host>/api/ws/scans/<id>` and folds the event stream into `{status, progress, logs, error}`. Because the server replays the backlog on connect, a reload mid-scan reconstructs the full log rather than starting blank. `onTerminal` fires when a terminal status arrives so the page can refetch the finished result.

## API client

`src/api.js` wraps `fetch` and throws `ApiError(message, status, detail)` on a non-2xx response, unwrapping FastAPI's `detail` field, which may be a string or an object with a `message`. It also declares the response types (`ScanMeta`, `ScanResult`, `Vulnerability`, `Settings`, and others), which is the closest thing in the repo to a written contract for the API.

## Building from source

```bash
./scripts/build_frontend.sh      # npm ci (or install) + vite build, into web/static
```

Or by hand:

```bash
cd lu77U_MobileSec/frontend
npm ci
npm run typecheck   # tsc --noEmit
npm run build       # emits into ../web/static
npm run dev         # Vite on :5173, proxying /api (and WebSockets) to 127.0.0.1:8000
```

For development, run the Python server separately with `lu77U-MobileSec --no-browser` and use the Vite dev server; the proxy forwards both REST and WebSocket traffic.

Rebuild and commit `web/static/` whenever the UI changes, since that directory is what the package ships.
