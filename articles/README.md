# Articles

How [SIXFINGERS](https://sixfingers.art) was decided, built and run, one real problem at a time, each with the measurements and, where it helps, the real code. The site's own source is private; these are the parts meant to be read.

If you only have time for two, read **[Design history](design-history.md)** for the product and design thinking and **[Image quality: blind tests and a switched-off AI layer](judged-blind.md)** for the applied AI. For the engineering, start with **[Rendering the laundromat on phones](grey-squares.md)**.

## Product and decisions

| Article | The problem it answers |
|---|---|
| **[Design history: from a Windows XP desktop to a laundromat](design-history.md)** | How the laundromat's interface was designed around the psychology of waiting (the room, the machine panel, the coins, the motion) and what it took to run it smoothly on a phone, then what the Windows XP desktop before it taught. |
| **[Removed features and why](what-i-took-out.md)** | A dated ledger of eleven features that were built and then removed on purpose (a rarity rank, a loyalty card, the "500 people ahead of you", a rating window the Horde could not accept), archived screens beside today's, the code behind each decision, and the four questions every new feature now has to answer. |
| **[Product rules](product-principles.md)** | The rules the product is run by, each dated and shown where it is enforced: no invented number, no dark pattern, every picture labelled as AI (a real download read back byte by byte), private by default, accessible, and honest about what volunteers are asked to give. |
| **[Operating a live product alone](running-it.md)** | Operating a live product without a team: what the site reports about itself, the private dashboard (its real code, captured on sample data), alerts that state their own rule, a constant-time access check, CSV injection, the priority relay, and the decisions the numbers changed. |

## Applied AI

| Article | The problem it answers |
|---|---|
| **[Image quality: blind tests and a switched-off AI layer](judged-blind.md)** | An extra AI layer that rewrote prompts was built properly, tested blind on 591 pictures from real visitors' sentences, and switched off. What improved the pictures was 512 pixels and 25 steps. |
| **[Choosing image models by measured latency](seven-machines.md)** | The models a free, anonymous site can get are nearly all cousins. Choosing them with a stopwatch rather than a headcount, and making them distinct with a seeded, shuffled deck of style cards. |
| **[Estimating wait time over a volunteer GPU queue](wait-time.md)** | Announcing a wait on a queue of volunteers nobody controls, without ever lying: a model refit from real washes, and a countdown that never climbs without saying so on the card. |

## Engineering

| Article | The problem it answers |
|---|---|
| **[Rendering the laundromat on phones](grey-squares.md)** | A GPU memory ceiling that only showed on a real phone, and the WebGL texture that replaced a tiled DOM surface. Debugging a device you cannot profile, and fixing the shape of a thing rather than its details. |
| **[Visual system: a photographic scene under a whole-pixel interface](two-worlds.md)** | A photographic room under an interface built entirely in whole pixels: one pixel unit, a typeface written in the source as rows of `#` and `.`, stepped corners instead of `border-radius`, icons built in four layers, colour taken from the room. Every board is rendered from the site's real code. |
| **[Silent failures](silent-failures.md)** | Bugs that returned valid results: a feed robot found still committing its own timestamp while this was written (765 of the repository's 844 commits) and closed with one line, a deploy that changed nothing, two checkers that disagreed, a check that failed on Windows line endings, and the checks that replaced trust. |

## Safety

| Article | The problem it answers |
|---|---|
| **[Securing a community catalogue](catalogue.md)** | How the Windows version let strangers add machines the site would call, safely: eight threats written down first, no executable field, the rule set chosen rather than guessed, thirteen hostile records run through the real checker, every returned image redrawn, and the robots that answer proposals. The checker is public, in this repository. |
| **[A homoglyph-aware word filter](../tools/WORD-GUARD.md)** | A homoglyph-aware defence that keeps the site from printing a slur, held to 405 checks on every change, and careful never to refuse a real name. The code sits next to it in `tools/`. |

The pictures and animations used across the project are in [`media/`](../media/).

Back to the [project page](../README.md).
