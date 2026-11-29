# Image quality on the AI Horde: blind tests, and a prompt-rewriting layer I switched off

By late October 2026, [SIXFINGERS](https://sixfingers.art) had a problem that no amount of interface polish could hide. Too many pictures came back looking unfinished: soft, smudged, sometimes a grey paste where a face should be. The site is built around the charm of early image models getting things wrong, and a six-fingered hand is part of that charm. Mush is not. Mush is just a bad picture.

This is how that was fixed, and how one of the fixes, an extra layer of AI that rewrote the visitor's sentence before the wash, was built, tested, and turned off because a blind test said it did not help. It is the most applied-AI part of the project, and the decision I am proudest of in it is the one that removed AI rather than added it.

## Why the pictures were soft

The settings were my own doing. The site runs on the [AI Horde](https://aihorde.net), where volunteers lend their graphics cards for free, and I had chosen from the start to ask for as little of their time as possible: small pictures of 384 pixels and only 12 to 14 sampling steps (the number of passes a model makes to refine an image), down to 320 pixels and 10 steps on machines with few volunteers behind them. Kind to the volunteers, cheap and quick.

The cost of that kindness showed up on screen. At 320 pixels and 10 steps, the Sketch machine produced grey sludge. A developer of the Horde put it plainly when the question came up: ten steps is definitely too little. The first correction, on 27 October, set a floor (never below 384 pixels and 12 steps), switched to a better sampler (DPM++ 2M, with the Karras schedule), and added a short list of things no machine should ever return: blur, low resolution, compression artefacts, scribbles, watermarks. Nothing in that list is against hands or fingers. Extra fingers are the house style; mush is not.

That helped, but "helped" was my impression, and the whole site is built on not trusting impressions. So the next step was a proper test.

## Research first, with sources

Before changing anything else, I started with research, under one rule: every claim comes with its source and a certainty level, verified in the Horde's code or official documentation, probable with a stated reason, or not found. It answered the questions that mattered for a free, anonymous site:

- **Can an anonymous visitor ask for 512 pixels and 25 steps?** Yes. The Horde's code does not block those values for anonymous requests below its cost thresholds.
- **Do "turbo" add-ons that work in 4 to 8 steps help?** They exist and are allowed, but a failed download is skipped silently and the picture comes out without them, in 8 steps, looking broken. Tested later: two to five minutes per wash, and four pictures out of ten empty. Rejected.
- **Does the long-prompt problem have a fix?** Stable Diffusion 1.5 tends to keep the start of a sentence and forget the rest when it is asked for several things at once. Word order, weights and shorter phrases help; a rewrite of the sentence might help more.

That last point led to the AI layer.

## The layer: rewriting the visitor's sentence

The idea was reasonable. The models in the room are old and literal. Ask one for "a dog and a cat having tea" and it may well draw a dog, or a cup, and forget the rest. So before a wash, the sentence would be rewritten into a concrete image prompt (main subject first, every object named, setting and light added) by a text model that Horde volunteers also run for free. It was built properly, not as a demo:

- **Two text models**, so the Horde could hand the job to whichever had a free volunteer (the first one ran out of volunteers entirely one lunchtime). Measured at 4 to 10 seconds.
- **A strict instruction**: keep every subject, object and action, in the visitor's own words; add only setting and light; never add a new character that could steal the scene; answer with one line and nothing else.
- **A guard on the answer.** A rewrite was only used if it fit on one line, stayed short, did not talk about the instruction, kept at least half of the visitor's words, and added nothing explicit, because the Horde's text models have no filter of their own. Anything else, and the visitor's sentence went through untouched.

The first test run showed why the instruction had to be strict. A visitor's "grandmother on a skateboard" came back from the rewriter with "a shopping basket" added, and the picture kept only the trolley: the new object had stolen the scene. That is where the rule against adding anything that could take over the picture came from. Two variants of the idea were then ready to compare with the plain sentence:

- **raw**: the visitor's sentence and the machine's style recipe, as before;
- **careful**: the sentence first and slightly weighted, one style word per picture, and a learned negative embedding in place of the long list of things to avoid;
- **rewritten**: the sentence rewritten by the text model, then handled like *careful*.

## The test: blind, on real sentences

A test where I know which picture came from which setting is not a test; I would see what I hoped to see. So the bench was built to be blind. The same sentences went to the same machines under each setting, through the free anonymous key, at a polite pace (never more than a few requests in flight, a second between two sends). Every picture was kept with its real wait time. Then a comparison sheet was assembled with one row per sentence and the variants shuffled under letters, with the key kept apart until after the choices were made.

**Round one: the picture settings.** The old setting (384 pixels, 12 to 14 steps) against larger and longer ones. I chose blind, row by row. The old setting was picked **3 times out of 84**. Every machine moved to 512 pixels and 25 steps on 29 October. The measured cost was small: a few seconds more per picture on machines with plenty of volunteers, nothing measurable on the slow ones, where the wait is the queue and not the painting.

**Round two: the sentence.** Thirty real sentences that visitors had typed on the site, all seven machines, 591 pictures, with several picks allowed per row so that a good picture was never lost to a slightly better one. The share of pictures kept:

| Strategy | Pictures kept |
|---|---|
| raw (the visitor's sentence, untouched) | **44 %** |
| rewritten by a text model | 32 % |
| careful | 30 % |

The plain sentence won, clearly. Looking at the sheets, the reason was visible: the rewrite made pictures more obedient and less surprising. It fixed the grandmother and flattened everything else. What actually improved quality was the size and the number of steps; touching the sentence mostly took freedom away from the model, and freedom is what the site is about.

## The decision

Every machine is set to *raw*. The rewriter, the careful mode and the guard all stay in the code, selectable machine by machine with a single line, in case a future model or a future machine changes the answer. None of them is used today.

I like this result because it runs against the reflex of the moment, which is to add one more model to fix the output of the last one. Here the extra model was well built, cheap and fast, and it still lost a blind test to doing nothing. The improvement that mattered was the boring one, two numbers in a request, and it was only found because the test was set up so that I could not fool myself.

Two habits I would carry to any applied-AI work from this:

1. **Judge outputs blind.** If you know which variant you are looking at, you are measuring your expectations.
2. **Test on real inputs.** The thirty sentences came from visitors, not from me. My own prompts would have flattered the rewriter, because I write the way it writes.

---

*More articles: [Choosing image models by measured latency](seven-machines.md) · [Removed features and why](what-i-took-out.md) · [Estimating wait time over a volunteer GPU queue](wait-time.md) · [all articles](README.md)*
