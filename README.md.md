# lu77U-MobileSec wiki

Reference documentation for lu77U-MobileSec, an Android APK security analysis tool that runs as a local web application.

The tool decompiles an APK, lets an AI model navigate the decompiled source with a fixed set of read tools, then optionally proves the resulting findings against a live device or emulator using adb and Frida. Output is a JSON result plus HTML and PDF reports generated on demand.

## Pages

| Page | Contents |
|---|---|
| [Installation](installation.md) | Python package, external tools (JADX, adb, Frida, mitmproxy, objdump), PDF dependencies |
| [Getting started](getting-started.md) | First run, settings you must fill in, running a scan, reading results |
| [Architecture](architecture.md) | Process model, module map, scan lifecycle, progress phases |
| [Static analysis](static-analysis.md) | Framework detection, JADX decompilation, code graph, agent loop, tools, skills |
| [Dynamic verification](dynamic-verification.md) | Triage, device setup, Frida, mitmproxy, the adb allowlist, verdicts |
| [AI providers](ai-providers.md) | Provider interface, per-provider configuration, models, structured output |
| [Configuration](configuration.md) | settings.json, credential storage, output directory, prompt overrides, skills |
| [HTTP API](http-api.md) | Every REST endpoint and the scan WebSocket protocol |
| [Reports and data model](reports.md) | result.json layout, severity and CVSS, HTML and PDF generation |
| [Web UI](web-ui.md) | SPA structure, build, dev server proxy |
| [Security model](security-model.md) | Trust boundaries and the controls at each one |
| [Troubleshooting](troubleshooting.md) | Common failures and what to check |
| [Development](development.md) | Repository layout, extension points, release process |

## Scope

This documents the code in this repository at version 0.1.4. Android is the only supported platform for analysis targets. Java and Kotlin apps get the full pipeline; other frameworks (Flutter, React Native, Cordova, Unity, Unreal, Xamarin, Kony, LibGDX) are detected and reported but not decompiled or analyzed.
