# ⚡ OpenClaudia Web Interface (`Cool-power-core-Claudia-web-interface-`)

A collection of **zero-install, single-file browser interfaces** for **OpenClaudia** AI marketing and growth workflows. Download any `.html` file and double-click it to run directly in Chrome, Edge, Firefox, or Safari—no Node.js, Python, build tools, or terminal required.

---

## 🚀 Quick Start

1. Download **`index-v3.html`** along with any studio or provider edition below.
2. Open **`index-v3.html`** in your browser to test your API key and launch any edition.
3. For **100% free usage**, use **`openclaudia-ollama.html`** locally or paste a free-tier key from **Google AI Studio**, **OpenRouter**, or **Groq** into any compatible edition.

---

## 📂 Complete Repository File Directory

### 1. Portal & Documentation
| File | Description |
| :--- | :--- |
| `index-v3.html` | **Latest Master Portal** with a live 11-provider API key & CORS connection tester and launcher cards for every edition. |
| `index-v2.html` | Previous portal release supporting the first 6 cloud providers + Ollama. |
| `index.html` | Original v1 portal page. |
| `README-v3.md` | Complete documentation covering all 14 HTML interfaces. |
| `CONTRIBUTING.md` | Architecture rules, `localStorage` prefix isolation standards, and `SKILL.md` schema for contributors and AI agents. |
| `.github/workflows/deploy-pages.yml` | GitHub Actions workflow to auto-deploy all interfaces to GitHub Pages. |

### 2. Multi-Provider Flagship Studios
| File | Skills | Key Capabilities |
| :--- | :---: | :--- |
| `openclaudia-power-core-v3.html` | 20 | Real-time SSE token streaming, 3-step automated pipelines, Brand Profile, `SKILL.md` editor, JSON workspace backup/restore. |
| `openclaudia-power-core-v2.html` | 18 | Multi-step output chaining (`Chain Output ->`), JSON workspace restore, multi-provider adapters. |
| `openclaudia-power-core.html` | 18 | Initial Power Core release with Brand Profile and JSON export. |
| `openclaudia-studio.html` | 16 | Categorized skill library, Markdown table renderer, run history, Dark/Light theme. |
| `openclaudia.html` | 5 | Lightweight starter interface for quick testing. |

### 3. Local / Offline Edition (Zero API Keys)
| File | Backend | Key Capabilities |
| :--- | :--- | :--- |
| `openclaudia-ollama.html` | Local Ollama (`localhost:11434`) | Auto-detects installed local models via `/api/tags`; runs completely offline at zero cost. |

### 4. Dedicated Cloud Provider Editions (12 Built-in Skills Each)
| File | Provider | Models & Provider-Specific Features |
| :--- | :--- | :--- |
| `openclaudia-gemini.html` | Google Gemini | `gemini-2.5-flash`, `gemini-2.5-pro` + **Google Search Grounding** toggle. |
| `openclaudia-claude.html` | Anthropic Claude | `claude-sonnet-4`, `claude-3-7-sonnet` + direct CORS headers & **Extended Thinking** toggle. |
| `openclaudia-venice.html` | Venice.ai | `llama-3.3-70b`, `deepseek-r1-671b` + **Web Search** & **Raw System Prompt** toggles. |
| `openclaudia-grok.html` | xAI Grok | `grok-3-latest`, `grok-3-mini-latest` + **Live Search** toggle. |
| `openclaudia-mistral.html` | Mistral AI | `mistral-large-latest`, `codestral-latest` + **Safe Prompt** toggle. |
| `openclaudia-perplexity.html` | Perplexity Sonar | `sonar-pro`, `sonar-deep-research` + **Search Recency** filter & source citations. |
| `openclaudia-deepseek.html` | DeepSeek | `deepseek-chat` (V3), `deepseek-reasoner` (R1) + expandable **Reasoning Trace** output. |
| `openclaudia-groq.html` | Groq LPU | `llama-3.3-70b-versatile`, `deepseek-r1-distill-llama-70b` + **latency timer**. |
| `openclaudia-cohere.html` | Cohere | `command-a-03-2025`, `command-r-plus` via Cohere v2 Chat API. |

---

## 🔒 Privacy & Local Storage Architecture

* **Zero Backend:** Every file runs 100% client-side in your browser. API keys are sent directly from your browser to your selected AI provider.
* **Isolated Storage Prefixes:** Every edition uses its own `localStorage` namespace (e.g., `oc_deepseek_`, `oc_groq_`, `oc_cohere_`) so custom skills, API keys, and Brand Profiles never collide when hosting multiple files on the same domain or GitHub Pages site.
