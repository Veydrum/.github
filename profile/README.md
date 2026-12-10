# Veydrum

Verified open-weight inference, sovereign by default.

Veydrum builds verified, OpenAI-compatible inference infrastructure and production engineering software. All public API doors enforce **Zero Data Retention (ZDR)** by default with fail-closed regional routing across Global, US In-Region, and EU In-Region endpoints.

---

## Veydrum Inference API

Point any OpenAI-compatible client, coding agent, or gateway at the regional door matching your latency and residency boundary:

| Routing Door | Base URL | TLS & Processing Residency |
| :--- | :--- | :--- |
| **Global** | `https://api.veydrum.com/v1` | Global ZDR routing across compliant regions |
| **US In-Region** | `https://us.api.veydrum.com/v1` | United States TLS termination & US-only ZDR processing |
| **EU In-Region** | `https://eu.api.veydrum.com/v1` | Frankfurt (`eu-central-1`) TLS & EU/EEA/UK/CH ZDR processing |

### Key Capabilities

- **Fail-Closed Zero Data Retention (ZDR):** Prompts, system instructions, tool definitions, and completions undergo ephemeral in-memory processing and are discarded immediately on completion or disconnect. Never written to disk, logged, or used for training. Responses return `x-veydrum-residency` and `x-veydrum-zdr` provenance headers; misdirected regional hosts fail closed with `HTTP 421`, and unavailable compliant capacity fails closed with `HTTP 429`.
- **Verified Endpoint Accuracy (Verification Benchmarks, Non-SLA):** Checksum-verified Apache 2.0 open weights and `veydrum/architect-1.1` gated at `>= 97%` relative accuracy retention versus BF16 reference weights, `0.0%` `:exacto` strict tool-calling and JSON Schema error (`161/161` / `150/150`), audited upstream EOS stop sets, and `enable_thinking = false` by default (opt-in per request via standard reasoning parameters). *Measured in pre-release verification; real-world latency varies by prompt length, concurrency, and region. Contractual SLAs are available on Dedicated capacity agreements only.*
- **Automatic Prompt Caching:** Session-aligned prefix caching (`x-session-id`) with up to `95%` cached-input token savings (`qwen4-35b-a3b`) billed automatically via standard `usage.prompt_tokens_details.cached_tokens`.
- **Bounded Semantic Versioning:** Call rolling aliases such as `veydrum/architect-1.1` or pin immutable releases (`veydrum/architect-1.1.0`), verified on every response via `x-veydrum-model-version`.

### Active Public Models

| Model ID | Upstream / Exact Pin | Context | Notes |
| :--- | :--- | :---: | :--- |
| `veydrum/architect-1.1` | `veydrum/architect-1.1.0` | `131K` | Proprietary Strict-ZDR software engineering, code diffing & tool calling (vision + text) |
| `qwen4-35b-a3b` | `Qwen/Qwen4-35B-A3B` | `131K` | Flagship Apache 2.0 MoE, vision + text, `95%` cached-input discount |
| `qwen3.8-27b` | `Qwen/Qwen3.8-27B` | `32K` | Apache 2.0 dense reasoning & strict tool calling |
| `qwen3.5-9b` | `Qwen/Qwen3.5-9B` | `32K` | Apache 2.0 low-latency dense model |

### Code Examples

See **[Veydrum/inference-examples](https://github.com/Veydrum/inference-examples)** for copy-paste Apache 2.0 quickstarts across `curl`, OpenAI TypeScript & Python SDKs, Vercel AI SDK, OpenRouter pinning, Hugging Face Inference Client, OpenCode, LiteLLM, Cline / Roo Code, Aider, and residency verification scripts.

---

## Tebrin

**[Tebrin](https://www.veydrum.com/products/tebrin)** is Veydrum's multi-model engineering and formal research workspace built in-house on Veydrum Inference. Multiple models investigate a repository in parallel against real test suites and proof checkers, staging proposed diffs in isolation until you decide what lands.

---

## Links & Documentation

- **Developer Docs:** [veydrum.com/developers](https://www.veydrum.com/developers)
- **Model Catalog:** [veydrum.com/models](https://www.veydrum.com/models)
- **Pricing:** [veydrum.com/pricing](https://www.veydrum.com/pricing)
- **Endpoint Quality & Benchmarks:** [veydrum.com/quality](https://www.veydrum.com/quality)
- **Security & ZDR Trust Center:** [veydrum.com/security](https://www.veydrum.com/security)
- **Live Service Status:** [veydrum.com/status](https://www.veydrum.com/status)
- **Ecosystem Integrations:** [veydrum.com/integrations](https://www.veydrum.com/integrations)
- **Developer Console:** [console.veydrum.com](https://console.veydrum.com)
- **Examples Repository:** [github.com/Veydrum/inference-examples](https://github.com/Veydrum/inference-examples)

Contact: [support@veydrum.com](mailto:support@veydrum.com) · Security: [security@veydrum.com](mailto:security@veydrum.com)
