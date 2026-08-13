# HTTP API

Base URL is the local server, for example `http://127.0.0.1:8000`. Interactive docs are served at `/api/docs` and the OpenAPI document at `/api/openapi.json`.

CORS allows `http://localhost` and `http://127.0.0.1` with and without ports 5173 and 8000, with credentials disabled. The server binds the loopback interface only.

## System

### `GET /api/health`

```json
{"ok": true}
```

### `GET /api/version`

```json
{"name": "lu77U-MobileSec", "version": "0.1.4"}
```

### `GET /api/status`

Readiness gate for scanning. Polled by the dashboard; its access-log lines are filtered out of the terminal.

```json
{"jadx_configured": true, "ollama_configured": true, "ready_for_analysis": true}
```

`ollama_configured` refers to the active provider, whichever it is. The name is historical.

## Scans

### `POST /api/scans`

`multipart/form-data`, with exactly one of:

| Field | Type | Notes |
|---|---|---|
| `file` | file | Filename must end in `.apk` |
| `path` | string | Absolute path to a local `.apk` inside the user's home directory |

```json
{"id": "9f2c1a7b4d0e"}
```

Errors:

| Status | Cause |
|---|---|
| 400 | Prerequisites not configured. The `detail` object carries `message` and the full `status` object |
| 400 | Not an `.apk`, path outside the home directory, file not found, or neither field supplied |

An uploaded filename is reduced to a safe basename before use: directory components stripped, characters outside `A-Za-z0-9._ -` replaced with `_`, and `.apk` appended if missing. A supplied path is resolved with symlinks followed, then checked against the home directory on a separator boundary. The APK is copied into the scan folder; the original is never analyzed in place.

### `GET /api/scans`

```json
{"scans": [ScanMeta, ...]}
```

Newest first, read by globbing `meta.json` under the output base.

### `GET /api/scans/{scan_id}`

```json
{"meta": ScanMeta, "result": ScanResult | null}
```

404 if the scan is unknown. `result` is null until the scan completes.

### `POST /api/scans/{scan_id}/stop`

Signals a queued or running scan to stop, without deleting it.

```json
{"stopping": "9f2c1a7b4d0e"}
```

404 if unknown, 400 if the scan is not active.

### `DELETE /api/scans/{scan_id}`

Cancels the scan if it is running, waits up to 10 seconds for the worker to unwind, then deletes the folder.

```json
{"deleted": "9f2c1a7b4d0e"}
```

### `GET /api/scans/{scan_id}/report/{fmt}`

`fmt` is `json`, `html` or `pdf`. The report is generated on request from the stored result and streamed as an attachment; nothing is cached server-side.

The download filename comes from the app name, the package name, or the stored filename stem, with unsafe characters replaced.

| Status | Cause |
|---|---|
| 404 | Unknown format, or no stored result |
| 400 | `pdf` requested while `pdf_generation` is disabled in Settings |
| 500 | PDF conversion failed (missing WeasyPrint or Edge) |

PDF conversion runs on a worker thread and the temporary file is deleted after the response is sent.

### `WS /api/ws/scans/{scan_id}`

Streams scan events. On connect the server sends the current `meta`, then replays the event backlog (up to 3000 events), then live events.

| `type` | Payload |
|---|---|
| `meta` | `{"meta": ScanMeta}` |
| `log` | `{"message": "..."}` |
| `progress` | `{"phase": "...", "percent": 0-100, "message": "..."}` |
| `status` | `{"status": "running" \| "completed" \| "failed" \| "cancelled", "error"?: "..."}` |

Every event also carries `scan_id` and an ISO-8601 UTC `ts`.

The socket is accepted even for an unknown scan id; it simply produces no events.

## Devices

### `GET /api/devices`

```json
{"devices": [{"serial": "emulator-5554", "model": "sdk_gphone64_arm64",
              "android_version": "13", "is_emulator": true}]}
```

### `GET /api/devices/{serial}/apps`

```json
{"packages": ["com.example.app", "..."]}
```

### `GET /api/devices/{serial}/checks`

Runs the real readiness checks against the device. Root is checked first, then the Frida check and the HTTPS check run concurrently on separate threads, since they share no device state. The whole call runs on a worker thread and takes several seconds.

```json
{
  "root": {"ok": true, "message": "Root access available"},
  "frida": {"ok": true, "message": "Frida 16.7.19 running; 143 processes visible."},
  "mitmproxy": {"ok": false, "message": "No HTTPS traffic captured — ..."}
}
```

These perform the same operations a scan performs, including pushing and starting frida-server and installing the mitmproxy CA, so a green result means the same thing it means inside a completed scan. frida-server is stopped again afterwards.

## Settings

### `GET /api/settings`

Returns the full settings snapshot. Secrets are never included; each provider carries a boolean `has_api_key` instead.

```json
{
  "active_provider": "ollama",
  "provider_order": ["ollama", "claude", "openai", "gemini", "custom"],
  "providers": {
    "ollama": {"name": "ollama", "display_name": "Ollama (local or cloud)",
               "model": "glm-4.6:cloud", "mode": "cloud", "base_url": null,
               "cloud_host": "https://api.ollama.com", "local_host": "http://localhost:11434",
               "has_api_key": true, "default_model": "glm-4.6:cloud", "needs_api_key": true}
  },
  "jadx_path": "/opt/homebrew/bin/jadx",
  "output_dir": "",
  "output_dir_default": "/Users/you/Documents/lu77U-MobileSec",
  "dynamic_verification": true,
  "agent_memory": true,
  "pdf_generation": true,
  "status": {"jadx_configured": true, "ollama_configured": true, "ready_for_analysis": true}
}
```

### `PUT /api/settings`

Partial update. Only the keys present are applied.

| Key | Type |
|---|---|
| `active_provider` | string, one of the five provider names |
| `jadx_path` | string |
| `output_dir` | string, empty resets to the default |
| `dynamic_verification` | boolean |
| `agent_memory` | boolean |
| `pdf_generation` | boolean |
| `providers` | object of `{provider: {model?, mode?, base_url?}}` |

Returns the fresh snapshot. 400 with a message for an unknown provider or a rejected `base_url`.

### `POST /api/settings/credentials`

```json
{"provider": "openai", "api_key": "sk-..."}
```

A null or blank `api_key` deletes the stored key. Responds `{"ok": true, "provider": "openai"}`.

### `GET /api/settings/models/{provider}`

```json
{"provider": "openai", "models": ["gpt-4o", "..."]}
```

Live listing where it is cheap, curated list otherwise. Any failure falls back to the curated list rather than erroring.

### `POST /api/settings/test`

```json
{"provider": "openai"}
```

`provider` may be null to test the active one. Constructs the provider and calls `validate_credentials()`.

```json
{"ok": false, "provider": "openai", "model": "gpt-4o",
 "error": "Validation failed — check key/base URL/model/network."}
```

Error text is deliberately generic. Provider exception messages can carry request URLs, file paths and credentials, so the detail goes to the server-side verbose log and the client gets a summary.

### Prompts

| Endpoint | Behaviour |
|---|---|
| `GET /api/settings/prompts` | Every editable prompt with `id`, `label`, `help`, `default`, `current`, `is_custom` |
| `PUT /api/settings/prompts/{prompt_id}` | Body `{"text": "..."}`. Saves an override. 400 for an unknown id or blank text |
| `DELETE /api/settings/prompts/{prompt_id}` | Reverts to the built-in default |

Prompt ids: `static_agent_system`, `java_kotlin_legacy`, `dynamic_verification_system`.

### Skills

| Endpoint | Behaviour |
|---|---|
| `GET /api/settings/skills` | `{"skills": [{"name", "filename", "size", "source"}]}`, where `source` is `user` or `builtin` |
| `POST /api/settings/skills` | Multipart `file` upload of a `.md` file |

Upload rules: the extension must be `.md`, the stem must match `^[A-Za-z0-9_-]+$`, the body must be valid UTF-8, and the size must be under 200 KB.

Uploads are written to `<config dir>/skills/`, not into the installed package, so they survive upgrades. The response reports `overwritten` when it replaced an earlier upload and `shadows_builtin` when a bundled skill of the same name now sits behind it.

## SPA

`GET /{full_path:path}` serves the built single-page app. `/assets` is mounted separately from `web/static/assets`. Any other path is resolved against `web/static` by matching each segment against a directory listing, so `..`, absolute paths and symlinked escapes cannot match; unmatched paths fall back to `index.html` with `Cache-Control: no-store` so client-side routes work on reload.

If no build is present, the route returns a small placeholder page explaining how to build the frontend.
