# Architecture

## Process model

One process. `lu77U-MobileSec` parses arguments, then calls `serve()` in [`web/server.py`](../lu77U_MobileSec/web/server.py), which builds the FastAPI app and runs uvicorn on `127.0.0.1`.

Inside that process:

- FastAPI serves the JSON API, the scan WebSocket, and the built React SPA.
- `JobManager` ([`web/jobs.py`](../lu77U_MobileSec/web/jobs.py)) runs scans on daemon threads, two at a time.
- Scan state lives on the filesystem, not in memory. `web/store.py` reads and writes `meta.json` and `result.json` inside each scan folder, so state survives a restart.
- Long blocking calls that must not stall the event loop (device checks, PDF conversion) are dispatched with `asyncio.to_thread`.

Worker threads are daemons on purpose. A `ThreadPoolExecutor` registers an `atexit` hook that blocks interpreter shutdown until each worker finishes its current task, which made Ctrl+C hang while a scan sat in a blocking adb or provider call. Daemon threads are abandoned at exit instead, and `cancel_all_active()` on shutdown gives in-flight scans a chance to clean up first.

## Module map

```
lu77U_MobileSec/
├── cli/                  argparse front end; hands off to web.server.serve
├── core/app.py           compatibility shim that also calls serve()
├── web/
│   ├── server.py         port selection, uvicorn, access-log filter
│   ├── app.py            FastAPI factory, CORS, SPA mounting
│   ├── jobs.py           JobManager: threads, cancellation, event fan-out
│   ├── store.py          scan folders, meta.json, result.json
│   ├── events.py         contextvar carrying the current scan id
│   ├── serializers.py    builds the result DTO the SPA renders
│   ├── routes/           system, scans, dynamic, settings
│   └── services/         analysis_service (pipeline), settings_service
├── detection/            framework detection + APK metadata extraction
├── framework_detector/   per-framework detectors and scoring
├── decompiler/           JADX subprocess wrapper
├── analyzers/
│   ├── java_kotlin_analyzer.py   phase 1 orchestration, code context
│   └── agent/            agent loop, navigation tools, code graph, skills
├── dynamic_analysis/     adb, Frida, mitmproxy, UI automation, verifier
├── ai/                   provider interface and five implementations
├── report_generator/     JSON export, HTML builder, PDF engines
├── config/               settings, paths, credentials, prompts, constants
├── tools_checker/        readiness checks for JADX and the active provider
├── utils/                CVSS, response parsing, output paths, verbose sink
├── skills/               markdown guidance injected into agent prompts
└── frontend/             React + Vite + TypeScript source; builds into web/static

scripts/build_frontend.sh  npm ci + vite build into web/static
tests/                     pytest suite (no device, model or network access)
```

## Scan lifecycle

```mermaid
flowchart TD
    A[POST /api/scans] --> B[prepare_scan: folder + meta.json]
    B --> C[JobManager._run on a daemon thread]
    C --> D[MobileSecurityDetector.detect]
    D --> E{Framework supported?}
    E -- no --> R[Detection-only result]
    E -- yes --> F[JADX decompile]
    F --> G[build_code_graph via androguard]
    G --> H[run_agent_analysis: bounded tool loop]
    H --> I[Attach code context to findings]
    I --> J{Device available and<br/>dynamic verification on?}
    J -- no --> K[Record reason, skip phase 2]
    J -- yes --> L[run_dynamic_verification]
    L --> M[Findings annotated with verdicts]
    M --> S[On-device session:<br/>env checks + UI exploration]
    S --> T[Runtime findings appended]
    K --> N[JSONExporter]
    T --> N
    R --> N
    N --> O[build_result DTO]
    O --> P[save result.json + meta summary]
```

`AnalysisService.run()` in [`web/services/analysis_service.py`](../lu77U_MobileSec/web/services/analysis_service.py) is the single place this sequence is expressed. Everything below it is UI-agnostic.

## Progress phases

The worker emits `(phase, percent, message)` events. Phases are named, and the UI shows both the name and the bar.

| Phase | Percent | Emitted by |
|---|---|---|
| `starting` | 3 | JobManager |
| `detecting` | 10 | AnalysisService |
| `analyzing` | 40 | AnalysisService |
| `decompiling` | 45, 58 | JavaKotlinAnalyzer |
| `agentic_start` | 62, 64 | JavaKotlinAnalyzer |
| `agentic_done` | 82 | JavaKotlinAnalyzer |
| `device_check` | 63 | AnalysisService (phase 2 entry) |
| `installing` | 65 | verifier |
| `dynamic_verify` | 70 | verifier |
| `dynamic_done` | 88 | AnalysisService |
| `device_check`, `frida_setup`, `http_check`, `visual_check`, `ui_interact`, `runtime_analysis` | 88 to 91 | DynamicAnalyzer, remapped into the session band |
| `session_done` | 91 | AnalysisService |
| `reporting` | 92 | AnalysisService |
| `finalizing` | 98 | AnalysisService |
| `done` | 100 | JobManager |

Percentages are not monotonic across the phase-2 boundary: static analysis reaches 82 before dynamic verification restarts at 63. Treat the phase name as the source of truth for where a scan is.

## Event fan-out

`JobManager._publish` appends every event to a per-scan backlog (capped at 3000, oldest dropped) and pushes it to each subscribed asyncio queue through `loop.call_soon_threadsafe`. A WebSocket client subscribing mid-scan receives the whole backlog first, then live events.

Verbose log lines reach the same stream through a sink. `utils/verbose.register_sink` is called at app startup with a callback that looks up the current scan id from a `contextvar` and calls `emit_log`. That is why every `verbose_print` inside the engine shows up in the browser for the scan it belongs to, with no plumbing at the call sites.

Event types on the wire: `meta` (sent once on connect), `log`, `progress`, `status`.

## Cancellation

`cancel_scan` sets a `threading.Event`. The worker's progress callback raises `ScanCancelled` the next time it is called with that flag set, so cancellation lands at a checkpoint rather than mid-write. `ScanCancelled` is re-raised through every intermediate `except Exception` handler in the pipeline so it cannot be swallowed by best-effort error handling.

Because a JADX run, a Frida download, or a provider call with a 120-second timeout can outlive the 10-second wait in `stop_and_delete`, `_finish_meta` checks whether the scan folder still exists before writing. A worker that finishes after its scan was deleted discards its result instead of recreating the folder.

## Error handling

A failed scan records a public message of the form `Scan failed (ref: <8 hex chars>)`. The full exception and traceback go to the server-side logger under the same reference. The reference, not the exception text, is what the browser sees.
