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

The install pulls in FastAPI, uvicorn, androguard, frida 16.7.19, frida-tools, uiautomator2, mitmproxy, WeasyPrint, keyring, platformdirs, httpx, Pygments and json_repair. See `[project.dependencies]` in `pyproject.toml` for exact pins.

The entry point is `lu77U-MobileSec`, defined in `pyproject.toml` as `lu77U_MobileSec.cli.main:main`.

## Required external tools

| Tool | Needed for | Notes |
|---|---|---|
| JADX | Every static scan | Path must be set in Settings. `brew install jadx` on macOS, or a release from https://github.com/skylot/jadx |
| An AI provider | Every static scan | One of Ollama, Claude, OpenAI, Gemini, or a custom OpenAI-compatible endpoint. See [AI providers](ai-providers.md) |

A scan will not start until `/api/status` reports `ready_for_analysis: true`, which requires both a valid JADX path and a configured active provider.

## Optional external tools

| Tool | Needed for | Notes |
|---|---|---|
| `adb` (Android platform-tools) | Dynamic verification, device endpoints | Must be on `PATH` |
| A rooted emulator or device | Frida injection, CA installation, `run-as` inspection | An emulator running a Google APIs (not Play Store) image is the usual choice |
| `objdump` (binutils) | `inspect_native` on `.so` libraries | Without it the tool returns an error string and the agent continues |
| mitmproxy | HTTPS interception check | Installed as a Python dependency, so normally already present |

Frida server binaries are downloaded automatically per device architecture and cached; see [Dynamic verification](dynamic-verification.md#frida-server-lifecycle).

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
```

The server binds `127.0.0.1` only. It tries port 8000, then 8765, then 8123, then an OS-assigned ephemeral port. The chosen URL is printed to the terminal.
