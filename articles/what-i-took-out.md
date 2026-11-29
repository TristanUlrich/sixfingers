# Removed features and why: rarity, loyalty, queue position, ratings

Most write-ups of a product list what it does. This one lists what [SIXFINGERS](https://sixfingers.art) used to do, or almost did, and no longer does. Every item below was built, or at least prototyped far enough to be looked at for real, and then removed on purpose. Taken together they explain the product better than its feature list, because each one is a decision about what the site is for.

## Things that would have made it "stickier"

**A rarity rank for every picture.** The Windows version graded each picture as it came out of its pack, on a five-step scale from Plain to Unspeakable, measured from the pixels. It was clever, it worked, and it shipped. I removed it the same day. It invented a hierarchy the pictures did not have, and it taught people to open packs hoping for a rank rather than looking at what came out. A strange picture is the point of the site; ranking strangeness turned it into a lottery.

**Ads, rewarded videos, an economy of packs.** Looked at in the first week and dropped. The technical argument was enough on its own: any limit enforced in a visitor's browser can be removed in ten seconds, so a scarcity built there only punishes the honest. But the real reason is simpler. Once I had decided the site would be free, a half-free version with an ad in the middle was worse than either a paid one or a free one.

**A loyalty card.** Ten washes, one free coin. It was built into the profile in October and removed on 13 October. It rewarded volume, and volume is exactly what the volunteers who power the site pay for with their own electricity. Coins exist to keep things fair for them, not to make people wash more.

**A rating system for pictures.** Built on 24 October: a small window to score a picture from 1 to 10 on quality and from 0 to 5 on how cursed it is, with the Horde's identifiers kept on every picture so the ratings could be sent back to improve the models. Tested for real, the Horde answered `AestheticsNotPublic`. Reading its source code explained why: anonymous requests are never shared, and only shared requests can be rated. The feature is switched off rather than faked. And while checking this, I found the legal pages still said anonymous pictures went to a public dataset. They no longer do, so the pages were corrected.

## Numbers that were true and still wrong

**Your place in the Horde's queue.** Early versions showed it, because it was real data straight from the Horde. It was also misleading: the Horde's queue counts every request for every model, so a visitor would read "500 people ahead of you" while their own machine had three. Removed. What the card shows now is the queue for that model alone, scaled by its share of the work, and it never goes up during a wash.

**The Horde's own time estimate.** Shown raw, once, it announced 1,464 seconds for a picture that arrived in 60. It is still read, but only as one input to an estimate built from real washes, and never displayed as it is. That work became its own article: [Estimating wait time over a volunteer GPU queue](wait-time.md).

**A single request for six pictures.** Technically the efficient choice, and it made the progress bar a lie: nothing moved for two minutes, then one volunteer painted all six in ten seconds. Six separate requests, sent 0.62 seconds apart because the Horde refuses more than two per second, are picked up by different volunteers and arrive one by one. Slightly less efficient, and true.

## Designs that were good and wrong for this

**Six "easier" redesigns of the Windows site.** When I noticed the XP desktop was hard for people who had never used Windows, six alternative directions were prototyped side by side. I did not like any of them, and kept the original, made bigger and simpler instead. Two months later the right answer turned out to be neither: a different place altogether. See [Design history: from a Windows XP desktop to a laundromat](design-history.md).

**Machines in every colour.** In the Windows version, each machine's case got its own colour. It turned the desktop into a toy. Only the folder inside the machine changes colour now; the case stays the same.

**Labels that explained.** A red badge with a "6" on unopened packs, then a yellow sticker. Both were notes stuck on the interface to explain it. They were replaced by the thing itself behaving: light leaking out of a closed folder, a folder that trembles as if something were alive inside.

**The laundromat's first ideas.** A cream text box, instant photos that slowly developed, a clothesline to hang the pictures on, a headlight reflection sweeping the room, a fogged porthole you wipe with your finger. Each was built in the first passes on 11 October and each went within a day, because it was either not made of the room's pixels or not made of the room's photograph. The rule that came out of it is its own article: [Visual system: a photographic scene under a whole-pixel interface](two-worlds.md).

**Previews of five pictures on every machine card.** Meant to show the difference between machines before a wash. In practice they did not help anyone choose, and a card is better with three measured numbers than with five thumbnails.

## How a feature earns its way out

Reading back over the list, the reasons fall into four groups, and they are the questions I now ask of anything new before it goes in:

1. **Does it serve the person, or the product's numbers?** Rarity, the loyalty card and ads all served engagement, and all left.
2. **Is it true, or just accurate?** The global queue position was accurate and misleading. A number that is real but tells the wrong story is still a lie.
3. **Does it belong to the world it sits in?** The clothesline was charming and was not part of the room.
4. **Does it actually work for a stranger?** The rating window was finished and could not do its job. A feature that cannot do its job is not shipped with a disclaimer; it is switched off.

None of this is minimalism for its own sake. SIXFINGERS has a physics simulation in its drum, three times of day, a radio with six real stations. It is generous where generosity is the point. What it refuses is anything that turns a strange, free, slightly magical thing into a machine for keeping people around.

---

*More articles: [Design history: from a Windows XP desktop to a laundromat](design-history.md) · [Product rules](product-principles.md) · [Estimating wait time over a volunteer GPU queue](wait-time.md) · [all articles](README.md)*
