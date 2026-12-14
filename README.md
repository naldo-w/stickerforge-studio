# StickerForge Studio

A single-file, fully client-side web tool that converts **pixel-art GIFs** into the
sticker formats each messaging platform demands — and converts **Telegram TGS
stickers** back into raster formats for use on every other platform.

No build step, no server, no upload. Open `index.html` and work.

---

## Why

Pixel-art animations are usually drawn as GIFs, but no major messaging platform
accepts GIF stickers directly — each demands its own format, canvas and size
limit. Converting by hand means juggling several command-line tools and losing
crisp pixels along the way.

StickerForge Studio does it in the browser with nearest-neighbour scaling, so
pixels stay square: no ghosting, no resampling blur, original frame timing
preserved.

## What it does

**GIF converter** — drop pixel-art GIFs; each file gets its own panel with live
previews of every output:

| Output | Target | Canvas | File |
| --- | --- | --- | --- |
| `TGS` | Telegram | 512 × 512 | `name.tgs` |
| `512APNG` | Signal (and any APNG sticker platform) | 512 × 512 | `name.png` |
| `512PNG` | static sticker / thumbnail | 512 × 512 | `name.png` |
| `512PNG NO PADDING` | static sticker, cropped to content | content bounds | `name.png` |

**TGS converter** — drop Telegram `.tgs` stickers to get the raster versions:

| Output | Canvas | File |
| --- | --- | --- |
| `512APNG` | 512 × 512 | `name.png` |
| `512PNG` | 512 × 512 (pick first / middle / last / any frame) | `name.png` |
| `512PNG NO PADDING` | content bounds | `name.png` |

APNG is exported with a `.png` extension — it is a valid PNG, and sticker
platforms accept it under that name. Every file keeps the source name; outputs
are separated by ZIP folder: `APNG/`, `512PNG/`, `512PNGNOPADDING/`, `TGS/`.

**JSON → TGS** — the button in the top bar opens a converter: drag Lottie `.json`
files onto the window, get gzipped Telegram `.tgs` files back (per-file download,
or all as a ZIP).

## Platform specs

| Platform | Animated format | Canvas | Size limit |
| --- | --- | --- | --- |
| [Telegram](https://core.telegram.org/animated_stickers) | TGS (Lottie) | 512 × 512 | ≤ 64 KB |
| [Signal](https://support.signal.org/hc/en-us/articles/360031836512-Stickers) | APNG | 512 × 512 | ≤ 300 KB (max 3 s) |

## Usage

1. **Add** — drop GIFs or `.tgs` files anywhere on the page. One panel per file.
2. **Review** — each panel shows source info and live previews of every output.
3. **Tune** — set defaults in Settings; override scale, FPS, frame range, loops
   or the PNG frame inside any panel.
4. **Export** — per output, per file, or all at once as a ZIP.

## Privacy

All conversion runs locally in the browser. **Your files are never uploaded.**
The only network requests the page makes are:

- Google Fonts (Faculty Glyphic, Sometype Mono)
- for TGS *input* only: a one-time `lottie-web` fetch from a CDN

## Running locally

It is one static HTML file. Either open `index.html` directly, or serve it:

```sh
python3 -m http.server 4173
# → http://localhost:4173
```

## Under the hood

- **APNG** — full-frame reconstruction (GIF disposal methods resolved, so no
  ghosting), timing preserved, transparent centered canvas, palette + delta +
  adaptive-filter compression.
- **TGS** — pixels emitted as vector rects, one precomp reused across 2 layers.
  The second copy is nudged by 0.4 px so the overlap fills the hairline seams
  that anti-aliased Lottie renderers show between adjacent rectangles.
- **PNG** — palette + adaptive filter, transparent background.
- **TGS input** — `lottie-web` renders each frame to an off-screen canvas at
  512 × 512; frames are then assembled into the raster outputs above.

## Tools & acknowledgements

Built on the methods of:

- [pixelart2tgs](https://github.com/sliva0/pixelart2tgs) by **sliva0** — the TGS
  vector-rect approach
- [apngasm](https://github.com/apngasm/apngasm) — APNG delta frames
- [oxipng](https://github.com/shssoichiro/oxipng) — PNG adaptive filtering
- [Lottie](https://airbnb.io/lottie/) — the animation format behind TGS

Type: [Faculty Glyphic](https://fonts.google.com/specimen/Faculty+Glyphic) and
[Sometype Mono](https://fonts.google.com/specimen/Sometype+Mono) via Google
Fonts. UI: BatchFrame Design System.

Thanks to the open-source community for making local, serverless tools like this
possible.

## Author

**Naldo Wong** — [@naldo.design](https://www.instagram.com/naldo.design)

## License

Copyright © 2026 Naldo Wong.

This program is free software: you can redistribute it and/or modify it under
the terms of the **GNU General Public License v3.0** as published by the Free
Software Foundation, either version 3 of the License, or (at your option) any
later version.

You may study, share and adapt this tool — derivative works must remain under
the same license. It is distributed in the hope that it will be useful, but
**without any warranty**; without even the implied warranty of merchantability
or fitness for a particular purpose.

See [`LICENSE`](LICENSE) for the full text, or
<https://www.gnu.org/licenses/gpl-3.0.html>.
