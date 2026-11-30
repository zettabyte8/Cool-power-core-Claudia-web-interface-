# OpenClaudia Web Interface — Complete Changelog (v1.0 to v4.0)

Repository: `zettabyte8/Cool-power-core-Claudia-web-interface-`

## Architecture & Invariants
* **Zero-Build Single-File HTML:** Every interface is self-contained (HTML + CSS + Vanilla JS) with zero external CDNs or npm dependencies.
* **Isolated Storage Namespaces:** Each dedicated provider edition uses its own `localStorage` prefix (`oc_openrouter_`, `oc_together_`, `oc_fireworks_`, `oc_deepseek_`, `oc_groq_`, `oc_cohere_`, `oc_mistral_`, `oc_pplx_`, `oc_gemini_`, `oc_venice_`, `oc_claude_`, `oc_grok_`, `oc_ollama_`) so keys and customized `SKILL.md` prompts never collide.

---

## Version History

### v4.0 — Extended Open-Weights & Router Providers
* **`openclaudia-openrouter.html`**: Dedicated OpenRouter edition featuring `:online` web-search suffix toggle and one-click access to `openrouter/free` auto-routing plus free-tier Llama 3.3 70B, Gemini 2.0 Flash, and DeepSeek R1 models.
* **`openclaudia-together.html`**: Dedicated Together AI edition (`api.together.xyz/v1`) supporting Llama 3.3 70B Turbo, DeepSeek R1/V3, Qwen 2.5 72B, and Mixtral 8x22B.
* **`openclaudia-fireworks.html`**: Dedicated Fireworks AI high-throughput serverless inference edition (`api.fireworks.ai/inference/v1`).

### v3.2 — Reasoning, LPU & Enterprise Providers + Master Portal v3
* **`openclaudia-deepseek.html`**: Native DeepSeek V3 & R1 interface with automatic `reasoning_content` display.
* **`openclaudia-groq.html`**: Groq LPU ultra-fast inference edition with latency telemetry.
* **`openclaudia-cohere.html`**: Cohere v2 Chat API (`command-a-03-2025`, `command-r-plus-08-2024`).
* **`index-v3.html` & `README-v3.md`**: Master GitHub Pages hub with live multi-provider API key verification.

### v3.1 — European & Real-Time Citation Providers
* **`openclaudia-mistral.html`**: Mistral AI edition with native `safe_prompt` toggle.
* **`openclaudia-perplexity.html`**: Perplexity Sonar edition with `search_recency_filter` and source citation rendering.

### v3.0 — Flagship Streaming Studio & Local Ollama
* **`openclaudia-power-core-v3.html`**: Added 20 marketing skills, real-time SSE token streaming, and 3-step automated pipelines.
* **`openclaudia-ollama.html`**: 100% free, zero-API-key local edition connecting to `localhost:11434`.
* **`index-v2.html` & `CHANGELOG-v3.md`**: Portal with built-in connection tester.

### v2.0 — Core Provider Editions & GitHub Scaffolding
* **`openclaudia-gemini.html`**, **`openclaudia-claude.html`**, **`openclaudia-venice.html`**, **`openclaudia-grok.html`**: Dedicated single-provider editions with native toggles (Search Grounding, Extended Thinking, Venice Web Search, Grok Live Search).
* **`README.md`**, **`CONTRIBUTING.md`**, **`deploy-pages.yml`**, **`index.html`**: GitHub repository documentation and Pages CI/CD workflow.

### v1.0 – v1.3 — Initial Prototypes & Power Core
* **`openclaudia.html`**: Minimal 5-skill single-file web UI.
* **`openclaudia-studio.html`**: Expanded to 16 skills, Brand Profile, custom skill editor, Dark/Light themes.
* **`openclaudia-power-core.html` & `openclaudia-power-core-v2.html`**: Added output chaining, JSON workspace backup/restore, and 18 categorized skills.
