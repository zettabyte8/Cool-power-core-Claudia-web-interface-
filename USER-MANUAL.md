# OpenClaudia Web Studio — Complete User Guide (No Coding Required!)

Welcome to **OpenClaudia Web Studio**! This manual is written specifically for beginners and non-technical users. You do not need to know how to code, use a terminal, or install any software to use these tools.

---

## 1. What is OpenClaudia Web Studio?

OpenClaudia Web Studio is a collection of simple, ready-to-use **AI Marketing Assistants** that run right inside your web browser (like Chrome, Safari, Edge, or Firefox). 

Instead of staring at a blank AI chat box and wondering what to type, OpenClaudia comes pre-loaded with **12 to 20 specialized marketing "Skills"** (like writing blog posts, planning social media calendars, auditing SEO, or writing ad copy). You simply pick a skill, type a few sentences about your business, and click **Run**.

### Why are there so many files?
In this repository, you will see two types of HTML files:
1. **All-in-One Studios** (`openclaudia-power-core-v3.html`, `openclaudia-studio.html`): Let you switch between multiple AI companies inside one screen.
2. **Single-Provider Editions** (e.g., `openclaudia-gemini.html`, `openclaudia-claude.html`, `openclaudia-grok.html`, `openclaudia-venice.html`): Built specifically for one AI service so you have fewer buttons and settings to worry about.

*Tip: If you are not sure where to start, use **`openclaudia-gemini.html`** or **`openclaudia-openrouter.html`**—both work with 100% free accounts!*

---

## 2. How to Open & Run It (3 Easy Steps)

You have two ways to use OpenClaudia:

### Option A: Use It Directly Online (Easiest)
If you are viewing this on GitHub Pages, simply open the main portal page (`index.html` or `index-v4.html`) and click **"Launch"** on whichever edition you want to use.

### Option B: Run It From Your Computer (Works Offline Until You Click Run)
1. **Download** any `.html` file from this repository (for example, `openclaudia-gemini.html`) to your Downloads folder or Desktop.
2. **Double-click** the file. It will automatically open in your regular web browser just like a normal website.
3. That's it! There is nothing to install.

---

## 3. Getting Your Free "API Key" (Your AI Passcode)

Because OpenClaudia runs directly in your browser without a middleman company charging you a monthly subscription, it needs a way to talk to the AI brain (like Google Gemini or OpenRouter). It does this using an **API Key**—think of this like a personal password that connects your screen to the AI.

**Your API key is saved only inside your own browser.** Nobody else can see it.

### How to get a 100% Free Key (No Credit Card Required):

#### Method 1: Google Gemini (Recommended for Beginners)
1. Go to [Google AI Studio](https://aistudio.google.com/).
2. Sign in with your regular Google / Gmail account.
3. Click **"Get API key"** on the left menu, then click **"Create API key"**.
4. Copy the long string of letters and numbers that appears.
5. Open **`openclaudia-gemini.html`** (or `openclaudia-power-core-v3.html` with **Google Gemini** selected) and paste that key into the **API Key** box at the top of the page.

#### Method 2: OpenRouter (Access Multiple Free AI Models)
1. Go to [OpenRouter.ai](https://openrouter.ai/) and create a free account.
2. Click your profile icon in the top right -> **Keys** -> **Create Key**.
3. Copy the key and paste it into **`openclaudia-openrouter.html`**.
4. Make sure a free model (such as `openrouter/free`) is selected in the dropdown menu.

*(Note: If you already pay for accounts with Claude, OpenAI, Grok, Venice, Mistral, Perplexity, DeepSeek, Groq, Cohere, Together, or Fireworks, you can grab an API key from their developer dashboards and use their matching OpenClaudia file!)*

---

## 4. Step-by-Step Tour of Your Workspace

Once you open an OpenClaudia HTML file, the screen is divided into **4 simple areas**:

### 1. The Top Bar (Settings & AI Brain)
* **Model Dropdown:** Lets you pick which version of the AI you want to use. ("Flash" or "Mini" models are super fast; "Pro" or "Large" models think deeper for complex tasks.)
* **API Key Box:** Where you paste your key. Once you paste it, your browser remembers it automatically for next time.
* **Special Toggles (varies by edition):** Some editions include handy switches like **Web Search** (lets the AI look up live info on the internet) or **Extended Thinking** (gives the AI extra time to plan complex answers).

### 2. The Left Sidebar (Your Marketing Skills)
This is your menu of built-in marketing experts. Click any skill to select it:
* **SEO Content Audit:** Finds keywords and improves your webpage's Google ranking.
* **Viral Blog Post:** Writes a complete, well-organized article with headings and bullet points.
* **7-Day Social Calendar:** Creates a full week of posts for LinkedIn, X (Twitter), and Instagram.
* **High-Converting Ads:** Writes 3 different ad styles so you can test which one gets more clicks.
* **Landing Page Copy:** Writes headlines, benefits, FAQs, and call-to-action buttons for a website.
* **Cold Outreach / Email Sequences:** Drafts persuasive emails to customers or leads.

### 3. The Brand Profile (Set It Once, Save Time Forever)
Look for the **Brand Profile** button or panel. Here you can type in:
* **Brand / Business Name** (e.g., *Sunny Side Bakery*)
* **Target Audience** (e.g., *Busy parents looking for healthy breakfast options*)
* **Brand Tone** (e.g., *Warm, friendly, and upbeat*)

Once saved, OpenClaudia **automatically** includes these details every time you run a skill—so you never have to repeat yourself!

### 4. The Bottom Input Box & Main Output Screen
* **Bottom Box:** Type what you want help with in plain English. Example: *"Write a launch announcement for our new gluten-free sourdough bread."*
* **Run Skill Button:** Click this (or press Enter/Ctrl+Enter) and watch the AI generate your marketing content in the large center window.

---

## 5. Handy Power Features Made Simple

Even though OpenClaudia is easy to use, it includes a few "pro" buttons that save you lots of copy-pasting:

* **Copy / Download `.md`:** When you like what the AI wrote, click **Copy** to paste it into Word/Google Docs, or click **Download** to save it straight to your computer.
* **Chain Output -> Next Skill:** Want to turn an SEO outline into a full blog post, and then turn that blog post into social media tweets? Click **Chain Output**! It takes the AI's finished answer and puts it right into your input box so you can run the next skill on it.
* **Run History:** Accidentally clicked away from a great answer? Open your **History** panel to view or restore previous results from your session.
* **Edit Skill Prompt (`SKILL.md`):** Curious how the AI knows what to do? Click **Edit Prompt** to read or tweak the behind-the-scenes instructions for any skill, or create your own custom button!

---

## 6. Troubleshooting & Frequently Asked Questions

### "It says 'Please enter an API key' or gives an 'Invalid API Key' error."
* Make sure you copied the **entire** key with no extra spaces at the beginning or end.
* Make sure you are using the matching file for your key (for example, a Google Gemini key will only work when **Google Gemini** is selected, not Claude or Grok).

### "I see an error about 'Quota' or 'Rate Limit'."
* Free AI keys have limits on how many requests you can send per minute. Wait 30 to 60 seconds and click **Run Skill** again.

### "Where is my data stored? Is it private?"
* All your settings, Brand Profile, custom skills, and API key are stored **locally in your own web browser** (`localStorage`). Nothing is sent to an OpenClaudia server—your prompts go directly from your browser to the AI provider you chose (like Google or OpenRouter).
* *Note:* If you clear your browser's cookies/site data or switch to a different browser, you will need to paste your API key again. (Use the **Backup / Export JSON** button in the Power Core editions if you ever want to save your custom skills to a file!)

### "Can I share these HTML files with a friend or coworker?"
* **Yes!** You can email any `.html` file to a coworker or put it on a shared drive. Your personal API key is **not** saved inside the `.html` file itself, so your account stays completely safe when sharing the file.
