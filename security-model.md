# Security model

The tool runs untrusted input (an APK) through a decompiler, hands the output to a model, and executes commands the model chooses against a device. Each of those is a trust boundary with a specific control.

## Trust boundaries

| Boundary | Untrusted input | Control |
|---|---|---|
| Browser to server | HTTP requests | Loopback-only bind, CORS restricted to localhost origins, credentials disabled |
| Upload and path entry | Filenames, local paths | Filename reduced to a safe basename; path resolved with symlinks followed and required to be inside the home directory on a separator boundary |
| Static file serving | Request paths | Each path segment matched against a directory listing rather than joined onto a path |
| Model to filesystem (phase 1) | Tool paths | Every path resolved against the JADX root and rejected on escape |
| Model to device (phase 2) | adb commands | Parsed with `shlex`, dispatched through a verb allowlist, every verb constrained to the target package |
| Settings to network | `base_url` | Scheme check plus DNS resolution rejected against private, loopback, link-local and unique-local ranges |
| Logs and responses | Exception text | Provider errors summarized before reaching the client; verbose output scrubbed for credentials |

## Server exposure

`uvicorn` binds `127.0.0.1` only. There is no authentication, because there is no remote surface by design. Exposing the port to a network gives anyone who can reach it full control of scans, settings and stored API keys.

CORS allows `http://localhost` and `http://127.0.0.1` with and without ports 5173 and 8000. `allow_credentials` is false.

## Path handling

Two request-driven path expressions exist and both are constrained:

- Local-path scan creation resolves the input with `os.path.realpath` after `expanduser`, then requires the result to start with the home directory plus a separator. The separator matters: a bare prefix test would also accept a sibling directory such as `<home>-other`.
- SPA static serving never joins a request path onto a directory. `_static_file()` walks the requested segments, matching each against `iterdir()` output and returning the `Path` the listing produced. `..`, absolute paths and symlinked entries cannot match an entry, and symlinks are rejected explicitly.

Scan ids are validated against `^[0-9a-f]{12}$` before any folder operation, and uploaded filenames are stripped to a basename with a restricted character set.

## The phase 1 sandbox

`AgentTools` resolves every model-supplied path against the JADX output root and raises if the result is neither the root nor beneath it. `objdump` output has the absolute host path replaced with the sandbox-relative one, so local filesystem layout is not disclosed to the model or into the transcript.

The only subprocess the phase 1 agent can cause is `objdump -T` on a `.so` file inside the sandbox, with a 15-second timeout and an argument list, not a shell string.

## The phase 2 allowlist

The model can propose adb commands, but `VerifyTools` never passes a model-supplied string to a shell. It tokenizes with `shlex`, strips `adb`, `-s <serial>` and `shell` prefixes, then dispatches on the verb. Nine verbs are permitted and each is checked:

- `run-as` must name the target package and use `ls`, `cat` or `find`, with `..` rejected and arguments shell-quoted.
- `dumpsys`, `pm`, `pidof` accept only exact forms naming the target package.
- `am start` and `am broadcast` must name the package via `-n <package>/<Component>` or `-p <package>`.
- `input` accepts `tap` with two integers, `text` (quoted), or `keyevent` with one integer.
- `getprop` takes exactly one shell-quoted property name.

The package itself is validated against an Android package-name pattern when the tool surface is constructed.

Frida is not constrained by an allowlist: a script runs arbitrary JavaScript inside the target process. That is the point of the tool, and it is bounded by the app's own sandbox, by the requirement for root, and by attaching only to the package under test.

## Credentials

Keys are stored in the OS keychain where one exists, and in a Fernet-encrypted file with 0600 permissions where none does. The fallback key file sits beside the ciphertext, so it protects against casual reads rather than against an attacker with filesystem access; the tool prints a one-time warning saying so.

Keys never appear in `settings.json`, and `GET /api/settings` reports only a `has_api_key` boolean.

Two leak paths were closed explicitly:

- The Gemini API key is sent in the `x-goog-api-key` header. It used to be a URL query parameter, which httpx repeats in exception text that is logged and returned to callers.
- `verbose_print` scrubs its input before printing or forwarding to the WebSocket sink, masking `?key=`, `api_key=`, `token=`, `password=`, `Bearer <token>` and `"secret": ...` patterns.

## Error disclosure

Scan failures reach the browser as `Scan failed (ref: <8 hex>)`, with the exception and traceback logged server-side under that reference. Provider test failures return a fixed summary rather than the provider's exception text, which can contain URLs, paths and credentials.

## Outbound requests

The tool makes network requests to: the configured AI provider, `api.github.com` and GitHub release downloads for frida-server, and `https://www.google.com/` during the HTTPS interception check. A custom provider `base_url` is checked against private ranges when saved, so a saved endpoint cannot be pointed at cloud metadata services or internal hosts.

## What this does not protect against

- A malicious APK is decompiled and read, not executed on the host. It *is* installed and launched on the device during phase 2, so use a disposable emulator.
- A hostile model response can waste steps and produce false findings. It cannot escape the path sandbox or the adb allowlist, but a Frida script it authors runs inside the target app.
- Anyone with access to the loopback port has full control. Do not forward it.
