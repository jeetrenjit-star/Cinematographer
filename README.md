# Cinematographer AI

A shot planning and analysis tool powered by the Google Gemini API.

## Features

- 15-section shot analysis — lens, lighting blueprint, camera settings, color strategy, film references, anti-patterns, and alternatives
- Knowledge base built from a 6-volume series on cinema craft (composition, lighting, lenses, story structure, dialogue, Sony Cinema Line)
- 15 reference tip categories covering shot sizes, angles, composition, focal length psychology, portrait lighting, genre specs, emotion-to-technique mapping, and more
- Gear-aware: all recommendations built around your specific cameras, lenses, lights, and modifiers
- Sony Cinema Line specific: FX30 crop math, FX3 low-light settings, S-Log3 workflow, base ISO discipline
- 9 Gemini models including 2.5 Pro, 2.5 Flash, 3.5 Flash
- Up to 5 API keys with auto-rotation on quota limits

## Setup

1. Get a free Gemini API key at [aistudio.google.com](https://aistudio.google.com/app/apikey)
2. Open the app and click **⚙ API Keys**
3. Paste your key and click **Set Active**

## Deploy to Netlify

**Drag & drop:** Go to [netlify.com](https://netlify.com) → Add new site → Deploy manually → drag the project folder (or zip).

**Git:** Connect this repo to Netlify. It will auto-deploy on every push to main.

## Deploy to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Source: **Deploy from a branch** → Branch: `main` → Folder: `/ (root)`
4. Save. Your site will be live at `https://yourusername.github.io/your-repo-name`

## Local development

No build step required — it is a single HTML file.

```bash
# Option 1: Python
python3 -m http.server 8080

# Option 2: Node
npx serve .
```

Then open `http://localhost:8080`

## Shot list formats

**Format A — Structured (recommended):**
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

## Knowledge base

Built from 6 volumes on the craft of cinema:
- Vol. 1: The Director's Eye — shot sizes, angles, composition, director signatures
- Vol. 2: Light & Shadow — three-point system, hard/soft light, color temperature, portrait lighting
- Vol. 3: The Glass — focal length psychology, aperture as emotion, depth of field, vintage glass
- Vol. 4: The Blueprint — three-act structure, Save the Cat beats, character arc
- Vol. 5: The Voice — subtext, iceberg principle, what the camera shows that dialogue cannot
- Vol. 6: Sony Cinema Line — FX30/FX3/FX6 specs, S-Log3 workflow, base ISO discipline, director emulation
