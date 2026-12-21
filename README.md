# BahrBot — Safety & Training Assistant

BahrBot is a lightweight web prototype for **Bahr Brothers Manufacturing, Inc.** that helps shop-floor employees quickly look up Lockout/Tagout (LOTO) procedures, PPE requirements, emergency action plans, and OSHA compliance references.

## Quick Start (No API Key Required)

This repository is configured for **zero-friction testing**—no API keys, build steps, or backend servers are required.

1. **Local:** Clone or download the repo and open `index.html` in any modern browser.
2. **GitHub Pages:** Enable GitHub Pages on the `main` branch (`Settings → Pages`) to share a live test URL with reviewers.

## What's Included

* **Client-Side Knowledge Engine (`queryBahrBot`):** Deterministic keyword and equipment-tag matching against the embedded safety knowledge base (LOTO for `GRDC-1`, `GRDC-2`, `SB-1`, `SB-2`; Shakeout PPE; Emergency Action Program; Authorized LOTO Personnel; OSHA 1910.147, 1910.1200, and Top 10).
* **Source Citations:** Every response displays the exact source document, folder path, document type, and equipment tag in the right-hand panel.
* **Built-In Tester Feedback:**
  * Testers can rate any answer with **👍 Yes / 👎 No** and attach an optional note.
  * The **Feedback** button in the header opens a log where testers can submit general notes and export all feedback as **CSV** or **JSON**.

## Architecture Notes for the Engineering Team

* **Moving to a Live LLM (Production):** Do **not** restore client-side API keys. Replace the `queryBahrBot(userQuery)` function in `index.html` with a `fetch()` call to a lightweight backend proxy (e.g., Cloudflare Worker, Vercel Function, or Express API) that holds the LLM API key server-side.
* **Branding:** The header currently uses a lightweight CSS monogram (`BB`). Replace `.bb-logo` with an external `<img src="assets/logo.png">` when adding official brand assets.
* **Security:** All dynamic text is rendered via `textContent` to prevent XSS. No proprietary data or credentials are stored in this repository.
