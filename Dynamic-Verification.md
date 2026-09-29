# Dynamic verification (phase 2)

Phase 2 does two things on the device, in order:

1. Finding verification. Each static finding is proven or not proven at runtime, and annotated with a verdict.
2. An on-device session. Environment checks (root, Frida, HTTPS interception, model vision) followed by a UI exploration loop, producing runtime findings that static analysis cannot establish.

## When it runs

Phase 2 starts when all of these hold:

- The framework is one that has an analyzer (Java/Kotlin, Flutter, React Native, Cordova, or Xamarin/.NET MAUI).
- Dynamic verification is enabled in Settings.
- At least one device is visible to `adb`. Emulators are preferred over physical devices.
- Static analysis succeeded.
- The package name was determined.

The two parts then apply independently:

| Part | Extra requirement | Skipped when |
|---|---|---|
| Finding verification | Phase 1's decompiled/extracted tree is still on disk and there is at least one finding | Reason recorded in `dynamic_session.reason` |
| On-device session | The app installs | Reason recorded in `dynamic_session.environment.reason` |

A scan with no static findings still runs the on-device session, since the environment checks and the UI loop do not depend on having something to verify.

Failures inside phase 2 are contained: each part records why it stopped, the other part's results survive, and phase 1's findings stand on their own. A broken device environment degrades the scan rather than failing it.

## Sequence

```mermaid
sequenceDiagram
    participant V as verifier
    participant P as AI provider
    participant D as device (adb/Frida)
    V->>P: triage: which findings need runtime proof?
    P-->>V: list of finding ids
    V->>D: install APK, check root, set up frida-server, launch app
    loop until every finding has a verdict or the budget runs out
        V->>P: context + transcript + verdicts so far + pending ids
        P-->>V: one action JSON
        V->>D: read_source / adb / frida
        D-->>V: observation (truncated to 4000 chars)
    end
    V->>V: merge verdicts into findings, stop frida-server
    V->>D: environment checks, then drive the UI
    D-->>V: env results, actions, runtime findings
```

## Triage

Running the device loop on a finding that the source already proves wastes tokens and device time. Before the loop, `_classify_needs_verification()` asks the model which findings need runtime proof.

The prompt states the split explicitly:

- Needs runtime proof: SQL injection, exported component and IPC or deep-link abuse, WebView JavaScript bridges, native and JNI memory-safety bugs, TLS and certificate-validation bypass, insecure storage or logging that only happens at runtime.
- Already conclusive statically: hardcoded secrets and API keys, `android:debuggable`, `android:allowBackup`, cleartext-traffic and network-security-config settings, other manifest flags.

Findings not selected lose their internal id and get no verification badge, which is correct: absence of a badge means "not applicable", not "failed to prove". If triage fails to parse or the provider errors, everything is verified, which is the safe default.

## Step budget

```
max_steps = clamp(2 * findings_needing_proof + 6, 20, 60)
```

A flat budget could not reach a verdict for every finding once there were more than a handful; a 19-finding run concluded only 4. Batched verdicts (one action closing several findings that share the same evidence) usually keep the real turn count well under the ceiling.

## Device setup

1. `adb install -r -g <apk>`. `-r` reinstalls over an existing copy so app data survives; `-g` grants runtime permissions up front, since the loop cannot dismiss permission dialogs. A failed install ends phase 2 and marks every selected finding not verified, with the install error as the reason.
2. Root check, via `su -c id` looking for `uid=0`.
3. `FridaManager.setup_and_verify()`. Without root this returns immediately and verification continues adb-only.
4. `adb shell monkey -p <package> -c android.intent.category.LAUNCHER 1` to launch the app.

## Tools

| Action | Arguments | Behaviour |
|---|---|---|
| `read_source` | `path` or `paths`, optional `start_line` | Same paged reader as phase 1, over the same artifact tree phase 1 produced (JADX/Blutter output, the decompiled bundle, the extracted `assets/www` tree, or the recovered assemblies). Up to 6 files per batch |
| `adb` | `command` | Runs a validated, package-scoped shell command |
| `frida` | `script` | Injects a JavaScript snippet into the target app and collects `send()` output |
| `note` | `text` | Records an observation with no side effect |
| `verdict` | `finding_id` or `finding_ids`, `status`, `evidence` or `reason` | Concludes one or several findings |

All tool output is truncated to 4000 characters.

### The adb allowlist

`VerifyTools` does not pass strings to a shell. It parses the requested command with `shlex`, strips any leading `adb`, `-s <serial>` and `shell` tokens, then dispatches on the verb through an allowlist. Every verb is constrained to the app under test.

| Verb | Accepted form |
|---|---|
| `logcat` | Fixed: last 200 lines filtered to the target app's pid |
| `run-as` | `run-as <package> <ls\|cat\|find> <path...>`, `..` rejected, arguments shell-quoted |
| `dumpsys` | Exactly `dumpsys package <package>` |
| `pm` | Exactly `pm path <package>` or `pm dump <package>` |
| `am` | `am start` or `am broadcast`, and the arguments must name the package via `-n <package>/<Component>` or `-p <package>` |
| `input` | `input tap <int> <int>`, `input text <text>` (quoted), `input keyevent <int>` |
| `screencap` | Fixed path on the device; returns a note, not image bytes |
| `getprop` | Exactly one property name, shell-quoted |
| `pidof` | Exactly `pidof <package>` |

Anything else is refused with a message listing what is allowed. The package name itself is validated against `^[a-zA-Z][a-zA-Z0-9_]*(\.[a-zA-Z][a-zA-Z0-9_]*)+$` when `VerifyTools` is constructed.

### Frida scripts

`FridaManager.run_script()` connects through the same `adb forward` tunnel used for verification, attaches to the running package (spawning and resuming it if it is not running), loads the script, collects `send()` messages for a bounded window, then unloads, detaches, removes the remote device and drops the forward. Output is capped at 8000 characters. `message.type == "error"` frames are surfaced as `ERROR: ...` lines rather than being dropped.

Scripts typically use `Java.perform` and `Interceptor.attach`. The Frida binding is pinned to 16.x because Frida 17 removed the built-in `Java` global from raw `create_script` scripts, which these hooks depend on.

## Loop control

- Deduplication. Read-only calls (`read_source`, and `adb` commands starting with `dumpsys`, `run-as`, `getprop`, `pm`, `logcat`, `cat`, `ls`) are cached by argument. A repeat returns the cached output prefixed with a reminder to record a verdict or move on. Side-effecting and nondeterministic calls (`am start`, `input`, `frida`) are never cached.
- Repeated-error abort. Three identical tool errors in a row end the loop. The abort reason becomes the `not_verified` reason for every finding still pending, and it says what failed rather than blaming the finding.
- Unknown actions get a corrective message. `inspect_native` in particular gets a specific reply pointing at the Frida equivalent, because the model tends to reach for the phase-1 tool.

## Verdicts

Each selected finding ends with a `dynamic_verification` block:

```json
{"status": "verified", "evidence": "dumpsys shows the provider exported with no permission; content query returned rows"}
```

```json
{"status": "not_verified", "reason": "Activity is exported but requires a signature permission this device cannot hold."}
```

A finding with no verdict at the end gets `not_verified` with either the abort reason or "Not reached within the dynamic-verification step budget."

The prompt is explicit that `not_verified` is a legitimate outcome for a real code-level issue that cannot be reached at runtime, and that evidence must never be invented.

## Session summary

`run_dynamic_verification` returns a session dict stored as `dynamic_session` in the result:

| Key | Meaning |
|---|---|
| `device`, `package` | What was targeted |
| `install` | `{ok, message}` from `adb install` |
| `frida` | `{ok, message}` from Frida setup |
| `total_count` | Findings selected by triage |
| `verified_count` | How many reached `verified` |
| `attempted` | Whether anything ran on the device |
| `skipped_reason`, `reason` | Present when verification did not run |
| `environment` | The on-device session's own summary (see below) |

## Frida server lifecycle

| Step | Detail |
|---|---|
| Version | Derived from the installed `frida` Python binding, falling back to 16.7.19. Server and binding versions must match |
| Architecture | From `getprop ro.product.cpu.abi`, mapped to a Frida arch. arm64-v8a, armeabi-v7a, x86_64 and x86 are supported |
| Download | GitHub release asset, XZ-decompressed, cached under the platform cache directory (`.../lu77U-MobileSec/frida/`) |
| Push | To `/data/local/tmp/frida-server`, made executable |
| Tunnel | `adb forward tcp:<28000 + crc32(serial) % 1000> tcp:27042`, so concurrent sessions against different devices do not collide |
| Verification | `frida-ps` against the tunnel; the process count is reported back |
| Teardown | `stop_server` runs in a `finally` block, including on cancellation. A stop that itself fails is logged and appended to the readiness result's message, rather than left silent - a stray `frida-server` keeps running as root on the device otherwise |

## HTTPS interception check

`MitmproxyManager.run_https_check()` performs a full round trip rather than a presence check:

1. On macOS, try to add an Application Firewall exception for the running interpreter. macOS silently drops inbound connections from non-loopback sources, such as an emulator's virtual network, to binaries with no explicit rule.
2. Install mitmproxy's CA into the device's system trust store, under the Android hash name. This needs root and a writable `/system`.
3. Start `mitmdump` on port 8080 with a flow-capture addon.
4. Point the device at the proxy: `adb reverse tcp:8080 tcp:8080`, then `settings put global http_proxy 127.0.0.1:8080`. Routing through the device's own loopback replaced an earlier approach using the `10.0.2.2` emulator alias, which only works on emulators.
5. Open `https://www.google.com/` on the device and wait up to 6 seconds for a decrypted flow.
6. Clear the device proxy configuration in a `finally` block.

Success means the app's traffic can be read in the clear through a CA the device merely trusts, which is what makes "no certificate pinning" a defensible finding. Failure messages distinguish the firewall case, the CA case, and the general routing case, because those need different fixes.

## On-device session

`DynamicAnalyzer` ([`dynamic_analysis/dynamic_analyzer.py`](../lu77U_MobileSec/dynamic_analysis/dynamic_analyzer.py)) runs after finding verification, against the same device and the app the verifier already installed. It performs, in order:

1. Root check.
2. Frida setup and verification.
3. The HTTPS interception check described below.
4. A visual check: open a known page on the device, screenshot it, and ask a vision-capable model whether the expected page rendered. This confirms the provider can actually see the device screen before anything relies on screenshots. Providers without vision support skip it.
5. Launch the app and drive its UI. `UIAutomator` connects with uiautomator2, dumps the UI hierarchy, detects login screens by keyword and by `password="true"` fields, and asks the model for the next tap or text input.
6. Derive runtime findings from the environment observations.

Two parameters differ from a standalone session, because a scan has already spent budget on static analysis:

| Parameter | Value in a scan | Why |
|---|---|---|
| `ui_steps` | 8 (standalone default is 20) | Each iteration costs a UI dump plus a model call |
| `skip_app_info` | true | The APK was already pulled and detected during phase 1, so re-pulling it from the device adds nothing |

The session reports progress 0 to 100 for itself; `AnalysisService` remaps that into the 88 to 91 band of the scan-level bar.

### Runtime findings

Findings derived here are appended to the same list the static findings live in, so they appear in `result.json`, the reports and the severity counts alongside everything else. Today that means the interceptable-HTTPS finding: a decrypted man-in-the-middle round trip through a manually installed system CA establishes that the exercised endpoints do not pin certificates, which no amount of source reading can prove.

### Session block

```json
{"attempted": true,
 "device": {"serial": "emulator-5554", "model": "sdk_gphone64_arm64",
            "android_version": "13", "is_emulator": true},
 "env_checks": {"root": true,
                "frida": {"ok": true, "message": "..."},
                "https_intercept": {"ok": true, "message": "..."},
                "ai_visual_check": {"ok": true, "message": "..."}},
 "actions": [{"iteration": 1, "action": "tap", "x": 540, "y": 1200,
              "reason": "open the notes screen", "success": true}],
 "runtime_findings": [{"vulnerability_type": "Interceptable HTTPS Traffic ...", "...": "..."}]}
```

When the session cannot run, the block is `{"attempted": false, "reason": "..."}` instead.
