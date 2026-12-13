# AI Master World — V5.2.2 Audio Update

Astro static site. Run:

```bash
npm install
npm run dev
npm run build
npm run preview
```

## Audio
- Includes a locally hosted 32-second looping cinematic control-room music track at `public/audio/control-room-ambience.wav`.
- Sound defaults to ON unless the visitor previously saved it OFF.
- Music volume is set to 78%; click effects are boosted.
- Music pauses when the browser tab is hidden and resumes when visible.
- Browser autoplay policies can block sound before the first user gesture. The site attempts autoplay immediately and automatically retries on the first click/tap/key press; the visitor does not need to press the sound toggle.
- The header toggle remains available to mute/unmute and the preference is saved locally.
# ai-master-world
