# Type Garden

A creative-coding playground that turns typed words into animated floral typography. Customize the artwork, experiment with color and motion, and export the result.

[Open the live demo](https://my-type-garden.vercel.app/)

## Run locally

```sh
git clone https://github.com/evil-git/beautiful-text.git
cd beautiful-text
python -m http.server 8000
```

Open http://localhost:8000. There is no build step or server-side database. Google Fonts are loaded remotely, so an internet connection is useful for the intended typefaces.

## Explore

- Type a short word or phrase to grow the garden.
- Open **Tune** to experiment with flower styles and fonts.
- Toggle pollen, grain, motion, and sound to suit your artwork.
- Regrow the garden for a different arrangement.
- Export PNG or SVG; the video recorder and PNG-frame ZIP offer additional ways to capture animations.

The video format depends on browser recording support. Use a share link only for text and settings you are comfortable sharing.

## Smoke-test checklist

- Type, edit, and delete a short phrase and verify the visual updates.
- Change the flower style and font and check that the controls stay responsive.
- Toggle visual effects and regenerate the composition.
- Export PNG and SVG and open both files.
- When supported, record a short animation or export a PNG-frame ZIP.
- Repeat basic typing and export checks in a mobile viewport.

All application code is in `index.html`. The renderer uses browser APIs, so performance varies by device and complexity of the artwork.
