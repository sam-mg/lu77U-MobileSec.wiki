# Getting started

## Starting the server

```bash
lu77U-MobileSec
```

This starts uvicorn on `127.0.0.1` and opens the dashboard in the default browser after a short delay.

| Flag | Effect |
|---|---|
| `-v`, `--version` | Print version and exit |
| `-V`, `--verbose` | Stream verbose analysis logs to the terminal, enable uvicorn access logs, and keep intermediate scan artifacts on disk |
| `--port N` | Bind a specific port (hidden from `-h`) |
| `--no-browser` | Do not open a browser (hidden from `-h`) |

`-V` changes behaviour beyond logging: the decompiled JADX tree, the copied APK, and provider request/response logs are kept in the scan folder instead of being deleted at the end of the run. Use it when investigating a bad scan, not for routine use.

Access logs for `GET /api/status` are filtered out, since the dashboard polls that endpoint every few seconds.

## Required settings

Open Settings in the dashboard and set:

1. JADX path. The absolute path to the `jadx` executable, for example `/opt/homebrew/bin/jadx`. The path is checked for existence, not executability.
2. An AI provider. Pick the active provider, paste its API key, and choose a model. Use the Test connection button to confirm the key and endpoint work before starting a scan.

Both must be satisfied. `POST /api/scans` returns HTTP 400 with the current status object when they are not.

Optional settings:

| Setting | Default | Effect |
|---|---|---|
| Output directory | `~/Documents/lu77U-MobileSec` | Where scan folders are written |
| Dynamic verification | on | Run phase 2 against a connected device when one is available: prove the findings, then run the on-device session |
| Agent memory | on | Pass phase 1's investigation transcript into phase 2 as extra context |
| PDF generation | on | Offer PDF export. Turn it off on a host without WeasyPrint or Edge |

## Running a scan

Two ways to start one, both `POST /api/scans`:

- Upload an `.apk` file through the dashboard.
- Give a local path. The path must resolve inside your home directory and end in `.apk`. It is copied into the scan folder rather than analyzed in place.

The scan runs in a background daemon thread. Up to two scans run at once; further scans wait on a semaphore. Progress, log lines and status changes stream over a WebSocket, and every event is also buffered (up to 3000 per scan) so a page reload replays the history.

A scan can be stopped with `POST /api/scans/{id}/stop`. Cancellation is cooperative: the worker checks a flag at each progress checkpoint and raises `ScanCancelled`, which unwinds the pipeline and stops frida-server if it was started. Deleting a running scan cancels it, waits up to 10 seconds for the worker to unwind, then removes the folder.

## What you get

Each scan produces a folder named `lu77U-MobileSec-<apk-stem>-<timestamp>` under the output directory, containing:

- `meta.json`: status, timings, phase, progress, and a summary block (counts by severity, security score, package name, framework).
- `result.json`: the full result the UI renders and the reports are built from.
- The engine's own analysis JSON, named `<apk-stem>_analysis-<timestamp>.json`.

With `-V`, the folder also keeps the JADX output tree, the copied APK, and any provider request/response logs.

Reports are generated on demand from `result.json` at `GET /api/scans/{id}/report/{json|html|pdf}`. Nothing is pre-rendered, so all three formats are always offered and the HTML always matches the current stored result.

## Adding a device for dynamic verification

1. Start an emulator or attach a device, and confirm `adb devices` lists it.
2. Root matters. Frida injection and CA installation both need it. Without root, phase 2 still runs but is limited to unprivileged adb commands.
3. In the dashboard, run the per-device checks. These perform the real operations a scan would perform (Frida push, start and `frida-ps` verification; a full HTTPS interception round trip including CA install), so they take several seconds and mean the same thing a green check in a finished scan means.

During a scan the device is chosen automatically: emulators are preferred over physical devices, and the first match wins. If no device is present, phase 2 is skipped and the reason is recorded in the result.

With a device attached, a scan installs the APK, proves what it can of the static findings, then runs the on-device session: environment checks, a short UI exploration loop, and any runtime findings that only a live app can establish. Expect a scan to take noticeably longer than a static-only one, since both parts spend model calls per step.
