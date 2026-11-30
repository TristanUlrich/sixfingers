# Visual system: a photographic scene under a whole-pixel interface

Most of the notes in this repository are about one hard problem each. This one is about a rule that runs through the whole of [SIXFINGERS](https://sixfingers.art) and decides how almost every pixel on the screen is made. The page is built from two layers that are never allowed to blend: a photograph of a laundromat, and an interface drawn entirely in whole pixels on top of it. Holding that line strictly is what makes the site read as one deliberate object rather than a website with a nice background.

The reason for the split is the subject of the site itself. Image models from the early era got the composition of a picture right and the anatomy wrong, which is where the six fingers and the name come from. The frame around those pictures should feel like it belongs to the same moment: a worn machine you operate, not a modern web app. So the room is a real, slightly grubby photograph, and everything you touch is made of the same coarse pixels as the six-finger cursor.

![A live capture of the site with a machine card open over the laundromat photograph, and two enlarged details: the card's stepped corner sitting on the soft photograph, and the pixel coin on the Generate button](../media/design/two-worlds-seam.png)

*A live capture at device scale 1, with two details enlarged five times. On one side of each seam the photograph is soft and graded; on the other, every edge is a whole number of screen pixels.*

## Contents

- [Why two layers rather than one style](#why-two-layers-rather-than-one-style)
- [The room stays a photograph](#the-room-stays-a-photograph)
- [One pixel unit for the whole interface](#one-pixel-unit-for-the-whole-interface)
- [A typeface written as text in the source](#a-typeface-written-as-text-in-the-source)
- [Frames with stepped corners](#frames-with-stepped-corners)
- [Icons built in four layers](#icons-built-in-four-layers)
- [Colour taken from the room](#colour-taken-from-the-room)
- [Two kinds of motion](#two-kinds-of-motion)
- [What the rule refuses](#what-the-rule-refuses)

## Why two layers rather than one style

A themed interface usually works by dressing standard components: a pixel font here, a retro colour there, rounded cards underneath. The result is recognisable within a second as a template with a costume on, because the costume never reaches the parts the designer did not think about, such as a focus ring, a scroll bar or the corner of a modal. SIXFINGERS takes the opposite approach. It decides what each layer is made of, and then makes every element out of that material, including the boring ones.

The photograph carries what pixels cannot: light, dirt, depth, the feeling of standing in a real place at night. The pixel layer carries what a photograph cannot: precise, legible, clickable controls that never pretend to be physical. Each layer is strong because it does not try to do the other one's job, and the contrast between them is the visual identity of the site.

## The room stays a photograph

The laundromat is one image of 6336 by 3564 pixels, generated with an image model and then retouched area by area: the neon, the INSTRUCTIONS sign, the names on the machine plates, the coin slot. It is relit into day, sunset and night, and each version is cut into layers (the wall without its machines, each drum without its door, each door on its own hinge, an out-of-order version of every machine). At rest a machine is simply part of the photograph, pixel for pixel; its own layers are composited back only while it shakes, opens or washes. How that photograph is drawn without tiling artifacts, and why it became a GPU texture, is its own note: [Rendering the laundromat on phones](grey-squares.md).

The rule for the room is that nothing in it is ever drawn in code. An object that belongs in the laundromat, whether a note stuck to a machine, a coin slot or a smear of dried paint, is painted into the photograph and relit with it. It is never a CSS box dressed up to look photographic, because a drawn object next to a real one reads instantly as fake, and several proposals were refused for exactly that reason.

## One pixel unit for the whole interface

Everything that is not the room, from windows and buttons to icons, coins, the prompt line and the letters that fall into the drum, is drawn in whole pixels of a single size. That size is one number, computed from the screen and exposed to the stylesheet as `--u`:

```js
// js/laverie/pixel.js
export const tp = () => Math.max(2, Math.min(6, Math.round(
  Math.min(innerHeight / 210, innerWidth / (innerHeight > innerWidth ? 230 : 115)))));
export const uEcran = () => petitEcran()
  ? Math.max(2, Math.round(1.67 * devicePixelRatio))   // phones: counted in real device pixels
  : Math.max(2, tp() - 1) * devicePixelRatio;
export const U = () => uEcran() / devicePixelRatio;      // the same unit, in CSS pixels
```

On a laptop screen of 1440 by 900 the unit is three screen pixels, which is what the capture above shows. Every border, gap, shadow and letter is a multiple of it, so no element ever has finer or coarser pixels than its neighbour, and the screen holds together the way a single sprite sheet does.

The phone branch has its own story. The first version counted the unit in CSS pixels, like everything else on the web, and on a phone that meant two CSS pixels per drawing pixel, which on a screen with three real pixels per CSS pixel became six real pixels per square: 22-pixel text and windows spilling off the edge. The fix was to count in real device pixels instead (four on a 3x screen, three on a 2x screen), which keeps every square crisp and brings body text to about 15 pixels. The text sizes follow the same logic. The typeface is 11 pixels tall, so a crisp line of text is always 11 times a whole number, and the hierarchy is built in whole notches rather than percentages: body text at 11 units, titles one notch above, secondary text one below, large numerals at exactly double.

## A typeface written as text in the source

The most literal expression of the rule is the font. A pixel font taken from the internet is one everybody has already seen on a hundred other sites, so SIXFINGERS has its own, and it does not live in a font editor. It is written letter by letter in the JavaScript source as rows of `#` and `.`, read and corrected by eye:

```js
// js/laverie/police.js
const G = {
  A: ['.###.', '#...#', '#...#', '#####', '#...#', '#...#', '#...#'],
  a: ['....', '....', '.##.', '...#', '.###', '#..#', '.###'],
  g: ['....', '....', '.###', '#..#', '#..#', '#..#', '.###', '...#', '.##.'],
  // capitals sit on seven rows, lowercase on five, descenders drop two more
};
```

![The SIXFINGERS typeface: the word SIXFINGERS with each glyph's cell grid visible, the full alphabet in capitals and lowercase with digits and punctuation, and four accent compositions showing a base letter plus an accent equals the accented letter, on an eleven-row grid](../media/design/typeface-sheet.png)

*Rendered from the glyph grids exported out of the live module. Every label on this board, and on the others in this note, is written in the same typeface.*

The grid has eleven rows: two for the accents of capitals, seven for capitals and digits, and two for descenders, with lowercase letters sitting on the bottom five rows of the capital height. Accents are not drawn into the letters. Each accented letter is composed at runtime from a base letter and one of six accent shapes, centred over it and raised for capitals:

```js
const ACCENTS = { aigu: ['.#', '#.'], grave: ['#.', '.#'], circ: ['.#.', '#.#'], trema: ['...', '#.#'], /* tilde, rond */ };
const COMPOSES = { 'é': ['e', 'aigu'], 'É': ['E', 'aigu'], 'î': ['ı', 'circ'], /* about fifty more */ };

const dx = Math.round((base.w - accent[0].length) / 2);           // centred over the letter
const dy = isCapital ? -2 : 0;                                     // capitals: rows above the cap height
```

Composing rather than drawing means an accent can never sit a pixel off on one letter and not on another, and adding a language costs a line in a table rather than a new drawing. One detail shows how closely the letters are read: `î` and `ï` are built on a dotless `ı`, so the accent never lands on top of the dot. A character that has not been drawn at all renders as a small hollow box, like on old terminals, because a gap in a sentence looks like a swallowed letter while a box looks like an honest absence.

The same grid also becomes a real web font. An offline script reads the grids and writes `fonts/sixfingers.woff2`, where each `#` becomes a square of 100 font units. The whole typeface weighs about 3 KB, and the browser renders it perfectly crisp at 11, 22, 33 or 44 pixels, which is exactly the set of sizes the unit system produces. The script still contains an option from an earlier pass that smoothed the diagonals with Scale2x, the pixel-doubling trick from console emulators, so that slopes would flow instead of stepping. It made the letters look softer than the icons, frames and cursor beside them, and version 2.4 went back to pure squares so that the text has exactly the same grain as everything else. For visitors who would rather read a standard font, the settings have a "plain text" switch that replaces the pixel font in pages and cards with the system one.

## Frames with stepped corners

Windows, cards, buttons and input fields all share one frame generator. It draws a small square image whose corners are a quarter-circle built from whole pixels, then hands it to CSS as a nine-slice `border-image`, the technique where corners stay fixed and edges stretch:

```js
// js/laverie/pixel.js, cadreURL(): one pass over a tiny canvas
if (dx < b && dy < b) {                                   // inside a corner
  const d = Math.hypot(b - 0.5 - dx, b - 0.5 - dy);
  if (d > b) continue;                                    // outside the quarter-circle: empty
  ring = d > b - 1 ? 0 : d > b - 2 ? 1 : d > b - 3 ? 2 : 3;
} else ring = Math.min(dx, dy, 3);
// ring 0 is the black outline, ring 1 the light edge, the rest is the fill
```

![The three frame types (a window, a pink button with a highlight and a heavy bottom shade, and a sunken field), followed by the same corner drawn by border-radius and by the site, each enlarged 28 times: the smooth one blends 22 shades, the site's uses three colours in whole steps](../media/design/frames-corners.png)

*The frame algorithm reproduced from `cadreURL()`. Below, the same six-pixel corner as CSS would draw it and as the site draws it.*

There is no `border-radius` on any frame, button or card. A smooth curve is drawn by mixing colours along its edge, which is invisible on a modern interface but stands out immediately next to pixel letters: it is the one thing on the screen that is not made of whole squares. The frame image is also rendered at the exact device resolution, with `u` set to real screen pixels per drawing pixel, so the browser never has to enlarge it. Any enlargement would trigger smoothing, and the crisp corner would turn into the very blur the system exists to avoid. Buttons use a three-pixel variant of the same frame, with a one-pixel highlight along the top and a thicker shade along the bottom, so that they read as raised without a single blurred shadow.

## Icons built in four layers

The icons follow the font's method. Each one is a grid in the source, with a richer vocabulary: `#` for the stroke, `o` for a soft fill, `h` for a highlight and `d` for a shade. What makes them a family rather than a collection is what the code adds on top: a one-pixel black outline around the silhouette and a one-pixel drop shadow beneath it, identical for every icon.

```js
// js/laverie/pixel.js, icone()
dot(SHADOW, 0, 1, filled);                                       // 1 px drop shadow
for (const [dx, dy] of [[-1, 0], [1, 0], [0, -1], [0, 1]]) dot(OUTLINE, dx, dy, filled);
dot(colour, 0, 0, (ch) => ch === '#');                           // stroke
dot(second, 0, 0, (ch) => ch === 'o');                           // fill
dot(light,  0, 0, (ch) => ch === 'h');
dot(shade,  0, 0, (ch) => ch === 'd');
```

![The coin icon in four stages: its grid of characters as written in the code, then stroke, fill, light and shade, then a one-pixel black outline, then a one-pixel drop shadow; below, twelve icons from the site sharing the same outline and shadow](../media/design/icon-anatomy.png)

*The coin, layer by layer, and twelve of the site's icons drawn by the same function.*

Because the outline and shadow are computed rather than drawn, an icon can be redrawn in any colour, and a new icon automatically carries the same visual weight as the old ones. The icons also taught a lesson about how they are placed in the page. They were first inserted as individual canvases, and on 27 October a phone recording showed black, half-painted pages: Chrome turns every canvas into its own graphics layer, and the collection page alone had 59 of them, almost all icons. Icons that never change are now drawn once and placed as ordinary images, painted into the page without a layer of their own. Canvases are kept only for things that really redraw, such as coins, displays and the laundry in the drum.

## Colour taken from the room

The interface palette is sampled from the photograph rather than chosen from a colour wheel: the cream of the wall tiles, the near-black of the grout, the pink of the neon, the brass of the coin slot. The darkest colour is `#0b0908`, a warm black, because pure black would sit on top of the photograph like a hole cut into it.

```js
export const PAL = {
  encre: '#1d1b19', noir: '#0b0908', nuit: '#1a1714', creme: '#f3ead6',
  rose: '#ff5c9a', or: '#f4b13a', gris: '#8f8676', /* ... */
};
```

On top of that shared palette, each machine lends its own colour to whatever belongs to it. The High Gloss machine is painted teal in the photograph, so its card, its progress bar, its button and the cards of its pictures in the collection are tinted `#3fb8c8`, as in the capture at the top of this note. The colour is passed down as a single CSS variable, `--machine`, so a card does not need to know which machine it belongs to in order to look right. The effect is that the interface seems to take its colour from the object you are standing in front of, which ties the two layers together without either one borrowing the other's material.

## Two kinds of motion

Each layer also keeps its own physics. The scene moves like filmed objects: a door swings on a spring and settles, the machine shakes with weight, letters tumble in water with drag and buoyancy, all computed frame by frame. The interface moves the way pixel art moves, in discrete steps. The stylesheet uses `steps()` timing in 26 places, so a neon tube flickers in whole states, a cursor blinks on and off, a sparkle advances frame by frame, and a button presses down in two steps of one unit rather than gliding. A smooth ease on a pixel element would show sub-pixel positions in between, which is the motion equivalent of a rounded corner.

## What the rule refuses

The system is as much a list of refusals as of choices. No object of the room is drawn in code, and no pixel of the interface is laid onto the photograph pretending to belong to it. No realistic reflection on a button, no photographic frame around a window, no smooth curve or blurred shadow in the interface, no flat pixel shape standing in the scene, and no stock font. Held strictly, a single unit, a single hand-made typeface, a single source for the palette and a hard line between photograph and pixels read as one intentional object. The moment any of them is relaxed, a smooth corner here or a borrowed font there, the whole page starts to read as a theme applied to a template. The consistency is not decoration; it is the difference between something made and something configured.

The interface and the font live in the private repository (`js/laverie/pixel.js`, `js/laverie/police.js`). This repository is the open side of SIXFINGERS: it holds the write-ups and the parts meant to be read, not the site's source. Both worlds are visible at [sixfingers.art](https://sixfingers.art).

---

*More engineering notes: [Rendering the laundromat on phones](grey-squares.md) · [Estimating wait time over a volunteer GPU queue](wait-time.md) · [A homoglyph-aware word filter](../tools/WORD-GUARD.md) · [all notes](README.md)*
