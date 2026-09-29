# Static analysis (phase 1)

Phase 1 turns an APK into findings, each tied to a file and line range in a decompiled or extracted artifact.

Five frameworks have an analyzer: Java/Kotlin (JADX), Flutter (Blutter), React Native (hermes-decomp or react-native-decompiler), Cordova (asset extraction), Xamarin/.NET MAUI (assembly recovery + optional ILSpy). All share the same scanners, agent engine and enrichment; only the route from APK to readable tree differs. Kony, LibGDX, Unity and Unreal stay detection-only.

## Pipeline order

```
detect → dispatch → preflight → decompile/extract
      → deterministic scanners (SAST)          ← runs BEFORE the agent
      → leads worklist from SAST findings
      → code graph: ownership → class map → call graph
      → partition call graph into regions
      → one agent per region, in parallel, budgeted
      → merge + dedupe → code-context enrichment
```

Two layers produce findings:

| Layer | Reads | Property |
|---|---|---|
| Deterministic scanners | Manifest, WebView setup, network config, shipped strings, Semgrep rules | Always runs, always complete, ~15 s |
| Agents | The code, navigated with read tools | Selective; bounded by steps and wall clock |

The scanners run first so their hits become a **worklist** the agents verify, rather than the agents searching open-endedly. Outputs are merged, agent version wins on a duplicate (richer description).

## 1. Detection and dispatch

`MobileSecurityDetector.detect()` ([`detection/detector.py`](../lu77U_MobileSec/detection/detector.py)) returns a `DetectionResult` from two things:

- `HybridFrameworkDetector.detect_all_frameworks()`: twelve detectors (Java, Kotlin, Flutter, React Native, Native, Cordova, Xamarin, Unity, Unreal, LibGDX, Kony, plus a zip-entry detector driven by `TECH_DETECTION_MAP` in `config/constants.py`). Each returns framework, confidence 0–1, matched indicators. Highest confidence wins. On failure, the five core detectors run individually and results at confidence ≥ 0.3 are kept.
- `BasicInfoExtractor.extract_basic_info()`: package name, app name, version name/code, min/target SDK, file size, component lists (androguard).

Indicators are mostly APK path signatures: `libflutter.so` + `assets/flutter_assets/`; `libreactnativejni.so` + `assets/index.android.bundle` + `libhermes.so`.

### Registry

`analyzers/registry.py` maps a lowercased framework name to an analyzer class:

| Names | Analyzer |
|---|---|
| `java`, `kotlin`, `generic`, `unknown`, `native (c/c++)` | `JavaKotlinAnalyzer` |
| `flutter` | `FlutterAnalyzer` |
| `react native`, `expo` | `ReactNativeAnalyzer` |
| `cordova` | `CordovaAnalyzer` |
| `xamarin`, `maui`, `.net maui` | `XamarinAnalyzer` |

Anything else is in `AnalysisService.UNSUPPORTED_FRAMEWORKS` (kony, kony visualizer, libgdx, unity, unreal) and gets a detection-only result.

`BaseAnalyzer.preflight()` then checks the framework's external tool. `False` degrades to the same detection-only shape, with the missing setting named in `analysis.error`. `analysis.decompilation_status` is `Unsupported Framework` or `Tool Not Configured`. Framework detection, app info, components and a report are still produced.

## 2. Source profiles

A `SourceProfile` ([`analyzers/agent/profiles.py`](../lu77U_MobileSec/analyzers/agent/profiles.py)) tells the shared machinery what app code looks like in a given artifact tree.

| Profile | Source extensions | Noise filtered | Orientation file |
|---|---|---|---|
| `JAVA_KOTLIN` | `.java`, `.kt` | `androidx/`, `android/`, `kotlin/`, `com/google/`, resource-qualifier and support-library paths | `AndroidManifest.xml` |
| `FLUTTER` | `.asm`, `.s`, `.S`, `.dis`, `.dart` | `dart/`, `flutter/`, `package:flutter/`, `sdk/` | `pp.txt` (Dart object pool) |
| `REACT_NATIVE` | `.js`, `.jsx`, `.ts`, `.tsx` | `node_modules/`, `metro-`, `regenerator` | `package-metadata.json` (written by the analyzer) |
| `CORDOVA` | `.js`, `.html`, `.htm` | `cordova.js`, `cordova_plugins.js`, `cordova-js-src/`, jQuery/Angular/Bootstrap | `config.xml` |
| `XAMARIN` | `.cs`, `.txt` | `System.`, `Microsoft.`, `Mono.`, `Xamarin.Forms`, `netstandard`, `mscorlib` | `assemblies.txt` (written by the analyzer) |

`AgentTools(root, profile=…)` ([`analyzers/agent/tools.py`](../lu77U_MobileSec/analyzers/agent/tools.py)) reads extensions, noise fragments and orientation candidates from the profile. `read_file` never filters by extension, so a graph node always resolves.

`BaseAnalyzer` ([`analyzers/base.py`](../lu77U_MobileSec/analyzers/base.py)) provides `preflight()`, `analyze()`, `run_agent()` and `enrich_vulnerabilities()`. `resolve_source_path` tries the path as given, then each `source_prefixes()` entry (JADX's `sources`/`resources` split), then a basename search.

## 3. Deterministic scanners (SAST)

`analyzers/sast/` ([`runner.py`](../lu77U_MobileSec/analyzers/sast/runner.py)) runs pure-Python extractors plus Semgrep over the artifact tree. Each scanner is wrapped separately, so one raising costs only its own findings.

| Scanner | Reads | Emits |
|---|---|---|
| `manifest` | AndroidManifest.xml | debuggable, allowBackup, cleartext, network security config, targetSdk/minSdk behaviour, dangerous and weakly-protected custom permissions, exported components, deep-link schemes |
| `webview` | Decompiled Java | WebView settings, taint from Intent extras into `loadUrl`, `@JavascriptInterface` bridge classes, `onReceivedSslError` overrides |
| `network-config` | `res/xml/` | cleartext per domain, user CA trust, debug-overrides, missing pin-set |
| `tls` | Decompiled Java | trust-all `TrustManager`, empty `checkServerTrusted`, always-true `HostnameVerifier`, pinning disabled by flag |
| `injection` | Decompiled Java | SQL by concatenation; escalated to Critical inside a ContentProvider |
| `secrets` | Every source file | Typed secret patterns and endpoints, downgraded for keys in known config files |
| `sdk-inventory` | Package layout | 28 SDK signatures with versions; debug SDKs (Flipper, Stetho, LeakCanary, Hyperion) in a release build |
| `signature-derived-key` | Decompiled Java | The app's own APK signing certificate (`getPackageInfo(..., GET_SIGNATURES)`, `signatures[0]`, `toCharsString()`) read alongside an HMAC/cipher/native call in the same file - a certificate anyone holding the APK can extract, standing in for a secret |
| `semgrep` | Decompiled Java | The bundled Android rules |

`signature-derived-key` only fires when both shapes are in the same file; reading the certificate on its own to check the app has not been re-signed (the common, safe case) is not reported. [`extractors/signature_derived_key.py`](../lu77U_MobileSec/analyzers/sast/extractors/signature_derived_key.py).

Per-profile selection (`runner._BY_PROFILE`):

| Profile | Scanners |
|---|---|
| `java_kotlin` | all nine |
| `flutter`, `react_native`, `cordova`, `xamarin` | `manifest`, `secrets` |
| unknown key | `manifest`, `secrets` (never nothing) |

`apk_path` is threaded through so the manifest scanner can decode AndroidManifest.xml straight from the APK with androguard. Non-Java source roots have no plain-XML manifest.

Two regexes carry comments about traps that failed silently:

- WebView taint matches its argument with `[^;]*?`, not `[^)]*`. Taint arrives nested (`loadUrl(getIntent().getStringExtra("u"))`) and a class excluding `)` stops at the inner paren.
- The SQL rule writes literals as `"[^"]*"`. SQL contains apostrophes (`WHERE name='`), so `[^"']*` stops at the first one.

### Semgrep

Dependency `semgrep>=1.100.0`. Invoked as:

```
semgrep scan --json --quiet --config <bundled rules> --metrics off --no-git-ignore --timeout 30
```

`--metrics off` keeps client app data off a third party. Every failure path (missing, wrong version, sandboxed, hung) degrades to an empty list.

Bundled rules live in [`rules/semgrep/android/mobile.yml`](../lu77U_MobileSec/rules/semgrep/android/mobile.yml), each carrying `metadata.vuln_class` and where relevant `metadata.chain_tag`:

| Rule id | `vuln_class` | `chain_tag` |
|---|---|---|
| `webview.loadurl-from-intent` | PLATFORM-02 | `deeplink_to_webview` |
| `webview.js-interface-added` | PLATFORM-04 | `js_bridge` |
| `webview.universal-file-access` | PLATFORM-05 | `webview_file_access` |
| `intent.redirect` | PLATFORM-03 | — |
| `ssl.bypass-handler-proceed` | NETWORK-01 | — |
| `crypto.weak-algorithm` | CRYPTO-01 | — |
| `pendingintent.mutable-implicit` | PLATFORM-08 | — |
| `storage.world-accessible-prefs` | STORAGE-01 | — |

### Leads

`analyzers/agent/leads.py` turns SAST findings into a worklist the agent confirms or refutes.

| Constant | Value | Meaning |
|---|---|---|
| `MAX_LEADS` | 120 | Total leads carried into the agent phase |
| `MAX_LEADS_PER_REGION` | 24 | Leads rendered in one region's slice |

Leads are ranked by severity, routed to the region that owns the lead's file (exact path, else a basename with exactly one owner), and unowned leads (manifest facts, `res/xml/`) go to whichever region currently holds the fewest. Nothing is dropped before the per-region cap. Each lead carries a scanner-specific instruction: what to check to turn "the construct is present" into "the value is exploitable".

With leads present the region's mission becomes *verify first, explore second*. With none, the prompt is byte-identical to the pre-leads version, which is what every non-Java framework still gets.

## 4. Code graph

Three layers, built before the agent starts.

### Ownership

`analyzers/agent/ownership.py` decides which DEX classes are the app's own code. Package-prefix matching fails on obfuscated release builds, so ownership propagates over inbound class references:

1. **Seed.** Packages holding a class under the application id or a manifest-declared component → `app`. Packages matching the framework list → `framework`. Packages matching the SDK tables → `vendor`.
2. **Propagate.** An undecided package whose callers are mostly app packages → `app`; decisively vendor callers → `vendor`. Repeat to convergence.
3. **Exclude the rest.** A package nothing internal calls has no evidence either way and is left out of the graph.

`classify_packages(dx, package, manifest_components)` returns `{"owner": {pkg: app|vendor|framework}, "stats": {…}}`. Stats reach the report as `agent_coverage.scope` (`app_classes`, `vendor_classes`, `framework_classes`, `undecided_classes`, `packages`, `synthetic_classes_skipped`, plus `source_checked` / `source_missing` / `source_repaired`).

Source resolution runs alongside: obfuscated class names that differ only by letter case cannot coexist on a case-insensitive filesystem, so some classes have no file in the decompiled tree. Those stay in the call graph (callers and callees remain correct) but cannot be read, and the count is reported (see [Coverage](#7-coverage-reporting)).

### Class map

`CodeNode` / `CodeGraph` ([`analyzers/agent/code_graph.py`](../lu77U_MobileSec/analyzers/agent/code_graph.py)) hold the containers, `render()` / `flagged_files()` / `node_for_file()`, and the shared secret regex. Each framework builds nodes its own way (see the per-framework sections).

A node is *flagged*, meaning the agent should read it before finishing, when it is exported, carries any sink signal, has hardcoded strings, or (Java/Kotlin) is a native bridge.

`CodeGraph.render()` caps at 120 entries.

### Call graph

`analyzers/agent/call_graph.py` builds a directed method-level `caller → callee` graph, scoped to the ownership-decided app classes. Calls that leave the app are not edges; the security-relevant ones are recorded on the node as `sinks`, so `rawQuery` stays visible without `android.database` joining the graph.

The graph is never rendered into the prompt. It is reached through tools:

| Limit | Value |
|---|---|
| `MAX_NEIGHBOURS` | 40 |
| `MAX_PATH_DEPTH` | 12 |
| `MAX_PATHS` | 5 |
| `MAX_MATCHES` | 40 |

`build_call_graph(dx, app_descriptors, class_roles)` returns `None` on any failure; the agent then works from text search alone.

## 5. Region partitioning

`analyzers/agent/partition.py` splits the call graph into **disjoint** regions, one per agent. This replaced category-based (attack-surface) partitioning, which read shared classes twice and split a deep-link → WebView chain across two agents.

The algorithm is a Voronoi partition on the call graph:

1. **Seeds.** Entry points, best first: exported + intent filter, then exported, then intent filter, then the rest. Ties break on SAST hit weight for that node's file, then `len(signals)`, then node key (so the partition is byte-identical on every run). Apps declaring no reachable components fall back to the most sink-heavy classes.
2. **Grow.** Multi-source BFS over undirected adjacency; every node goes to the entry point that reaches it in fewest hops. Smaller regions claim first at each depth.
3. **Rebalance.** If largest/smallest exceeds `BALANCE_RATIO`, re-grow claiming one node at a time from whichever region is currently smallest, weighted by SAST hits rather than raw class count.
4. **Cap and merge.** Regions above the node cap are split; regions below the floor are merged into a neighbour.

| Constant | Value |
|---|---|
| `MAX_REGION_NODES` | 110 |
| `MIN_REGION_NODES` | 8 |
| `MAX_REGIONS` | 8 |
| `BALANCE_RATIO` | 2.0 |

A `Region` carries `key`, `members`, `seeds` and `families` (sink families present, commonest first).

### Region guidance

`analyzers/agent/surfaces.py` still defines the five Android attack surfaces, but they now supply *guidance* rather than the partition. `guidance_for_families(families)` maps a region's sink families to up to three surfaces and returns their objectives plus the skills to preload.

| Surface | Node roles / sink families | Objective |
|---|---|---|
| `component_exposure` | `exported-*`, `ipc` | What can an unprivileged third-party app invoke, and what does it get? |
| `deeplinks_intents` | `ipc`, `uri`, nodes with intent filters | Where does Intent and deep-link data end up? |
| `storage` | `prefs`, `sql`, `storage` | What is written at rest, and what is in it? |
| `network_webview` | `webview`, `js_bridge` | What does each WebView load, and what is bound into it? |
| `native_secrets` | `native`, `native-call`, `crypto`, `logging`, nodes with strings, plus native libraries | What secrets and broken primitives are in the app and its native code? |

Native libraries are not in the call graph, so no region owns them; `_assign_native_libs` distributes them round-robin.

## 6. Budgets

Two independent ceilings, both configurable in Settings (`agent_budget`, see [Configuration](Configuration.md#settingsjson)). `0` in either field means unbounded.

| Setting | Default | Scope |
|---|---|---|
| `max_steps_per_region` | 40 | Per region, one LLM call per step |
| `max_minutes` | 45 | Wall clock across the whole fan-out (regions run in parallel, so they share the clock) |

`allocate_steps` splits the step budget proportionally to region size, with a floor so no region gets too few turns to do anything. `max_steps=None` maps every region to `None`.

In [`analyzers/agent/budget.py`](../lu77U_MobileSec/analyzers/agent/budget.py), `Deadline` is a drop-in replacement for a bare `time.monotonic()` float, registered with `BaseAIProvider.add_throttle_observer`. Every throttle credits its blocked seconds back to the clock, so a provider outage is not charged to the user's coverage budget. Credit is capped at `MAX_CREDIT_FRACTION = 0.5` of the original budget. `deadline.close()` is called when the fan-out ends so later throttles (validation, chain building) cannot extend a finished budget. `run_agent_analysis` still accepts a plain float, so every other caller is unaffected.

## 7. Coverage reporting

Every analyzer returns `agent_coverage`, and the HTML report renders it as a notice at the top when the phase did not finish.

```json
{
  "regions": [{"key": "...", "nodes": 110, "steps": 29, "files_read": 41,
               "stop_reason": "budget_time", "findings": 6}],
  "complete": false,
  "regions_incomplete": 1,
  "regions_total": 2,
  "degraded_reason": "the scan's time budget was reached",
  "leads": {"total": 66, "routed": 48, "unowned": 4, "per_region": {"...": 24}},
  "scope": {"app_classes": 552, "source_checked": 552, "source_missing": 12, "...": "..."}
}
```

`stop_reason` values:

| Value | Meaning |
|---|---|
| `reported` | The model submitted a report. The only value that counts as complete |
| `budget_steps` | Per-region step budget exhausted; a final report was forced |
| `budget_time` | Wall-clock budget reached |
| `provider_error` / `provider_unavailable` | The provider failed or its circuit opened |
| `unparseable` | Output could not be parsed into an action |
| `cancelled` | Scan stopped |
| `failed` | The region's worker raised |

`degraded_reason` prefers the provider's own `unavailable` message, then `budget_time`, then `budget_steps`, then a generic "one or more regions did not finish".

Two report notices come from this block: **Incomplete analysis** (the AI phase stopped early) and **Incomplete source** (classes the decompiler never emitted). They are separate because one is about the model's budget and the other about the input.

## 8. Agent loop

`run_agent_analysis()` ([`analyzers/agent/agent_loop.py`](../lu77U_MobileSec/analyzers/agent/agent_loop.py)) drives one region. It stops on `report`, an exhausted step or time budget, a provider failure, or cancellation. Cancellation is polled every turn.

Each turn sends a system prompt plus a user prompt of three parts:

1. **Initial context**, re-sent verbatim every turn, never truncated: detected framework; the region's objective and (when present) its leads worklist; the orientation file capped at 6000 characters; then the code map, capped at 120 entries and 20000 characters (`CodeGraph.render`). With a graph, the flat file tree is replaced by the map plus a short list of resources the graph doesn't cover (`app_resource_files()`, driven by `profile.resource_globs`, capped at 150 entries).
2. **Rolling transcript.** Entry-level compaction with hysteresis, not a sliding character window: entries append for free until the rendered transcript would exceed 60000 characters, then whole oldest entries (never split mid-entry) are dropped down to 35000 characters, with a `… [N earlier turns dropped]` stub. Between compactions the prefix handed to the model (`initial_context` immediately followed by the transcript's start) is byte-identical turn to turn, which a sliding window (the old `_truncate_tail`, which shifted by roughly one entry's length every turn) could never give a provider's prefix cache to hold onto. `transcript` itself is never trimmed; only what's rendered into the prompt is, so checkpointing, the salvage path and a forced final report always see every turn.
3. **Steps remaining** (omitted when unbounded).

The reply is one JSON object matching `NEXT_ACTION_SCHEMA`. The system prompt and core skill are resolved fresh every call from `profile.key`, so a prompt override saved in Settings applies to the next scan with no restart.

On a provider that can hold this region's conversation as a live CLI session (`provider.has_session(region_key)`, see [AI providers](AI-Providers.md#subscription-cli-providers)), turns after the first send none of the above: only the newest transcript entry, since the session itself already has everything from prior turns.

### Tools

| Action | Arguments | Behaviour |
|---|---|---|
| `list_files` | `path` | Immediate children with sizes, capped at 200 |
| `read_file` | `path` or `paths`, optional `start_line` | File text with a 1-based line gutter, up to 12000 characters |
| `search_code` | `pattern`, optional `path` | Case-insensitive regex over the profile's source extensions, `file:line: match`, stops at 60. An invalid regex is retried as a literal |
| `inspect_native` | `path` to a `.so` | `objdump -T`, truncated at 12000 characters |
| `find_method` | `method` | Resolves a bare, qualified or full-key name to app methods |
| `callers` | `method` | One hop back |
| `callees` | `method` | One hop forward |
| `call_path` | `method` (source), `target` | Whether and how a sink is reachable from an entry point |
| `entry_points` | — | Attacker-reachable methods to start from |
| `add_finding` | `vulnerabilities` | Records confirmed findings **without ending the loop** |
| `report` | `vulnerabilities` | Merges final findings and ends the loop |

Division of labour: **text search locates, the call graph explains**. A shared helper can have 100+ callers; `call_path` returns the one route that reaches it from the code under review.

Findings do not depend on the final `report`. `add_finding` accumulates server-side (deduplicated on title + file + line) and survives a forced final report and a mid-run provider error. Only cancellation discards them.

Details:

- **Paging.** A file larger than one read budget is paged. Repeating `read_file` on the same path with no `start_line` continues after the last line shown; tracked in `AgentTools._read_progress`.
- **Batching.** `read_file` with `paths` reads up to 8 files or 28000 characters in one step.
- **Sandboxing.** Every path resolves against the artifact root and is rejected on escape. `objdump` output has the absolute host path replaced with the sandbox-relative one.
- **Noise filtering.** An unscoped `search_code` skips the profile's noise fragments. An explicit `path` searches everything under it.

### Coverage and anti-loop control

- A `report` while flagged files remain unread is rejected once, with a nudge listing up to 12 unread files and an example batched read. The second `report` is accepted.
- Two consecutive identical action signatures, or a read past the end of an already-read file, append the same nudge and reset the counter.

### Parsing model output

1. Thinking-token stripping. Paired `<think>…</think>` removed; a lone `</think>` means only text after the last one is kept.
2. Fence stripping, then `json.loads` via [`utils/json_utils.py`](../lu77U_MobileSec/utils/json_utils.py), which uses `object_pairs_hook` to keep the **first** populated value of a repeated key (stock `json.loads` keeps the last, which is usually a short restatement).
3. Brace-counting extraction of the first balanced top-level object, string-aware.
4. Report coercion. A bare array, or an object with `vulnerabilities` / `findings` / `results` and no `action`, is treated as a report.
5. Salvage. Every balanced `{…}` containing exactly one `"title"` is extracted and its fields pulled with regex.

If the provider errors before a single valid action, `completed_ok=False`. Java/Kotlin then falls back to the legacy full-dump path; no other framework has a fallback.

### Running out of steps

`_force_final_report` makes one more call with a system prompt permitting only a JSON array of findings: no tool calls, no prose.

## 9. Parallel execution

`analyzers/agent/fanout.py` runs one `run_agent_analysis` per region, in parallel. There is no sub-agent runtime: these are independent invocations sharing only the provider and the read-only source tree.

Four threading hazards are handled explicitly:

1. **contextvars do not cross threads.** Verbose output reaches a scan's live log through the `current_scan_id` contextvar. Each worker starts under its own `contextvars.copy_context()`, one copy per thread, since a single `Context` may only be entered by one thread at a time.
2. **`emit_progress` is an unlocked read-modify-write of `meta.json`.** Only the parent emits, holding a lock across the counter bump and the emit. Each completed region moves the bar within 64–82.
3. **Thread exceptions do not reach the parent.** Each worker's exception is captured and re-raised on the parent after the join, with `ScanCancelled` taking priority over any partial result.
4. **Provider logs collide.** `OutputManager.get_ollama_log_path` builds a second-resolution filename; the worker's thread name (its region key) disambiguates it.

Fan-out is unlimited by design: all regions launch together, up to `MAX_REGIONS`. Combined with the job manager's two concurrent scans, that multiplies burst LLM load; per-provider concurrency is capped by `max_concurrent_requests` (see [AI providers](AI-Providers.md#concurrency-and-throttling)).

Duplicate findings are merged on `(title, file, line)`, first occurrence winning, with the region recorded on the survivor. Transcripts are stitched with a `===== REGION: <key> =====` header each.

## 10. Resumable scans

`web/checkpoint.py` makes a scan resumable after Ctrl+C, a crash or a pause. Layout inside the scan folder:

```
checkpoint/progress.json        stage marker + cheap-to-lose facts
checkpoint/agent-<region>.json  one file per region worker
```

Stages, in order: `decompiled`, `sast_done`, `agents_done`. A checkpoint at stage *S* means every stage up to and including *S* finished and its output is recorded.

One file per region means no shared writer, so region workers checkpoint concurrently with no coordination. Region keys are stable across runs because `partition_graph` is deterministic, so a checkpoint file matches its region by key. A region that already reported is skipped entirely on resume.

Everything degrades to "start over": a missing, unreadable or malformed checkpoint just runs the scan from the top. Nothing in the module may raise into a scan.

See [Getting started](Getting-Started.md#pausing-and-resuming) for the UI and [HTTP API](HTTP-API.md#post-apiscansscan_idpause) for the endpoints.

## 11. Skills

Markdown files in [`lu77U_MobileSec/skills/`](../lu77U_MobileSec/skills/) are appended to the agent's system prompt.

**Core skill**, always loaded, keyed by profile (`skills_loader.CORE_SKILLS`):

| Profile | Core skill |
|---|---|
| `java_kotlin` | `java_kotlin_security` |
| `flutter` | `flutter_dart_security` |
| `react_native` | `react_native_security` |
| `cordova` | `cordova_hybrid_security` |
| `xamarin` | `xamarin_dotnet_security` |

**Planned up front** (`_planned_skills`): `_ALWAYS_LOADED = ("vulnerability_classes", "finding_quality")` comes first, ahead of the region's own surface skills (from `guidance_for_families`, keyed on its sink families), so the assembled skill text is `[core, vulnerability_classes, finding_quality, <surface skills>]` for every region of a scan, not `[core, <surface skills>, vulnerability_classes, finding_quality]`. Deciding up front keeps the system prompt stable across turns, which is what makes provider-side prompt caching possible; putting the always-loaded pair right after `core` makes that stable span a shared PREFIX across regions too, since two regions' differing surface skills then sit after it rather than between it and `core`.

**Contextual** (`_contextual_skills`), added as the agent works and sticky once loaded:

| Trigger | Adds |
|---|---|
| Manifest path or keyword | `manifest_review`, `android_analysis` |
| `exported`, `intent-filter`, `provider`, `receiver`, `getintent`, deep link, scheme, `addJavascriptInterface`, `pendingintent`, `rawquery`, `execsql` | `vulnerability_classes`, `chain_building` |
| `buildconfig`, `sdk`, `gradle`, `google-services`, `firebase`, `flipper`, `stetho` | `sdk_analysis` |
| `dexclassloader`, `class.forName`, `getdeclaredmethod`, `obfuscat`, `proguard`, `decrypt`, `smali`, or a path of one/two-letter segments | `reading_obfuscated_code` |
| `\b(ssl\|tls\|trust\|https?\|cert\|hostname\|network\|socket\|pinning)\b` (word boundary; plain substring fired inside `clasSSLoader`) | `network_security` |
| `inspect_native`, `.so`, `jni`, `native` | `offensive_android`, `native_library_analysis` |
| `jiagu`, `stubapp`, `dexhelper`, `secneo`, `nesec`, `stubshell`, `libshell`, `apkwrapper`, `packer`, `loadlibrary`, `attachbasecontext` | `packed_app_triage` |
| `cipher`, `secretkeyspec`, `messagedigest`, `mac`, `frida`, `hook`, `sharedpreferences`, `okhttp` | `frida_hook_recipes` |
| `objection`, `sslpinning`, `keystore`, `sqlite`, `shared_preferences`, `root detection`, `rootbeer`, `isrooted`, `run-as`, `keygenparameterspec` | `objection_runtime_toolkit` |
| `dart`, `ffi`, `pubspec`, `platform channel`, `methodchannel`, `.asm` | `flutter_dart_security` |
| `hermes`, `bundle`, `asyncstorage`, `webview`, `requirenativecomponent`, `react-native` | `react_native_security` |
| `cordova`, `config.xml`, `inappbrowser`, `phonegap`, `www/`, `innerhtml`, `deviceready` | `cordova_hybrid_security` |
| `inspect_native`, `am start`/`broadcast`/`startservice`, `content://`, `adb`, `reachab`, `exploitab`, `proof`, `osv`, `sbom`, `cyclonedx`, `purl`, `advisory`, `verified` | `evidence_discipline` |
| `inspect_native`, `objection`, `frida`, `mitmproxy`, `burp`, `repackag`, `apktool`, `logcat`, `sslpinning`, `authoriz`, `in scope`/`in-scope`, `out of scope`/`out-of-scope` | `authorized_dynamic_testing` |
| `exported`, `md5`, `sha1`/`sha-1`, `getinstance`, `addjavascriptinterface`, `javascriptinterface`, `dexclassloader`, `class.forname`, `buildconfig`, `allowbackup`, `usescleartext`, `granturipermissions`, `placeholder`, `client_id`/`client id`, `api_key`/`apikey`, `false positive` | `false_positive_patterns` |
| `getintent`, `getstringextra`, `getparcelableextra`, `getserializableextra`, `getdata`, `getqueryparameter`, `rawquery`, `execsql`, `loadurl`, `loaddata`, `evaluatejavascript`, `runtime.exec`, `processbuilder`, `startactivity`, `readobject`, `taint`, `source to/-sink`, `dataflow`/`data flow` | `taint_source_to_sink` |

Twenty-two skills ship. `tests/test_skills.py` asserts every bundled skill is reachable by at least one route, that every referenced name resolves to a real file, and that none carries third-party attribution. Reachability is gathered from `CORE_SKILLS`, the surface tuples, and the bare string literals in `agent_loop.py` — so a skill added to the directory without a route is an orphan and fails that test.

`vulnerability_classes` defines the catalogue codes findings carry in `vuln_class`. Prefixes are OWASP MASVS control groups: `PLATFORM-01`…`08`, `STORAGE-01`…`04`, `NETWORK-01`…`04`, `CRYPTO`, `SECRET`, `CODE`, `SUPPLY`, `AUTH`, `BUILD`, `BACKEND`. [`validation/taxonomy.py`](../lu77U_MobileSec/validation/taxonomy.py) is the single source of truth for a class's label, standalone-reportability and required proof, and the schema description the model receives is generated from it.

Two splits are load-bearing: `NETWORK-01` (TLS validation disabled, standalone High) is separate from `NETWORK-03` (no pinning, defence in depth); and the `BUILD` group exists so build configuration is never tagged as a vulnerability class, which is what stopped `minSdkVersion 14` being proposed as half of a deep-link chain.

Users can add or shadow skills through Settings; see [Configuration](Configuration.md#skills).

## 12. Code context enrichment

Before the artifact tree is deleted, `BaseAnalyzer.enrich_vulnerabilities()` attaches real source to each finding:

1. Resolve `file` via `resolve_source_path`.
2. Take `line_number` / `line_end`. With no usable line, locate the reported `code_snippet` by its most specific line, skipping bare braces.
3. Build a window of 4 lines either side; store raw lines, per-line Pygments HTML, and the exact vulnerable span as `code_snippet`.

The model is never asked to echo code back. Pygments picks the lexer from the extension, so Dart, JS/TS and C# highlight correctly with no extra code. A finding whose file cannot be resolved keeps its other fields and has no `code_context`.

## 13. Analyzer result shape

Every `analyze()` returns the keys `AnalysisService` reads:

| Key | Meaning |
|---|---|
| `success` | Decompilation/extraction and analysis completed |
| `vulnerabilities` | Findings, enriched with code context |
| `analysis_time`, `files_analyzed` | Report statistics |
| `jadx_output_dir`, `source_root` | Same value, two keys. The artifact root, kept on disk when phase 2 follows (`defer_cleanup`) |
| `static_transcript` | Full investigation transcript, passed to phase 2 when agent memory is on |
| `code_graph` | Reused by phase 2 for per-finding structure hints |
| `agent_coverage` | What the AI phase examined and why it stopped |
| `error` | Present (with `success: False`) on failure |

## 14. Java/Kotlin

`JavaKotlinAnalyzer` ([`analyzers/java_kotlin_analyzer.py`](../lu77U_MobileSec/analyzers/java_kotlin_analyzer.py)).

### Decompilation

```
jadx --output-dir <scan folder>/<apk stem>_jadx_output_<timestamp> \
     --no-imports --show-bad-code <apk>
```

`--show-bad-code` keeps partially-decompiled methods as comments instead of dropping them. A non-zero exit is tolerated when the output directory exists and is non-empty. Error count is parsed from stdout (`ERROR - <n>`). The tree has `sources/` (Java) and `resources/` (manifest, res, assets, native libs).

androguard analysis is **prefetched on a background thread** while JADX runs, so the code-graph build does not pay for it serially. The join is normally instant.

### Class map

Built with androguard for classes ownership decided are the app's own.

| Field | Source |
|---|---|
| `role` | Manifest: `exported-activity`/`-provider`/`-service`/`-receiver`, or the unexported equivalent |
| `intent_actions` | Intent filter actions, minus `MAIN` |
| `extends` | Superclass of the outer class |
| `methods` | Up to 12 method names, excluding constructors |
| `signals` | Sink families matched against outgoing calls |
| `strings` | Up to 6 `const-string` literals matching a secret or URL pattern, truncated to 60 chars |
| `refs` | Up to 8 other app classes this class calls |

Sink families: `sql` (`execSQL`, `rawQuery`, `SQLiteDatabase;->query`), `prefs`, `logging` (`Landroid/util/Log;`), `crypto` (`Cipher`, `MessageDigest`, `SecretKeySpec`), `webview` (`loadUrl`, `addJavascriptInterface`, `setJavaScriptEnabled`), `runtime` (`Runtime;->exec`, `ProcessBuilder`), `storage` (`getExternalStorage`, `openFileOutput`, `MODE_WORLD`), `uri` (`getLastPathSegment`, `getQueryParameter`), `native` (`System;->loadLibrary`), `ipc` (`getStringExtra`, `getParcelableExtra`), `display` (`TextView;->setText`).

A class loading a native library gets role `native-bridge` (unless already exported); its callers gain a `native-call` signal. Native `.so` files are listed separately, deduplicated by filename across ABI directories. Any failure returns `None` and the agent falls back to the flat file tree.

`_flag_js_bridges` scans the JADX `sources/` tree (bounded to 60 000 files) for `@JavascriptInterface` annotations, which androguard does not surface per method, and adds a `js_bridge` signal listing the exposed method names. That makes the bridge class flagged, so coverage tracking requires it be read. The bridge *implementation* is the data-exposure surface, distinct from the `addJavascriptInterface` call site the `webview` sink already flags.

### Legacy full-dump fallback

If the agent loop cannot run, `analyze_files_for_vulnerabilities()` builds one prompt containing the manifest, filtered `strings.xml`, app layouts, backup and data-extraction rules, and every app Java file, then asks for a JSON array in a single call. File selection skips `R.java`, framework packages, and files under 500 characters with no `class` declaration. Java/Kotlin only.

## 15. Flutter

`FlutterAnalyzer` ([`analyzers/flutter_analyzer.py`](../lu77U_MobileSec/analyzers/flutter_analyzer.py)) targets the Dart AOT binary.

1. `extract_native_libs()` ([`decompiler/apk_payload.py`](../lu77U_MobileSec/decompiler/apk_payload.py)) pulls `lib/arm64-v8a/*.so` with `zipfile`, since Blutter is arm64-v8a only. No arm64-v8a libs fails here with a specific reason.
2. Check `libapp.so` is present.
3. `run_blutter()` ([`decompiler/blutter_runner.py`](../lu77U_MobileSec/decompiler/blutter_runner.py)) runs `python3 blutter.py <lib dir> <out dir>`. First run against an unseen Dart version compiles the SDK; the timeout is 30 minutes and the progress message says so. Success is judged by artifacts (`pp.txt`, or a non-empty `asm/`), not the return code.

Output: `asm/*` (per-file disassembly), `pp.txt` (object pool including string literals), `objs.txt`, `blutter_frida.js` (unused).

`build_flutter_graph()` ([`analyzers/flutter/graph.py`](../lu77U_MobileSec/analyzers/flutter/graph.py)) builds one node per file under `asm/`, at file granularity, since Blutter's per-symbol header format has no published spec. `role` is `entry-point` (filename contains "main"), `native-bridge` (`dart:ffi`/`DynamicLibrary`), else `app-class`.

Dart sinks: `network` (`HttpClient`, `package:http`, `Dio(`), `tls` (`badCertificateCallback`, `HttpOverrides`), `storage` (`SharedPreferences`, `sqflite`, `Hive.`), `secure_storage` (`flutter_secure_storage`), `crypto` (`pointycastle`, `package:encrypt`), `webview` (`webview_flutter`, `loadUrl`), `platform_channel` (`MethodChannel`, `EventChannel`), `ffi`, `logging` (`print(`, `debugPrint(`).

Secrets from `pp.txt` are attached to a synthetic `ObjectPool` node rather than guessed onto a class. Nothing recoverable → `None` → flat file tree.

## 16. React Native

`ReactNativeAnalyzer` ([`analyzers/react_native_analyzer.py`](../lu77U_MobileSec/analyzers/react_native_analyzer.py)) targets the JS bundle.

1. `find_js_bundle()` looks for `assets/index.android.bundle`, else any `assets/*.bundle`.
2. `is_hermes()` checks the first 4 bytes against the Hermes magic (`C6 1F BC 03`).
3. Hermes → `decompile_hbc()` ([`decompiler/hermes_runner.py`](../lu77U_MobileSec/decompiler/hermes_runner.py)): `hermes-decomp decompile <bundle> -o <out>/bundle.js`. Optional `modules`/`secrets` subcommands run afterwards if the installed build supports them.
4. Plain JS → `decompile_js_bundle()` ([`decompiler/rn_bundle_decompiler.py`](../lu77U_MobileSec/decompiler/rn_bundle_decompiler.py)): `react-native-decompiler -i <bundle> -o <out> --noEslint`.

Neither tool handles the other's input, which is why both exist and the route is chosen by sniffing. A `package-metadata.json` recording the bundle member path and detected format is written as the profile's orientation file.

`build_rn_graph()` ([`analyzers/react_native/graph.py`](../lu77U_MobileSec/analyzers/react_native/graph.py)) handles two shapes:

- **Module directory**: one node per `.js`/`.jsx`/`.ts`/`.tsx`, `cls` from the filename, `refs` from `require(...)`, `role` `entry-module` when the file calls `AppRegistry.registerComponent`. `node_modules/` filtered.
- **Single file** (`bundle.js`): each recognized `function <name>(` header is split into a real file under `functions/`, so `read_file`, `search_code` and enrichment all work unmodified. No recognizable headers → one node for the whole file.

JS sinks: `network` (`fetch(`, `XMLHttpRequest`, `axios.`), `storage` (`AsyncStorage`, `react-native-fs`, `MMKV`), `secure_storage` (`react-native-keychain`, `EncryptedStorage`), `webview` (`WebView`, `injectedJavaScript`, `onMessage`), `eval` (`eval(`, `new Function(`), `crypto` (`crypto-js`, `CryptoJS`), `deeplink` (`Linking.getInitialURL`, `Linking.openURL`), `logging` (`console.log`).

## 17. Cordova

`CordovaAnalyzer` ([`analyzers/cordova_analyzer.py`](../lu77U_MobileSec/analyzers/cordova_analyzer.py)). Nothing to decompile: the app ships plain HTML/JS/CSS under `assets/www/`. No external tool; `preflight()` is always ready.

`extract_cordova_www()` unzips every `assets/www/**` member preserving the tree below `assets/www/`, and pulls `config.xml` (from `res/xml/config.xml`, else root) to the root. Directory entries are skipped; any member escaping the destination (zip-slip) is refused. No `assets/www/` → the analyzer reports the APK isn't a Cordova app.

`build_cordova_graph()` ([`analyzers/cordova/graph.py`](../lu77U_MobileSec/analyzers/cordova/graph.py)) builds one node per `.js`/`.html`/`.htm`. `role`: `entry-page` (HTML with `deviceready`/`cordova.js`), `page` (other HTML), `app-script` (JS). `refs` from `<script src>` and `require(...)`. The Cordova runtime and common vendored libraries are noise; the app's own `plugins/`, its native-bridge surface, is kept.

Sinks: `dom_xss` (`innerHTML`, `document.write`, `.html(`, `insertAdjacentHTML`), `eval`, `network` (`XMLHttpRequest`, `fetch(`, `$.ajax`), `cordova_exec`, `inappbrowser` (`InAppBrowser`, `window.open(`), `file` (`requestFileSystem`, `resolveLocalFileSystemURL`, `FileTransfer`), `storage` (`localStorage`, `openDatabase(`, `sqlitePlugin`), `webintent`, `geolocation`, `crypto` (`CryptoJS`), `deeplink` (`handleOpenURL`), `logging`.

`config.xml` defines the trust boundary: the whitelist (`<access origin>`, `<allow-navigation>`), the CSP and the plugin list. The `cordova_hybrid_security` skill directs the agent to read it first.

The prebuilt [DVHMA](https://github.com/logicalhacking/DVHMA) APKs under `etc/vulnerable-apps/` are the Cordova test fixtures (`tests/test_cordova_dvhma.py`, skipped when absent).

## 18. Xamarin / .NET MAUI

`XamarinAnalyzer` ([`analyzers/xamarin_analyzer.py`](../lu77U_MobileSec/analyzers/xamarin_analyzer.py)). The DEX is a launcher plus Mono bindings; the app is .NET assemblies inside the APK. `preflight()` is always ready, because recovery is pure Python. An optional decompiler changes the scan's *quality*, not its existence.

### Assembly recovery

`extract_xamarin_assemblies()` ([`decompiler/xamarin_extractor.py`](../lu77U_MobileSec/decompiler/xamarin_extractor.py)) handles three container formats:

| Format | Shape | Where |
|---|---|---|
| Plain PE | `.dll` stored as-is | `assemblies/`, `assets/assemblies/`, `unknown/assemblies/` |
| `XALZ` | Per-DLL LZ4 behind a 12-byte header (magic, index, uncompressed size) | Same; Xamarin.Android 9.4+ with compression on |
| `XABA` | One AssemblyStore blob with an offset index | `assemblies.blob`; in MAUI 9, `lib/<abi>/libassemblies.*.blob.so` |

Detection is by **magic bytes, not filename**. Stores get renamed, and a MAUI blob carries a `.so` extension while being no such thing. The `XABA` magic reads as `BAAX` on disk (little-endian `0x41424158`), so a naive `startswith(b"XABA")` finds nothing.

LZ4 block format has no stdlib decoder, so `_lz4_block_decompress` implements it. Matches may overlap the write cursor, which is how LZ4 encodes runs, so a match is copied byte by byte; slicing produces silently wrong output.

The AssemblyStore index layout varies by Xamarin version. `_try_descriptors` tries several descriptor sizes and accepts a layout only when every entry points inside the blob with a plausible length. A wrong guess is rejected rather than producing garbage.

### Two levels of fidelity

`write_string_sidecars()` writes a `<Assembly>.dll.txt` of printable strings beside every recovered `.dll`, in ASCII **and UTF-16LE**, since .NET stores user strings as UTF-16LE. That is what makes the scan work without a decompiler: agent tools read text, a `.dll` is binary, and Xamarin builds ship largely unobfuscated, so the string table holds endpoint URLs, connection strings and keys.

With `xamarin_decompiler_path` set (or `ilspycmd` on `PATH`), `decompile_assemblies()` ([`decompiler/ilspy_runner.py`](../lu77U_MobileSec/decompiler/ilspy_runner.py)) additionally decompiles the app's own assemblies to C#. Framework assemblies are skipped.

An `assemblies.txt` inventory separating app from framework assemblies is written either way, and is the profile's orientation file.

### Code graph

`build_xamarin_graph()` ([`analyzers/xamarin/graph.py`](../lu77U_MobileSec/analyzers/xamarin/graph.py)) maps decompiled C# only. With string sidecars alone there is no structure to graph, so it returns `None` and the agent works from the flat file tree.

`role` comes from C# attributes: `[Activity]`, `[Service]`, `[BroadcastReceiver]`, `[ContentProvider]`, with `Exported = true` or an `[IntentFilter]` making it `exported-*`.

.NET sinks: `tls` (`ServerCertificateValidationCallback`, `DangerousAcceptAnyServerCertificateValidator`), `network` (`HttpClient`, `WebClient`), `webview` (`Xamarin.Forms.WebView`, `AddJavascriptInterface`, `BlazorWebView`), `sql` (`SqliteCommand`, `CommandText`), `prefs` (`Preferences.Set`, `Application.Current.Properties`; note that `SecureStorage` is the Keystore-backed one and the others are not), `storage`, `crypto` (`TripleDES`, `CipherMode.ECB`, `Rfc2898DeriveBytes`), `serialization` (`BinaryFormatter`, `TypeNameHandling`), `ipc`, `native` (`DllImport`), `logging`, `reflection`.

`ServerCertificateValidationCallback` returning `true` disables TLS verification for every request the app makes.

### Verification status

No real Xamarin APK was available while this was written. Every parse path is bounds-checked and returns rather than raising, and the container formats are exercised against synthetic fixtures in `tests/test_xamarin.py`, including an LZ4 round-trip with an overlapping match. Treat the AssemblyStore path as unverified against a production build.
