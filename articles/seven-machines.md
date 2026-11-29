# Choosing image models by measured latency, and per-image style recipes

[SIXFINGERS](https://sixfingers.art) promises seven washing machines that each do something different. Under the hood, that promise was harder to keep than it looks, because the models a free, anonymous site can actually get served are nearly all relatives of the same one. This is how the seven were chosen, with a stopwatch rather than a spec sheet, and how they were made to feel distinct anyway, by giving each one a deck of style cards that is shuffled for every wash.

You can see the result before reading how it works: the [same prompt washed on all seven machines](../README.md#one-prompt-seven-machines), six pictures each, unretouched.

## The problem: four cousins and two twins

The site runs on the [AI Horde](https://aihorde.net), a network of volunteers who run image models for strangers. In principle the Horde offers well over a hundred models. In practice, an anonymous request (no account, no key, no credits) is served after everyone who holds priority, and only the models that volunteers actually keep loaded come back in a reasonable time.

When I lined up the seven models that passed that test against the Horde's own reference sheet, the picture was uncomfortable. Four of them were realistic blends from the same Stable Diffusion 1.5 family. Two were anime models that were close to twins. Only one was the plain base model. Seven machines, and on a plain prompt, several of them returned pictures you could not tell apart.

## Choosing by stopwatch, not by headcount

The obvious way to pick a model is by how many volunteers run it. The Horde publishes that number for every model, and it predicts almost nothing. A volunteer who has a hundred models loaded counts as one worker for each of them, but serves the most requested ones first. I saw that number mislead me three separate times before I stopped looking at it.

So models are chosen the way you would choose anything that has to be fast: the same sentence, sent to several candidates at the same moment, and a stopwatch.

- **26 August**, for the third machine of the Windows version: Deliberate came back in 75.8 seconds. Another popular model took 526 seconds. Two more were abandoned at 600.
- **12 October**, the evening the laundromat went live: the same prompt went to eight models at once, and two machines changed model that night because almost nobody was running their old one. The same evening, 191 preview pictures were washed across the seven machines to compare them side by side.
- **13 October**, a wider bench. The models with a strong style of their own (pencil, pixel art, a famous animation studio's look, comic books, and others) were all abandoned after six minutes, on two prompts each. The large modern models at their real size of 1024 pixels (the Flux and SDXL generation) took more than ten minutes; the best of them answered in 379 seconds; one refused outright, asking for 53 credits in advance.

The conclusion was not the one I wanted. The models that would give seven strongly different looks were exactly the ones an anonymous visitor could not get. The models that came back in about a minute were the cousins.

## The answer: a recipe per machine, then a recipe per picture

If the models could not supply the difference, the prompt could. Each machine got a recipe: a few words of style added to the visitor's sentence, and a few things the picture should avoid, sent after the `###` separator that the Horde reads as a negative prompt. The first version was one recipe per machine: the sketch machine added pencil and crosshatching, the cinematic one added a film still and dramatic light.

It worked, and on 13 October I looked at the test sheets and did not want to choose. The sketch machine's pencil pictures were good and its ink pictures were good, and I wanted both in the same wash. So the recipe stopped being a single line and became a small library, sorted along a few axes: the technique, the light, the colour. For every wash, each axis is shuffled like a deck of cards, and the six pictures draw from the top in order. Two pictures in the same wash never get the same combination, and two washes of the same sentence never come out alike.

Here is the painting machine's library, as it is in the site:

```js
deliberate: {                     // the Brushwork machine
  avoid: 'photo, photograph, 3d render, text, watermark',
  axes: [
    ['oil painting, thick impasto', 'watercolor painting on paper', 'gouache painting, flat shapes',
     'impressionist painting', 'dutch golden age oil painting', 'acrylic painting, bold brushwork'],
    ['visible brush strokes', 'canvas texture', 'soft wet edges', 'palette knife',
     'loose and expressive', 'careful glazing'],
    ['warm palette', 'cool palette', 'limited palette', 'chiaroscuro', 'pastel colors',
     'vivid complementary colors'],
  ],
},
```

And the shuffle itself, which is short (identifiers translated from French; the logic is as it runs):

```js
// A small, reproducible random draw seeded by the wash, so the same wash
// always produces the same six recipes, even if it is resumed after the page closed.
function draw(seed) {
  let s = (Number(seed) >>> 0) || 1;
  return () => { s ^= s << 13; s >>>= 0; s ^= s >> 17; s ^= s << 5; s >>>= 0; return s / 4294967296; };
}
function shuffle(list, rnd) {                       // Fisher-Yates
  const a = list.slice();
  for (let k = a.length - 1; k > 0; k--) { const j = Math.floor(rnd() * (k + 1)); [a[k], a[j]] = [a[j], a[k]]; }
  return a;
}

export function sixPrompts(machine, sentence, seed, n = 6) {
  const r = RECIPES[machine];
  sentence = String(sentence).replace(/#/g, ' ');            // '#' would break the negative separator
  if (!r) return Array(n).fill(`${sentence} ### ${NEVER}`);   // Standard, Photographic: the bare model
  const rnd = draw(seed);
  const decks = r.axes.map((axis) => shuffle(axis, rnd));     // one shuffled deck per axis
  const out = [];
  for (let k = 0; k < n; k++) {
    const words = [], avoid = [r.avoid, NEVER];
    for (const deck of decks) {
      const card = deck[k % deck.length];                     // picture k draws card k from each deck
      if (typeof card === 'string') words.push(card);
      else { words.push(card.t); if (card.avoid) avoid.push(card.avoid); }
    }
    out.push(`${sentence}, ${words.join(', ')} ### ${avoid.join(', ')}`);
  }
  return out;
}
```

Three details in there carry more weight than their size suggests:

- **The draw is seeded, not random.** The seed belongs to the wash and is saved with it, so a wash that is interrupted (a phone dropping the page while the visitor switches apps) resumes with exactly the same six recipes. A recipe that changed halfway through a wash would be a quiet bug nobody could reproduce.
- **A card can carry its own exclusions.** On the sketch machine, the pencil and ink cards each add "color" to the things to avoid, and one card out of six does not: that picture keeps a little watercolour. Six black and white faces in a row looked grim, and this keeps the effect without making it a series.
- **Two machines have no recipe on purpose.** Standard and Photographic send the visitor's sentence as typed. Standard is Stable Diffusion 1.5, the model everything else descends from, and its job in the room is to show the raw model with all its strangeness.

The `NEVER` list, added later to every machine including the two bare ones, is short and specific: blur, low resolution, compression artefacts, scribbles, watermarks, text. Nothing in it is against hands. Extra fingers are what the site is named after.

## Names that say what the machine does

The machines first had playful names: Cold Snap, Inkwell, Merge of Merges. Once the recipes were in place, the names no longer told a visitor anything, so on 13 October three plates were re-engraved in the photograph of the room to say what each machine does: BRUSHWORK, SKETCH, CINEMATIC. Because the plates are part of the photograph, that meant retouching and relighting the image at three times of day, and changing the file names so that browsers would not keep showing the old plate from their cache for a week.

## When a machine has nobody behind it

One last case follows from building on volunteers: some evenings, nobody at all is running a machine's model. A machine is never shown as out of order for that. It borrows the closest model (the two realistic machines lean on each other, as do the two anime ones), keeps its own recipe, and says so on its card, for example: "tonight on Dreamshaper: no volunteer runs Deliberate". The visitor still gets a wash that looks like the machine they chose, and the card does not pretend.

## What I would do with a budget

There is an honest limit to all of this. Recipes make seven machines out of a family of cousins; they do not make a cousin into a different model. The way past it is known: a key for the site with Horde credits, kept on the server, would put washes ahead of the anonymous queue and open the large modern models that currently take ten minutes or refuse. That needs an account and a running cost, which the site has deliberately avoided so far. Until then, the stopwatch decides what is in the room, and the deck of cards decides what each picture looks like.

---

*More articles: [Image quality: blind tests and a switched-off AI layer](judged-blind.md) · [Estimating wait time over a volunteer GPU queue](wait-time.md) · [Design history: from a Windows XP desktop to a laundromat](design-history.md) · [all articles](README.md)*
