<div align="center">

<img src="docs/royal-preview.svg" alt="Aarav and Meera — Royal Cinematic Wedding Invitation" width="100%" />

<h1>WebMorrow · The Royal Wedding Edition</h1>

<p><em>An invitation beyond imagination.</em></p>

<a href="https://weddinginvitation-phi-gray.vercel.app">Live Experience</a> · <a href="https://github.com/khushisoni2004/wedding_invitation">Source Repository</a>

</div>

## The experience

This is a portrait-first, cinematic Indian royal wedding invitation for **Aarav Verma & Meera Sharma**. It is designed to feel like a handmade royal invitation coming alive through real wedding cinema, parchment, silk, palace light and subtle interactive motion.

## Crafted into the invitation

| Chapter | Experience |
| --- | --- |
| Divine opening | Direct Ganesha footage with `ॐ गणेशाय नमः` and cinematic reveal typography |
| Royal gateway | Palace gateway film with warm architectural grading and spatial depth |
| Royal Sandesh | Animated parchment, wooden rollers, ribbon pull and invitation reveal |
| Wedding universe | Haldi, Mehndi, Sangeet, Wedding and Reception films with distinct moods |
| Finale | Forever Together film with an interactive blessing lantern |

### Visual language

- Royal wine, deep burgundy, antique champagne gold and warm ivory
- Great Vibes, Cinzel Decorative, Cormorant Garamond, Jost and Tiro Devanagari Hindi
- Portrait-first `9:16` cinematic framing with uncropped mobile video
- Royal parchment, sandalwood, velvet, brass and palace-inspired gradients
- Reduced-motion support and offscreen video pausing

## Run locally

```bash
python3 -m http.server 4173
```

Open `http://127.0.0.1:4173`.

No framework install or build step is required. The project is intentionally lightweight static HTML, CSS and JavaScript so it can be hosted anywhere.

## Customize for a new couple

Wedding data and ceremony metadata are centralized near the top of [`app.js`](app.js) in the `wedding` object. Replace the MP4 files under [`AI-Assets/Videos`](AI-Assets/Videos) while keeping the configured filenames, or update the manifest references.

Names and dates baked into AI-generated video pixels cannot be changed through configuration alone; those clips need to be regenerated or edited separately.

## Media manifest

```text
01-divine-ganesha.mp4
02-royal-gateway.mp4
03-bride-groom-varmala.mp4
04-royal-invitation-final.mp4
05-golden-haldi.mp4
06-emerald-mehndi.mp4
07-musical-sangeet.mp4
08-sacred-wedding.mp4
09-grand-reception.mp4
10-forever-together.mp4
```

An optional licensed/original soundtrack can be placed at `AI-Assets/Audio/royal-wedding.mp3`. Do not add unlicensed commercial music.

## Deploy to Vercel

This repository is already deployed as a static Vercel project:

**Production:** https://weddinginvitation-phi-gray.vercel.app

For a new deployment, import the repository into Vercel, choose the **Other** framework preset, leave the build command empty and use the repository root as the output directory.

## Honest demo notes

- RSVP behavior is local demo functionality and does not message the couple.
- Lantern blessings are local demo interactions until a backend is connected.
- Royal Heritage Palace, Indore is fictional demo venue data.
- No unlicensed Bollywood soundtrack is bundled.

## Project structure

```text
index.html       Invitation markup and media references
style.css        Royal visual system, portrait layout and animation
app.js           Scene interactions, countdown and video control
AI-Assets/       Supplied cinematic videos and invitation artwork
docs/            Animated README artwork
```

<div align="center"><sub>Crafted with love and technology by WebMorrow.</sub></div>
