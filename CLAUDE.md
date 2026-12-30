# Working on the AA228V/CS238V lecture decks

Sydney edits these decks while practicing lectures: small wording fixes, moved or resized images, build order, timing.
The repo is the source of truth for every published deck. Edit here; don't send changes back through Claude Design.
Pushing to `main` publishes to https://smkatz12.github.io/aa228v-lectures/ about a minute later.

## Layout

- `index.html`: lecture list, grouped by book chapter (not lecture number).
- `lectures/NN-short-name/index.html`: one deck per folder, exported from Claude Design. Media lives in `images/` and `uploads/` beside it.
- `lectures/*/deck-stage.js`, `support.js`, `image-slot.js`: deck runtime from the export. Don't edit.
- `shared/deck-ink.js`, `shared/present.js`: ink, laser, navigation and present mode, a pinned copy of
  [lecture-deck-tools](https://github.com/smkatz12/lecture-deck-tools) (see `shared/README.md`). Don't edit here; changes go to lecture-deck-tools and are copied in on purpose.
- `lectures/*/ink.json`: Sydney's published ink, written by the deck's Publish button. Never edit or delete.
- `tools/staff-intro/`: page TAs use to make their Lecture 1 intro slides (it downloads a file with two `<section>`s).
- `handoff/`: material from the original Keynote-to-Claude Design conversion. Reference only.

## Finding a slide

Each slide is a `<section data-label="…" data-screen-label="NN Label">` on a 1920×1080 canvas, in deck order.
Sydney will usually name a lecture and a slide title or number ("Lecture 5, 'Why find failures'"), or send a screenshot.
Find the section by `data-label` or by the number in `data-screen-label`. If more than one slide matches, ask which one.

## How slides are built

- Everything is absolutely positioned with percentage `left/top/width/height`. To move or resize something, change those numbers.
- Builds: `data-builds="N"` on the section is the number of clicks; `data-b="k"` on an element makes it appear on click k
  (no `data-b` = shown when the slide opens). `data-enter` picks the entrance (`up`, `fade`, `pop`, `wipe`, …),
  `data-delay` is seconds after the click, `data-dur` a duration. `data-draw` on an SVG path draws the stroke.
  When adding or removing a build step, keep `data-builds` equal to the highest `data-b` on the slide.
- `data-mm="key"`: magic move. Elements with the same key on consecutive slides animate between their positions,
  so changing one end changes the motion. Keep keys matching when editing either slide.
- Other attributes (`data-out`, `data-dim`, `data-ride`, `data-words`, `data-demo`, `data-yt`, …) are handled by the deck's own
  engine, the inline `<script type="text/x-dc">` near the end of each `index.html`. The engines differ slightly between decks,
  so read that deck's script before relying on an attribute you haven't seen in it.
- Math is pre-rendered KaTeX HTML inside `<span data-tex-done="">` (no LaTeX source is kept; the CSS loads from jsDelivr).
  To change an equation, render the new LaTeX with `katex@0.16.11` (`npm i katex@0.16.11`;
  `katex.renderToString(tex, {output: 'html'})`) and replace the whole span's contents. For a one-symbol change, editing the rendered text is fine.
- Live demos (`data-demo`) are inline JavaScript in the same file. Change them only when asked.

## House style

- Background `#040404`; text white.
- Headings: Gill Sans (`'Gill Sans','Gill Sans MT',Cabin,sans-serif`), uppercase, `letter-spacing:.25em`.
- Body: Palatino (`Palatino,'Palatino Linotype','Book Antiqua','URW Palladio L',P052,serif`). Emphasis is italic plus color.
- Accent colors: `#80b9ff` (main blue), `#56b4e9`, `#c3b8ff` (lavender).
- Photo frames: `border-radius:18px; border:1.5px solid #9a9a9a; background:#0d0d0d; overflow:hidden`.
- Copy styles from a neighbouring element on the same slide rather than inventing new ones.

## Rules that matter

- **Ink is keyed by slide number.** Adding, deleting or reordering slides in a deck that has an `ink.json` shifts all later ink
  onto the wrong slides. Before doing that, say so and confirm with Sydney. Edits within a slide are safe.
- New images go in that lecture's `images/` folder with a relative `src="images/…"`. Prefer SVG or PDF-converted SVG for figures, so they stay sharp.
- Leave `<meta name="deck-id">` alone: it keys the ink storage.
- Don't touch other lectures than the one being edited.

## Publishing a change

1. Make the edit, then check the HTML still parses and the section count is unchanged
   (unless slides were deliberately added or removed).
2. Commit with a message naming the lecture and slide, e.g. `Lecture 5: reorder builds on "Why find failures"`. Batch a round of notes into one commit per lecture.
3. `git push` to `main`, then `gh run list -L 1` until the Pages build shows `completed success`.
4. The cloud shell usually can't load the site or the CDNs the decks use. If the built-in browser is available, open the live slide to check it;
   otherwise tell Sydney which slides changed so Sydney can look.

## Adding a lecture

See `README.md` ("Adding a lecture"). In short: copy the Claude Design export into `lectures/NN-short-name/`, rename the deck to `index.html`,
set `deck-id`, point the ink and present scripts at `../../shared/`, rewrite hosted image URLs to `images/`, and add it to the top-level `index.html`.

## Known loose ends

- `lectures/13-linear-reachability`: the slide title still says "Lecture 11".
- Lectures 15 (Neural Network Verification) and 17 (Explainability) haven't been converted yet.
