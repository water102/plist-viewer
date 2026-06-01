# SpriteMaster — Development plan

Saved from product analysis (2025-06). Focus: **high-priority** items that improve daily debugging and export workflow without a build step.

## Context

Single-file browser app (`index.html`): Cocos2d + TexturePacker format 3, pack-mode detection, overlap repair, Phaser/Pixi JSON export.

## Analysis summary (saved)

**Strengths:** Zero install, strong rotated-frame handling, overlap tools, game-engine JSON export.

**Gaps identified:** Animation player followed search filter only; no keyboard nav; drop order/pairing fragile; large atlases hard to pan; export relied on Chrome folder API.

**Medium-term ideas (not in this phase):** Module split + tests, plist diff, batch atlases, JSON→plist, visual offset edit, PWA, GitHub Pages, LICENSE, README screenshots.

**Suggested roadmap after P1–P5:** tests → GitHub Pages demo → batch/compare features.

## High-priority backlog

| ID | Item | Problem | Success criteria |
|----|------|---------|------------------|
| P1 | **Animation groups** | Player follows search filter, not real clips | Dropdown lists auto-detected groups (`walk_01`, `walk_02` → `walk`); timeline uses group frames only |
| P2 | **Keyboard shortcuts** | Slow on large atlases | `←`/`→` frame, `Space` play/pause, `/` focus search; ignored when typing in inputs |
| P3 | **Smart file pairing** | Dropping plist + PNG may load in wrong order / wrong pair | Match by basename; one plist + one image auto-pair; banner if `metadata.size` ≠ image size |
| P4 | **Atlas zoom / pan** | Large sheets hard to inspect | Fit / 100% / +/- ; wheel zoom; drag to pan; hit-test still selects frames |
| P5 | **Export ZIP** | Folder picker only (Chrome); many loose PNGs | Download `{base}_frames.zip`; keep directory picker as fallback |

## Implementation order

1. **P1** — Reuse `detectSpriteAnimations()`; add `animGroupSelect`; refactor `updateAnimationFrames()`.
2. **P2** — Global `keydown` handler with input guard.
3. **P3** — `collectDroppedFiles()` + `applyPairedAssets()`; parse `metadata.size` in `parsePlistXml`.
4. **P4** — `#atlasViewport` + `#atlasPanLayer`; view state `atlasView`; toolbar controls.
5. **P5** — JSZip CDN; `exportAllZip()` primary; `showDirectoryPicker` fallback + progress modal.

## Out of scope (this phase)

- Module split, automated tests, PWA, batch multi-atlas, JSON→plist import.

## Status

| ID | Status | Notes |
|----|--------|-------|
| P1 | done | `animGroupSelect` — All frames + auto-detected clips |
| P2 | done | `←` `→` `Space` `/` |
| P3 | done | Basename pairing; `metadata.size` warning banner |
| P4 | done | Fit / 1:1 / +/- ; wheel zoom ; drag pan |
| P5 | done | JSZip CDN → `{base}_frames.zip`; folder picker on failure / no JSZip |

## Next (from original analysis)

- Module split + unit tests on `test/` plists
- Compare two plists, batch atlases, PWA, GitHub Pages demo
- Pin or vendor CDN assets for offline use

_Update this table as items ship._
