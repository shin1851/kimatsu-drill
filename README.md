# 美学美術史学演習 期末ドリル

An exam-prep study page for a Japanese art-history course (Venetian school to Neoclassicism and Goya).
The page opens on the entrance of a 3D museum; the other tabs are the drill. No framework and no build step. The museum uses three.js, kept in `museum/`.

- Public page, the only one: https://shin1851.github.io/kimatsu-drill/
- https://shin1851.github.io/kimatsu-museum/ was a second page until 2026-12-26. It now only forwards here. Do not add features there
- Private Claude artifacts, updated separately: the full page is https://claude.ai/artifact/TtKfxQZsQFm2oovqbnszyN (slug `d9b80b53-3586-4483-b60c-e36021d8f729`); https://claude.ai/artifact/9U3cLGno3CJzn1ts3665AC (slug `448fcc8d-6516-459a-9c35-75d6a262e3fd`) is the drill without the museum

## Files

| Path | What it is |
|---|---|
| `index.html` | The app: CSS, flashcards, multiple choice, artworks, assignment essays and all logic |
| `museum/`, `tools/` | The 3D museum and the tools that bake its light. See `museum/README.md` |
| `study.js` | Text for 並べ替え, 穴埋め, くらべて書く and ノート: people, timeline, cloze passages, comparison essays, glossary, notes. Loaded before the main script. If it fails to load, those tabs hide |
| `motion.js` | Makes 188 of the pictures move. Engine and per-picture motion scripts, see below |
| `masks.js` | Outlines of the people in 103 of those pictures, so the background stays still when they move |
| `dust.js` | The diamond dust that scatters from the pointer or finger. `STEP` sets how densely it falls and `MAX` how many grains can exist at once. It follows the diamond button (`#mvb`), like the moving pictures. Where that button is hidden, "reduce motion" decides |
| `icon.png`, `icon-shine.png`, `icon-touch.png` | The 「美」 icon: the browser tab, the 12 frames of its gleam (64px each, side by side), and the phone home screen. The gleam on opening the page is `#hello` in `index.html`, with its own copy of the icon and a strip of 12 figures cut out of paintings (made with the Mac Vision framework). The Mona Lisa there is from Wikimedia Commons (C2RMF retouched, public domain); the other 11 come from `img/` |
| `img/*.jpg` | 211 images, max 800px. The page uses all of them |
| `画像候補リスト.md` | Source link, licence and photographer for the Wikimedia Commons images. The only record of photo credits, so keep it |

## Run it

```bash
python3 tools/serve.py 8771
```

Then open http://127.0.0.1:8771/. It must be served; from `file://` the pictures stay still and the museum does not open.

Fonts come from Google Fonts. Offline, the page falls back to system Japanese fonts.

## Moving pictures (`motion.js`)

Each picture is split into a fine mesh, and WebGL bends only the people and parts named in its script. No image files are changed.

Each main figure is a small skeleton: breathing lifts the torso, the head turns and the torso follows a little later, and arms move shoulder, elbow, hand. A figure moves, holds the pose, then moves again. A final smoothing step (`soften`) removes seams where two movements meet.

- `MOVES` has one line per picture, keyed by the image name. The comment at the top of the file explains every command (`A` a figure, `L` its arm or leg, `y` eyes, `h` a head in a crowd, `w` cloth, and so on).
- `GAIN` sets how strong all motion is (1 is the current strength).
- `masks.js` holds one line per picture: a 100-cell-wide black and white outline, run-length encoded. It was made on a Mac with the Vision framework. Pictures without a line, mostly crowds and distant figures, still move, but the ground right next to a figure moves with it. A `~` in front of a command ignores the outline.
- `l` moves a soft light over the picture without bending anything. It is used for buildings, sculptures and furniture, for flames, and beside nude figures, whose bodies stay still. A picture can have up to 8.
- Pictures without a line in `MOVES` stay still. These are photos of sculptures and buildings, and still lifes, from before the 83 pictures added in December 2026; all 83 of those move. The 72px thumbnails in the lists also stay still.
- Only pictures on screen are drawn, at about 30 frames a second.
- The diamond button beside the tabs (`#mvb`, styles under `.gem{`) turns the moving pictures and the diamond dust on and off together. The choice is saved in the browser as `bk-mv`. Until someone presses it, the system setting "reduce motion" decides. The button hides itself where WebGL does not work.

## Where things are in `index.html`

Search for these strings; line numbers will drift as you edit.

| Search for | Contents |
|---|---|
| `:root{color-scheme` | Colour tokens, light and dark through `light-dark()` |
| `const LEC=` | Lecture names, used for the label on each card; the array index is the lecture number |
| `const F=[` | 218 flashcards (一問一答) |
| `const W=[` | 182 artworks, all with a picture (作品一覧) |
| `const M=[` | 99 multiple-choice questions (四択) |
| `const E=[` | 10 essay questions (記述・課題) |
| `const P=` | Image metadata. This and the next three are each one long line of JSON |
| `const PQ=` / `WP=` / `EP=` | Which images go with which question, work or essay |
| `const QV=` | Exceptions for the pictures shown with the question (see below) |
| `let S=` | All UI state |
| `const STAR=` | The star that flashes on a correct 四択 answer. `glint` floats the same star over 覚えた when a flashcard is marked as known |
| `.gold{` / `.spk{` | The gold title and its sparkles |
| `#reveal{` | The glint on 答えを見る: `sweep` (light band), `glow` (gold edge) and `wink` (stars) share one 3.6 s cycle. Off when "reduce motion" is on |
| `--lift:` | The raised look of a button under the pointer or finger |
| `const flash=` / `mcq=` / `essay=` / `works=` | One render function per tab |
| `const render=` | Redraws the stats and current tab |
| `document.addEventListener("click"` | All button actions, mapped by element id |

## Data formats

Each row is an array that a trailing `.map()` turns into an object.

```js
// F: flashcard
[lecture, isAssignment, question, answer, isTechnique, isRepeated, pictures?]
// pictures: {key: 1 = show, "text" = show with this note, 0 = only with the answer}. Rows without it use PQ and QV

// W: artwork
[lecture, isAssignment, title, artist, year, location, isRepeated, kind, "keyword/keyword"]

// M: multiple choice. The correct option is always first; options are shuffled when shown
[lecture, isAssignment, question, [correct, wrong, wrong, wrong], explanation, isTechnique, isRepeated]

// E: essay. n = target length in characters, kw = keywords checked against the draft
{id, l, k, t, r, n, tt, q, a, kw}

// P: image, keyed by filename without .jpg
{c: caption, w: width, h: height, f: CommonsURL, l: licence, a: photographer, u: 1 if user-supplied}
// f, l and a are kept as a record. The page does not show them
```

Flags are `0`/`1`, and trailing ones can be left off. They drive the badges on each card:
`k` 課題 (assignment), `r` 繰り返し (repeated across lectures), `t` 技法 (technique).

Pictures appear with the question, without their caption, and the caption appears with the answer. `QV` lists the
exceptions by a substring of the question (every question must keep at least one picture that is not held back): `0` holds a picture back until the answer, because it would give the answer
away or mislead; a string is a short note shown under it.

Lecture numbers follow the course handouts. Two are special: `11` is the Neoclassicism assignment and
`12` is 講義横断 (cross-lecture summaries). There are no filters: every mode draws from the full range, and
flashcards start in a random order.

Every mode has a 順番 switch with 頻出度順 (most important first). The scores are in `FQ`, keyed by a type letter
(`f` flashcard, `m` multiple choice, `w` artwork, `a` person, `e` event, `c` cloze, `q` essay) plus `hash(text or id)`.
A score adds up: repeated across lectures (+30), assignment (+25), and the weight of the key terms in the question and
answer. A term's weight comes from the number of handouts (lectures 1–11) it appears in, how often it appears, and a
general importance rating of 0–3 set by judgement. ★★★ is the top 20% of a mode and ★★ the next 40%.
In 四択 and 並べ替え, items already answered in this order go to the back until all have been seen.

The 四択 tab also generates questions from `W`: "who made this?" for every work, and "where is it?" only for
works flagged `k` or `r`. "すべて" mixes the 99 written questions, one generated question per artwork and one per person: 377 in total. Other types: keywords, year, person, and typing the artist's name (`nameOK` forgives small spelling differences).

The 出そうなキーワード tab (`const kw=`) collects every question related to the reader's own keywords. `kidx` builds the text that is
searched for each format, `kterm` adds an artist's other names, and `nk0` evens out kana, ヴ/ブ, long vowels and dots. 四択, 穴埋め and
記述 reuse the normal screens; `gomode` keeps their unfinished rounds apart from the ones in the normal tabs.

`study.js` sets `window.STUDY`. Each list starts with a comment that gives its format: `GN` generic keywords, `AR` people,
`EV` timeline, `CZ` cloze passages (`{answer}` marks a blank), `CT` comparison essays, `TM` glossary, `NT` notes in a small markup.
People and artworks named in the notes become buttons automatically (`links`).

「Claudeで採点」 uses the `sample` capability of claude.ai. Anywhere else, such as GitHub Pages, its button stays hidden.

## Things that break quietly

- **Editing a question's text resets its progress.** A card's id is `hash(question)`.
- **Editing a question's text drops its 頻出度 score to 0,** so it sorts last. Move its entry in `FQ` to the new hash.
- **Editing a question's text can drop its image.** `PQ` matches substrings of the question, in both `F` and `M`.
- **A new picture can give its question away.** It shows before the answer unless you add it to `QV`.
- **`WP` matches the exact work title.** Two works with the same title would share an image.
- **Every key used in `PQ`, `WP` or `EP` needs an entry in `P` and a file in `img/`.** A missing `P` entry
  throws when that card renders.
- **Edit `P`, `PQ`, `WP` and `EP` with a script.** Parse the JSON, change it and write it back.

## Saved data

`localStorage`, per browser and per origin, so progress on claude.ai does not carry over to a local copy.

| Key | Contents |
|---|---|
| `bk-marks` | Card id → `1` 覚えた, `2` 要復習 |
| `bk-ses` | Where 一問一答 was left: `c` current card, `s` ratings of this session, `o` shuffle order, `b` cards being repeated, `k` cards drawn from わからない, `w` 覚えたカードを隠す. Removed when nothing has been done yet |
| `bk-prv` | Up to three earlier 一問一答 sessions left by restarting or changing the order or range, newest first, same shape as `bk-ses`. Cleared together with all card records |
| `bk-chk` | わからない checks per format, and `bk-rng` which formats draw from them. Details in `museum/README.md` |
| `bk-mus` | Museum progress and settings |
| `bk-kw` | 出そうなキーワード: `w` the reader's keywords (`t` text, `on` used or not), `f` the unfinished flashcard run (`ids`, `i` position, `r` ratings) |
| `bk-mst` | Multiple-choice totals: `{c: correct, n: answered}`. "正答率をリセット" on the 四択 tab clears only this |
| `bk-mv` | Moving pictures and diamond dust: `1` on, `0` off. Written only when the diamond button is pressed |
| `bk-drafts` | Essay id → draft text (assignments and comparisons) |
| `bk-mng` | Multiple-choice questions answered wrongly, until answered correctly |
| `bk-ord` | 並べ替え totals: `{c: all correct, n: graded}` |
| `bk-clz` | Cloze topic → `{b: best score, n: times}`. The key is a hash of the topic title |
| `bk-om` | Order chosen per mode: `f` 頻出度順, `s` shuffle, empty for the default |
| `bk-fsn` | Items already answered in 頻出度順, per question type |
| `bk-memo` | Note section id → the reader's own memo |

`window.claude.hot` and the `claude:export` listener only do something inside claude.ai. Elsewhere they are inert.

## Adding a flashcard

1. Add a row to `F`, for example `[7,0,"質問？","答え。",0,1],`.
2. For an image, put a JPEG in `img/`, add its entry to `P`, then add `["substring of the question", ["key"]]` to `PQ`.
3. Add a score to `FQ` under `"f"+hash(question)`; without one the card sorts last in 頻出度順.
4. Reload. Counts and badges update themselves.

To shrink an image the way the existing ones were made:

```bash
sips -s format jpeg -s formatOptions 66 -Z 800 input.png --out img/key.jpg
```

## Updating the live artifact

With the claude-artifacts connector: call `list_files` for the current version, then `publish_files` with the slug,
that version as `base_version`, and `index.html` plus any new images. Files you don't name are kept.

## Content and image rights

- Answers marked 〔補足〕, and the Winckelmann material, come from general art history rather than the handouts.
- Most images are public domain. Some photographs are CC BY or CC BY-SA, which require credit to the photographer.
  The page shows no photo credits, by request; they are recorded in `画像候補リスト.md`.
- `lucrezia.jpg` and `raising.jpg` were supplied by the user, so they have no Commons link.
