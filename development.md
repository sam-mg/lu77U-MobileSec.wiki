# Development

## Local setup

```bash
git clone https://github.com/sam-mg/lu77U-MobileSec.git
cd lu77U-MobileSec
python -m venv .venv && source .venv/bin/activate
pip install -e ".[claude]"
python -m lu77U_MobileSec -V        # or: lu77U-MobileSec -V
```

`python -m lu77U_MobileSec` and the console script both land in `cli.main:main`.

Test APKs live in `etc/APKs/` (DIVA is the usual target, since it has a wide spread of deliberate flaws). Design notes and diagrams are in `etc/Documents/`.

## Layering

The dependency direction is one-way:

```
cli  →  web  →  services  →  engine (detection, analyzers, dynamic_analysis, report_generator)
                              ↑
                          ai, config, utils
```

`AnalysisService` is the only place the full pipeline is sequenced. Engine modules take a `verbose` flag and optional `progress` and `is_cancelled` callbacks, and never import anything from `web/`. Keeping that direction is what allowed the terminal UI to be replaced by a web UI without touching the engine.

Three conventions worth preserving:

- `verbose_print(msg, verbose)` everywhere, rather than a logger. A sink registered at app startup routes those lines to the right scan's WebSocket using a `contextvar`, so call sites need no plumbing.
- `ScanCancelled` is re-raised through every intermediate `except Exception`. Best-effort error handling must not swallow cancellation.
- Best-effort enhancements return `None` and log, rather than raising. The code graph, dynamic verification and report generation all follow this: a failure degrades the scan instead of failing it.

## Extension points

### Adding an AI provider

1. Subclass `BaseAIProvider` in `ai/`. Implement `analyze`, `list_models`, `validate_credentials`, and `default_model`. Override `supports_vision` if the model accepts images.
2. `analyze` must return `{"response": str}` or `{"error": str}` and must not raise for provider-side failures.
3. Map the `schema` argument onto the provider's structured-output mechanism. Where the API needs an object at the top level, wrap the array under `vulnerabilities`, as the OpenAI and Claude providers do.
4. Register the class in `PROVIDER_CLASSES` (`ai/provider_factory.py`), add the name to `user_settings.PROVIDERS`, a config block in `DEFAULT_SETTINGS`, a display name and default model in `ai/registry.py`, and a branch in `tools_checker/ollama_checker.check_ai_provider_configured` if readiness differs from "has an API key".
5. Keep credentials out of URLs. Anything in a request URL reappears in httpx exception text, which is logged and returned.

### Adding a framework detector

1. Subclass `BaseFrameworkDetector` in `framework_detector/`, implement `detect(input_path)` returning `{"framework", "confidence", "indicators"}` or `None`.
2. Append an instance to the list in `HybridFrameworkDetector.__init__`.
3. For a pure file-signature detector, add entries to `TECH_DETECTION_MAP` in `config/constants.py` instead; the zip-entry detector picks them up with no new class.
4. Decide whether the framework belongs in `AnalysisService.UNSUPPORTED_FRAMEWORKS`. Anything not in that set goes down the Java/Kotlin path, which assumes JADX can produce usable sources.

### Adding an agent tool

1. Add the method to `AgentTools` (phase 1) or `VerifyTools` (phase 2). Resolve any path through the existing sandbox helper; do not build paths from model input by hand.
2. Add the action name to the relevant `NEXT_ACTION_SCHEMA` enum and describe its arguments in the schema.
3. Add a dispatch branch in the loop, and decide whether results are cacheable. In phase 2, read-only calls belong in `_dedup_key`; side-effecting ones must not be cached.
4. Document the action in the system prompt. `config/prompts.py` help text warns users not to remove action names from an override, so both must stay in step.

### Adding a skill

Drop a markdown file into `lu77U_MobileSec/skills/` to bundle it, or upload it through Settings to install it into `<config dir>/skills/` for the current user. Either way it is keyed by filename stem, and a user file shadows a bundled one of the same name. To have it load automatically, add a keyword rule in `_contextual_skills` (`analyzers/agent/agent_loop.py`).

Skills are prompt text, so keep them short and specific. Everything loaded is re-sent on every turn of the loop.

## Frontend

See [Web UI](web-ui.md) for structure and the known build gap. The build output goes to `lu77U_MobileSec/web/static`, which is what `MANIFEST.in` ships; the frontend source is pruned from the distribution.

## Testing

```bash
pip install -e ".[dev]"
python -m pytest
```

`tests/` covers the parts where a silent regression would be expensive and the behaviour is checkable without a device or a model:

| File | Covers |
|---|---|
| `test_cvss.py` | Base scores against FIRST's published vectors, severity bands, prefix and metric-order tolerance, and that an unparseable vector means "no score" rather than zero |
| `test_agent_parsing.py` | Thinking-token stripping (including the lone `</think>` case), balanced-object extraction, report coercion, and salvage of malformed findings |
| `test_agent_tools.py` | The phase-1 sandbox, the paged reader and its continuation behaviour, search filtering, and source inventory |
| `test_verify_tools.py` | The phase-2 adb allowlist: prefix stripping, package scoping, traversal and unknown-verb refusals |
| `test_analysis_service.py` | Phase 2 orchestration: runtime findings merging into the report, the session running without static findings, progress remapping, and failures degrading instead of raising |
| `test_web_paths.py` | Static-file resolution against traversal and symlinks, scan-id validation, upload filename sanitising |
| `test_utils.py` | Verbose-log redaction and the URL and truncation helpers |

Device work, provider calls and JADX are stubbed; nothing in the suite touches the network, a device, or the user's settings file. Anything involving a real device or model still needs a manual scan:

```bash
lu77U-MobileSec -V        # scan etc/APKs/DIVA.apk and read the verbose log
```

## Release

`.github/workflows/python-publish.yml` runs on a published GitHub release: it builds an sdist and wheel with `python -m build`, checks them with `twine check`, and publishes to PyPI through trusted publishing (`id-token: write`, environment `pypi`). No manual upload step.

Before tagging:

1. Bump `version` in `pyproject.toml` and `__version__` in `lu77U_MobileSec/__init__.py` together. They are currently both `0.1.4`. `APP_VERSION` in `config/settings.py`, which is stamped into report metadata, derives from `__version__` and needs no separate edit.
2. Run `python -m pytest`.
3. Rebuild the frontend with `./scripts/build_frontend.sh` if the UI changed, and commit `web/static/`, since that is what ships.

## Repository conventions

- Comments explain why, not what. Several of the non-obvious decisions (daemon threads, the Frida 16.x pin, tail-truncating the transcript, the lone `</think>` case) are documented at the site that depends on them; keep that habit when changing them.
- Docstrings on module and class level carry the design rationale; the wiki summarizes it rather than replacing it.
- Contributions: fork, branch, verify with `python -m lu77U_MobileSec -V`, open a pull request. Issues and security reports both go to the GitHub issue tracker.
