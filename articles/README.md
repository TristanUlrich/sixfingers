# Articles

How [SIXFINGERS](https://sixfingers.art) is built, one hard problem at a time, each with the measurements and the real code. The site's own source is private; these are the parts meant to be read.

If you only read one, read **[The grey squares](grey-squares.md)**: it is the clearest picture of how I debug something I cannot see.

| Article | The problem it answers |
|---|---|
| **[The grey squares](grey-squares.md)** | On real phones the room turned into grey squares. Two weeks of correct optimisations that changed nothing, a GPU memory ceiling nobody could profile, and the rebuild as a single WebGL texture that ended it. |
| **[The honest countdown](wait-time.md)** | How do you announce a wait on a queue of volunteers nobody controls, without ever lying? A model refit from real washes, and a countdown that is not allowed to go up. |
| **[Two worlds](two-worlds.md)** | A real photograph, and an interface drawn entirely in whole pixels on top of it, down to a font written as rows of `#` and `.`. The one rule that keeps the whole thing from looking like a template. |
| **[A machine is data, never code](catalogue.md)** | Letting strangers add machines the site will then call, without opening a security hole: no executable field, the rule set chosen rather than guessed, the SSRF and injection refusals, and every returned image redrawn through a canvas. |
| **[The word guard](../tools/WORD-GUARD.md)** | Keeping slurs out of anything the site prints, even disguised with look-alike letters, without ever refusing a real person's name. Held to a table of 297 cases; the code sits next to it in `tools/`. |
| **[Measured, honest, responsible](product-principles.md)** | The rules the product is run by, beyond the code: no invented number, no dark pattern, every picture labelled as AI, private by default, accessible, and kind to the volunteers who power it. |

The pictures and animations used across the project are in [`media/`](../media/).

Back to the [project page](../README.md).
