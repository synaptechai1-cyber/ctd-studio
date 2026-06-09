# CTD Africa — Content Studio

AI-powered market content generator. Creates posters, social captions, reel scripts and email newsletters for any business. Built as a PWA — installs on phone like a native app.

## Deploy to Cloudflare Pages (free)

### 1. Push to GitHub
```bash
git init
git add .
git commit -m "initial"
git remote add origin https://github.com/YOUR_USERNAME/ctd-africa-studio.git
git push -u origin main
```

### 2. Connect to Cloudflare Pages
1. Go to [pages.cloudflare.com](https://pages.cloudflare.com)
2. Click **Create a project** → **Connect to Git**
3. Select your `ctd-africa-studio` repo
4. Build settings:
   - **Framework preset:** None
   - **Build command:** _(leave blank)_
   - **Build output directory:** `/` (or leave blank)
5. Click **Save and Deploy**

Your app will be live at `https://ctd-africa-studio.pages.dev` in ~30 seconds.

### 3. Custom domain (optional)
In Cloudflare Pages → Custom domains → add `studio.ctd-africa.com` (or similar).

---

## Install on phone

### Android (Chrome)
1. Open the app URL in Chrome
2. Tap the **⋮ menu** → **Add to Home screen**
3. Done — it installs like a native app

### iOS (Safari)
1. Open the app URL in Safari
2. Tap the **Share button** (box with arrow)
3. Scroll down → **Add to Home Screen**
4. Done

---

## Setup & usage

1. Open the app → tap **⚙️ Setup** tab
2. Fill in your business name, industry, voice, and USP
3. Paste your **Anthropic API key** (`sk-ant-…`) — get one at [console.anthropic.com](https://console.anthropic.com)
4. Toggle which platforms you post to
5. Switch to any tab and start generating:
   - **🎨 Poster** — SVG poster with live preview, colour themes, download
   - **✍️ Captions** — Platform-specific captions + hashtags for all channels
   - **🎬 Reels** — Scene-by-scene reel scripts with hooks and audio suggestions
   - **✉️ Email** — Full email with subject line, body, CTA — copy as text or HTML
   - **📅 Calendar** — Schedule content, view in monthly calendar

## Buffer integration
Each generated piece has a **🔗 Queue in Buffer** button that opens Buffer's composer pre-filled with your content. Free Buffer tier supports Instagram, Facebook, X, and LinkedIn scheduling.

---

## File structure
```
ctd-africa-studio/
├── index.html       # Main app
├── manifest.json    # PWA manifest
├── sw.js            # Service worker (offline support)
└── icons/
    ├── icon-192.png
    └── icon-512.png
```

## Requirements
- Anthropic API key (pay-as-you-go, ~$0.01–0.03 per generation)
- Modern browser (Chrome, Safari, Firefox)
- Internet connection for AI generation

---
© 2025 CTD Africa
