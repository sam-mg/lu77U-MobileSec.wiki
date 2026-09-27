# Installation

## Python package

Requires Python 3.12 or newer.

```bash
pip install lu77U-MobileSec
```

Anthropic support is an optional extra, because the `anthropic` SDK is not a base dependency:

```bash
pip install "lu77U-MobileSec[claude]"     # Claude provider
pip install "lu77U-MobileSec[dev]"        # pytest, for running the test suite
pip install "lu77U-MobileSec[all]"        # both
```

From a checkout:

```bash
pip install -e .
```

The install pulls in FastAPI, uvicorn, androguard, semgrep, frida 16.7.19, frida-tools, uiautomator2, mitmproxy, WeasyPrint, keyring, cryptography, platformdirs, httpx, Pygments, defusedxml and json_repair. See `[project.dependencies]` in `pyproject.toml` for exact pins.

The entry point is `lu77U-MobileSec`, defined in `pyproject.toml` as `lu77U_MobileSec.cli.main:main`.

## Required external tools

| Tool | Needed for | Notes |
|---|---|---|
| JADX | Every static scan | Path must be set in Settings. `brew install jadx` on macOS, or a release from https://github.com/skylot/jadx |
| An AI provider | Every static scan | One of Ollama, Claude, OpenAI, Gemini, or a custom OpenAI-compatible endpoint. Several API keys per provider can be stored and are rotated on an exhausted quota. See [AI providers](AI-Providers.md) |
| Semgrep | The Semgrep pass in the deterministic scanner layer | Installed as a Python dependency (`semgrep>=1.100.0`), so it arrives with the package. Nothing to configure: it is found on `PATH` or run as `python -m semgrep` |

A scan will not start until `/api/status` reports `ready_for_analysis: true`, which requires both a valid JADX path and a configured active provider. This gate is unaffected by whether Flutter/React Native tools are installed. See below.

## Framework decompiler tools (optional, per framework)

Unlike JADX, none of these block scanning at all. Blutter and the React Native decompilers are only needed the first time you scan a Flutter or React Native app, and a scan of one without its tool configured degrades to a detection-only report instead of being blocked. See [Static analysis](Static-Analysis.md) for how each fits into the pipeline, and [Configuration](Configuration.md#framework-decompiler-tools) for the exact enforcement rule.

| Tool | Needed for | Notes |
|---|---|---|
| Blutter | Flutter static analysis | Clone and build from https://github.com/worawit/blutter, then set `blutter_path` to `blutter.py` in that checkout. Compiles a Dart-version-specific executable on its first run against an unseen Dart version, so expect the first Flutter scan to take a while. arm64-v8a only |
| hermes-decomp | React Native static analysis, Hermes-compiled bundles | Download a release or build from source at https://github.com/SymbioticSec/hermes-decomp (Rust 1.70+), then set `hermes_decomp_path`. Supports Hermes bytecode versions 40-99 |
| react-native-decompiler | React Native static analysis, plain-JavaScript bundles | `npm install -g react-native-decompiler`, then set `rn_decompiler_path` to its executable. Does not support Hermes bytecode or Webpack v5 bundles, which is why both RN tools exist and the scan picks between them automatically by sniffing the bundle |
| ilspycmd | Xamarin/.NET MAUI decompilation to C# | `dotnet tool install -g ilspycmd`. Found on `PATH` when `xamarin_decompiler_path` is unset. Unlike the three above, its absence does **not** make a Xamarin scan detection-only. See below |

Two frameworks need no external tool at all:

- **Cordova.** The app's logic ships as plain HTML/JS under `assets/www/` inside the APK, so the analyzer extracts it with stdlib `zipfile` and is always ready.
- **Xamarin / .NET MAUI.** The .NET assemblies are recovered in pure Python, including LZ4 decompression and AssemblyStore unpacking. `ilspycmd` is optional in a stronger sense than the three above: without it the scan analyses the assemblies' extracted strings, and because Xamarin builds are usually shipped unobfuscated those hold endpoint URLs, connection strings and API keys largely intact. Installing it adds decompiled C# on top.

## Optional external tools

| Tool | Needed for | Notes |
|---|---|---|
| `adb` (Android platform-tools) | Dynamic verification, device endpoints | Must be on `PATH` |
| A rooted emulator or device | Frida injection, CA installation, `run-as` inspection | An emulator running a Google APIs (not Play Store) image is the usual choice |
| `objdump` (binutils) | `inspect_native` on `.so` libraries | Without it the tool returns an error string and the agent continues |
| mitmproxy | HTTPS interception check | Installed as a Python dependency, so normally already present |

Frida server binaries are downloaded automatically per device architecture and cached; see [Dynamic verification](Dynamic-Verification.md#frida-server-lifecycle).

## PDF rendering

PDF export goes through two different backends depending on the host:

- macOS and Linux: WeasyPrint, which needs Pango and its dependencies at the system level. `brew install weasyprint` on macOS; `sudo apt install libpango-1.0-0 libharfbuzz0b libpangoft2-1.0-0` on Debian and Ubuntu; `sudo dnf install pango` on Fedora.
- Windows: headless Microsoft Edge. `msedge.exe` is located under `C:\Program Files (x86)\Microsoft\Edge\Application\` or `C:\Program Files\Microsoft\Edge\Application\`, falling back to `PATH`.

JSON and HTML export never depend on either backend.

## Verifying the install

```bash
lu77U-MobileSec -v      # prints the version
lu77U-MobileSec -h      # prints usage
lu77U-MobileSec         # starts the server and opens the dashboard
lu77U-MobileSec -V      # same, plus verbose logging and a persisted scan.log
```

The server binds `127.0.0.1` only. It tries port 8000, then 8765, then 8123, then an OS-assigned ephemeral port. The chosen URL is printed to the terminal.
