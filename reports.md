# Reports and data model

## Two JSON files per scan

`meta.json` is scan bookkeeping. `result.json` is the analysis result that the UI renders and every report is built from.

### meta.json

```json
{
  "id": "9f2c1a7b4d0e",
  "dir": "/Users/you/Documents/lu77U-MobileSec/lu77U-MobileSec-DIVA-20260813_101500",
  "kind": "static",
  "filename": "DIVA.apk",
  "status": "completed",
  "created_at": "2026-08-13T10:15:00+00:00",
  "started_at": "2026-08-13T10:15:01+00:00",
  "finished_at": "2026-08-13T10:22:47+00:00",
  "duration": 466.2,
  "progress": 100,
  "phase": "done",
  "error": null,
  "summary": {
    "primary_framework": "Java",
    "total_vulnerabilities": 19,
    "critical": 3, "high": 7, "medium": 6, "low": 3,
    "security_score": 0.0,
    "package_name": "jakhar.aseem.diva",
    "app_name": "Diva",
    "analysis_supported": true
  },
  "reports": {"json": true, "html": true, "pdf": true}
}
```

`status` is one of `queued`, `running`, `completed`, `failed`, `cancelled`. On failure, `error` holds a reference message of the form `Scan failed (ref: 1a2b3c4d)`; the exception and traceback are in the server log under the same reference.

### result.json

```json
{
  "metadata":            {"tool", "version", "timestamp", "target", "analysis_date"},
  "framework_detection": {"detected", "primary_framework", "confidence",
                          "confidence_level", "frameworks": [...]},
  "application_info":    {"package_name", "app_name", "version_name", "version_code",
                          "min_sdk", "target_sdk", "file_size", "file_size_mb",
                          "permissions", "activities", "services", "receivers", "providers"},
  "vulnerability_analysis": {"analyzed", "total_vulnerabilities",
                             "by_severity": {"critical": 3, "high": 7, ...},
                             "vulnerabilities": {"critical": [...], "high": [...], ...}},
  "analyzer_details":    {"framework", "analysis_time", "files_analyzed",
                          "decompilation_status", "error"},
  "summary":             {"framework_detected", "vulnerability_scan_complete",
                          "total_vulnerabilities", "critical_count", "high_count",
                          "medium_count", "low_count", "security_score"},
  "analysis":            {"supported", "success", "files_analyzed", "analysis_time",
                          "framework", "decompilation_status", "unsupported_framework", "error"},
  "dynamic_session":     {"device", "package", "install", "frida",
                          "total_count", "verified_count", "attempted",
                          "environment": {"env_checks", "actions", "runtime_findings"}},
  "reports":             {"json": true, "html": true, "pdf": true}
}
```

`vulnerability_analysis.by_severity` holds counts; `vulnerability_analysis.vulnerabilities` holds the findings themselves, bucketed by the same keys.

`reports` records which formats a scan will serve. JSON and HTML are always true, because both are rendered on demand rather than written at scan time; `pdf` follows the `pdf_generation` setting as it stood when the scan finished.

`dynamic_session.environment` carries the on-device session: the environment checks, the UI actions taken, and any runtime findings. Those findings are also merged into `vulnerability_analysis`, so they count toward the totals and the score.

If the engine's JSON export fails for any reason, `build_result` back-fills `framework_detection`, `application_info`, `vulnerability_analysis` and `summary` from the in-memory detection result, so the UI always has the blocks it expects.

### A finding

```json
{
  "title": "SQL injection in NotesProvider",
  "severity": "High",
  "cvss_vector": "AV:L/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:N",
  "cvss_score": 8.4,
  "description": "...",
  "file": "sources/jakhar/aseem/diva/NotesProvider.java",
  "location": "",
  "line": 76, "line_start": 76, "line_end": 80,
  "impact": "...",
  "exploitation": "...",
  "recommendation": "...",
  "cwe": "CWE-89",
  "owasp_mobile": "M4: Insufficient Input/Output Validation",
  "code_snippet": "...the exact vulnerable lines...",
  "code_context": {
    "start_line": 72, "end_line": 84,
    "highlight_start": 76, "highlight_end": 80,
    "lines": ["...", "..."],
    "lines_html": ["<span class=...>", "..."]
  },
  "dynamic_verification": {"status": "verified", "evidence": "..."}
}
```

`code_context` is filled from disk after analysis, with 4 lines of real source on each side of the cited span and per-line Pygments HTML so the UI and the HTML report can colorize without running a highlighter. `dynamic_verification` is present only for findings that phase 2 selected; its absence means "not applicable", not "unproven".

## Severity and scoring

Severity is derived, not taken at face value.

1. The model is asked for a CVSS v3.1 base vector, and told that severity is computed from it.
2. `ResponseParser.normalize_vulnerability` normalizes any severity word it was given as a fallback.
3. If a `cvss_vector` is present and parses, `utils/cvss.py` computes the base score using FIRST's published formula, including the specified round-up-to-one-decimal function, and the severity band replaces whatever word the model chose. Both `cvss_score` and the derived severity are stored.
4. An invalid vector is dropped and the word-based severity stands.

The parser tolerates the optional `CVSS:3.1/` prefix, out-of-order metrics, and appended temporal or environmental metrics, which are ignored since only the base score is computed.

Severity bands follow FIRST: 0.0 Informational, 0.1 to 3.9 Low, 4.0 to 6.9 Medium, 7.0 to 8.9 High, 9.0 to 10.0 Critical.

### Security score

```
score = 100 - 20*critical - 10*high - 5*medium - 2*low - 0.5*info, clamped to [0, 100]
```

It is a blunt aggregate, not a risk model. A handful of critical findings floors it at 0, so treat it as a coarse comparison between scans of the same app rather than an absolute rating. A scan where analysis did not run scores 0.0.

## Report generation

All three formats come from the stored `result.json` at request time.

| Format | Path |
|---|---|
| JSON | The stored result, re-serialized |
| HTML | `render_report_html()` feeds `ComprehensiveHTMLBuilder` |
| PDF | The same HTML, converted by WeasyPrint or headless Edge. Returns 400 when `pdf_generation` is off |

`report_renderer.py` bridges the two shapes. The HTML builder was written against the live `DetectionResult` objects, so the renderer wraps the stored JSON in small shims (`_DetectionResultShim`, `_BasicInfoShim`, `_FrameworkResultsShim`) that expose the same attributes, and flattens the severity-bucketed findings back into one list. One builder therefore produces both the scan-time and the on-demand report, with no second implementation to keep in sync.

The HTML report contains: header with counts and score, an unsupported-framework notice where relevant, statistics, a findings index grouped by title, per-finding detail with the highlighted code table, CWE links, dynamic verification badges, app info, components, framework confidence, and analysis details.

### PDF backends

| Host | Backend | Failure mode |
|---|---|---|
| macOS, Linux | WeasyPrint | Missing Pango and friends; `/report/pdf` returns 500 and the log names the import error |
| Windows | Headless Microsoft Edge | `msedge.exe` not found under Program Files or on `PATH` |

The Windows path exists because WeasyPrint's native dependencies are awkward to install there, while Edge ships with the OS.

JSON and HTML never touch either backend, so a machine without PDF support still gets complete reports.
