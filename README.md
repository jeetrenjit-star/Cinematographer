# Cinematographer AI — by Lumeon Productions

A PWA shot planning and analysis tool powered by Google Gemini API.

## Features

- **15-section shot analysis** — lens, lighting blueprint, camera settings, color strategy, film references, anti-patterns, and alternatives
- **Smart re-parse** — edit your shot list and only changed/new shots get re-analyzed; unchanged shots keep their existing analysis
- **Project Manager** — auto-saves every project locally; save, load, and switch between multiple projects; export/import as JSON to share with collaborators
- **Auto-save** — saves on every state change, every 30 seconds, and when the screen locks or the app is backgrounded
- **Analyze All** — one button processes every unanalyzed shot sequentially with a live progress bar
- **15 reference tip categories** — shot sizes, angles, composition, lenses, aperture, lighting, portrait patterns, color, genre, emotion mapping, depth, movement, directors, Sony Cinema Line, mistakes
- **Knowledge base from 6 volumes** on the craft of cinema
- **11 Gemini models** — 2.5 Pro, 2.5 Flash, 2.5 Flash Lite, 2.0 Flash, 2.0 Flash Lite, 3.5 Flash, 3.5 Flash Lite, 3.1 Pro, 3.5 Pro, 1.5 Pro, 1.5 Flash
- **Up to 5 API keys** with auto-rotation on quota limits
- **Installable PWA** — add to home screen on iOS and Android

## Quick Start

1. Get a free Gemini API key at [aistudio.google.com](https://aistudio.google.com/app/apikey)
2. Open the deployed app → tap **⚙ API Keys** → paste your key
3. Set your project name, type, and genre
4. Confirm or edit your gear kit
5. Paste your shot list and hit **Parse**
6. Tap any shot card to analyze it, or hit **⚡ Analyze All**

## Deploy to Netlify

Drag and drop this folder (or zip) onto [netlify.com](https://netlify.com) → Add new site → Deploy manually.

## Deploy to GitHub Pages

1. Push this folder to a GitHub repo
2. Settings → Pages → Branch: `main` → Folder: `/ (root)` → Save

## Install as PWA (after deploying)

**Android:** Open in Chrome → three-dot menu → "Add to Home screen"  
**iPhone:** Open in Safari → Share button → "Add to Home Screen"

## Shot list formats

**Format A — Structured:**
```
Scene 1, Shot 1
Location: INT. OFFICE - NIGHT, Framing: MCU, Angle: Eye Level, Lens: Sigma 30mm, Camera: FX30
Sarah stares at the email. Her hand trembles.
```

**Format B — Classic:**
```
SCENE 1 — INT. OFFICE - NIGHT
Shot 1 — MCU — Sarah stares at the email, hand trembling.
```

**Freeform:** Any format — AI parses it automatically (requires API key).

## Project sharing

Export any project as a `.json` file from 📁 Projects → ↓ Export JSON.  
Import on another device or share with a collaborator — all analyses are included, nothing needs to be re-run.
