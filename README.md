# MindfulMentor Static Page 🌙🧘‍♂️

A friendly, clean **static landing experience** for MindfulMentor—built with plain **HTML + Tailwind (CDN) + Vanilla JavaScript**.

This repo is designed to be easy to host on any static platform (GitHub Pages, Netlify Static Sites, etc.) and quick to customize.

---

## ✨ What’s inside

### 1) `index.html` — Main landing page
A full “MindfulMentor” landing with:
- **Calm, glassy UI theme** (smooth gradients + glow)
- **Interactive breathing reset** (2-minute style session)
- **Mood reset** (quick “choose how you feel” buttons)
- **Mindful AI Chat widget modal** (front-end demo UI)
- **Mindful Humor Break** using **JokeAPI** ✅
- **Community challenges** call-to-action sections
- **Cookie consent + Privacy / Terms / Data Rights modals**

### 2) `joke-generator.html` — Standalone Joke Generator page
A simpler page focused on humor:
- “Get a Joke” button
- Share / copy controls (depending on the JS implementation)
- Recent joke history
- Uses **JokeAPI** for joke fetching

---

## 🚀 Live behavior (important notes)

### External APIs
- **JokeAPI**: `https://jokeapi.dev/`
  - The joke generator pages fetch jokes directly from the browser.

### Styling dependencies
- **Tailwind via CDN** (in `index.html`)
- **Inter font** via Google Fonts

---

## 🧩 Expected file structure

Because these pages are standalone HTML, the assets they reference must exist in the right folders.

### For `index.html`
- Works as-is in this repo because its styling + JavaScript are embedded in the file.

### For `joke-generator.html`
This file expects external assets:
- `css/joke-generator.css`
- `js/joke-generator.js`

If you move `joke-generator.html` into a different repository, make sure those folders (and files) are copied over too—otherwise you’ll see an unstyled page and/or missing functionality.

---

## 🛠️ Getting started

### Prerequisites
- Any modern web browser

### Run locally
No build step is required.
1. Clone the repo
2. Open `index.html` in your browser (or use a simple static server if you prefer)

---

## 🎛️ Customization tips

- **Hero text / CTA buttons**: edit the copy inside `index.html`
- **Instagram links & handle**: search for `mindfulmentor_ai`
- **Breathing flow**: adjust the cycle timing logic in the embedded script in `index.html`
- **Joke Generator UI / behavior**:
  - Update `js/joke-generator.js`
  - Update styles in `css/joke-generator.css`

---

## 🔗 Hosting

Works well on:
- Netlify (static)
- GitHub Pages
- Any static hosting provider

---

## 📜 License
Add your license file (or link to it) before publishing.

---

## 🤝 Contributing
If you want to improve the UI, add features, or fix the JokeAPI integration, open an issue or submit a pull request.

