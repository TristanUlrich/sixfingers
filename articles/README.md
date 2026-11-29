# Articles

How [SIXFINGERS](https://sixfingers.art) was decided, built and run, one real problem at a time, each with the measurements and, where it helps, the real code. The site's own source is private; these are the parts meant to be read.

If you only have time for two, read **[Design history](design-history.md)** for the product and design thinking and **[Image quality: blind tests and a switched-off AI layer](judged-blind.md)** for the applied AI. For the engineering, start with **[Rendering the laundromat on phones](grey-squares.md)**.

## Product and decisions

| Article | The problem it answers |
|---|---|
| **[Design history: from a Windows XP desktop to a laundromat](design-history.md)** | Every interface the site has had and every iteration inside it: the mark, the folders, 112 desktop icons, the opening ritual, the laundromat's panel, coins and motion. Re-rendered from the original code, framed by the psychology of waiting. |
| **[Removed features and why](what-i-took-out.md)** | The rarity ranks, the loyalty card, the "500 people ahead of you" and the rest: features built, then removed on purpose, and the four questions behind each cut. |
| **[Product rules](product-principles.md)** | The rules the product is run by, beyond the code: no invented number, no dark pattern, every picture labelled as AI, private by default, accessible, and kind to the volunteers who power it. |
| **[Operating a live product alone](running-it.md)** | Operating a live product without a team: what the site reports about itself, the computed alarms on the dashboard, its security, and the decisions it changed. |

## Applied AI

| Article | The problem it answers |
|---|---|
| **[Image quality: blind tests and a switched-off AI layer](judged-blind.md)** | An extra AI layer that rewrote prompts was built properly, tested blind on 591 pictures from real visitors' sentences, and switched off. What improved the pictures was 512 pixels and 25 steps. |
| **[Choosing image models by measured latency](seven-machines.md)** | The models a free, anonymous site can get are nearly all cousins. Choosing them with a stopwatch rather than a headcount, and making them distinct with a seeded, shuffled deck of style cards. |
| **[Estimating wait time over a volunteer GPU queue](wait-time.md)** | Announcing a wait on a queue of volunteers nobody controls, without ever lying: a model refit from real washes, and a countdown built never to go up. |

## Engineering

| Article | The problem it answers |
|---|---|
| **[Rendering the laundromat on phones](grey-squares.md)** | A GPU memory ceiling that only showed on a real phone, and the WebGL texture that replaced a tiled DOM surface. Debugging a device you cannot profile, and fixing the shape of a thing rather than its details. |
| **[Visual system: a photographic scene under a whole-pixel interface](two-worlds.md)** | A photographic room over an interface built entirely in whole pixels, with a typeface written in the source as a grid of `#` and `.`. The single rule the whole visual system follows. |
| **[Silent failures](silent-failures.md)** | A deploy that changed nothing, a robot that lost the right to read, two checkers that disagreed, a loop that believed it was alive: the quiet bugs, and the checks that replaced trust. |

## Safety

| Article | The problem it answers |
|---|---|
| **[Securing a community catalogue](catalogue.md)** | How the open catalogue stays safe to let strangers extend: no executable field, the rule set chosen rather than guessed, the SSRF and injection refusals, and every returned image redrawn through a canvas. The checker is public, in this repository. |
| **[A homoglyph-aware word filter](../tools/WORD-GUARD.md)** | A homoglyph-aware defence that keeps the site from printing a slur, held to a written table of 297 cases, and careful never to refuse a real name. The code sits next to it in `tools/`. |

The pictures and animations used across the project are in [`media/`](../media/).

Back to the [project page](../README.md).
