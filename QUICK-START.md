# ⚡ OpenClaudia Web Studio — Quick-Start Cheat Sheet

> **Zero installation. Zero coding. Runs 100% inside your web browser.**

---

## 🚀 3-Step Quick Start

1. **Open the App**
   * **Online:** Visit your live GitHub Pages site (`index.html`) and click **Launch** on any edition (start with **Power Core v3** if you're unsure).
   * **Offline / Local:** Download any `.html` file from the repository and **double-click it** to open it in Chrome, Safari, Edge, or Firefox.
2. **Add a Free AI Key**
   * Choose a provider in the top bar (e.g., **Google Gemini** or **OpenRouter**).
   * Paste your free API key into the key box at the top right (it saves automatically in your browser only).
   * *Want zero API keys?* Open **`openclaudia-ollama.html`** to run free AI models locally on your own computer via Ollama.
3. **Run Your First Skill**
   * Pick a marketing skill from the left sidebar (e.g., *Viral Blog Post*, *SEO Content Audit*, or *7-Day Social Calendar*).
   * Type a quick description of your product, website, or topic in the bottom box.
   * Click **Run Skill** (or press **Ctrl + Enter** / **Cmd + Enter**).

---

## 🔑 Where to Get a Free AI Key (No Credit Card Required)

| Provider | Best File to Use | How to Get a Free Key |
| :--- | :--- | :--- |
| **Google Gemini** *(Recommended)* | `openclaudia-power-core-v3.html` or `openclaudia-gemini.html` | Sign in at [aistudio.google.com](https://aistudio.google.com) → Click **Get API key** → **Create API key**. |
| **OpenRouter** *(Multiple Free Models)* | `openclaudia-power-core-v3.html` or `openclaudia-openrouter.html` | Sign in at [openrouter.ai](https://openrouter.ai) → Go to **Keys** → **Create Key** (use `openrouter/free`). |
| **Local Ollama** *(100% Offline & Free)* | `openclaudia-ollama.html` | Install from [ollama.com](https://ollama.com), download a model, and open the HTML file—no key needed. |

---

## 📂 Which File Should I Open?

* **`index.html`** — The main launcher dashboard with live API connection testers and links to every version.
* **`openclaudia-power-core-v3.html`** — **Best all-in-one studio** (20 marketing skills, real-time streaming, 3-step automated pipelines, and multi-provider support).
* **`openclaudia.html`** — Ultra-lightweight starter version if you want the simplest possible interface.
* **`openclaudia-[provider].html`** — Dedicated single-provider editions pre-tuned for **Gemini**, **Claude**, **Venice**, **Grok**, **Mistral**, **Perplexity**, **DeepSeek**, **Groq**, **Cohere**, **OpenRouter**, **Together**, **Fireworks**, or **Ollama**.

---

## 💡 4 Power Tips for Better Results

* **Fill Out Your Brand Profile Once:** Click **Brand Profile** to save your business name, target audience, and tone. Every skill will automatically tailor its writing to match.
* **Chain Skills Together:** After generating an output (like an SEO outline), click **Chain Output → Next Skill** to feed that result directly into another skill (like the Blog Writer).
* **Edit Any Skill Prompt:** Click **Edit Skill Prompt** to view or customize the underlying instructions, or create your own reusable custom skills.
* **Save & Back Up Your Work:** Use the **Copy**, **Download .md**, or **Export Workspace (.json)** buttons to save your generated content and custom skills.

---

## 🛠️ Quick Troubleshooting

| Issue | How to Fix It |
| :--- | :--- |
| **"Invalid API Key" or Error 401/403** | Re-copy your key without extra spaces and make sure the dropdown matches your key's provider. |
| **Rate Limit / Quota Exceeded (Error 429)** | Free tiers limit requests per minute. Wait 30–60 seconds and click **Run Skill** again, or switch to `openrouter/free`. |
| **Ollama Won't Connect** | Make sure the Ollama app is running in the background and you have at least one model pulled (`ollama pull llama3.2`). |
| **Where is my data stored?** | Everything stays strictly inside your browser's `localStorage`—nothing is ever sent to a third-party server other than your chosen AI provider. |
