# Notes

- One static file (`game/index.html`, ~23 KB): the harbor is painted twice per frame by the same
  seeded canvas routine (`drawScene`), so the panels are pixel-identical except the 10 planted
  differences, each gated on the panel variant flag. No images, fonts, libraries or network.
- Differences: moon crescent/full, balloon colours, bird count, clock time, lighthouse beam,
  rooftop cat, one lit window, sail colours, one lantern colour, café/tea sign.
- Guessing accepts clicks on either panel (nearest unfound difference within its radius);
  markers ring the spot on both panels with a check badge and pop animation. HUD shows
  still-hidden counter, found x/10, timer, score, mistakes, progress pips.
- Wrong guess: red X, +5 seconds, -50 points, combo reset. Hint (3): dashed golden ring pulses
  around a random unfound difference on both panels, -150 points. Combo scoring 200+25/combo,
  win time bonus. Keyboard: arrows + Enter/Space, H, R. Sound: WebAudio oscillator chimes.
- Screenshot states are real game states via query params (`?found=6&time=112&miss=1&hint=1`,
  see `shots.json`), rendered in headless Chromium at 1280x840, saved as JPEG under 256 KiB.
- `vendor/makefun-game.ts` copied unchanged from the official kit (sha256 matches the kit
  manifest for this competition); `main.ts` copies game/ + screenshots/ to /output and writes
  dossier.json via the vendored `buildDossier`.
