# OpenClaudia Web Interfaces — Release Changelog & Agent Handoff (v3.0)

## Why Versioned Filenames Are Used
To prevent browsers from auto-renaming updated downloads as `filename (1).html` or `filename (2).html`, each major release in `zettabyte8/Cool-power-core-Claudia-web-interface-` uses an explicit version suffix (`-v2`, `-v3`).

## Latest Release Inventory (`v3.0`)
| File | Role | Key Additions |
| :--- | :--- | :--- |
| `index-v2.html` | GitHub Pages Portal | Adds a client-side **Live API Key & Connection Tester** for Gemini, OpenRouter, Claude, Venice, Grok, and Ollama, plus cards linking every release. |
| `openclaudia-power-core-v3.html` | Flagship Multi-Provider Studio | Expands library to **20 skills**, adds **real-time SSE token streaming**, **3-step automated pipelines**, persistent Brand Profile, custom `SKILL.md` editor, and JSON workspace backup/restore. |
| `openclaudia-ollama.html` | Local Zero-Key Edition | Dedicated browser client for local Ollama instances (`localhost:11434`) with automatic `/api/tags` model discovery. |

## Architecture & Invariants for AI Agents
1. **Zero Build Step:** Every `.html` file is completely self-contained (inline CSS + vanilla JS) and works both over `file://` and static hosting (GitHub Pages).
2. **Storage Namespacing:**
   - `oc_v3_*`: Used exclusively by `openclaudia-power-core-v3.html` (`oc_v3_skills`, `oc_v3_brand`, `oc_v3_history`, `oc_v3_provider`, `oc_v3_model`, `oc_v3_key`, `oc_v3_theme`).
   - Provider editions (`oc_gemini_*`, `oc_claude_*`, `oc_venice_*`, `oc_grok_*`) maintain isolated keys so multi-tab usage never collides.
3. **Streaming Contracts:**
   - **Gemini:** `POST /v1beta/models/{model}:streamGenerateContent?alt=sse&key={key}`
   - **Anthropic Claude:** `POST /v1/messages` with `anthropic-dangerous-direct-browser-access: true` and `stream: true`
   - **OpenAI-Compatible (OpenRouter, Venice, Grok, Ollama):** `POST /v1/chat/completions` with `stream: true`
