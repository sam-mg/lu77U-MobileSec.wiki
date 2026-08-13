# AI providers

Every model call in the pipeline goes through one interface. Swapping providers changes no analysis code.

## The interface

`BaseAIProvider` ([`ai/base_provider.py`](../lu77U_MobileSec/ai/base_provider.py)):

```python
analyze(prompt, system_message=None, schema=None, images=None) -> dict
list_models() -> list[str]
validate_credentials() -> bool
default_model() -> str
supports_vision() -> bool
```

`analyze` returns `{"response": "<raw JSON string>"}` on success or `{"error": "<message>"}` on failure. It never raises for a provider-side problem, which is what lets the agent loops treat a failed call as a step rather than a crash.

`schema` is a JSON Schema describing the expected reply. Each provider maps it to its own structured-output mechanism:

| Provider | Mechanism |
|---|---|
| Ollama | `format=<schema>` on a streamed `chat` call |
| OpenAI | `response_format` JSON schema, with the array wrapped in an object under `vulnerabilities` |
| Claude | A tool named `report_vulnerabilities` whose `input_schema` wraps the array the same way |
| Gemini | `generationConfig.responseSchema` with `responseMimeType: application/json` |
| Custom | Plain OpenAI-compatible chat completion; schema is advisory |

`images` carries raw PNG bytes for vision-capable models. It is used by the device visual check, and ignored by providers that cannot accept images.

## Provider construction

`build_provider(name)` and `get_active_provider()` ([`ai/provider_factory.py`](../lu77U_MobileSec/ai/provider_factory.py)) are the only places a provider is instantiated. They read the provider's config block from settings and its API key from the credential store, so no call site handles secrets.

## Per-provider configuration

### Ollama

Two modes.

- Cloud (`mode: "cloud"`): host defaults to `https://api.ollama.com`, requires an API key sent as a bearer token.
- Local (`mode: "local"`): host defaults to `http://localhost:11434`, no key. Readiness is a health request to `/`.

Requests stream and are retried up to 3 times with a delay starting at 2 seconds and multiplying by 1.5 up to 10 seconds. The read timeout is 600 seconds with a 30-second connect timeout. A bounded timeout is necessary here: the ollama client defaults to none, so a stalled cloud stream would hang a scan indefinitely.

Model listing: in local mode, whatever `/api/tags` reports. In cloud mode, cloud-tagged models already pulled locally, followed by a curated fallback list (`deepseek-v3.1:671b-cloud`, `gpt-oss:20b-cloud`, `gpt-oss:120b-cloud`, `kimi-k2:1t-cloud`, `qwen3-coder:480b-cloud`, `glm-4.6:cloud`, `minimax-m2:cloud`).

Vision support is inferred from the model name (`llava`, `vision`, `-vl`, `moondream`, `minicpm-v`, `gemma3`, `pixtral`, `llama3.2-vision`, and similar).

In verbose mode with an output manager attached, each request and response is written to `<apk>_Ollama_Request_Response_<timestamp>.md` in the scan folder.

### Claude

Needs the optional dependency: `pip install "lu77U-MobileSec[claude]"`. The SDK is imported lazily, so the package works without it as long as Claude is not the active provider.

Findings come back through a tool call rather than free text. Curated models: `claude-opus-4-8`, `claude-opus-4-7`, `claude-sonnet-4-6`, `claude-haiku-4-5`. All accept images.

### OpenAI

Chat Completions against `https://api.openai.com/v1`, 120-second timeout, JSON-schema response format. Curated models: `gpt-4o`, `gpt-4o-mini`, `gpt-4.1`, `o4-mini`.

### Gemini

`https://generativelanguage.googleapis.com/v1beta`. The API key is sent in the `x-goog-api-key` header, never in the URL query string, because httpx repeats the request URL in exception text that gets logged and returned. Curated models: `gemini-2.5-pro`, `gemini-2.5-flash`, `gemini-2.0-flash`.

### Custom

Any OpenAI-compatible endpoint. Set `base_url`; the API key is optional and sent as a bearer token when present. Model listing falls back to the curated list, since a custom endpoint may not implement `/models`.

The base URL is validated when saved: the scheme must be `http` or `https`, `localhost` is rejected, and the host is resolved and rejected if it lands in a private, loopback, link-local or unique-local range. Cloud metadata endpoints (`169.254.0.0/16`) are covered by that. A name that does not resolve at save time is allowed through and simply fails at request time.

## Defaults

| Provider | Default model |
|---|---|
| ollama | `glm-4.6:cloud` |
| claude | `claude-opus-4-8` |
| openai | `gpt-4o` |
| gemini | `gemini-2.5-flash` |
| custom | none; must be set |

## Readiness

`check_ai_provider_configured()` decides whether `/api/status` reports the provider as ready:

- Ollama in local mode: always ready; server and model selection are handled at request time.
- Ollama in cloud mode, Claude, OpenAI, Gemini: an API key must be stored.
- Custom: a base URL must be set.

This is a configuration check, not a liveness check. `POST /api/settings/test` performs the live check by constructing the provider and calling `validate_credentials()`.

## The finding schema

`VULNERABILITY_SCHEMA` ([`ai/schema.py`](../lu77U_MobileSec/ai/schema.py)) is an array of finding objects. The fields that carry weight:

| Field | Notes |
|---|---|
| `title` | Short, specific name |
| `cvss_vector` | Required. CVSS v3.1 base vector. Severity is computed from this, not chosen |
| `severity` | Fallback only, used when the vector is missing or invalid |
| `file`, `line` | Must point at real decompiled source. `line` accepts `"8"`, `"6-7"`, `"lines 6 to 9"` or an integer |
| `description`, `impact`, `exploitation`, `recommendation` | Prose fields |
| `cwe`, `owasp_mobile` | Classification |

Code snippets are deliberately not requested. The tool reads the cited lines from disk instead, which removes transcription errors and shortens responses.

Two helpers absorb model sloppiness. `parse_line_span` extracts the first two integers from whatever the model wrote and orders them. `coerce_to_vuln_list` unwraps a JSON string, or a dict keyed by `vulnerabilities`, `results`, `findings` or `issues`, into a plain list.

## Choosing a model

The agent loops need a model that reliably emits one JSON object per turn and follows a step budget. Practical requirements:

- Structured output support. Providers without it drift into prose and force the salvage paths.
- A context window large enough for the initial context (manifest plus code map) re-sent every turn, plus up to 60000 characters of transcript.
- Reasonable latency. Each turn is one round trip, and a 30-step phase 1 plus a 20-to-60 step phase 2 multiply it.

Small local models generally fail to drive the loop and fall through to the full-dump path.
