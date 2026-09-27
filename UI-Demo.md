# UI demo

Fastest way to see the dashboard: open the hosted static demo, no install, no scan.

[https://sam-mg.github.io/lu77U-MobileSec/](https://sam-mg.github.io/lu77U-MobileSec/)

It is the real React app (`lu77U_MobileSec/frontend/src`), unmodified, pointed at pre-generated JSON instead of a live server. Every read (`/api/version`, `status`, `scans`, `scans/:id`, `scans/:id/logs`, `settings`, `settings/models/:provider`) resolves to a file under `demo/public/demo-data/`, built by `scripts/build_demo_data.py`. Any write (create/stop/pause/resume/delete scan, settings save, credential test) returns HTTP 501, which the app renders through its normal error path. Buttons look and behave like the real thing, but nothing runs.

Deployed by `.github/workflows/demo-pages.yml` on every push to `main` that touches the frontend. The build runs from the frontend directory, not the repository root:

```bash
cd lu77U_MobileSec/frontend
npm ci
npm run build:demo        # vite build --config demo/vite.config.demo.js
```

Output goes to `demo-dist/` at the repository root, which is what the Pages artifact uploads.

Use the `npm run` script rather than calling `npx vite` directly. From the repository root there is no `node_modules`, so `npx` resolves nothing locally and downloads whatever major version is current from the registry — currently Vite 8, whose rolldown-based config loader fails against this project's pinned Vite 6 config with an `UNRESOLVED_ENTRY` error that names the config file and looks like a missing-file problem rather than a version one.

## Running the demo locally instead

```bash
cd lu77U_MobileSec/frontend
npm ci
npm run dev:demo          # vite --config demo/vite.config.demo.js
```

Opens on `http://localhost:5174`.

## Running the real dashboard (live data, needs a scan)

Not a demo: this drives an actual local server, see [Getting started](Getting-Started.md).

```bash
lu77U-MobileSec
```

For frontend source changes, run backend and Vite dev server separately (see [Web UI](Web-UI.md)):

```bash
lu77U-MobileSec --no-browser          # backend on :8000
cd lu77U_MobileSec/frontend && npm run dev   # Vite on :5173, proxies /api to :8000
```
