# SpriteMaster | Plist & Sprite Sheet Viewer

A modern, high-performance tool to view texture atlas **plist** files and their associated **sprite sheet images** (Cocos2d-style).

## Key Features

- **Modern UI**: Sleek dark mode with glassmorphism and animations.
- **Search & Filter**: Quickly find frames in large atlases.
- **Instant Preview**: Live crop of the selected frame with rotation support.
- **Frame Data Panel**: Inspect position, size, and toggle `rotated`.
- **Size Swap**: Swap width/height for a frame when needed.
- **Animation Player**: Play frame-by-frame animations with FPS control.
- **Timeline Controls**: First/Prev/Next/Last frame navigation.
- **Drag & Drop**: Drop PLIST and Image files anywhere to load.
- **Save Project**: Export updated `.plist` and `.png` based on edits.
- **Zero Installation**: Single-file HTML tool that runs entirely in your browser.

## How to use

1. Open `index.html` in your browser.
2. Click **PLIST** to choose your `.plist` file.
3. Click **Image** to choose the matching sprite sheet.
4. Use the sidebar to search and select frames.
5. Use **Animation Player** to preview frame-by-frame sequences and adjust FPS.
6. Use **Save** to export the updated `.plist` and `.png`.

## Tips

- **Rotated toggle**: Switch `Rotated` in the DATA panel to update preview and border highlight.
- **Size Swap**: Click **Swap** to swap width/height of the current frame.
- **First/Prev/Next/Last**: Navigate frames in sequence quickly.

## Technical Details

- Supports standard Cocos2d `.plist` formats.
- Handles `rotated` sprites and `sourceColorRect` offsets.
- Supports OpenGL (Y-Bottom) origin toggle.
- Built with Tailwind CSS and Lucide Icons.

## Files

- `index.html` – The core application.
