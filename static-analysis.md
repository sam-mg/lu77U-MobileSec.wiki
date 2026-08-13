# Static analysis (phase 1)

Phase 1 turns an APK into a list of findings, each tied to a file and a line range in the decompiled source. It runs on every scan.

## 1. Framework detection

`MobileSecurityDetector.detect()` ([`detection/detector.py`](../lu77U_MobileSec/detection/detector.py)) runs two things and returns a `DetectionResult`:

- `HybridFrameworkDetector.detect_all_frameworks()` runs twelve detectors over the APK: Java, Kotlin, Flutter, React Native, Native, Cordova, Xamarin, Unity, Unreal, LibGDX, Kony, and a zip-entry detector driven by `TECH_DETECTION_MAP` in `config/constants.py`. Each returns a framework name, a confidence between 0 and 1, and the indicators that matched. The highest confidence wins as primary.
- `BasicInfoExtractor.extract_basic_info()` pulls package name, app name, version name and code, min and target SDK, file size, and the component lists (activities, services, receivers, providers) using androguard.

Indicators are mostly file-path signatures inside the APK, for example `libflutter.so` and `assets/flutter_assets/` for Flutter, or `libreactnativejni.so`, `assets/index.android.bundle` and `libhermes.so` for React Native.

If the hybrid detector raises, the code falls back to running the five core detectors individually and keeping results at confidence 0.3 or above.

### Supported and unsupported frameworks

`AnalysisService.UNSUPPORTED_FRAMEWORKS` lists the frameworks that get a detection-only report: cordova, kony, kony visualizer, libgdx, unity, unreal, xamarin, flutter, react native, expo. Anything else, including anything that came back Unknown, goes down the Java/Kotlin path.

An unsupported result still contains framework detection, app info, components, and a report; it has no findings and its `analysis.decompilation_status` is `Unsupported Framework`.

## 2. Decompilation

`JavaKotlinDecompiler.jadx_decompile()` shells out to the configured JADX binary:

```
jadx --output-dir <scan folder>/<apk stem>_jadx_output_<timestamp> \
     --no-imports --show-bad-code <apk>
```

`--show-bad-code` matters: JADX emits partially-decompiled methods as comments rather than dropping them, which keeps obfuscated or partially-failing classes readable. A non-zero exit code is tolerated as long as the output directory exists and is non-empty, since JADX reports per-class failures through its exit status while still producing usable output. The error count is parsed out of stdout (`ERROR - <n>`) for the log.

The resulting tree has `sources/` (Java) and `resources/` (manifest, res, assets, native libraries).

## 3. Code graph

`build_code_graph()` ([`analyzers/agent/code_graph.py`](../lu77U_MobileSec/analyzers/agent/code_graph.py)) builds a security-annotated map of the app's own classes with androguard, before the agent starts. It exists because a flat file tree is a poor map: it is mostly framework noise, and it says nothing about what any class does.

For each class that is not framework code (`Landroid/`, `Landroidx/`, `Lkotlin/`, `Ljava/`, `Lcom/google/`, and similar prefixes, plus generated `R` and `BuildConfig`):

| Field | Source |
|---|---|
| `role` | Manifest. `exported-activity`, `exported-provider`, `exported-service`, `exported-receiver`, or the unexported equivalent. A component counts as exported when `android:exported="true"`, or when the attribute is absent and it declares an intent filter |
| `intent_actions` | Intent filter action names, minus `MAIN` |
| `extends` | Superclass of the outer class |
| `methods` | Up to 12 method names, excluding constructors |
| `signals` | Sink families matched against outgoing calls |
| `strings` | Up to 6 `const-string` literals matching a secret or URL pattern, truncated to 60 characters |
| `refs` | Up to 8 other app classes this class calls |

Sink families and the call signatures that produce them:

| Family | Matches |
|---|---|
| `sql` | `execSQL`, `rawQuery`, `SQLiteDatabase;->query`, `compileStatement` |
| `prefs` | `SharedPreferences`, `getDefaultSharedPreferences` |
| `logging` | `Landroid/util/Log;` |
| `crypto` | `Cipher`, `MessageDigest`, `SecretKeySpec`, `IvParameterSpec`, `Ljava/security/` |
| `webview` | `loadUrl`, `loadData`, `addJavascriptInterface`, `setJavaScriptEnabled`, `evaluateJavascript`, `setAllowFileAccess` |
| `runtime` | `Runtime;->exec`, `ProcessBuilder` |
| `storage` | `getExternalStorage`, `openFileOutput`, `MODE_WORLD`, `getExternalFilesDir`, `Landroid/os/Environment;` |
| `uri` | `getLastPathSegment`, `getQueryParameter` |
| `ipc` | `getStringExtra`, `getData`, `getSerializableExtra`, `getParcelableExtra` |
| `native` | `System;->loadLibrary`, `System;->load` |
| `display` | `TextView;->setText` |

A class that loads a native library gets the role `native-bridge` (unless it is already exported), and classes that call it gain a `native-call` signal. Native `.so` files found in the JADX tree are listed separately, deduplicated by filename across per-ABI directories.

A class is *flagged*, meaning the agent should read it before finishing, when it is exported, has any signal, has hardcoded strings, or is a native bridge.

`render()` produces the text block sent to the model: entry points first, then classes with signals, then a bare comma-separated list of classes without signals, then native libraries. It caps at 120 entries.

Graph construction is best-effort. Any failure returns `None` and the agent falls back to the flat file tree with no other behaviour change.

## 4. Agent loop

`run_agent_analysis()` ([`analyzers/agent/agent_loop.py`](../lu77U_MobileSec/analyzers/agent/agent_loop.py)) drives a bounded loop, default 30 steps. Each turn sends the provider a system prompt plus a user prompt built from three parts:

1. Initial context, re-sent verbatim every turn and never truncated: detected framework, the AndroidManifest.xml content (capped at 6000 characters), and either the code graph or the flat file tree. With a graph, the file tree is dropped and replaced by a short list of security-relevant resource files (`res/xml/`, `res/raw/`, `res/values/strings.xml`) the graph cannot cover.
2. The rolling transcript of previous actions and observations, capped at 60000 characters with the *oldest* dropped first.
3. The number of steps remaining.

The model replies with a single JSON object matching `NEXT_ACTION_SCHEMA`.

### Tools

| Action | Arguments | Behaviour |
|---|---|---|
| `list_files` | `path` | Immediate children with sizes, capped at 200 entries |
| `read_file` | `path` or `paths`, optional `start_line` | Returns file text with a 1-based line-number gutter, up to 12000 characters |
| `search_code` | `pattern`, optional `path` | Case-insensitive regex over `.java` and `.kt` files, `file:line: match` output, stops at 60 matches. An invalid regex is retried as a literal string |
| `inspect_native` | `path` to a `.so` | `objdump -T` output, truncated at 12000 characters |
| `report` | `vulnerabilities` | Ends the loop |

Details that matter:

- Paging. A file larger than one read budget is paged, not truncated. Repeating `read_file` on the same path with no `start_line` continues from the line after the last one shown; per-path progress is tracked in `AgentTools._read_progress`.
- Batching. `read_file` with `paths` reads up to 8 files or 28000 characters in one step. Each provider round trip costs on the order of 15 seconds, so batching is the main lever on wall-clock time.
- Sandboxing. Every path is resolved against the JADX output root and rejected if it escapes. `objdump`'s output has the absolute host path replaced with the sandbox-relative one, so the model never sees local filesystem layout.
- Noise filtering. An unscoped `search_code` skips framework packages and qualified resource directories (`values-fr`, `drawable-hdpi`) so a single match budget is not spent on 80 locale copies of `strings.xml`. An explicit `path` searches everything under it.

### Coverage and anti-loop control

The loop tracks which flagged files have been read and which native libraries have been inspected.

- If the model calls `report` while flagged files remain unexamined, the report is rejected once. The transcript gets a nudge listing up to 12 unread files and an example batched-read action. The second `report` is accepted regardless.
- If two consecutive steps produce the same action signature, or a read hits the end of an already-read file, the same nudge is appended and the counter resets.

### Parsing model output

Model output is unreliable enough that parsing happens in layers:

1. Thinking-token stripping. Paired `<think>...</think>` blocks are removed. A lone `</think>` means everything before it was reasoning, so only text after the last one is kept. This fixed a real failure where a draft `read_file` action inside the reasoning was executed instead of the actual report that followed.
2. Fence stripping, then `json.loads`.
3. Brace-counting extraction of the first balanced top-level object, which is string-aware so braces inside strings do not confuse it.
4. Report coercion. A bare JSON array, or an object carrying `vulnerabilities` / `findings` / `results` without an `action`, is treated as a report.
5. Salvage. If the response still cannot be parsed but looks like a report, every balanced `{...}` containing exactly one `"title"` is extracted and its fields pulled out with regex. This recovers findings from responses broken by things like `"line": 76-80 (manifest export)`.

If the provider errors before a single valid action, `run_agent_analysis` returns `completed_ok=False` and the caller falls back to the legacy path. Junk output for three consecutive steps with no valid action has the same effect.

### Running out of steps

If the budget is exhausted without a `report`, `_force_final_report` makes one more call with a different system prompt that permits only a JSON array of findings, no tool calls and no prose.

## 5. Skills

Markdown files in [`lu77U_MobileSec/skills/`](../lu77U_MobileSec/skills/) are appended to the agent's system prompt.

- `java_kotlin_security` is always loaded.
- `manifest_review` loads once a path or pattern mentions the manifest.
- `network_security` loads on `ssl`, `trust`, `http`, `cert`, `hostname`, `network`, `socket`.
- `offensive_android` loads on `inspect_native`, or on `.so`, `jni`, `native`.

Once a skill is triggered it stays loaded for the rest of the loop. Users can add or replace skill files through Settings; see [Configuration](configuration.md#skills).

## 6. Legacy full-dump fallback

If the agent loop cannot run, `analyze_files_for_vulnerabilities()` builds one large prompt containing the manifest, filtered `strings.xml`, app-specific layouts, backup and data-extraction rules, and every app Java file, then asks for a JSON array of findings in a single call.

File selection here skips `R.java`, framework packages, and files under 500 characters with no `class` declaration. This path exists for providers that cannot drive a tool loop; it is slower per token, has no navigation, and is not the default.

## 7. Code context enrichment

Before the decompiled tree is deleted, `_enrich_vulnerabilities_with_context()` walks the findings and attaches real source:

- Resolve the model's `file` value against the JADX tree, trying the path as given, under `sources/`, under `resources/`, then a recursive basename search.
- Take the cited `line_number` and `line_end`. If no usable line was given, locate the reported `code_snippet` in the file by its most specific line, skipping bare braces.
- Build a window of 4 lines of context on each side, and store the raw lines, per-line syntax-highlighted HTML from Pygments, and the exact vulnerable span as `code_snippet`.

The model is not asked to echo code back, which removes a large source of transcription errors. A finding whose file cannot be resolved keeps its other fields and simply has no `code_context`.

## Outputs

`analyze_java_kotlin_apk()` returns:

| Key | Meaning |
|---|---|
| `success` | Whether decompilation and analysis completed |
| `vulnerabilities` | Findings, enriched with code context |
| `analysis_time`, `files_analyzed` | Report statistics |
| `jadx_output_dir` | Kept on disk when phase 2 will follow (`defer_cleanup`) |
| `static_transcript` | The full investigation transcript, passed to phase 2 when agent memory is on |
| `code_graph` | Reused by phase 2 for per-finding structure hints |
