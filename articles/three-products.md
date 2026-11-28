# Three products in two months: how SIXFINGERS found its shape

SIXFINGERS did not start as a laundromat. In the two months between the first commit on 14 August 2026 and the laundromat going live on 12 October, it was three different products, each one built far enough to be used, judged, and then either kept or thrown away. The engine underneath barely changed after the first night. What changed was the answer to a harder question: what should it feel like to ask a machine for a picture?

This is that story, with the decisions that moved it and the reasons behind them. The other articles in this [folder](README.md) are about how individual parts are built; this one is about why the whole thing looks the way it does.

## Version zero: a placeholder dressed as a product (13 August)

The first idea was a platform for "cursed" generations, the strange and funny failures of image models, with a timeline of models from 2022 onwards. The first prototype had no real model behind it at all. A small Python script produced abstract textures in place of pictures, so the interface could be shown before anything worked. Looked at honestly the same evening, it was a placeholder dressed as a product, and it was dropped.

The constraints that shaped everything afterwards were decided that night, and none of them has moved since:

- **It costs nothing, to anyone.** My laptop at the time, an Intel MacBook Air with 8 GB of memory, would have needed ten to twenty minutes per picture. Paid inference services were ruled out because I wanted the site free for visitors and free to run. A hosted GPU option was studied and rejected because it put too much friction in front of a first visit.
- **No server.** The answer, settled at two in the morning on 14 August, was a purely static site that talks from the visitor's browser directly to the [AI Horde](https://aihorde.net), a network of volunteers who run image models for strangers, free, anonymous, with no key. A second provider was tried alongside and turned out to be blocked for browsers by its bot protection.
- **The first real picture** came back that night: Will Smith eating spaghetti, from Stable Diffusion 1.5, in 13.5 seconds.

Version 1 shipped at 3 am the same night: a dark terminal-style page with a dial that carried one sentence through nine models from 2022 to 2024, and a "lineup" mode that ran all nine at once so you could watch the hands get better. It was called SevenFingers.

## Version two: a Windows XP desktop and packs of cards (16 August to 17 September)

Two days later I came back with a complete rethink. The reference was the pack-opening mechanic of card games: you do not receive a picture, you receive a sealed pack and open it. The setting was an operating system from the era when these strange images belong, a faithful Windows XP desktop. The decisions taken that evening are the ones I still stand by:

- **No money, for now.** Ads and rewarded videos were looked at and dropped: a limit enforced in the browser can be bypassed in ten seconds, and once the idea was free, the honest move was to go all the way with it.
- **All rights reserved.** The first version had shipped under an open licence; it was withdrawn three days later. I wanted the site to be mine.
- **Six, not seven.** On the fourth day the name changed, because six fingers is the real, recognisable failure of generated hands. SevenFingers became SIXFINGERS, and a pack became six pictures.

Before any code, a research pass established the fact the whole version rested on: a single request to the Horde for seven pictures came back in 13 to 38 seconds. The desktop went live on 18 August. Over the following month it grew a ritual (a pack was a Windows folder you knocked on in a darkened room until light broke out of it), local accounts with no server and no password, an export of a whole account to a file, a public catalogue that strangers could add machines to, and a small social wall built on GitHub Discussions.

It was a real product with real depth, and it had a real problem. On 23 August I noticed it myself: the site was so faithful to Windows that it was hard to use for anyone who did not know Windows. Six "easier" redesign directions were prototyped side by side. I rejected all six and kept the original, made bigger and simpler: taskbar from 40 to 48 pixels, icons from 32 to 40, text from 11 to 13, fifteen menu entries down to seven. That held for a while. But by mid-September the conclusion was hard to avoid: the mechanics were right and the skin was wrong.

## Version three: a laundromat, in one day (11 October)

After three and a half weeks away from it, I came back on 11 October with one instruction to myself: keep everything that works, change the whole skin. The only things allowed to survive were the name and the six-fingered hand.

The idea was a retro laundromat. You write a sentence, it goes into a washing machine, and the pictures come out one at a time. A laundromat is a place built for waiting, which is exactly what a free model on volunteer computers asks of you. And the constraint that made it work came early that afternoon: **one wall, seen from the front, the machines facing you**, as a real photograph, with the whole interface in coarse pixels on top of it.

The day went like this:

- Four master photographs of the room were generated. I picked the fourth, the one where the machines were less dirty, and had three things retouched: the neon would read "sixfingers", the yellow sign would say INSTRUCTIONS, the cork board would go.
- By seven in the evening the master scene was finished at 6336 by 2688 pixels, with each machine's name engraved on its plate and no real brand anywhere. By eight it existed at three times of day, with the wall emptied of machines, each drum without its door, and seven out-of-order variants, all cut to measured coordinates. The whole room cost about 104 credits on the image service; the sounds, the font, the icons and everything else cost nothing, because they are made in code.
- At ten that evening, before giving any feedback on the first pass, I asked for the critical review first. It said the site "gave nothing back" after a wash, the show happened in miniature, four machines out of seven were out of reach on a phone. That list matched most of mine, and the next five versions followed overnight.

The laundromat replaced the Windows site on 12 October at 17:20. The old code is archived, not deleted, and the public catalogue survived the change untouched.

## What stayed constant

Three products in two months sounds like a lack of direction. Looking back, I read it the other way round. The parts that were decided on the first night never moved: free, no server, the AI Horde, measured numbers rather than invented ones. The parts that moved were the ones that should be tested on real use: the metaphor, the ritual, the skin. Each version was built far enough to be used for real before it was judged, and each one left something behind that the next one kept:

| Version | What it taught | What survived |
|---|---|---|
| The placeholder | A demo without a real engine is not a product | The constraints: free, static, no key |
| The terminal | Watching models fail is fun, but a dial is not an experience | The real engine and the first measurements |
| Windows XP | A ritual makes the wait worth having; a skin can lock people out | The ritual, accounts, export, the public catalogue, the word guard |
| The laundromat | A place made for waiting fits a product made of waiting | Everything above, in a room people understand at first sight |

The lesson I take from it is about when to commit. Commit early to the things that are about values and cost (who pays, what it refuses to do, what it promises), because those are expensive to change later and cheap to decide now. Stay loose on the things that are about feel, because you cannot know them until people have used them. SIXFINGERS changed its skin twice and its principles never.

---

*More articles: [What I took out](what-i-took-out.md) · [Better pictures, judged blind](judged-blind.md) · [Measured, honest, responsible](product-principles.md) · [all articles](README.md)*
