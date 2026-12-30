# Working on the AA228V/CS238V lecture decks

Sydney edits these decks while practicing lectures: small fixes (wording, images, build order, timing) and larger
improvements that make slides smoother and more interactive (see "Bigger changes").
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
- `reference/second-order-methods/`: a model deck to learn from (see "Bigger changes"). Don't edit.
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

## Bigger changes: smoother, more interactive slides

Small fixes are only part of the job. The decks started as Keynote slides, so many of them still carry Keynote's limits:
static figures, text-heavy builds, animations that only fake a process. Now that the decks are HTML, Sydney wants to
improve them where it helps students. Propose and make larger changes when they make an idea clearer, for example:

- Turn a static plot or a sequence of build steps into a live figure: drag a point, move a slider, step a simulation,
  resample with a button, toggle between methods on the same axes.
- Replace a "fake" animation (a series of screenshots or hand-placed shapes) with one computed in the page, so it is exact and can be replayed.
- Smooth the flow between slides: carry a figure across slides with `data-mm` instead of cutting to a new copy,
  reveal one idea per click, cut text that the speaker will say anyway.
- Merge slides that repeat a figure with small changes into one interactive slide (see the ink rule below first).
- Clean up layouts that were constrained by Keynote: alignment, consistent spacing, readable font sizes, sharper (SVG) figures.

### The model to aim for: `reference/second-order-methods/`

Sydney's favourite deck so far is the AA222 *Second-Order Methods* lecture (Algorithms for Optimization, ch. 6), built
from the book chapter rather than from Keynote. It is kept in `reference/second-order-methods/` as a model (not linked from the site; don't edit it).
Read its slide list and its demo script before proposing a redesign. What makes it work:

- **Question, then answer.** A slide poses a question in one line ("What happens when f is exactly quadratic?"),
  and the next slide answers it, often with a live demo. The heading carries across with `data-mm`.
- **One idea per slide, few words.** Short sentences in large type; the speaker says the rest.
- **Demos that show the mechanism, not a picture of it.** Fit a parabola and jump to its bottom with Step / Reset buttons;
  click the plot to pick a new starting point; zoom to show a local approximation; switch between failure cases
  (oscillation, divergence, a maximum, flat curvature) on the same axes; side-by-side Newton vs. secant; a "race" of
  gradient descent, DFP, BFGS and L-BFGS on Rosenbrock with Play / Reset; a counter that shows how Hessian size grows with dimension.
- **Builds stay simple.** Most demo slides have no click builds; the live demo is the build.
- **A "Your turn" slide** with a worked answer revealed on click, and a short summary at the end.
- **How the demos are written** (in the single inline `<script>` at the end): a numeric core of pure functions
  (line search, trajectories), checked in node before wiring up the drawing; small helpers for buttons, toggles and
  clickable plots that call `stopPropagation()` so a tap on a control never advances the slide; demos rebuilt on the
  deck's `slidechange` event so they reset when the slide is revisited; plots drawn on canvas in the house colors.

Note: that deck is structured differently from the AA228V decks (its engine and demos live in a plain inline `<script>`;
the AA228V decks keep theirs in a `text/x-dc` script), so borrow its patterns and code, not its file structure.

How to work on these:

1. **Propose before building.** For anything beyond a small fix, describe the change in a few lines
   (what the slide does now, what it would do, why it is clearer) and wait for Sydney's OK. Offer two options when the right direction isn't obvious.
2. **One slide or one short run of slides at a time.** Keep each change easy to review and to revert.
3. **Keep the content correct.** The decks follow the book *Algorithms for Validation*. Don't change definitions, notation,
   equations or algorithm steps unless asked. When a demo computes something, it must match the method as taught (same notation, same example system).
4. **Make it work for presenting.** Sydney lectures from an iPad with an Apple Pencil, with ink on top of the slides, and also from a laptop with a clicker or keyboard.
   - Interactive controls need large tap targets and must work with touch and Pencil, not just a mouse.
   - Don't capture the arrow keys, space, P, L or Esc, which drive navigation, present mode and the laser.
   - Every interactive slide needs a sensible starting state that looks right before anyone touches it, and should reset when the slide is revisited.
   - Clicker advances should still step through the slide's builds in order; interaction is extra, never required to move on.
5. **Stay self-contained.** Write demos as plain JavaScript and SVG/canvas inside the deck's `index.html`, following the existing `data-demo` slides in that deck.
   Don't add new libraries or CDNs; the decks already depend on React, KaTeX CSS and Google Fonts loading from the internet.
6. **Keep the house style** (below). New elements should look like they belong in the deck.

## Rules that matter

- **Ink is keyed by slide number.** Adding, deleting or reordering slides in a deck that has an `ink.json` shifts all later ink
  onto the wrong slides. Before doing that, say so and confirm with Sydney. Edits within a slide are safe.
  When a redesign would merge or split slides, prefer keeping the same number of sections (for example, keep a slide
  and make the next one the interactive version) unless Sydney says the ink for that lecture doesn't matter.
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
