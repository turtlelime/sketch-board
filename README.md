# Turtlelime Sketch Board (prototype)

Free online whiteboard for logo ideas, website wireframes and brand
mind-maps, in the Turtlelime cream/lime template. Not published yet —
Tirth to see it first.

## How it works
- `index.html` — single static page. The whiteboard is the real
  **Excalidraw** React component (MIT), embedded the official
  no-bundler way: ES modules + import map, pinned versions from the
  esm.sh CDN:
  - `@excalidraw/excalidraw@0.18.0` (prod build + CSS)
  - `react@19.0.0`, `react-dom@19.0.0`
  - `window.EXCALIDRAW_ASSET_PATH` points at the same pinned CDN
    folder so fonts/assets load from there.
- First load needs internet (board + fonts download from CDN, a few
  MB), then the browser caches them. It is **not** fully offline.
- Drawing auto-saves to `localStorage` in the visitor's browser
  (elements only) and restores on reload. Export PNG/SVG and
  save/open `.excalidraw` files work from the board's own menu.
- Full-screen button and "Clear Saved Drawing" button included.

## Licences (all commercial-use OK)
| Part | Licence |
|---|---|
| Excalidraw whiteboard | MIT — `licenses/EXCALIDRAW-MIT.txt` |
| React / ReactDOM | MIT — `licenses/REACT-MIT.txt` |
| Page design + glue code | Turtlelime |

Attribution is in `NOTICE.txt` and the page footer. The Excalidraw
name/logo is not used as Turtlelime's brand; the tool is branded
"Turtlelime Sketch Board" with "powered by Excalidraw" credit.

## Test locally
```sh
cd ~/workspace/turtlelime/sketch-board
python3 -m http.server 8765
# open http://localhost:8765/
```
Draw, reload (drawing should restore), export PNG from the board menu.

## To publish (after Tirth approves)
1. Create public repo `turtlelime/sketch-board`, push this folder.
2. Enable GitHub Pages from `main` root →
   https://turtlelime.github.io/sketch-board/
3. Verify live in a real browser (draw + export + reload-restore).
4. Add to the 20-tools index, then show Tirth the post design before
   any social post (caption must carry the working tool link).

## Limits / honest notes
- CDN-dependent: if esm.sh is down, the board does not load (page
  shows a clear message). Self-hosting the Excalidraw dist + fonts in
  the repo is possible later for reliability, at the cost of a much
  bigger repo.
- Auto-save is per-browser/per-device only; no account, no cloud sync,
  no live collaboration (that is Excalidraw+ paid territory).
- Images pasted into the board may not restore after reload (only
  elements are auto-saved, not image files) — export important work.
