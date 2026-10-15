# lu77U-MobileSec

An Android APK security analysis tool that runs as a local web application.

A scan decompiles or extracts the app's code, runs deterministic scanners over it, hands their hits to several AI agents as a worklist to confirm or refute, partitions the app's call graph so each agent owns a disjoint slice, reviews every flagged file and native library once more after the agents, grades every finding, joins the ones that form an exploit chain, and optionally proves them against a live device using adb and Frida. Output is a JSON result plus HTML and PDF reports.

## Start here

| If you want to | Read |
|---|---|
| See the dashboard without installing anything | [UI demo](https://github.com/sam-mg/lu77U-MobileSec/wiki/UI-Demo) |
| Install it and run a first scan | [Installation](https://github.com/sam-mg/lu77U-MobileSec/wiki/Installation), then [Getting started](https://github.com/sam-mg/lu77U-MobileSec/wiki/Getting-Started) |
| Understand how a scan works | [Architecture](https://github.com/sam-mg/lu77U-MobileSec/wiki/Architecture), then [Static analysis](https://github.com/sam-mg/lu77U-MobileSec/wiki/Static-Analysis) |
| Know why a finding has the severity it does | [Validation and chains](https://github.com/sam-mg/lu77U-MobileSec/wiki/Validation-and-Chains) |
| See how well it finds known vulnerabilities | [Benchmarks](https://github.com/sam-mg/lu77U-MobileSec/wiki/Benchmarks) |
| Read the result JSON | [Reports and data model](https://github.com/sam-mg/lu77U-MobileSec/wiki/Reports) |
| Drive it from code | [HTTP API](https://github.com/sam-mg/lu77U-MobileSec/wiki/HTTP-API) |
| Change or extend it | [Development](https://github.com/sam-mg/lu77U-MobileSec/wiki/Development) |
| Know the rules a contribution has to pass | [Development → repository conventions](https://github.com/sam-mg/lu77U-MobileSec/wiki/Development#repository-conventions) |
| Fix something that broke | [Troubleshooting](https://github.com/sam-mg/lu77U-MobileSec/wiki/Troubleshooting) |

## All pages

| Page | Contents |
|---|---|
| [Installation](https://github.com/sam-mg/lu77U-MobileSec/wiki/Installation) | Python package, external tools (JADX, Blutter, hermes-decomp, react-native-decompiler, ilspycmd, Ghidra, adb, Frida, mitmproxy, objdump), PDF dependencies |
| [Getting started](https://github.com/sam-mg/lu77U-MobileSec/wiki/Getting-Started) | First run, required settings, running a scan, pause/resume, reading results |
| [Architecture](https://github.com/sam-mg/lu77U-MobileSec/wiki/Architecture) | Process model, module map, scan lifecycle, progress phases, cancellation and resume |
| [Static analysis](https://github.com/sam-mg/lu77U-MobileSec/wiki/Static-Analysis) | Detection and dispatch, deterministic scanners, the leads worklist, ownership, the call graph, region partitioning, budgets, the agent loop, the file review, coverage reporting, checkpointing, and each framework's own decompiler and code graph |
| [Validation and chains](https://github.com/sam-mg/lu77U-MobileSec/wiki/Validation-and-Chains) | Deduplication, the twenty-one mechanical gates, the model review passes, cross-referencing, and exploit chain building |
| [Dynamic verification](https://github.com/sam-mg/lu77U-MobileSec/wiki/Dynamic-Verification) | Triage, device setup, Frida, mitmproxy, the adb allowlist, verdicts |
| [AI providers](https://github.com/sam-mg/lu77U-MobileSec/wiki/AI-Providers) | Provider interface, the key pool, error classification, concurrency and throttling, per-provider configuration, structured output |
| [Configuration](https://github.com/sam-mg/lu77U-MobileSec/wiki/Configuration) | settings.json, agent budget, credential storage, output directory, prompt overrides, skills |
| [HTTP API](https://github.com/sam-mg/lu77U-MobileSec/wiki/HTTP-API) | Every REST endpoint and the scan WebSocket protocol |
| [Reports and data model](https://github.com/sam-mg/lu77U-MobileSec/wiki/Reports) | result.json layout, coverage block, severity and CVSS, the score formula, HTML and PDF generation |
| [Web UI](https://github.com/sam-mg/lu77U-MobileSec/wiki/Web-UI) | SPA structure, scan controls, log panel, build, dev server proxy |
| [UI demo](https://github.com/sam-mg/lu77U-MobileSec/wiki/UI-Demo) | Hosted static demo, running it locally, difference from the real dashboard |
| [Benchmarks](https://github.com/sam-mg/lu77U-MobileSec/wiki/Benchmarks) | Ghera benchmark results: what it finds in 60 vulnerable apps, what it still reports in their fixed versions, how that compares with other tools, and how to rerun it |
| [Security model](https://github.com/sam-mg/lu77U-MobileSec/wiki/Security-Model) | Trust boundaries and the controls at each one |
| [Troubleshooting](https://github.com/sam-mg/lu77U-MobileSec/wiki/Troubleshooting) | Common failures and what to check |
| [Development](https://github.com/sam-mg/lu77U-MobileSec/wiki/Development) | Repository layout, extension points, test suite, the commenting standard and push gate, release process |

## What it supports

Android only. Five frameworks get the full pipeline of decompilation or extraction, deterministic scanners, a code map and the agent phase: **Java/Kotlin, Flutter, React Native, Cordova, Xamarin/.NET MAUI**.

| Framework | External tool | Without it |
|---|---|---|
| Java/Kotlin | JADX (required for every scan) | No scan at all |
| Flutter | Blutter for release builds; none for debug builds (source recovered from `kernel_blob.bin`) | Release build: detection-only report. With Blutter configured but unable to disassemble the build (no arm64-v8a slice, or a Dart version it cannot build), the scan runs on libapp.so's strings, the platform layer and native libraries, marked as reduced coverage |
| React Native | hermes-decomp for Hermes bundles; none for plain-JavaScript bundles (built-in Metro splitter) | Hermes bundle: detection-only report |
| Cordova | none; web assets are plain files in the APK | n/a |
| Xamarin / .NET MAUI | `ilspycmd` (optional) | Scan still runs, on the assembly strings |

Flutter and React Native scans also decompile the app's Java/Kotlin platform layer with JADX, where native modules, platform-channel handlers and device-integrity checks live.

In any framework, native `.so` libraries can be decompiled to C with headless **Ghidra** (optional); without it they are inspected by symbols and strings.

Unity, Unreal, Kony and LibGDX are detected and reported, but not decompiled or analyzed.

## What a scan will tell you

- **Findings**, each tied to a real file and line, with syntax-highlighted source read from disk.
- **Why each finding sits where it does**: every finding carries a gate result. Nothing is deleted; a finding that fails a gate is demoted, labelled, and excluded from the score.
- **Exploit chains**, where several weak findings combine into one attack path.
- **What the scan did not cover**: if the AI phase stopped on a time budget, a step budget or a failing provider, the report says so at the top; if part of the app could only be read in reduced form (a Flutter build Blutter cannot disassemble), it says what was read instead; and if the analysis did not run at all, it says why rather than reporting nothing found. A provider quota that runs out on every key, or a provider that cannot be reached, pauses the scan instead, and auto-resume picks it up later.
- **Runtime verdicts**, where a device was attached.

**The same APK scanned twice with the same model will not give an identical report.** The agents, the reviewers and the device verifier are model calls and are not repeatable; the scanners, gates and scoring are. Expect the same issues at broadly the same severities, not the same words. See [UI demo](https://github.com/sam-mg/lu77U-MobileSec/wiki/UI-Demo#same-apk-same-model-not-the-same-report) and [Troubleshooting](https://github.com/sam-mg/lu77U-MobileSec/wiki/Troubleshooting#two-scans-of-the-same-apk-give-different-reports).

Scans are pausable and resumable: the expensive agent phase is checkpointed per region, and a scan interrupted by a crash or Ctrl+C is picked back up on the next start.

## Scope

Documents the code in this repository at version 0.1.5. Android is the only supported platform for analysis targets.
