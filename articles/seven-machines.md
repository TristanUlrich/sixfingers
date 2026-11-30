# Choosing image models by measured latency, and per-image style recipes

*How the seven machines of SIXFINGERS were chosen with a stopwatch rather than a spec sheet, and how a family of near-identical models was made to look distinct with a shuffled deck of style cards.*

[SIXFINGERS](https://sixfingers.art) promises seven washing machines that each do something different. That promise was harder to keep than it looks, because the models a free, anonymous site can actually get served are nearly all relatives of the same one. This article covers both halves of the answer: how the seven models were chosen by measuring what actually comes back, and how each machine was given a library of style "cards" that is shuffled for every wash, so that seven cousins produce seven recognisable looks and no two washes come out alike.

You can see the result before reading how it works: the [same prompt washed on all seven machines](../README.md#one-prompt-seven-machines), six pictures each, unretouched.

**Contents**

1. [Four cousins and two twins](#1-four-cousins-and-two-twins)
2. [Choosing by stopwatch](#2-choosing-by-stopwatch)
3. [From one recipe per machine to one recipe per picture](#3-from-one-recipe-per-machine-to-one-recipe-per-picture)
4. [The deck, in code](#4-the-deck-in-code)
5. [What the recipes produce](#5-what-the-recipes-produce)
6. [When nobody is running a machine's model](#6-when-nobody-is-running-a-machines-model)
7. [The honest limit](#7-the-honest-limit)

---

## 1. Four cousins and two twins

The site runs on the [AI Horde](https://aihorde.net), a network of volunteers who run image models for strangers. In principle it offers well over a hundred models; on the 25th of August it listed 163, every one with at least one volunteer. In practice, an anonymous request (no account, no key, no credits) is served after everyone who holds priority, and only the models that volunteers actually keep loaded come back in a reasonable time. On the 13th of October, about fourteen computers were really available to everyone at once.

When I lined up the seven models that passed that test against the Horde's own reference sheet, the picture was uncomfortable. Four of them were realistic blends from the same Stable Diffusion 1.5 family, two were anime models close to twins, and only one was the plain base model. Seven machines, and on a plain prompt several of them returned pictures you could not tell apart. The site had a variety problem that model choice alone could not solve.

## 2. Choosing by stopwatch

The obvious way to pick a model is by how many volunteers run it, since the Horde publishes that number for every model. It predicts almost nothing. A volunteer with a hundred models loaded counts once for each of them but serves the most requested ones first, so a model can show six volunteers and still never come back. I saw that number mislead three separate times before I stopped looking at it, and it became a rule in the project: models are chosen the way you would choose anything that has to be fast, by sending the same sentence to several candidates at the same moment and timing them.

<img src="../media/model-latency.png" width="900" alt="A chart of measured waits for one anonymous picture by model. The three models kept, Anything v5, Deliberate and AbsoluteReality, came back in 18 to 150 seconds. In a race on 26 August, Deliberate took 76 seconds and Rev Animated 8 minutes 46, while two other popular models gave nothing after 10 minutes. Ten models with a strong style gave nothing after 6 minutes. Large modern models at 1024 pixels took 5 to more than 10 minutes, and one refused outright.">

<sub>From the project's measurement log. Every bar is a real anonymous request; the waits move from hour to hour, so they are a snapshot, not constants.</sub>

The chart holds three separate lessons. The race of the 26th of August, run to choose a third machine for the Windows version of the site, is why Deliberate is in the room: 76 seconds against almost nine minutes for another popular model and nothing at all from two more. The bench of the 13th of October is the one I would rather not have seen, because the models that would have given seven strongly different looks out of the box, those with a pronounced style of their own (pencil, pixel art, comic books, a famous animation studio's look), were exactly the ones an anonymous visitor could not get: ten of them produced nothing in six minutes. And the large modern models at their real size of 1024 pixels, the Flux and SDXL generation that everyone talks about, took five to more than ten minutes, with one refusing outright and asking for 53 credits in advance.

The models that came back in about a minute were the cousins. On the evening the laundromat went live, two machines changed model because almost nobody was running their old one, and 191 preview pictures were washed across the seven machines to compare them side by side. The comparison confirmed the problem of the previous section: chosen for speed, the machines looked alike.

## 3. From one recipe per machine to one recipe per picture

If the models could not supply the difference, the prompt could. Each machine got a recipe: a few words of style added to the visitor's sentence, and a few things the picture should avoid, sent after the `###` separator that the Horde reads as a negative prompt. The first version gave each machine a single line, pencil and crosshatching for the sketch machine, a film still and dramatic lighting for the cinematic one.

It worked, and on the 13th of October I looked at the test sheets and did not want to choose. The sketch machine's pencil pictures were good and its ink pictures were good, and I wanted both in the same wash. So a recipe stopped being one line and became a small library sorted along a few axes, typically the technique, the light and the colour. For every wash, each axis is shuffled like a deck of cards and the six pictures draw from the top in order, so two pictures in the same wash never get the same combination and two washes of the same sentence never come out alike. At the same time the machines were renamed after what their recipes do, and the new names were engraved on their plates in the photograph of the room (the story is in [Design history](design-history.md)).

| Machine | Model | What the deck draws from | Always avoided |
|---|---|---|---|
| Brushwork | Deliberate | a technique (oil impasto, watercolour, gouache, impressionist, Dutch golden age, acrylic), a brushwork, a palette | photo, 3D render, text, watermark |
| Daydream | Anything Diffusion | an anime style (illustration, cel shading, manga panel, painted background, chibi, 1990s still), a colour or composition | photo, 3D, text, watermark |
| Sketch | Anything v5 | a medium (graphite, ink, charcoal, ink wash, lineart with screentone, ink and watercolour), a line quality, a tone | photo, photorealism, 3D render, blur; colour on five cards out of six |
| Standard | Stable Diffusion 1.5 | nothing: the sentence goes in as typed | (only the shared list below) |
| High Gloss | Dreamshaper | a style (digital painting, concept art, glossy 3D render, fantasy illustration, studio shot, storybook), a light | text, watermark, blur |
| Cinematic | AbsoluteReality | a shot (film still, poster, wide shot, close-up, anamorphic frame, over the shoulder), a light, a colour grade | flat lighting, cartoon, illustration, text, watermark |
| Photographic | ICBINP | nothing: the sentence goes in as typed | (only the shared list below) |

A short list is added to every machine, including the two that take the sentence as typed: blur, low resolution, compression artefacts, scribbles, smudges, watermarks and stray text. Nothing in it is about hands or fingers. The extra fingers are what the site is named after; the list is only there to avoid mush.

## 4. The deck, in code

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

And the shuffle that turns it into six prompts (identifiers translated from French; the logic is as it runs):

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

Running the site's real function on the same sentence with two different seeds shows what a visitor gets from two washes of "an astronaut riding a horse" on Brushwork:

| Picture | Wash with seed 1234 | Wash with seed 98765 |
|---|---|---|
| 1 | watercolor painting on paper, careful glazing, limited palette | gouache painting, flat shapes, loose and expressive, vivid complementary colors |
| 2 | dutch golden age oil painting, loose and expressive, chiaroscuro | dutch golden age oil painting, careful glazing, cool palette |
| 3 | acrylic painting, bold brushwork, visible brush strokes, vivid complementary colors | impressionist painting, canvas texture, limited palette |
| 4 | impressionist painting, canvas texture, warm palette | oil painting, thick impasto, soft wet edges, chiaroscuro |
| 5 | gouache painting, flat shapes, palette knife, pastel colors | acrylic painting, bold brushwork, palette knife, pastel colors |
| 6 | oil painting, thick impasto, soft wet edges, cool palette | watercolor painting on paper, visible brush strokes, warm palette |

Three details in that code carry more weight than their size suggests. The draw is seeded rather than random: the seed belongs to the wash and is saved with it, so a wash interrupted when a phone drops the page resumes with exactly the same six recipes, and a recipe that changed halfway through a wash would be a quiet bug nobody could reproduce. A card can carry its own exclusions: on the sketch machine, the pencil and ink cards each add "color" to the things to avoid and one card out of six does not, so that picture keeps a little watercolour, because six black and white faces in a row looked grim. And two machines have no recipe on purpose. Standard is Stable Diffusion 1.5, the model everything else descends from, and its job in the room is to show the raw model with all its strangeness.

## 5. What the recipes produce

These are real washes of "an astronaut riding a horse", taken on the live site on the 28th of November, six pictures per wash and nothing picked over.

<img src="../media/machines/brushwork.jpg" width="900" alt="Six paintings of an astronaut riding a horse from Brushwork: a loose watercolour, a flat gouache poster, a bright impasto, a naive oil, a classical equestrian portrait, and a gilt-framed oil under a swirling night sky.">

<sub>Brushwork (Deliberate): six techniques from one deck, from watercolour to a gilt-framed oil.</sub>

<img src="../media/machines/sketch.jpg" width="900" alt="Six drawings of an astronaut riding a horse from Sketch: bold black ink, ink wash on tan paper, a soft pencil study, a comic-book panel with screentone, a faint graphite sketch, and a detailed pencil rendering.">

<sub>Sketch (Anything v5): ink, wash, pencil and a comic panel, from the same sentence.</sub>

<img src="../media/machines/cinematic.jpg" width="900" alt="Six film stills of an astronaut riding a horse from Cinematic: a rearing horse under a starship hull, a close-up of a white horse at golden hour, a gallop under storm clouds, a low-angle portrait, a rider kicking up dust, and a black and white frame above the clouds.">

<sub>Cinematic (AbsoluteReality): a shot, a light and a grade per picture.</sub>

<img src="../media/machines/standard.jpg" width="900" alt="Six raw Stable Diffusion 1.5 pictures of an astronaut riding a horse: a man and a child in a field beside a white horse, an astronaut floating over the Earth with no horse, a rider in a red suit, a painted rider on a black horse, a close-up of a chestnut horse, and a rider in a red-dirt arena.">

<sub>Standard (Stable Diffusion 1.5), no recipe: the raw model, a stranger in a field and a horse that vanishes included.</sub>

Brushwork and Cinematic share a model family with two other machines, and the recipes are what make them unmistakable. Standard is the control: the same sentence with nothing added, which is why it is the machine that looks most like the early era the site is about.

## 6. When nobody is running a machine's model

Building on volunteers means that some evenings nobody at all is running a given model. A machine is never shown as out of order for that. It borrows the closest model, keeps its own recipe, and says so on its card, for example: "tonight on Dreamshaper: no volunteer runs Deliberate". The pairs were chosen so that the recipe still makes sense on the borrowed model:

| Machine | Its model | If nobody runs it, it borrows |
|---|---|---|
| Brushwork | Deliberate | Dreamshaper (High Gloss) |
| High Gloss | Dreamshaper | Deliberate (Brushwork) |
| Standard | Stable Diffusion 1.5 | Deliberate |
| Daydream | Anything Diffusion | Anything v5 (Sketch) |
| Sketch | Anything v5 | Anything Diffusion (Daydream) |
| Cinematic | AbsoluteReality | ICBINP (Photographic) |
| Photographic | ICBINP | AbsoluteReality (Cinematic) |

The wait shown on the card is then computed for the borrowed model, since that is the queue the wash will actually join. The visitor still gets a wash that looks like the machine they chose, and the card does not pretend otherwise.

## 7. The honest limit

Recipes make seven machines out of a family of cousins; they do not turn a cousin into a different model. The way past that limit is known: a key for the site with Horde credits, kept on the server, would put washes ahead of the anonymous queue and open the large modern models that currently take ten minutes or refuse. That needs an account and a running cost, which the site has deliberately avoided so far. Until then, the stopwatch decides what is in the room, and the deck of cards decides what each picture looks like.

The method generalises beyond this site. When the input you can afford is limited, measure what is actually available rather than what is advertised, accept the constraint, and move the differentiation to the layer you control, here a few words of prompt, organised so that variety is a property of the system rather than an accident.

---

*Related: [Image quality: blind tests and a switched-off AI layer](judged-blind.md) · [Estimating wait time over a volunteer GPU queue](wait-time.md) · [Design history](design-history.md) · [all articles](README.md)*
