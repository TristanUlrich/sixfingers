# Image quality on the AI Horde: blind tests, and a prompt-rewriting layer I switched off

*How SIXFINGERS went from soft, unfinished pictures to its current settings in October 2026: the research, the blind benchmark, an extra AI layer that was built properly and lost, and what decided it.*

By late October, [SIXFINGERS](https://sixfingers.art) had a problem that no amount of interface work could hide. Too many pictures came back looking unfinished: soft, smudged, and sometimes a grey paste where a face should have been. The site is built around the charm of early image models getting things wrong, and a six-fingered hand is part of that charm, but mush is not. Mush is just a bad picture, and it was arriving often enough to undermine everything around it.

This article describes how that was fixed. Part of the fix was two numbers in a request. The other part was an additional layer of AI that rewrote the visitor's sentence before sending it, which was designed carefully, tested blind against real visitors' sentences, and switched off because it lost. It is the most applied-AI part of the project, and the decision in it I value most is the one that removed a model rather than added one.

**Contents**

1. [Where the soft pictures came from](#1-where-the-soft-pictures-came-from)
2. [Research before changes](#2-research-before-changes)
3. [A benchmark that could not flatter me](#3-a-benchmark-that-could-not-flatter-me)
4. [Round one: picture settings](#4-round-one-picture-settings)
5. [The rewriting layer](#5-the-rewriting-layer)
6. [Round two: thirty real sentences](#6-round-two-thirty-real-sentences)
7. [The decision, and what stayed in the code](#7-the-decision-and-what-stayed-in-the-code)
8. [What I take from it](#8-what-i-take-from-it)

---

## 1. Where the soft pictures came from

The settings were my own doing. The site runs on the [AI Horde](https://aihorde.net), where volunteers lend their graphics cards to strangers for free, and from the start I had chosen to ask as little of their time as possible: pictures of 384 pixels and only 12 to 14 sampling steps (the number of passes a diffusion model makes to refine an image from noise), dropping to 320 pixels and 10 steps on machines with few volunteers behind them. It was kind to the volunteers and quick for visitors, and it was the cause of the problem.

At 320 pixels and 10 steps, the Sketch machine produced grey sludge, and a developer of the Horde put it plainly when the question came up: ten steps is definitely too little. A first correction on the 27th of October set a floor of 384 pixels and 12 steps, switched every machine to a better sampler (DPM++ 2M with the Karras noise schedule), and added a short list of things no machine should ever return: blur, low resolution, compression artefacts, scribbles, watermarks and stray text. Nothing in that list is about hands or fingers, because extra fingers are the house style and mush is not.

That helped, but "it helped" was an impression, and the whole site is built on not trusting impressions. The next step was to find out properly.

## 2. Research before changes

Before touching anything else, I started with research under one rule: every claim had to come with a source and a certainty level, either verified in the Horde's own code or documentation, probable with the reasoning stated, or marked as not found and to be tested. The point was to separate what the Horde actually allows an anonymous visitor from what forum posts say it allows. The findings that shaped the rest:

| Question | Finding | Certainty |
|---|---|---|
| Can an anonymous request ask for 512 px and 25 steps? | Yes. The Horde's code does not block these values for anonymous requests below its cost thresholds. | Verified in the code |
| What is the biggest gain without tricks? | 512 by 512, 25 steps, DPM++ 2M Karras, guidance scale 5 to 7. | Verified, then measured |
| Do "turbo" add-ons (LCM, Hyper-SD) give good pictures in 4 to 8 steps? | They exist and anonymous requests may use them, but if a volunteer fails to download one it is skipped silently and the picture comes out without it, at 8 steps, broken. | Verified; tested in the bench |
| Does the Horde's high-resolution fix help? | It is disabled for SD 1.5 at 512 pixels or below, so it does nothing at the sizes the site uses. | Verified in the code |
| Do learned negative embeddings cost anything? | One unit of the Horde's currency per request in total; volunteers download them automatically. | Verified; anonymous access to be tested |
| Why does a sentence with several subjects lose half of them? | SD 1.5 weights the start of the prompt and merges subjects; word order, weights and short phrases help. | Probable, with sources |

Two of those rows explain why the eventual answer was so simple. The settings that mattered most were allowed and free, and the clever shortcuts carried a failure mode that would have been invisible in production: a turbo add-on that silently does not load produces a bad picture with no error anywhere.

## 3. A benchmark that could not flatter me

A test in which I know which picture came from which setting is not a test, because I would see what I hoped to see. So the benchmark was built to be blind from the start. The same sentences went to the same machines under each setting, through the free anonymous key, and every picture was kept with its real wait time and the settings it was made with. Each variant is a small function that turns a machine and a sentence into the six requests a wash would send (translated from the French source; the values are as they ran):

```python
def v_current(machine, sentence, seed, n):     # the site as it was: 384 px, 14 steps
    return [request(p, MODELS[machine], 384, 384, steps=14, cfg=7, sampler='k_dpmpp_2m', karras=True, seed=seed + k * 7919)
            for k, p in enumerate(recipe(machine, sentence, seed, n))]

def v_512_25(machine, sentence, seed, n):      # the candidate: 512 px, 25 steps
    return [request(p, MODELS[machine], 512, 512, steps=25, cfg=6, sampler='k_dpmpp_2m', karras=True, seed=seed + k * 7919)
            for k, p in enumerate(recipe(machine, sentence, seed, n))]
```

The same seeds were used for every variant, so differences came from the settings and not from luck, and the recipes came from the site's own code rather than a copy. Three other details were there to keep the comparison fair and the volunteers unbothered. All requests were shuffled together before sending, so that every variant shared the same hours of the queue, since a setting tested at three in the morning would look faster than one tested at nine in the evening. No more than nine requests were ever in flight, with at least a second between two sends. And the run could be stopped and resumed without asking twice for a picture it already had.

The comparison sheet was then built for judging without knowing. Each row is one sentence on one machine, the pictures of every variant in that row are shuffled together with a fixed random seed, and nothing on the sheet says which picture came from which setting. You keep every picture you would keep, as many as you like per row, or tick "none of these" when nothing deserves it; strange and cursed pictures are welcome, mush is not. Only after the last machine does a summary reveal how many kept pictures each variant earned.

## 4. Round one: picture settings

The first round compared the site's settings at the time with larger and longer ones, along with the turbo add-ons and a few other variants from the research. I judged it blind, row by row. **The old setting was kept 3 times out of 84.** On the 29th of October every machine moved to 512 pixels and 25 steps, and the turbo add-ons were rejected: they took two to five minutes per wash in practice, and four pictures out of ten came back empty.

<img src="../media/quality-before-after.jpg" width="900" alt="Two rows of six portraits of an old fisherman made by the Standard machine. The first row, at 384 pixels and 14 steps, has harsher contrast and smoother, slightly plastic skin. The second row, at 512 pixels and 25 steps, shows finer texture in the beards, wrinkles and fabric, and softer natural light.">

<sub>Re-run for this article on 30 November through the live site, with its built-in switch for the old settings (`?qualite=0`): the same sentence on the same machine, one real wash each. Different seeds, so compare the finish rather than the faces.</sub>

On a single sentence the difference is real but not dramatic, and that is exactly why the test had to be blind. The old setting tends towards harsher contrast and smooth, slightly plastic skin; the new one keeps the texture of a beard, the weave of a jacket and the softness of daylight. Across 84 rows, that small difference added up to a near-unanimous choice. The measured cost was modest: a few seconds more per picture on machines with plenty of volunteers, and nothing measurable on the slow ones, where the wait is the queue and not the painting.

## 5. The rewriting layer

Settings fix the finish of a picture. They do not fix the other common complaint, which is that the models in the room are old and literal: ask one for "a dog and a cat having tea" and it may draw a dog, or a teacup, and forget the rest. The idea for the second round was reasonable and fashionable at once. Before a wash, the visitor's sentence would be rewritten into a concrete image prompt, main subject first and every object named, by a text model that Horde volunteers also run for free, measured at 4 to 10 seconds.

It was built as a production feature rather than a demo. The instruction given to the text model is short and strict, and it is the actual text the site would send:

```
You rewrite image prompts for Stable Diffusion 1.5. Keep EVERY subject, object and action of the user's idea,
using the user's own words for them, put the main subject first, then add only setting and light. Never add a new
object or character that could steal the scene, and never make things small or tiny unless asked. Short
comma-separated phrases, at most 35 words, no style words, no explanation, answer with the prompt only, on one line.
Example: a dog and a cat having tea -> a small dog and a tabby cat sitting at a tiny table, drinking tea from
porcelain cups, teapot, cozy living room
```

The rule against adding anything that could steal the scene was written after the first test run. A visitor's "grandmother on a skateboard" came back from the rewriter with "a shopping basket" added, and the picture kept only the trolley: the new object had taken over.

The instruction alone is not enough, because text models do not always follow instructions, and the Horde's text models have no content filter of their own. So every answer goes through a guard before it is allowed anywhere near an image model, and anything that fails it is discarded silently, so the visitor's original sentence goes through untouched (translated from the French source):

```js
export function keep(sentence, answer) {
  let t = String(answer || '').replace(/^\s*(<\|channel>)?\s*(thought\d*)+\s*(<channel\|>)?/i, ''); // models that "think" aloud first
  t = (t.split('\n').map((x) => x.trim()).find(Boolean) || '').replace(/^["'\s]+|["'\s]+$/g, '');
  if (EXPLICIT.test(t) && !EXPLICIT.test(sentence)) return null;     // nothing explicit the visitor did not ask for
  if (!t || /[<>]/.test(t) || t.length > 400) return null;           // no markup, nothing runaway
  if (/\b(user|prompt|rewrite|guidelines?|stable diffusion)\b/i.test(t)) return null;  // no talking about the instruction
  const n = t.split(/\s+/).length;
  if (n < 3 || n > 60) return null;                                   // one short line, as asked
  const wanted = [...new Set(wordsOf(sentence).filter((w) => !EMPTY.has(w)))];
  if (wanted.length) {
    const present = new Set(wordsOf(t));
    const kept = wanted.filter((w) => present.has(w) || present.has(w.replace(/s$/, '')) || present.has(w + 's'));
    if (kept.length * 2 < wanted.length) return null;                 // at least half of the visitor's own words
  }
  return t.replace(/#/g, ' ');                                        // '#' would break the negative-prompt separator
}
```

To show what the guard is for, I ran the site's exact instruction again for this article, on 30 November, on four sentences that real visitors had typed, using two text models that had volunteers that day, and judged each answer with the site's real guard function:

| Visitor's sentence | What the text model returned | Guard |
|---|---|---|
| a knight trying to use an atm | a knight in full armor trying to use an atm, in a dark, rainy medieval village square, torchlight, moody, fog | kept |
| a whole kingdom in a jam jar | a whole kingdom in a jam jar, tiny houses, castle, glass jar, wooden table, soft natural light | kept |
| a shy hippo at a ballet class | a shy hippo at a ballet class, in a bright studio with a barre, a barre, a mirror, a ballet barre, a barre, a barre, a barre… (the word repeated about forty times) | rejected: over 60 words |
| mozart as a dj | mozart as a dj, in a dark club, with neon lights, smoke machine, large speaker system, smoke machine… (the whole list repeated) | rejected: over 60 words |

Two good rewrites and two runaway loops out of four, answered in 3 to 33 seconds. That is a fair picture of what a free text model gives you on a given afternoon, and it is why the guard is written as a list of refusals rather than a list of hopes. The same day showed a second fragility: the two models the site's own code asks for no longer had a single volunteer, so the live layer would simply have timed out after 14 seconds on every wash and passed every sentence through unchanged. Built correctly, the layer fails safe. It still fails.

Two variants of the idea were prepared to compare against the plain sentence:

- **raw**: the visitor's sentence with the machine's style recipe, exactly as before;
- **careful**: no AI, the sentence first and slightly weighted, a single style word per picture instead of three, the quality words each model family responds to, and a learned negative embedding in place of the long list of things to avoid;
- **rewritten**: the sentence rewritten by the text model, then handled like *careful*.

## 6. Round two: thirty real sentences

The second round used thirty sentences that visitors had actually typed on the site, chosen to cover the range, from one word ("chaos", "a unicorn") to small scenes ("a sandwich so tall it has an elevator", "an office meeting held underwater"), with insults and private people removed. All seven machines, all three strategies, 591 pictures, judged blind on the same sheet, with several picks allowed per row so that a good picture was never lost to a slightly better one.

| Strategy | Share of pictures kept |
|---|---|
| raw (the visitor's sentence, untouched) | **44 %** |
| rewritten by a text model | 32 % |
| careful (no AI, restructured) | 30 % |

The plain sentence won clearly, and looking back at the sheets, the reason was visible. Rewriting made pictures more obedient and less surprising. It fixed the grandmother on the skateboard and flattened almost everything else: more conventional framing, more predictable lighting, fewer of the odd interpretations that make a SIXFINGERS picture worth keeping. Restructuring the sentence without AI had the same effect for the same reason. What actually improved quality was the size and the number of steps; touching the sentence mostly took freedom away from the model, and on a site built around the surprise of what comes out, freedom is the product.

## 7. The decision, and what stayed in the code

Every machine is set to the raw strategy. The careful mode, the rewriter and its guard all remain in the code, selectable machine by machine with a single line, in case a future model or a future machine changes the answer:

```js
// The strategy of each machine (29 October, chosen blind on the bench). All at 512 px and 25 steps;
// what changes is the sentence sent: raw, careful, or rewritten by a text model and then careful.
// Second round, 30 real visitors' sentences, 591 pictures: raw 44 %, careful 30 %, rewritten 32 %.
export const STRATEGY = {
  sd15: 'raw', deliberate: 'raw', anything: 'raw',
  anythingv5: 'raw', dream: 'raw', absolute: 'raw', icbinp: 'raw',
};
```

One more option was set aside rather than rejected: an upscaler that doubles pictures to 1024 pixels, sharp and clean, but 2.7 times heavier to store in a phone's collection. It stays in reserve until storage, not quality, is the constraint.

## 8. What I take from it

The result runs against the reflex of the moment, which is to add one more model to fix the output of the last one. Here the extra model was well built, cheap, fast when it answered, and guarded against its own failures, and it still lost a blind test to doing nothing. The improvement that mattered was the plain one, two numbers in a request, and it was only found because the test was set up so that I could not fool myself.

Three habits I carry from this into any applied-AI work:

1. **Judge outputs blind.** If you know which variant you are looking at, you are measuring your expectations.
2. **Test on real inputs.** The thirty sentences came from visitors, not from me. My own prompts would have flattered the rewriter, because I already write the way it writes.
3. **Count the failure modes of a free model, not only its average.** A layer that loops, adds objects, or loses its only volunteers on an ordinary afternoon needs a guard and a fallback before it needs a benchmark, and the benchmark should then ask whether the layer is worth its failures at all.

---

*Related: [Choosing image models by measured latency](seven-machines.md) · [Estimating wait time over a volunteer GPU queue](wait-time.md) · [Design history](design-history.md) · [all articles](README.md)*
