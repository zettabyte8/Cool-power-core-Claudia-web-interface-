# 🌐 How to Enable GitHub Pages (Zero-Download Live Link)

Follow these simple steps to turn on **GitHub Pages** for your `Cool-power-core-Claudia-web-interface-` repository so anyone can open and use OpenClaudia directly in their web browser without downloading a ZIP file.

---

## Step 1: Open Your Repository Settings
1. Go to your repository on GitHub:  
   `https://github.com/zettabyte8/Cool-power-core-Claudia-web-interface-`
2. Click the **Settings** tab in the top navigation bar of your repository (near the far right).

---

## Step 2: Open the Pages Menu
1. Look at the left-hand sidebar.
2. Scroll down to the **Code and automation** section and click **Pages**.

---

## Step 3: Select Your Publishing Source
1. Under **Build and deployment**, look for the **Source** dropdown menu.
2. Choose **Deploy from a branch** *(or select **GitHub Actions** if you have already placed `deploy-pages.yml` inside `.github/workflows/`)*.

---

## Step 4: Choose Your Branch & Folder
1. Under the **Branch** section:
   * Click the first dropdown (`None`) and select **`main`**.
   * Keep the second folder dropdown set to **`/ (root)`**.
2. Click the **Save** button.

---

## Step 5: Copy Your Live Zero-Download Link
1. Wait **1 to 3 minutes** for GitHub to build and publish your site, then refresh the **Pages** settings page.
2. A banner will appear at the top saying:  
   > **Your site is live at `https://zettabyte8.github.io/Cool-power-core-Claudia-web-interface-/`**
3. Copy that URL and paste it into your repository's **About** section (gear icon on the main repo page) and your `README.md` so visitors can launch `index.html` with a single click!

---

## Quick Troubleshooting
* **404 Page Not Found:** Make sure `index.html` is located in the root folder of your `main` branch (not inside a subfolder) and wait 2–3 minutes after clicking Save.
* **Updating Your Live Site:** Whenever you upload or edit `.html` files on the `main` branch, GitHub Pages automatically updates your live link within 1–2 minutes.
