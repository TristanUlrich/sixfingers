# Articles

How [SIXFINGERS](https://sixfingers.art) was decided, built and run, one real problem at a time, each with the measurements and, where it helps, the real code. The site's own source is private; these are the parts meant to be read.

If you only have time for two, read **[What I took out](what-i-took-out.md)** for the product judgment and **[Better pictures, judged blind](judged-blind.md)** for the applied AI. For the engineering, start with **[The grey squares](grey-squares.md)**.

## Product and decisions

| Article | The problem it answers |
|---|---|
| **[Three products in two months](three-products.md)** | From a placeholder to a Windows XP desktop to a laundromat built in a day: what changed, what never did, and when to commit. |
| **[What I took out](what-i-took-out.md)** | The rarity ranks, the loyalty card, the "500 people ahead of you" and the rest: features built, then removed on purpose, and the four questions behind each cut. |
| **[Measured, honest, responsible](product-principles.md)** | The rules the product is run by, beyond the code: no invented number, no dark pattern, every picture labelled as AI, private by default, accessible, and kind to the volunteers who power it. |
| **[Running it alone](running-it.md)** | Operating a live product without a team: what the site reports about itself, the computed alarms on the dashboard, its security, and the decisions it changed. |

## Applied AI

| Article | The problem it answers |
|---|---|
| **[Better pictures, judged blind](judged-blind.md)** | An extra AI layer that rewrote prompts was built properly, tested blind on 591 pictures from real visitors' sentences, and switched off. What improved the pictures was 512 pixels and 25 steps. |
| **[Seven machines out of one family of models](seven-machines.md)** | The models a free, anonymous site can get are nearly all cousins. Choosing them with a stopwatch rather than a headcount, and making them distinct with a seeded, shuffled deck of style cards. |
| **[The honest countdown](wait-time.md)** | Announcing a wait on a queue of volunteers nobody controls, without ever lying: a model refit from real washes, and a countdown built never to go up. |

## Engineering

| Article | The problem it answers |
|---|---|
| **[The grey squares](grey-squares.md)** | A GPU memory ceiling that only showed on a real phone, and the WebGL texture that replaced a tiled DOM surface. Debugging a device you cannot profile, and fixing the shape of a thing rather than its details. |
| **[Two worlds](two-worlds.md)** | A photographic room over an interface built entirely in whole pixels, with a typeface written in the source as a grid of `#` and `.`. The single rule the whole visual system follows. |
| **[Failures that look like success](silent-failures.md)** | A deploy that changed nothing, a robot that lost the right to read, two checkers that disagreed, a loop that believed it was alive: the quiet bugs, and the checks that replaced trust. |

## Safety

| Article | The problem it answers |
|---|---|
| **[A machine is data, never code](catalogue.md)** | How the open catalogue stays safe to let strangers extend: no executable field, the rule set chosen rather than guessed, the SSRF and injection refusals, and every returned image redrawn through a canvas. The checker is public, in this repository. |
| **[The word guard](../tools/WORD-GUARD.md)** | A homoglyph-aware defence that keeps the site from printing a slur, held to a written table of 297 cases, and careful never to refuse a real name. The code sits next to it in `tools/`. |

The pictures and animations used across the project are in [`media/`](../media/).

Back to the [project page](../README.md).
