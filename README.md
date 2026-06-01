# SpriteMaster | Plist & Sprite Sheet Viewer

A modern, browser-based tool to inspect **Cocos2d-style texture atlas** `.plist` files and their matching **sprite sheet** images. No build step or server required.

## Features

- **Atlas viewport** — Full-sheet preview with per-frame highlights and overlap conflict zones.
- **Frame sidebar** — Search, frame count, and quick selection; warnings for uncertain layout (`?`) or overlapping rects (`!`).
- **Live preview** — Cropped frame with correct rotation; download the current frame as PNG.
- **Frame data** — Position, output size, **Swap** width/height, and `rotated` handling.
- **Atlas layout (Cocos2d rotated)** — Auto-detects **direct** vs **swapped** packing; manual toggle when detection is ambiguous.
- **Overlap repair** — Detects frames sharing the same atlas cell; copy atlas rect from a reference frame.
- **Animation player** — Clip dropdown (auto-detected groups), play/pause, FPS (1–60), timeline, keyboard shortcuts (`←` `→` `Space`, `/` for search).
- **Atlas navigation** — Fit / 1:1 / zoom, mouse wheel, drag to pan.
- **Smart load** — Pairs `.plist` + image by base name; warns if `metadata.size` ≠ image dimensions.
- **Drag & drop** — Load `.plist` and image (PNG, JPG, etc.) anywhere on the page.
- **Export**
  - **Export ZIP** — Download all frames in one `{name}_frames.zip` (progress UI).
  - **Export JSON** — [TexturePacker](https://www.codeandweb.com/texturepacker)-compatible atlas JSON for **PixiJS** and **Phaser 3**, including auto-detected `animations` from numbered frame names (e.g. `walk_01`, `walk_02`).
  - **Save plist** — Download an updated `.plist` (works when opening `index.html` as a local file).
- **Zero install** — Single `index.html`; runs entirely in the browser (CDN: Tailwind CSS, Lucide icons).

## Quick start

1. Open [`index.html`](index.html) in a modern browser.
2. Drag and drop your `.plist` and the matching sprite sheet image onto the page.
3. Pick frames in the sidebar; use the atlas viewport and preview panels to verify crops.
4. Optionally adjust layout or overlapping frames, then use **Save plist**, **Export JSON**, or **Export ZIP**.

Sample plists are in [`test/`](test/) for trying the viewer without your own assets.

## UI overview

| Area | Purpose |
|------|---------|
| Header | Export All, Export JSON, Save plist |
| Sidebar | Search, frame list, texture metadata |
| Atlas viewport | Full sheet + selection highlight |
| Preview | Single-frame crop and **Save** PNG |
| Animation player | Timeline and FPS when frames are loaded |
| Frame data | Pos/size, layout toggle, overlap align |

## Tips

- **Uncertain layout** — For rotated Cocos2d frames, use **Toggle layout (direct ↔ swapped)** in Frame data, then **Save plist**.
- **Overlapping frames** — Fix the reference frame first, then **Copy atlas rect from …** on dependent frames.
- **Export JSON** — Frame names like `hero_run01.png` / `hero_run02.png` may produce an `animations.hero_run` block in the JSON.
- **Preview Save** — Downloads only the selected frame, not the whole atlas.

## Supported formats

- **Cocos2d plist** — `frame`, `offset`, `rotated`, `sourceColorRect`, `sourceSize`.
- **TexturePacker format 3** — `textureRect`, `spriteOffset`, `textureRotated`, `spriteSize`, `spriteSourceSize`.
- Layout is chosen automatically per frame (`cocos2d` vs `format3`).
- Rotated sprites, trim offsets, and `sourceColorRect` are respected when drawing and exporting.

## Tech stack

- Vanilla JavaScript (no bundler)
- [Tailwind CSS](https://tailwindcss.com/) (CDN)
- [Lucide](https://lucide.dev/) icons (CDN)
- Fonts: Outfit, JetBrains Mono

## Project layout

```
plist-viewer/
├── index.html    # Application
├── README.md
├── docs/
│   └── PLAN.md   # Roadmap and priority backlog
└── test/         # Example .plist files for manual testing
```

## License

No license file is included in this repository; add one if you plan to distribute or contribute.
