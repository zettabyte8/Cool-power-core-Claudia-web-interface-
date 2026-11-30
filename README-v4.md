# ⚡ OpenClaudia Web Studio (`Cool-power-core-Claudia-web-interface-`)

[![License: MIT](https://img.shields.io/badge/License-MIT-orange.svg)](https://opensource.org/licenses/MIT)
[![Zero Build Step](https://img.shields.io/badge/Build-Zero%20Dependencies-brightgreen.svg)](#quick-start)
[![Client-Side Only](https://img.shields.io/badge/Architecture-100%25%20Client--Side-blue.svg)](#architecture)

A complete suite of **17 zero-install, single-file HTML web interfaces** for running **OpenClaudia** marketing, SEO, copywriting, and growth workflows directly in any modern web browser—no Node.js, Python, Docker, or terminal setup required.

---

## 🚀 Quick Start

1. **Download or Clone** this repository (or open the live GitHub Pages portal via `index-v4.html`).
2. **Double-click any `.html` file** to open it directly in Chrome, Edge, Safari, or Firefox.
3. **Connect a Free or Paid AI Provider:**
   * **100% Free Local (No API Key):** Use `openclaudia-ollama.html` or `openclaudia-power-core-v3.html` with [Ollama](https://ollama.com/) running on `http://localhost:11434`.
   * **Free Cloud Tiers:** Paste a free API key from [Google AI Studio](https://aistudio.google.com/) (`openclaudia-gemini.html`) or [OpenRouter](https://openrouter.ai/) (`openclaudia-openrouter.html`).
4. **Select a Marketing Skill**, customize your **Brand Profile**, and generate or chain outputs.

---

## 📂 Complete Repository File Directory (17 Interfaces + Portal & Docs)

### 🌐 Master Portals
| File | Description |
| :--- | :--- |
| **`index-v4.html`** | **Latest Master Portal** — Launch cards for all 17 interfaces, category filters, and a live 13-provider browser API key & CORS tester. |
| `index-v3.html` | Previous portal covering 14 interfaces and an 11-provider connection tester. |
| `index-v2.html` | Portal introducing live API key verification and 10 interface cards. |
| `index.html` | Initial GitHub Pages launcher for the first 8 interfaces. |

### 🎛️ Multi-Provider Core Studios (5 Editions)
| File | Skills | Key Capabilities |
| :--- | :---: | :--- |
| **`openclaudia-power-core-v3.html`** | **20** | **Flagship Release:** Real-time SSE token streaming, 3-step automated pipelines (`Full Content Engine`, `Product Launch Funnel`, `Paid Acquisition Pack`), 5 providers, Brand Profile, live `SKILL.md` editor, JSON backup/restore. |
| **`openclaudia-power-core-v2.html`** | **18** | Multi-step output chaining (`Chain Output -> Next Skill`), persistent Brand Profile, custom `SKILL.md` prompt editor, JSON workspace import/export, run history. |
| **`openclaudia-power-core.html`** | **18** | First Power Core release introducing output chaining and JSON workspace backup across Gemini, OpenRouter, OpenAI, Anthropic, and Ollama. |
| **`openclaudia-studio.html`** | **16** | Categorized skill library with live search, Markdown table/code renderer, custom skill builder, Dark/Light themes, and `.md`/`.html` export. |
| **`openclaudia.html`** | **5** | Minimalist, ultra-fast starter interface supporting Gemini, OpenRouter, and OpenAI. |

### 🔌 Dedicated Provider Editions (12 Editions)
Each dedicated edition includes isolated `localStorage` keys (preventing collisions when switching files), a provider-specific color theme, native model selectors, Brand Profile injection, live `SKILL.md` editing, output chaining, run history, and `.md` export.

| Provider | File | Storage Prefix | Native Models & Provider-Specific Features |
| :--- | :--- | :--- | :--- |
| **Ollama (Local)** | `openclaudia-ollama.html` | `oc_ollama_` | **Zero API key / 100% offline** (`localhost:11434`), auto-detects installed models via `/api/tags`. |
| **Google Gemini** | `openclaudia-gemini.html` | `oc_gemini_` | `gemini-2.5-flash`, `gemini-2.5-pro`, `gemini-2.0-flash` + **Google Search Grounding** toggle. |
| **OpenRouter** | `openclaudia-openrouter.html` | `oc_openrouter_` | `openrouter/free` auto-router, free Llama 3.3 70B / Gemini 2.0 / DeepSeek R1 + **`:online` Web Search** toggle. |
| **Anthropic Claude** | `openclaudia-claude.html` | `oc_claude_` | `claude-sonnet-4-20250514`, `claude-3-7-sonnet`, `claude-3-5-haiku` + **Extended Thinking** toggle & direct CORS header. |
| **xAI Grok** | `openclaudia-grok.html` | `oc_grok_` | `grok-3-latest`, `grok-3-mini-latest`, `grok-2-latest` + native **Live Search** toggle. |
| **Venice.ai** | `openclaudia-venice.html` | `oc_venice_` | `llama-3.3-70b`, `deepseek-r1-671b`, `qwen-2.5-vl` + **Web Search** & **Raw System Prompt** toggles. |
| **Mistral AI** | `openclaudia-mistral.html` | `oc_mistral_` | `mistral-large-latest`, `mistral-small-latest`, `codestral-latest` + **Safe Prompt** guardrail toggle. |
| **Perplexity** | `openclaudia-perplexity.html` | `oc_pplx_` | `sonar-pro`, `sonar`, `sonar-reasoning-pro`, `sonar-deep-research` + **Search Recency** filter & auto-citations. |
| **DeepSeek** | `openclaudia-deepseek.html` | `oc_deepseek_` | `deepseek-chat` (V3) & `deepseek-reasoner` (R1) with **Reasoning Trace** extraction block. |
| **Groq LPU** | `openclaudia-groq.html` | `oc_groq_` | `llama-3.3-70b-versatile`, `deepseek-r1-distill-llama-70b`, `mixtral-8x7b` + **Inference Latency Timer**. |
| **Cohere** | `openclaudia-cohere.html` | `oc_cohere_` | Cohere v2 Chat API (`command-a-03-2025`, `command-r-plus-08-2024`, `command-r-08-2024`). |
| **Together AI** | `openclaudia-together.html` | `oc_together_` | Serverless open-weights (`Llama-3.3-70B-Instruct-Turbo`, `DeepSeek-R1`, `Qwen2.5-72B`). |
| **Fireworks AI** | `openclaudia-fireworks.html` | `oc_fireworks_` | Fast serverless inference (`llama-v3p3-70b-instruct`, `deepseek-r1`, `qwen2p5-72b-instruct`). |

*(Note: Count totals 17 standalone HTML studio/provider files: 5 Multi-Provider Core Studios + 12 Dedicated Provider Editions—counting Together AI and Fireworks AI individually—plus the `index*.html` master portals.)*

---

## 🏗️ Architecture & Developer Invariants

* **Zero External Runtime Dependencies:** Every HTML file bundles its own CSS, vanilla ES6+ JavaScript, Markdown parser, and REST API fetch adapters inline. Files execute reliably over both `file://` and `https://`.
* **Privacy-First Local Persistence:** API keys, Brand Profiles, custom skills, and run histories are stored strictly in browser `localStorage` under isolated prefixes (`oc_v3_`, `oc_gemini_`, `oc_claude_`, etc.). No telemetry or proxy servers are used.
* **GitHub Pages Ready:** Includes `.github/workflows/deploy-pages.yml` for automated static deployment.

### Documentation & Handoff Files
* `README-v4.md` — Latest master repository documentation (this file).
* `CHANGELOG-v4.md` — Chronological release log across versions `v1.0` through `v4.0`.
* `README-and-Agent-Guide.md` — Technical handoff specification (`localStorage` schemas, `SKILL.md` object contracts, and API adapter patterns) for AI coding agents.
* `CONTRIBUTING.md` — Contribution guidelines for adding new skills or provider editions.
