# The museum (美術館 tab)

Eleven rooms, one per lecture, each in the manner of its period, hold all 182 works. Walk by pressing the floor, press a work to step up to it, answer two questions, and its title appears on the brass plate.

It is part of the drill page: `index.html` in the folder above holds the tab, the entrance view and `window.MUSEUM`, the bridge between the two. Paths below start from that folder.

The museum uses three.js 0.180.0 (MIT, `museum/three-LICENSE.txt`), kept in the repo.

## Files

| Path | What it is |
|---|---|
| `museum/ui.css` | Styles of the entrance tab and of everything drawn over the 3D view |
| `museum/museum.js` | Walking, doors, approaching a work, questions, floor plan, settings, adaptive quality. Loaded only when someone enters |
| `museum/find.js` | Search by title or artist: readings, other names, original spellings, and the matching itself. `audit()` lists works and artists that still lack an entry |
| `museum/fx.js` | The renderer: materials, baked light, sun shadows, floor reflections, mirrors, light shafts, glow, painting surface, brass plates |
| `museum/rooms.js` | The 11 rooms: walls, ceilings, furniture, lamps, and where each work hangs (`r.hang`, `r.ceil`) |
| `museum/kit.js`, `geo.js`, `mat.js` | Building parts, geometry helpers, procedural materials |
| `museum/works.js` | Aspect ratio, real height in cm and kind of each work. Sizes on the wall follow the real ones loosely, to stay readable. `SEEN` rewords the question where the picture on the wall is not the work itself (Patel's view of Versailles) |
| `museum/plan.json` | Positions of rooms, doors, furniture and works, in visiting order. Generated |
| `museum/r1…r11.webp`, `light.json` | Baked light: day, night and light direction stacked in one image per room. Generated |
| `museum/p/` | Pictures of the rooms for the entrance and the floor plan |
| `tools/` | Bake tools, see below. Not used by the page |

## Run it

```bash
python3 tools/serve.py 8771
```

Then open http://127.0.0.1:8771/. It must be served; `file://` does not work. The museum needs WebGL 2. Without it the entrance says so and the drill tabs still work.

## After adding a work

A new work in `W` must also get a line in `museum/works.js`, a place in `museum/rooms.js`, and (if its title has kanji, or the artist is new) an entry in `museum/find.js`.

## After changing a room

Moving a work, door, lamp or wall makes the baked light and the plan out of date. With `serve.py` running:

1. Open `/tools/export.html?n=ROOM` for each changed room and wait a few seconds. It saves the geometry to `tools/bake/`.
2. `python3 tools/bake.py 3072 ROOM…` traces the light and writes `museum/rN.webp` and `light.json`. The number is rays per point: 256 for a quick look, 3072 for the final one (15 to 90 seconds a room on an M4). Needs a Mac with hardware ray tracing, the Xcode command line tools and Pillow.
3. Open `/tools/plan.html`, then copy `tools/bake/plan.json` to `museum/plan.json`.

Colours of glass, light shafts (`r.fog`), exposure (`r.expo`) and anything in `fx.js` can change without a new bake.

## Saved in the browser

`bk-mus` holds `d` (works whose title is open), `last` work, `room`, and the settings: `quiz` (questions or explanations), `ord` (`l` hanging order, `f` 頻出度順, `u` only the works checked わからない), `mood` (`d` day, `n` night), `q` (quality: `a` auto, `h` high, `l` light) and `lv` (the step auto quality settled on). Museum answers also count in the drill's own records: `bk-mst` and `bk-mng`.

`bk-chk` holds the わからない checks, one set per format: `f` flashcards, `m` multiple choice (keys such as `a:title` for the artist and `k:title` for the matching words), `o` ordering, `c` fill-in, `q` essays. The museum's two questions per work use the same `m` keys, so a check made in front of a painting also shows up in 四択. `bk-rng` remembers which formats draw from the checked questions. `bk-ses` holds where 一問一答 was left (card, ratings, order), so it resumes after the page is closed. `bk-prv` holds up to three earlier sessions to go back to. While one is unfinished, the entrance shows a button that goes straight to it.

## Things worth knowing

- Figures in the paintings move with the drill's `motion.js`, when the diamond button is on and the visitor stands in front of the work.
- Search (the lens button or `/`) treats hiragana and katakana, ヴ and ブ, long vowels and dots as the same. It flies to the work and opens the explanation instead of the questions, because the title is already known.
- Only the current room and its neighbours stay in memory; `around()` in `museum.js` loads and drops them.
- Every render pass that reads the one before it costs about half a millisecond in Safari, whatever its size. That is why the glow uses three passes and the shafts one. Think twice before adding more.
- The rooms are imitations of period styles, not models of real buildings.
