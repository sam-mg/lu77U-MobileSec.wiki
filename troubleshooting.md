# Troubleshooting

Run with `-V` first. Verbose mode streams the engine's own log to the terminal and to the browser, and keeps the JADX tree, the copied APK and provider request logs in the scan folder.

## Scans will not start

`POST /api/scans` returns 400 with a `status` object. Check which flag is false:

| Flag | Fix |
|---|---|
| `jadx_configured` | The JADX path is empty, still the placeholder, or does not exist on disk. Set an absolute path to the executable |
| `ollama_configured` | The active provider has no stored key (or, for custom, no base URL). This flag covers whichever provider is active, despite the name |

## JADX decompilation fails

The analyzer treats decompilation as failed only when the output directory is missing or empty; a non-zero exit code with output present is tolerated, since JADX reports per-class failures that way.

Check, in order:

- The path points at the launcher script (`jadx`), not the GUI (`jadx-gui`).
- Java is installed and on `PATH`. JADX is a JVM tool and fails with no useful message otherwise.
- The APK is not an `.apks`, `.xapk` or split bundle. Only a single `.apk` is supported.
- Disk space. A large app expands to a lot of source.

## The agent produces no findings

Distinguish three cases in the verbose log:

- `Agentic loop unsupported by provider; using full-dump fallback` means the provider errored or emitted unparseable output before any valid action. Usually a model that cannot follow a JSON schema. Switch models.
- `Agent step budget exhausted; forcing a final report` means 30 steps went by without a report. Common with models that re-read the same files; the forced report still returns whatever was found.
- A report with an empty array means the model looked and concluded nothing was there. Check the code map line in the log (`Code graph built: N app class(es), M flagged file(s)`) to confirm the app's own classes were actually found.

## Code graph did not build

`Code graph build failed (...); falling back to file tree` in the log. The loop still works, using the flat file tree, with lower quality guidance. Causes are androguard failing to parse the APK, or the APK containing no classes matching the app package.

## No device found for phase 2

The result records `dynamic_session.reason`. Check:

- `adb devices` lists the device and it is not `unauthorized` or `offline`.
- `adb` is on the `PATH` of the process running the server, which may differ from your interactive shell.
- Dynamic verification is enabled in Settings.
- Static analysis succeeded. Phase 2 needs the decompiled tree that a failed phase 1 never produced.

## Frida checks fail

| Message | Meaning |
|---|---|
| `Root access is required for Frida.` | The device is not rooted. Use an emulator with a Google APIs image, not a Play Store image |
| `frida-tools not available on PATH.` | Install `frida-tools`; it ships as a dependency but may be missing from the active environment |
| `Unsupported architecture: <abi>` | Only arm64-v8a, armeabi-v7a, x86_64 and x86 are mapped |
| `Failed to download/extract frida-server` | No network access to GitHub releases, or the pinned version has no asset for that architecture |
| `frida-server did not start.` | Usually SELinux or a stale process. Check `/data/local/tmp/frida-server` on the device |

Version mismatch is the subtle one. The on-device server version is derived from the installed `frida` Python binding, and the binding is pinned to 16.x deliberately: Frida 17 removed the built-in `Java` global from raw `create_script` scripts, which the verification hooks use. Upgrading `frida` past 16.x breaks phase 2 hooks even though the connection succeeds.

If the loop aborts with "a device tool failed identically 3 times in a row", the runtime environment is broken rather than the finding being unprovable; the message names the failing call.

## HTTPS interception fails

`run_https_check` returns a message that distinguishes the causes:

- Firewall. On macOS, the Application Firewall silently drops inbound connections from the emulator's virtual network to an interpreter with no explicit allow rule. The tool tries to add one; if it cannot, grant it manually.
- CA install. Writing the mitmproxy CA into the system trust store needs root and a writable `/system`. On a modern emulator this may require restarting adbd as root and remounting.
- Routing. Some emulator network configurations do not route through the configured proxy even after `adb reverse`. This is a known limitation and the message says so.

A failed check does not fail the scan; it means no interception evidence is available for findings that would rely on it.

## PDF export returns 400

`pdf_generation` is off in Settings. Turn it back on, or use JSON or HTML. Scans that finished while it was off also record `reports.pdf: false` in their meta, so the download button stays hidden for them until they are re-run.

## PDF export returns 500

macOS and Linux need WeasyPrint's native dependencies (Pango and friends). Windows needs Microsoft Edge. See [Installation](installation.md#pdf-rendering). JSON and HTML export are unaffected, so use those while fixing the backend.

## `inspect_native` returns an error

`objdump is not installed on this host` means binutils is missing. Install it, or accept that native libraries will be listed but not inspected. The agent continues either way.

## Ctrl+C does not exit

It should. Workers are daemon threads specifically so interpreter shutdown is not blocked by a scan sitting in a long adb, Frida or provider call. If the process hangs, it is not the scan runner; check for a foreground subprocess such as JADX inheriting the terminal.

## A scan is stuck at a percentage

Percentages are not monotonic across the phase boundary: static analysis reaches 82 and dynamic verification restarts at 63. Read the phase name, not the bar. A long silence at `dynamic_verify` usually means a provider call in flight; each turn is one round trip and can take 15 seconds or more.

## Deleted scan reappears, or does not

Neither should happen. A worker that finishes after its scan was deleted checks whether the folder still exists and discards its result rather than recreating it. `stop_and_delete` waits 10 seconds for a cancelled worker to unwind, which is shorter than a JADX run or a 120-second provider call, so a delete during a long step returns before the worker notices; the folder is still removed.

## Settings changes seem ignored

Settings are cached in-process after first load. Changes through the UI or the API refresh the cache; hand-editing `settings.json` while the server runs does not. Restart after editing the file directly.

## Uploaded skill is not being used

Uploads land in `<config dir>/skills/` and shadow a bundled skill of the same name. Check `GET /api/settings/skills`: the entry should report `"source": "user"`. A skill with a new name is only loaded when something triggers it, which means either the core skill name or a keyword rule in `_contextual_skills`.

## The scan spends a long time on the device

Phase 2 has two parts, and both cost a model call per step: verification (up to 60 steps, scaled to the number of findings) and the on-device session (up to 8 UI iterations plus the environment checks). Turn off dynamic verification in Settings for static-only scans, or detach the device.
