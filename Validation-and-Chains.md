# Validation and chains

Between phase 1 producing findings and the report being written, every finding is deduplicated, graded, and joined into exploit chains where one exists. All of it runs in `AnalysisService._grade_findings`, after the static and dynamic phases and before the JSON export.

Order: **dedupe → gates → model review → cross-reference → chain build → chains graded → re-sort**. The first three happen inside `validate_findings`. Validation runs first so the gates have marked `chain_eligible`; a confirmed chain then writes back into its components' gate results.

The whole stage is best-effort. A grading failure leaves the findings exactly as the analyzers produced them.

## Nothing is ever deleted

A finding that fails a gate is **downgraded, labelled with the reason, and excluded from the security score**. It still appears in the report, near the bottom.

The audience owns the app. `allowBackup=true` is a legitimate thing for them to know about their own build even though no attacker can use it against their users. Losing a true statement about the app is a worse failure than showing one at the wrong severity.

## Verdicts

| Verdict | Effect |
|---|---|
| `PASS` | Unchanged |
| `DOWNGRADE` | Severity lowered one rung (or to the reviewer's proposal, if lower), reason recorded |
| `CHAIN_REQUIRED` | Forced to Informational. Real, but only matters combined with another finding |
| `FALSE_POSITIVE` | Forced to Informational. A rule matched, the code does not support the claim |
| `INFORMATIONAL` | Forced to Informational. Worth knowing, not a vulnerability |

There is no `KILL`. Verdicts are ordered weakest to strongest and the worst one a finding collects wins, so a weak-class finding reported at LOW confidence lands on `CHAIN_REQUIRED`, not `DOWNGRADE`, and carries both reasons.

`FALSE_POSITIVE` is kept, not deleted, so the tool's mistakes stay auditable.

Every finding gains a `gate_result`:

```json
{
  "verdict": "CHAIN_REQUIRED",
  "reasons": ["Backup-extractable app data. Backup is a documented platform feature, and the default below targetSdk 31. What matters is what would be in the backup: name a credential in app storage and this becomes a real extraction path."],
  "warnings": ["Confirm the app's targetSdkVersion before treating this as exploitable."],
  "original_severity": "Medium",
  "final_severity": "Informational",
  "chain_eligible": true,
  "weak_class_rule": "WEAK-02",
  "mechanically_refuted": false,
  "needs_recitation": false
}
```

`original_severity` is kept so a demoted finding reads as a deliberate judgement rather than the tool under-rating the issue.

## Deduplication

[`validation/dedupe.py`](../lu77U_MobileSec/validation/dedupe.py) runs first inside `validate_findings`, before any gate. Grading a defect twice wastes a review slot on each copy and lands both in the report at different severities, which reads as two problems and makes the score count one defect twice.

Exact `(title, file, line)` matching is not enough. The same defect arrives worded twice, one line apart, or seen once from the manifest and once from the class (different files, so no path-based key can ever join them).

Findings are grouped by **vulnerability class + subject**, where the subject is the component name mined from the title, description and filename rather than the path. `infer_vuln_class` takes an explicit code from the model when it is one of ours, else infers from wording, most specific hint first (`SQL injection` beats `content provider`).

Findings with no inferable class are never grouped, because guessing that two unclassifiable findings are the same defect deletes a real second issue.

The survivor keeps the highest severity of the group and records what corroborated it. Two findings agreeing is evidence, not noise.

Immediately after dedupe, `validate_findings` backfills two fields once, so gates, the chain builder and the report all see the same values: a missing `vuln_class` from `infer_vuln_class`, and a missing `cvss_score` from an existing vector (never overwriting a score the agent path already computed).

## Mechanical gates

[`validation/gates.py`](../lu77U_MobileSec/validation/gates.py) runs first. Every check either matches a rule table or reads a field; nothing here interprets prose. `apply_gates` runs them in this order:

| # | Gate | Effect |
|---|---|---|
| 1 | `classify_weak` | Weak-class table → `CHAIN_REQUIRED` (chain-eligible) or `INFORMATIONAL` |
| 2 | `check_decompiler_noise` | Cited evidence is a JADX diagnostic (`/* JADX ERROR:`, a stack frame) → `FALSE_POSITIVE` |
| 3 | `check_claim_evidence` | Title names a construct from the claim table that its own cited code does not contain → `FALSE_POSITIVE` |
| 4 | `check_api_claim` | Title names API methods, all of them absent from the cited code → `FALSE_POSITIVE` |
| 5 | `check_source_resolution` | `source_unresolved`: the cited basename collides and nothing disambiguates it → `DOWNGRADE` |
| 6 | `check_confidence` | `LOW` always downgrades; `MEDIUM` downgrades only when nothing backs it |
| 7 | `check_evidence` | Neither a file nor a code excerpt cited → `DOWNGRADE` |
| 8 | `check_evidence_depth` | Caps by how much the region behind the finding actually read |
| 9 | `check_citation_target` | Cited line is a `package`/`import` statement or a bare type declaration → `DOWNGRADE`, cap Low, flag `needs_recitation` |
| 10 | `check_sql_provenance` | Concatenated operand resolves to a constant or a catalogue name → cap Informational |
| 11 | `check_webview_mitigations` | Hardening calls near the cited line lower the ceiling a rung each |
| 12 | `check_vendor_code` | Finding sits in a bundled third-party SDK → cap Medium |
| 13 | `check_public_identifier` | Firebase app id, native OAuth client id and similar → cap Informational, backfill `SECRET-03` (or `BACKEND-01` for a Firebase database URL) |
| 14 | `check_platform_context` | Adds warnings, never a downgrade |

Gates 1–7 set the verdict; 8–13 are severity **caps** that leave the verdict alone. `mechanically_refuted` marks a `FALSE_POSITIVE` reached with no model call.

### The catalogue

[`validation/taxonomy.py`](../lu77U_MobileSec/validation/taxonomy.py) is the single source of truth for vulnerability classes: code, label, MASVS group, whether it is reportable standalone, and what a finding of that class must prove. The model's schema description and the `vulnerability_classes` skill both derive from it.

Prefixes are OWASP MASVS control groups: `PLATFORM`, `STORAGE`, `NETWORK`, `CRYPTO`, `SECRET`, `CODE`, `SUPPLY`, `AUTH`, `BUILD`, `BACKEND` — the last used by `check_public_identifier` (gate 13 above) for a Firebase database URL.

Two splits are load-bearing:

- `NETWORK-01` (TLS validation disabled by a trust-all `TrustManager`, a standalone High) is separate from `NETWORK-03` (no pinning, defence in depth).
- The `BUILD` group exists so build configuration is never tagged as a vulnerability class. Folding those notes into `PLATFORM` once let `minSdkVersion 14` be proposed as the WebView half of a deep-link chain.

### Weak classes

[`validation/weak_classes.py`](../lu77U_MobileSec/validation/weak_classes.py) holds twelve rules, each describing something true about the app that is not a vulnerability standing alone:

| Rule | Class | Chain-eligible |
|---|---|---|
| WEAK-01 | No certificate pinning | Yes |
| WEAK-02 | Backup-extractable app data | Yes |
| WEAK-03 | Debuggable release build | No |
| WEAK-04 | Missing anti-tamper control | No |
| WEAK-05 | Cleartext permitted by configuration | Yes |
| WEAK-06 | Missing binary hardening flags | No |
| WEAK-07 | Certificate shipped inside the app | No |
| WEAK-08 | Third-party data collection | No |
| WEAK-09 | Clipboard access | Yes |
| WEAK-10 | Code not obfuscated | No |
| WEAK-11 | Legacy platform behaviour from SDK levels | Yes |
| WEAK-12 | Permissions requested | Yes |

Chain-eligible rules become `CHAIN_REQUIRED`; the rest become `INFORMATIONAL`. Backup enabled alone is a note; backup enabled plus a session token in SharedPreferences is account takeover.

Matching uses the catalogue code when the finding carries one of ours, and falls back to title wording otherwise. The **description is deliberately not searched**. Descriptions mention other classes in passing ("unlike the backup setting, this one is exploitable") and matching those would demote real findings.

### Claim terms

[`validation/claim_terms.py`](../lu77U_MobileSec/validation/claim_terms.py) backs gates 3 and 4. A title is a claim about a specific API or algorithm; whatever it names must physically appear in the cited source. When it does not, the claim is refutable with no model call.

Each `ClaimTerm` is two-sided:

| Field | Meaning |
|---|---|
| `triggers` | What a **title** must say for the finding to be gated at all. The opt-in |
| `aliases` | What the **code** must contain for the claim to stand. Deliberately wider |

Twenty-one terms ship: `aes`, `des`, `rsa`, `md5`, `sha1`, `ecb`, `rawquery`, `execsql`, `jsbridge`, `jsenabled`, `fileaccess`, `trustmanager`, `hostnameverifier`, `sslerror`, `exec`, `dexclassloader`, `pendingintent`, `sharedprefs`, `biometric`, `webviewload`, `logging`.

Single-token triggers match on a word boundary, so `aes` does not fire inside "phrases" and `des` does not fire inside "describes". Multi-word and punctuated triggers (`runtime.exec`, `js bridge`) match as substrings.

Abstract titles ("App requests 5 dangerous permissions", "No network security config declared") name no construct, so they never reach the gate.

The gate skips, in order: no salient term in the title; the finding is a chain (a chain's evidence lives on its components); the file could not be resolved; there is no code evidence at all (absence of evidence is `check_evidence`'s job, not a refutation).

### Evidence depth

`check_evidence_depth` grades a finding by how much the region behind it actually investigated. Scanner findings carry no `agent_origin` and are untouched.

| Condition | Effect |
|---|---|
| `agent_origin == "forced_report"`, fewer than 3 files read **and** fewer than 3 searches | `INFORMATIONAL`. Written up after the region stopped early, no evidence base |
| `cited_file_read is False` | Cap Medium. The AI never opened the file it cites |
| Fewer than 5 files read | Cap High. Too shallow to support a Critical |

The fields come from the fan-out: `region_key`, `region_files_read`, `region_searches`, `agent_origin`, `cited_file_read`.

### Platform context

Some Android claims depend on declared SDK levels: implicit export below targetSdk 31, `PendingIntent` mutability at 31, cleartext defaults at 28, user CA trust at 24. These produce **warnings, not downgrades**. Telling the reader what to check beats a downgrade based on a guess about a manifest the gate did not read.

## The model passes

[`validation/validator.py`](../lu77U_MobileSec/validation/validator.py) then reviews every finding, **including the ones the deterministic scanners produced**, in two separate passes.

### Verifying rule findings

A pattern matching in a file is evidence that a pattern matched. The WebView with `setJavaScriptEnabled(true)` may only load bundled local HTML; the concatenated SQL may only receive constants; the long base64 string may be a public certificate. Answering needs the code *around* the match.

Every finding whose `source` is `static-analyzer` or `semgrep` goes through a pass sent **real numbered source** around the cited line, taken from the enriched `code_context` with the matched line marked. One question: does this code actually do what the finding claims?

The prompt names the recurring false-positive shapes: a WebView that only loads bundled content, SQL from constants, a "secret" that is a public certificate or client identifier, a path behind a `BuildConfig.DEBUG` guard, a match inside bundled library code, a match on a comment or a similarly-named API, a call nothing reaches.

| Reviewer says | Effect |
|---|---|
| `CONFIRMED` | Kept, marked `rule_verified`, reason recorded. May lower severity, never raise it |
| `UNVERIFIED` | Downgraded one rung. The excerpt was too small to decide, so it stays as a lead |
| `FALSE_POSITIVE` | Demoted to Informational, labelled "reviewed against the source and not confirmed" |

Confirmation does not rescue a weak class: confirming `allowBackup` really is true does not make it a vulnerability.

Batches of ten, not twenty-five, because each carries real source.

### Reviewing agent findings

These came from something that had already read the code, so the question is whether they are worth their severity. The pass applies seven questions (exploitability on an unmodified device, reachability from an entry point, build relevance, novelty against documented platform behaviour, concrete attacker gain, proof, standalone value), plus four follow-ups on demonstrability, specificity, distinctness and actionability.

Each finding carries a `proof_expected` line from its class in the catalogue, so "does it prove what it claims" has a per-class answer.

### Constraints on both

- **They see the mechanical verdict.** Telling the reviewer a rule already fired stops it re-deriving a weaker answer.
- **They may only weaken a finding, never strengthen it.** A reviewer that can promote turns validation into a second, unanchored analysis pass.
- **Every batch is independent.** One failing request costs its own findings' review, not the pass and not the mechanical verdicts already recorded.

Without a provider, or when one errors, the mechanical gates still run and their verdicts stand.

## Cross-referencing

`annotate_related_findings` ([`validation/chains.py`](../lu77U_MobileSec/validation/chains.py)) runs before the model-backed chain builder, is deterministic, and cannot fail a scan. Two sources of relatedness:

1. **The chain table.** `find_candidate_chains` runs with no model; `build_chains` discards anything it cannot get confirmed, so without a provider the pairing was computed and thrown away.
2. **Same file.** Three findings on one WebView Activity are one component's problem and belong together in the reader's eye.

Deliberately not a chain finding, and carrying no severity: a cross-reference is the part that is safe to state unconfirmed.

## Chains

[`validation/chains.py`](../lu77U_MobileSec/validation/chains.py) combines findings that form one attack path.

Most of what a mobile scan finds is a step, not a bug. A deep link that accepts a URL is a step; a WebView with a JavaScript bridge is a step. Together they are remote code execution reachable from a link in a text message.

### Matching, then confirming

Matching is deterministic; confirmation is not.

A rule table pairs findings by vulnerability class, which is reliable and cheap. Whether component A can actually reach component B *in this app* is a question about the code, so one model call answers it with both findings in front of it. An unconfirmed pair is dropped, not reported as a maybe; `build_chains` without a provider returns nothing.

Matching falls back to keywords when a finding has no `vuln_class`, since the field is optional in the schema and models skip optional fields constantly.

### The table

Two priority chains are evaluated first:

- **CHAIN-01**: deep link → WebView → native bridge. The attacker's page runs in the WebView and calls every `@JavascriptInterface` method on the bound object, with the app's permissions and data.
- **CHAIN-02**: deep link → unfiltered router → authenticated WebView. Cookie and token theft, local file reads via `file://`, script execution via `javascript:` and `data:`. Routers commonly check `http://` and `https://` and forget the other three schemes.

Then CHAIN-03 to CHAIN-10: exported provider + SQL injection; exported component + unvalidated Intent data; `allowBackup` + stored credential; WebView file access + attacker-influenced URL; unprotected broadcast + token in the extras; mutable `PendingIntent` + implicit base Intent; weak TLS + credentials on that channel; weak crypto + locally extractable ciphertext.

The matcher is quadratic in findings, so candidates are priority-ordered and capped at 24 before the model sees them.

### The result

A confirmed chain is a finding of its own: a different vulnerability from either component, with its own severity, CVSS vector and fix. Its severity is the pattern's, never below its components'.

Components stay in the report and gain a `chained_into` back-reference. A component demoted with `CHAIN_REQUIRED` gets the confirming chain appended to its gate reasons.

Chains are then graded by `validate_findings` themselves, since a chain is a claim like any other.

```json
{
  "title": "Deep link reaches a WebView with a native JavaScript bridge",
  "severity": "Critical",
  "vuln_class": "CHAIN-01",
  "source": "chain-builder",
  "chain": {
    "id": "chain-001",
    "pattern": "CHAIN-01",
    "priority": true,
    "components": ["Exported activity accepts a deep link url parameter",
                   "Class exposes 142 @JavascriptInterface method(s) to WebView content"],
    "flow": ["Victim opens myapp://open?url=https://attacker.example/x",
             "WebViewActivity passes the url extra to loadUrl without host validation",
             "The attacker's page calls AndroidBridge.getSessionToken()"]
  }
}
```

## Security score coupling

Informational carries weight 0. Validation demotes gate-failed findings to Informational rather than deleting them, so any penalty there would let a downgraded note keep dragging the score, and the number would measure how verbose the model was.

[`utils/scoring.py`](../lu77U_MobileSec/utils/scoring.py) is now the single formula for every consumer (JSON exporter, HTML builder, web serializer). See [Reports](Reports.md#security-score).

## Where it surfaces

`vuln_class`, `gate_result`, `chain`, `chained_into`, `related_findings`, `source`, `surface` and `confidence` travel through three whitelists that each drop unlisted keys silently: `utils/response_parser.normalize_vulnerability`, `report_generator/json_exporter._build_vulnerability_data`, and `web/serializers`. A new finding field must be added to all three.

In the HTML report a chain renders its attack path as an ordered list under a red callout; a gate result renders as the quietest block on the card. A clean `PASS` with nothing to say renders nothing. The web UI mirrors both.

Findings are sorted worst-first after grading, so a downgraded note sinks and a chain lands above its own components.
