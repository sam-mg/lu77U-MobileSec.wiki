# Configuration

Configuration lives in three places: a JSON settings file, the OS credential store, and the scan output directory. Nothing is read from environment variables.

## Locations

Paths come from `platformdirs` ([`config/paths.py`](../lu77U_MobileSec/config/paths.py)).

| What | macOS | Linux | Windows |
|---|---|---|---|
| Config dir | `~/Library/Application Support/lu77U-MobileSec` | `~/.config/lu77U-MobileSec` | `%LOCALAPPDATA%\lu77U-MobileSec` |
| Settings | `<config dir>/settings.json` | same | same |
| Encrypted secrets fallback | `<config dir>/.secrets.enc` and `.fernet_key` | same | same |
| Frida binary cache | `<cache dir>/lu77U-MobileSec/frida/` | same | same |
| Scan output (default) | `~/Documents/lu77U-MobileSec` | same | same |

Scan output defaults to a visible, user-owned folder rather than an application-support directory, so scan artifacts are easy to find and delete.

## settings.json

```json
{
  "active_provider": "ollama",
  "providers": {
    "ollama": {"mode": "cloud", "model": "", "cloud_host": "https://api.ollama.com",
               "local_host": "http://localhost:11434"},
    "claude": {"model": ""},
    "openai": {"model": ""},
    "gemini": {"model": ""},
    "custom":  {"model": "", "base_url": ""}
  },
  "jadx_path": "",
  "output_dir": "",
  "pdf_generation": true,
  "dynamic_verification": true,
  "agent_memory": true,
  "prompt_overrides": {}
}
```

| Key | Effect |
|---|---|
| `active_provider` | Which provider the pipeline builds. One of `ollama`, `claude`, `openai`, `gemini`, `custom` |
| `providers.<name>.model` | Model id. Empty means the provider's default |
| `providers.ollama.mode` | `cloud` or `local`, selecting which host field applies |
| `providers.custom.base_url` | OpenAI-compatible endpoint. Validated against private and loopback ranges when saved |
| `jadx_path` | Absolute path to the JADX executable. Checked for existence |
| `output_dir` | Base directory for scan folders. Empty means the default |
| `dynamic_verification` | Whether phase 2 runs when a device is available |
| `agent_memory` | Whether phase 2 receives phase 1's transcript as extra context |
| `prompt_overrides` | Per-prompt replacement text, keyed by prompt id |
| `pdf_generation` | Whether PDF export is offered. When off, `reports.pdf` is false on new scans and `/report/pdf` returns 400. Useful on hosts without WeasyPrint or Edge |

The file is loaded once and cached. On load, defaults are deep-merged under whatever is on disk, so keys added in a newer version appear automatically without a migration step. On first run, the legacy constants in `config/settings.py` seed `jadx_path`, the Ollama model and the Ollama cloud host; secrets are never seeded from there.

Edit through the UI or `PUT /api/settings`. Hand-editing works but the running server keeps its cache until restart.

## Credentials

API keys never go in `settings.json`.

`config/credentials.py` stores each key in the OS keychain under service `lu77U-MobileSec` and username `<provider>_api_key`, using `keyring`. Backends: Keychain on macOS, Credential Manager on Windows, Secret Service on Linux.

Where no keychain backend exists, typically a headless Linux host, the tool falls back to a Fernet-encrypted file:

- `<config dir>/.secrets.enc`, mode 0600
- `<config dir>/.fernet_key`, mode 0600, generated on first use

The fallback prints a one-time warning that this is not hardware-backed and the directory needs protecting. The key sits next to the ciphertext, so the encryption protects against casual reads, not against an attacker with filesystem access.

Reads try the keychain first and fall back to the file. Deletes clear both.

## Prompt overrides

Three prompts are editable at `GET/PUT/DELETE /api/settings/prompts`:

| Id | Drives |
|---|---|
| `static_agent_system` | The phase 1 agent loop, on every scan |
| `java_kotlin_legacy` | The full-dump fallback for providers that cannot drive the loop |
| `dynamic_verification_system` | The phase 2 loop |

Constraints that the code depends on, surfaced as help text in the UI:

- `static_agent_system` must keep the action names `list_files`, `read_file`, `search_code`, `inspect_native`, `report` and the `cvss_vector` field.
- `java_kotlin_legacy` must keep its trailing `ANDROID SOURCE CODE TO ANALYZE:` line, because the analyzer appends source directly after it.
- `dynamic_verification_system` uses `{package}` as a literal placeholder. Substitution is a plain string replace, not `str.format`, so braces elsewhere in a pasted JSON example cannot break it.

An override replaces the default in full. Delete it to revert.

## Skills

Skills are markdown files injected into agent system prompts. They are loaded from two directories:

| Directory | Contents |
|---|---|
| `<config dir>/skills/` | Skills uploaded by the user. Searched first |
| [`lu77U_MobileSec/skills/`](../lu77U_MobileSec/skills/) | Skills bundled with the package |

A user file shadows a bundled file of the same name rather than overwriting it, so uploading `manifest_review.md` replaces the shipped guidance while it exists and deleting it restores the original. Uploads live outside the package, so a reinstall or upgrade leaves them alone.

Four skills ship with the tool:

| File | Loaded |
|---|---|
| `java_kotlin_security.md` | Always, in phase 1 |
| `manifest_review.md` | When a path or pattern mentions the manifest |
| `network_security.md` | On TLS, HTTP, certificate, hostname, socket keywords |
| `offensive_android.md` | On `inspect_native`, `.so`, `jni`, `native`; also always loaded in phase 2 |

Upload a new one with `POST /api/settings/skills`. The filename stem becomes the skill id. `GET /api/settings/skills` reports each skill's `source` as `user` or `builtin`.

A skill that is neither bundled nor referenced by a keyword rule is still loadable, but nothing triggers it automatically; see [Development](development.md#adding-a-skill).

## Scan storage layout

```
<output base>/
└── lu77U-MobileSec-<apk-stem>-<YYYYmmdd_HHMMSS>[-<scan id>]/
    ├── meta.json                              status, timings, summary
    ├── result.json                            the result DTO
    ├── <apk-stem>_analysis-<timestamp>.json   engine export
    ├── <apk-stem>.apk                         verbose runs only
    ├── <apk-stem>_jadx_output_<timestamp>/    verbose runs only
    └── <apk-stem>_Ollama_Request_Response_*.md   verbose Ollama runs only
```

Scan ids are 12 hex characters and are validated against `^[0-9a-f]{12}$` before any folder operation. A scan id resolves to its folder through the `dir` recorded in `meta.json`, an in-process cache, or a glob over `lu77U-MobileSec-*/meta.json`, in that order. The timestamp collision case appends the scan id to keep folder names unique.

After a normal run, the JADX tree, the copied APK, and provider logs are deleted; the JSON files stay. `-V` keeps everything.
