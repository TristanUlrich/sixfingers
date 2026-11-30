# Removed features and why: rarity, loyalty, queue position, ratings

Most write-ups of a product describe what it does. This one describes what [SIXFINGERS](https://sixfingers.art) used to do, or came close to doing, and no longer does. Every item below was built, or prototyped far enough to be judged on a real screen, and then taken out on purpose. Read together, they explain the product better than its feature list, because each removal is a decision about what the site is for and, just as often, about whom it must not be unfair to.

The project keeps a dated log of every idea that was refused, which is where the dates and quotes below come from. Nothing here is reconstructed from memory.

## Contents

- [The ledger](#the-ledger)
- [Features that would have kept people around](#features-that-would-have-kept-people-around)
- [Numbers that were true and still misleading](#numbers-that-were-true-and-still-misleading)
- [A feature that could not do its job](#a-feature-that-could-not-do-its-job)
- [Designs that did not belong to the room](#designs-that-did-not-belong-to-the-room)
- [The questions a new feature now has to answer](#the-questions-a-new-feature-now-has-to-answer)

## The ledger

| Date (2026) | What was built | How far it got | Why it left |
|---|---|---|---|
| 16 August | Ads, rewarded videos, an economy of packs | Designed | A limit enforced in the browser is bypassed in ten seconds; then the site became free |
| 17 August | A rarity rank measured on every picture's pixels | Shipped at 12:52 | Removed by 22:42: it invented a hierarchy the pictures did not have |
| 18 August | A red "6" badge, then a yellow sticker, on unopened packs | Shipped | Labels explaining the interface, replaced by the interface behaving |
| 23 August | Six "easier" redesigns of the Windows desktop | Prototyped side by side | None was liked; the existing design was enlarged instead |
| 31 August | Machines in every colour | Shipped | "It was turning into a toy" |
| 11 October | A cream text box, developing instant photos, a clothesline, a headlight sweep, a fogged porthole | Built, all on the first day of the laundromat | Not made of the room's photograph, or not made of its pixels |
| 12 October | Five preview pictures on every machine card | Built | They did not help anyone tell the machines apart |
| 12 to 13 October | A loyalty card: ten washes, one free coin | Shipped | It rewarded volume, which volunteers pay for |
| 13 October | The visitor's place in the Horde's global queue | Shipped | "500 people ahead of you" when the machine had three |
| 13 October | One request for six pictures | Shipped since August | Nothing moved for two minutes, then everything arrived at once |
| 24 October | A rating window sending scores back to the Horde | Built and tested live | The Horde cannot accept ratings for anonymous requests |

## Features that would have kept people around

The first group is the most instructive, because each of these is a standard growth mechanic, each one worked, and each one was removed for the same underlying reason: it served the product's numbers rather than the person in front of it.

**A rarity rank for every picture.** The Windows version of the site graded each picture as it came out of its pack, on a five-step scale from Plain to Unspeakable, computed from the pixels themselves. It was clever, it worked, and it shipped at 12:52 on 17 August. By 22:42 the same day it was gone, in a commit titled "drop rarity". It invented a hierarchy the pictures did not have, and it taught people to open packs hoping for a rank instead of looking at what came out. A strange picture is the whole point of the site, and ranking strangeness turned that into a lottery. The rule written that evening still stands: nothing on the site is scored, ranked or rolled. A picture is one you keep or one you do not, and that is your call rather than a number's.

**Ads, rewarded videos and an economy of packs.** These were sketched on 16 August, in the project's first days, and dropped the same week. The technical argument would have been enough on its own: any limit enforced in a visitor's browser can be removed in ten seconds with the developer tools, so a scarcity built there only punishes the honest. The deeper reason is that once the site was going to be free, a half-free version with an advert in the middle was worse than either a paid product or a free one. The site now accepts donations and sells nothing, and no feature is unlocked by paying.

**A loyalty card.** In the laundromat's second week, the profile opened on a "laundry card": a cream card stamped with a scribbled circle in the colour of each machine you had used, and a star that paid out a free coin after ten washes. It looked charming and it was exactly the kind of detail that makes a place feel real.

![On the left, the profile on 12 October with its laundry card, seven of ten circles stamped in machine colours and a star promising a free coin, above six statistics; on the right, today's profile with three numbers and an invitation to sign in](../media/design/took-out-loyalty.jpg)

*The archived profile from 12 October, and the profile as it is today.*

It was taken out the next day, 13 October. A loyalty card rewards volume, and volume is precisely what the volunteers who power the site pay for with their own graphics cards and electricity. Coins on SIXFINGERS exist to keep the queue fair for those volunteers and for everyone waiting in it; a mechanism that encourages people to wash more works directly against that. The same pass removed most of the statistics around the card (first wash, hearts given, words per prompt, days on the site), which were decoration pretending to be information. The profile now shows the person and three numbers that mean something: washes, pictures and favourite machine.

## Numbers that were true and still misleading

The site has a rule that any number shown on screen is a number that was measured. These three removals are the cases where that rule turned out not to be enough, because a measured number can still tell the wrong story.

**The visitor's place in the Horde's queue.** Early versions of the site showed the visitor's position in the AI Horde's queue, straight from the Horde's own response. It was real data, and it was misleading: that position counts every request for every model on the network, so a visitor would read "500 people ahead of you" while the machine they had chosen had three requests waiting. It was removed on 13 October. The card now shows the queue for that model alone, and the wait estimate never climbs in silence during a wash.

![The three numbers on a machine card: a wait of 1:20, 0 requests ahead and 4 helpers](../media/design/took-out-card-numbers.png)

*What the card counts today, captured live: the wait for this machine, the requests ahead on this machine, and the volunteers currently running it.*

**The Horde's own time estimate.** Shown raw in an early version, it once announced 1,464 seconds for a picture that arrived in 60. It is still read, as one input among several, but never displayed as it is; the countdown on the site comes from a model fitted on real washes. That work became its own article: [Estimating wait time over a volunteer GPU queue](wait-time.md).

**A single request for six pictures.** Asking the Horde for six pictures in one request was the obvious and efficient choice, and it was what the site did for two months. Measured on the evening of 13 October, it made progress a lie: the request waited two or three minutes, then a single volunteer painted all six in about ten seconds. Nothing moved, then everything arrived. Six separate requests of one picture each are picked up by different volunteers, and in the same measurement they arrived one by one between the 110th and the 155th second. The Horde refuses more than two submissions per second, so the requests are spaced out:

```js
// js/horde.js: six requests of one picture, not one request of six (13 October 2026)
for (let k = 0; k < PACK_SIZE; k++) {
  const body = { prompt, params: { n: 1, seed: String((Number(seed) + k * 7919) % 4294967295), ... }, models: [model] };
  job = await envoyer(body);               // retried with backoff if the Horde answers 429
  if (job && job.id) ids.push(job.id);
  await sleep(620);                        // the Horde accepts at most two submissions per second
}
```

It costs a little more network traffic and a few hundred milliseconds at the start of a wash. In exchange, every picture that appears is a picture that has just been finished, and the six slots fill at the pace the volunteers actually work.

## A feature that could not do its job

**A rating window for pictures.** On 24 October the site gained a small "rate it" window: how good a picture is, from 1 to 10, and how cursed, from 0 to 5, with the Horde's identifiers kept on every picture so that the ratings could be sent back to the Horde, which uses them to improve its models and rewards them with kudos. It was finished, styled and wired up. Tested for real, the Horde answered `AestheticsNotPublic`.

Reading the Horde's source code explained why. Its request handler forces the `shared` flag to false for every request except one experimental model, and only shared requests can be rated. Anonymous visitors, who are almost everyone on SIXFINGERS, can therefore never rate anything. The feature was switched off rather than faked, and the reason is written next to the switch so that it can be turned back on if the Horde ever reopens sharing:

```js
// js/laverie/notes.js
/* (24 October, read in the Horde's code, horde/apis/v2/stable.py): `shared` is
   forced to false for every request except the "SDXL_beta" model, and only shared
   requests can be rated. Rating cannot give anything back today: it is switched
   off, ready if the Horde reopens sharing. */
export const NOTES_ACTIVES = false;
```

Checking this had a useful side effect. The site's legal pages still said that anonymous pictures were contributed to a public dataset, which had been true when they were written and was no longer true. They were corrected the same day.

## Designs that did not belong to the room

The last group is about the visual system rather than the product, and the reasons are aesthetic in the strict sense: each idea was pleasant on its own and wrong for the place it sat in.

**The laundromat's first ideas.** On 11 October, the first day of the laundromat, the prompt was typed into a cream text box laid over the floor. The pictures came out as instant photos in a worn frame and slowly developed, then hung on a clothesline. A headlight reflection swept across the room, and there was a proposal to wipe a fogged porthole with a finger. All of them were gone by the evening.

![On the left, the first pass of the laundromat on 11 October with a cream "Write a phrase" box sitting on the floor; on the right, the same room today with the prompt typed directly onto the tiles](../media/design/took-out-prompt.jpg)

*The first pass, and the room today. The machines have changed names since, and the prompt line is now part of the floor rather than a box placed on it.*

The cream box was the clearest case. It was a perfectly ordinary text field, and that was the problem: it looked like a web form placed on top of a photograph, a generic component that could have come from any site. Today the prompt is a chevron and a line of pixel letters typed straight onto the tiles, with ghost suggestions writing themselves when the line is empty. The photos, the clothesline and the headlights failed for the same reason in the other direction: they were drawn objects pretending to be part of the photograph. The rule that came out of that day is its own article: [Visual system: a photographic scene under a whole-pixel interface](two-worlds.md).

**Labels that explained.** In the Windows version, unopened packs first carried a red badge with a "6", then a yellow sticker. Both were notes stuck onto the interface to explain it. They were replaced by the object behaving: light leaking out of a closed folder, and a folder that trembles as if something were alive inside. An interface that needs a label to say "open me" has usually not made opening feel worth doing.

**Machines in every colour.** On 31 August, each machine on the Windows desktop got its own case colour. It turned the desktop into a toy, in the words of the log, and the cases went back to one colour: only the folder inside a machine kept its own. The idea came back in a better form in the laundromat, where the machines are painted in the photograph and lend their colour to the interface rather than the other way round.

**Six "easier" redesigns.** On 23 August, after noticing that the Windows desktop was hard for people who had never used Windows, six alternative directions were prototyped and laid out side by side. None of them was liked, and the original was kept, made larger and simpler instead. Two months later the real answer turned out to be neither: a different place altogether, told in [Design history: from a Windows XP desktop to a laundromat](design-history.md).

**Previews on every machine card.** On 12 October each machine card showed five pictures it had made from the same prompt, meant to show the difference between machines before a wash. In practice they did not help anyone choose, and they were set aside. A card is clearer with three measured numbers than with five thumbnails.

## The questions a new feature now has to answer

Reading back over the ledger, the reasons fall into four groups, and they have become the questions asked of anything new before it goes in.

1. **Does it serve the person, or the product's numbers?** Rarity, the loyalty card and advertising all served engagement, and all left.
2. **Is it true, or merely accurate?** The global queue position and the single six-picture request were both accurate and both misleading. A real number that tells the wrong story is still a lie.
3. **Does it belong to the world it sits in?** The clothesline was charming, and it was not part of the room.
4. **Can it actually do its job for a stranger?** The rating window was finished and could not work for anonymous visitors. A feature that cannot do its job is not shipped with a disclaimer; it is switched off and documented.

None of this is minimalism for its own sake. SIXFINGERS has a physics simulation in its drum, three times of day, and a radio with real stations. It is generous wherever generosity is the point. What it refuses is anything that would turn a strange, free and slightly magical thing into a machine for keeping people around.

---

*More articles: [Design history: from a Windows XP desktop to a laundromat](design-history.md) · [Product rules](product-principles.md) · [Estimating wait time over a volunteer GPU queue](wait-time.md) · [all articles](README.md)*
