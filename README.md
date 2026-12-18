# Lipik Studio

Premium web page for making Lipik keyboard themes — colours, per-key paint,
background photo, spacebar photo,
special-key colours (spacebar / Enter / ?123), letter font picker, icon style
(Material / Holo / Rounded, the app's exact sets), day/night variants — and sharing them as `.lipiktheme`
files.

Live: https://lipikstudio.pages.dev/ and
https://lipiklab.github.io/lipikstudio/

- `index.html` — the whole page, one self-contained file, published minified.
  The readable source is kept locally (not published) at
  `~/workspace/lipik-studio-source/index.src.html`; edit that, then run
  `node build.mjs` there to regenerate this `index.html`. Do not edit the
  minified file directly.
- `THEME-FORMAT.md` — the `.lipiktheme` format contract. The app importer
  must implement it identically (WYSIWYG).

## Rules baked in

- Import/export changes colours, background, letter font and icon style only — never key shape/size,
  keyboard height, style, or any app setting. `suggestedStyle` is info only.
- Preview keyboard is built from the app's own measurements at fresh-install
  defaults (100% height): Bangla / Phonetic / English boards, all four
  styles (Flat, Bordered, Rounded, Mechanical) as preview only.
- Generic presets only; signature designs stay inside the app.
- Background photo capped at 500 KB, spacebar photo at 100 KB,
  both auto-downscaled on the page.
- Import validates everything before applying; a bad file changes nothing.
- English UI, light/dark page modes, harmony
  suggestions, mobile sticky preview, preset search and favourites, undo/redo buttons.

## Privacy

Everything runs on the visitor's device. Photos and themes are never sent
anywhere; there are no trackers and no external requests at all — every
font is self-hosted from this repository (fonts/).
