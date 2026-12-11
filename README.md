# WebMorrow — Royal Cinematic Wedding Invitation

An immersive, mobile-first Indian royal wedding invitation for **Aarav Verma & Meera Sharma** — designed as a cinematic invitation experience rather than a conventional website.

## Highlights

- Direct cinematic opening with Lord Ganesha and `ॐ गणेशाय नमः`
- Portrait-first 9:16 video presentation with uncropped media framing
- Royal palace gateway scene with cinematic door treatment
- Animated Sandesh invitation scroll with draggable/tap-to-open ribbon
- Centralized ceremony manifest for Haldi, Mehndi, Sangeet, Wedding and Reception
- Automatic ceremony video rotation with offscreen video pausing
- Royal typography using Great Vibes, Cinzel Decorative, Cormorant Garamond, Jost and Tiro Devanagari Hindi
- Countdown, itinerary, finale lantern interaction and responsive mobile layout
- Reduced-motion support and no framework/build dependency

## Run locally

```bash
python3 -m http.server 4173
```

Open `http://127.0.0.1:4173`.

## Customize

Ceremony data and dates are centralized near the top of `app.js` in the `wedding` object. Update the video filenames and wedding details there, then replace media under `AI-Assets/Videos` while preserving referenced filenames.

Names and dates visibly baked into supplied AI-generated videos cannot be changed through JavaScript configuration alone; those videos must be regenerated or edited separately.

## Media

The supplied cinematic MP4 assets `01-divine-ganesha.mp4` through `10-forever-together.mp4` are preserved. An optional licensed soundtrack can be placed at `AI-Assets/Audio/royal-wedding.mp3`. Do not add unlicensed commercial music.

## Deployment

Deploy the repository as a static site on Vercel, Netlify or GitHub Pages. On Vercel, select the **Other** framework preset, leave the build command empty and use the repository root as the output directory.

## Demo limitations

- RSVP responses are local demo data and are not delivered to the couple.
- Lantern blessings are local demo interactions until a backend is configured.
- The venue is fictional demo data: Royal Heritage Palace, Indore.
- No unlicensed Bollywood soundtrack is bundled.

## Project structure

```text
index.html       Invitation markup and media references
style.css        Royal visual system and responsive animations
app.js           Interactions, countdown, video control and configuration
AI-Assets/       Supplied video and image assets
```

Crafted with love and technology by WebMorrow.
