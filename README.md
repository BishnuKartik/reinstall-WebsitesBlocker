# FocusAI — Website Blocker & Deep Insights

A small, static landing page for **FocusAI**, a browser extension for website blocking and focus management. This page is designed for people who have uninstalled the extension: it explains the available features, collects optional feedback, and links to the browser extension stores.

> **This repository contains the landing page only.** It does not contain the FocusAI browser-extension source code.

## What the page includes

- A responsive overview of FocusAI features, including site blocking, focus modes, schedules, usage limits, and productivity insights.
- An embedded feedback form for users who choose to share why they uninstalled.
- Links to FocusAI listings on the Chrome Web Store and Microsoft Edge Add-ons.
- Developer profile and contact links.

## Preview locally

No build tools or dependencies are required. Clone or download the repository, then open `index.html` in a browser. For a local web-server preview, run:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Landing page markup, styles, and small page scripts |
| `logo.png` | FocusAI logo used on the page |
| `chrome.png` | Chrome store icon |
| `edge.png` | Microsoft Edge icon |
| `developer.png` | Developer profile image |

## Links

- [Find FocusAI on the Chrome Web Store](https://chromewebstore.google.com/search/bishnukartik?hl=en-US&utm_source=ext_sidebar)
- [Find FocusAI on Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/search?developer=BishnuKartik)
- [Developer on LinkedIn](https://www.linkedin.com/in/bishnukartik-sah-696244275/)
- [Developer on Facebook](https://www.facebook.com/shah.bishnu.508739/)

## External services

The page embeds a Google Form for feedback and loads web fonts from Google Fonts. Those services require an internet connection. The extension's own privacy and offline behavior are separate from this landing page.
