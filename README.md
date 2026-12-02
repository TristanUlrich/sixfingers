<div align="center">

<img src="art/icon.png" width="88" alt="">

# SIXFINGERS

A laundromat for prompts. You write one, pick a washing machine, and six pictures come out of the door.

**[sixfingers.art](https://sixfingers.art)** · free, no sign-up

</div>

https://github.com/user-attachments/assets/5550d859-6a0f-4a8c-9da3-a5ceab9cba43

<p align="center"><sub>One complete wash, filmed on the live site at night: walking up to High Gloss, "a cat wearing a tiny hat", the coin, the letters in the drum, your turn, the six pictures, the door. Everything is real time except the wait in line, about nine minutes that evening, which is sped up.</sub></p>

**A free image generator in the browser, dressed as a laundromat, designed and built on my own.** You write a prompt, choose one of seven washing machines, drop a coin, and six pictures are painted for you by a network of volunteers who lend their graphics cards for free.

I'm [Tristan Ulrich](https://github.com/TristanUlrich), a business student in Paris. Behind the costume there are about 18,000 lines of JavaScript with no framework, no dependency and no build step, a photographic room relit and cut into layers, a WebGL renderer, a typeface written in the source, a wait estimate refit from real washes, and one rule everywhere: every number on the screen was measured.

## The articles

Twelve write-ups, each about one real problem, with the measurements and the real code. They are the best way to see how the project was thought through, and they all live in [`articles/`](articles/). If you only have time for two, read **[Design history](articles/design-history.md)** for the product and design thinking and **[Image quality: blind tests and a switched-off AI layer](articles/judged-blind.md)** for the applied AI.

**Product and decisions**

| Article | The problem it answers |
|---|---|
| **[Design history: from a Windows XP desktop to a laundromat](articles/design-history.md)** | How the laundromat's interface was designed around the psychology of waiting (the room, the machine panel, the coins, the motion) and what it took to run it smoothly on a phone, then what the Windows XP desktop before it taught. |
| **[Removed features and why](articles/what-i-took-out.md)** | A dated ledger of eleven features built and then removed on purpose, archived screens beside today's, and the four questions every new feature now has to answer. |
| **[Product rules](articles/product-principles.md)** | The rules the product is run by, each dated and shown where it is enforced: no invented number, no dark pattern, every picture labelled as AI (a real download read back byte by byte), private by default. |
| **[Operating a live product alone](articles/running-it.md)** | Operating a live product without a team: the private dashboard (its real code on sample data), alerts that state their own rule, its security, and the decisions the numbers changed. |

**Applied AI**

| Article | The problem it answers |
|---|---|
| **[Image quality: blind tests and a switched-off AI layer](articles/judged-blind.md)** | An extra AI layer that rewrote prompts was built, tested blind on 591 pictures, and switched off. What actually improved the pictures was two numbers. |
| **[Choosing image models by measured latency](articles/seven-machines.md)** | The models a free site can get are nearly all cousins. Choosing them with a stopwatch, and making them distinct with a shuffled deck of style cards. |
| **[Estimating wait time over a volunteer GPU queue](articles/wait-time.md)** | How do you announce a wait on a queue of volunteers nobody controls, without ever lying? A model refit from real washes, and a countdown that never climbs without saying so. |

**Engineering**

| Article | The problem it answers |
|---|---|
| **[Rendering the laundromat on phones](articles/grey-squares.md)** | On real phones the room turned into grey squares. Two weeks of correct optimisations that changed nothing, a GPU memory ceiling nobody could profile, and the rebuild as a single WebGL texture that ended it. |
| **[Visual system: a photographic scene under a whole-pixel interface](articles/two-worlds.md)** | A real photograph, and an interface drawn entirely in whole pixels on top of it, down to a font written as rows of `#` and `.`. The one rule that keeps the whole thing from looking like a template. |
| **[Silent failures](articles/silent-failures.md)** | The bugs that cost the most never turned anything red, starting with a robot found still committing its own timestamp while the article was written (765 of 844 commits), closed with one line. The checks that replaced trust. |

**Safety**

| Article | The problem it answers |
|---|---|
| **[Securing a community catalogue](articles/catalogue.md)** | Letting strangers add machines the site will then call, without opening a security hole: eight threats, thirteen hostile records judged live by the real checker. |
| **[A homoglyph-aware word filter](tools/WORD-GUARD.md)** | Keeping slurs out of anything the site prints, even disguised with look-alike letters, without ever refusing a real person's name. Held to 405 checks on every change, mostly real names that must pass. |

**On this page** · [What it is](#what-it-is) · [Why it exists](#why-it-exists) · [How a wash goes](#how-a-wash-goes) · [One prompt, seven machines](#one-prompt-seven-machines) · [In numbers](#in-numbers) · [How it is built](#how-it-is-built) · [The wait](#how-the-wait-is-estimated) · [Reliability](#a-wash-does-not-get-lost) · [Phones](#phones-tablets-and-safari) · [Security](#security-and-privacy) · [Running it](#running-it) · [This repository](#what-this-repository-is)

## What it is

SIXFINGERS is a small website that makes pictures with AI image models. It is dressed as one wall of an old laundromat. There are seven machines, and each one runs a different model. You write a prompt on the floor (the sentence you give the model), drop a coin in a machine, and your words get pulled in and washed. When the machine beeps you hold the door until it bursts, and six pictures come out.

It's free and you don't sign up for anything. The pictures come from the [AI Horde](https://aihorde.net), a network of people who lend their graphics cards to strangers for free.

## Why it exists

I made this because I missed something, and I wanted a place to go back to it.

For a few years at the start of the 2020s, asking a machine for a picture was new, and it was bad in a way that was its own reward. You typed a sentence, you waited, and what came back was never quite what you asked for: a face with the eyes not level, a hand with six fingers, a street whose signs spelled nothing in no language. You could not predict it, and that unpredictability was the whole pleasure of it. It felt less like running a tool than like asking something strange a question and watching what it dreamed up. That period was short. The models got good, the mistakes got rare, the surprise wore off, and the waiting got designed away behind a progress bar. SIXFINGERS is an attempt to keep the parts of the bad old version that were worth keeping: the not-knowing, the small wait, and the little ceremony of getting something back.

The name is from that era too. Image models are bad at hands: ask one for a person waving and the hand can come back with six fingers, or four, or a thumb on the wrong side. Stable Diffusion 1.5, the model behind the orange machine in the middle, was the first one most people could actually run, and it gets the composition of a picture right while getting the anatomy wrong. That gap, between what it grasps and what it cannot, is where the six fingers live, and the name, and the sign on the wall: "Not responsible for extra fingers."

A free model on volunteer computers can take a minute, sometimes several, and most sites hide that behind a spinner. I wanted the wait to be the part you enjoy, so I built a room made for waiting. A laundromat is exactly that: you put something in, you watch it go round, and you get your things back a little changed.

The first version, from August to October 2026, was a fake Windows XP desktop, and six pictures arrived as a sealed pack you opened by knocking on it. The laundromat replaced it on 12 October 2026, and the idea finally had the room it wanted. → The whole story, version by version: [Design history: from a Windows XP desktop to a laundromat](articles/design-history.md)

## How a wash goes

**Pick a machine.** Clicking a machine walks you up to it. Its card says which model it runs and what that model is good at, then three numbers, all measured live: "wait", how long a wash would take if you started now; "ahead", how many requests are already waiting for this machine; and "helpers", how many volunteer computers are running its model right now.

<img src="media/machine-card.jpg" width="900" alt="Close-up of the yellow Daydream machine with its card: Anything Diffusion, 2023, a short description, then the wait, the number of requests ahead and the computers online, and a Generate button with a coin">

**Drop a coin.** The coin goes into the slot, the door swings open and the letters of your prompt fly in one at a time.

<img src="media/wash.gif" width="820" alt="A real wash: a coin goes in, the door swings open, and the letters of the prompt 'an astronaut riding a horse' fly in and tumble in the drum while the countdown starts.">

**Wait in line.** The red display on the machine becomes a countdown, like a real one, and it never climbs without saying why on the card. The drum runs a programme picked at random for each wash: turns one way then the other, rocking, short shakes, pauses, and quick bursts of spin that pin the letters to the wall before letting them drop. You don't have to stand there: up to three machines can wash at once, and one that finishes while you're elsewhere lights up and beeps.

<img src="media/washing.jpg" width="900" alt="The machine mid-wash: pixel letters tumbling in water behind the glass, the card with six squares in coarse pixels and the countdown">

**Your turn.** When a volunteer picks up your prompt, the machine chimes. From there the six pictures appear one by one in the squares as they really finish, the drum rinses, drains and spins, and the countdown reaches 0:00 exactly when the machine stops.

**Hold the door.** When the machine is done it glows. You press and hold, the drum rumbles, steam hisses through the seal, and the door blows open. The six pictures come out one at a time.

<img src="media/door-burst.gif" width="820" alt="Holding the door on the glowing Brushwork machine until it bursts open and a finished picture, an astronaut on horseback painted like an old oil portrait, flies out and settles in the middle of the screen.">

Every wash is kept in your collection with its prompt, its machine and its date, in your browser. Signing in with Google or GitHub (accounts on Supabase, hosted in Paris) lets a collection follow you from one device to another; it is optional.

<img src="media/collection.png" width="900" alt="The collection window in pixel style, holding two washes side by side: six variations of 'a cat wearing a tiny hat' and six of 'an astronaut riding a horse', with a search box and tabs to sort by newest, oldest or machine.">

**Share it.** Any picture can be published to the wall, the public page of the laundromat, in two taps. A post can be opened, washed again with the same prompt, shared or reported, and every post has its own address (`sixfingers.art/p/...`), rendered on the server so that a link pasted in WhatsApp, Discord or iMessage shows the pictures and the prompt. Text on the wall goes through the same [word guard](tools/WORD-GUARD.md) as everything else the site prints.

## One prompt, seven machines

The same sentence, **"an astronaut riding a horse"**, washed once on each of the seven machines, from left to right on the wall. Every picture below is a real result from the live site, taken on 28 November 2026 and not retouched or picked over: six pictures per wash, exactly as they came out of the door.

**Brushwork** · Deliberate. Paints everything. Each picture gets its own technique (oil with thick impasto, watercolour, gouache, impressionist, Dutch golden age, acrylic), its own brushwork and its own palette.

<img src="media/machines/brushwork.jpg" width="900" alt="Six paintings of an astronaut riding a horse: a loose watercolour, a flat gouache poster in a starry circle, a bright impasto, a cheerful naive oil, a classical equestrian portrait, and a gilt-framed oil under a swirling night sky.">

**Daydream** · Anything Diffusion. A strong anime style that ignores half of what you type, and the regulars' favourite (there's a note on it that says so). The recipe moves between cel shading, manga panels, chibi and 1990s anime stills.

<img src="media/machines/daydream.jpg" width="900" alt="Six anime pictures of an astronaut riding a horse: soaring above the Earth, a white horse against a blue planet, a 1980s anime hero on a pink horse, a chibi astronaut with cat ears on a bright pink background, a clean cel-shaded rider, and a stylised grey horse in a green nebula.">

**Sketch** · Anything V5. Pencil, ink and paper: graphite, pen, charcoal, ink wash, clean lineart. One picture in six keeps a little watercolour, because six black and white faces in a row felt grim.

<img src="media/machines/sketch.jpg" width="900" alt="Six drawings of an astronaut riding a horse: a bold black ink drawing, an ink wash on tan paper, a soft pencil study, a comic-book panel with screentone, a faint graphite sketch, and a detailed pencil rendering.">

**Standard** · Stable Diffusion 1.5. No recipe at all: your prompt goes in as you typed it. This is the model everything else here was built from, and the one with the most extra fingers. Its six pictures are the early era in miniature: a stranger in a field, a horse that vanishes, an astronaut floating like a toy over the Earth.

<img src="media/machines/standard.jpg" width="900" alt="Six raw Stable Diffusion 1.5 pictures of an astronaut riding a horse, with the old model's oddities: a man and a child standing in a field beside a white horse, an astronaut floating over the Earth with no horse at all, a rider in a red suit, a painted rider on a black horse, a close-up of a chestnut horse, and a rider in a red-dirt arena.">

**High Gloss** · Dreamshaper. The most capable and the least surprising. Concept art, glossy renders, storybook illustration, studio light.

<img src="media/machines/high-gloss.jpg" width="900" alt="Six glossy renders of an astronaut on a chestnut horse: a studio shot on grey, a figurine on a wooden base, a candlelit room with tall windows, a sunset silhouette, a desert under pink clouds, and a starry sky with the sun rising behind.">

**Cinematic** · AbsoluteReality. Every picture is a film still or a poster: its own shot, its own light (rim light, golden hour, a single hard lamp) and its own colour grade.

<img src="media/machines/cinematic.jpg" width="900" alt="Six film stills of an astronaut riding a horse: a rearing horse under a curved starship hull, a close-up of a white horse's head at golden hour, a gallop under storm clouds, a low-angle portrait with mountains behind, a rider kicking up dust in an arena, and a black and white frame above a sea of clouds.">

**Photographic** · ICBINP ("I Can't Believe It's Not Photography"). No recipe. It looks like a real camera took it, right up until you look at the hands. Or, here, until you notice that half the time it forgot the horse.

<img src="media/machines/photographic.jpg" width="900" alt="Six photographic pictures from the prompt an astronaut riding a horse: a horse rearing under the Milky Way, a horse leaping above the clouds, a rider in a racecourse, and three where the model forgot the horse entirely: an astronaut walking on a ramp above the Earth, a smiling astronaut in a cockpit, and an astronaut posing in front of the planet.">

Each machine adds a "recipe" to your prompt: a few words of style, and a list of things the picture should avoid. A machine does not have one fixed recipe. It has a small library sorted along a few axes (technique, light, colour), and for every wash each axis is shuffled like a deck of cards, so the six pictures each get a different combination and two washes of the same prompt never come out alike.

→ How the seven were chosen and how the recipes work, with the code: [Choosing image models by measured latency](articles/seven-machines.md)

I chose the models with a stopwatch. On 12 October 2026 I sent the same prompt to eight models at the same time and kept the ones that came back in a reasonable time; two machines changed model that evening because almost nobody was running their old one. And when nobody is running a machine's model at all, it borrows the closest one and keeps its own recipe, so no machine is ever out of order.

## The room changes with the time

The light coming into the room follows your own clock: daylight, sunset, and night with the neon doing most of the work.

<table>
<tr>
<td><img src="media/room-day.jpg" alt="The laundromat by day: seven coloured washing machines, a yellow INSTRUCTIONS sign, a pink neon that reads sixfingers, a chequered floor"></td>
<td><img src="media/room-sunset.jpg" alt="The laundromat at sunset, warm orange light across the floor"></td>
<td><img src="media/room-night.jpg" alt="The laundromat at night, blue and dim, the pink neon glowing"></td>
</tr>
</table>

It also works on a phone and a tablet: the machine stands under the icons, its card sits underneath at a fixed size, you swipe from one machine to the next, the pages take the whole screen, and the prompt moves above the keyboard.

<table>
<tr>
<td><img src="media/phone-room.jpg" width="200" alt="SIXFINGERS on a phone at night: the sign, the machines and the prompt line on the floor"></td>
<td><img src="media/phone-machine.jpg" width="200" alt="The High Gloss machine on a phone, with its card underneath"></td>
<td><img src="media/phone-washing.jpg" width="200" alt="The High Gloss machine washing on a phone, with the countdown"></td>
<td><img src="media/tablet-machine.jpg" width="300" alt="The Cinematic machine on a tablet held upright, with its card underneath"></td>
</tr>
</table>

## In numbers

All measured, with the date when it matters.

| | |
|---|---|
| From the first commit to the laundromat going live | 14 August to 12 October 2026, two months |
| Commits on the site | 349 |
| JavaScript | about 18,000 lines, no framework, no dependency, no build step |
| The room | one photograph, 3 times of day, each cut into layers; about 104 image-generation credits in all |
| First load of the laundromat | 1.3 MB, ready in 1.6 s from Paris (12 October) |
| Ideas that type themselves on the empty prompt line | about 3,000 |
| Recorded washes behind the wait model | refit from the last 40, validated on 62 |
| Pictures judged blind to choose the settings and the prompt strategy | 84, then 591 |
| Checks the safety rules are held to on every change | 405 for the word filter, 35 for the catalogue |

## How it is built

No framework, no dependency, no build step: plain JavaScript modules served as they are, and one stylesheet. It costs very little to run and has few moving parts to rot.

**The room is one photograph.** A laundromat of 6336 by 3564 pixels, generated with an image model and then retouched area by area: the neon, the sign, the names on the machine plates, the small details (a note on Daydream, dried paint on Brushwork, an old photo on Photographic). It is relit into day, sunset and night, and each version is cut into layers: the wall without machines, each drum without its door, each door on its own hinge, an out-of-order version of every machine. At rest a machine is exactly the background, pixel for pixel; only when it shakes or opens do the layers show.

**It is drawn by the graphics card.** The whole photograph is uploaded once as a WebGL texture, and a canvas the size of your screen draws the part the camera is looking at, so moving and zooming change three numbers instead of asking the browser to repaint a six-thousand-pixel surface. Getting there was the hardest problem of the project: the earlier version ran out of memory on phones and painted grey squares in place of the room. → [Rendering the laundromat on phones](articles/grey-squares.md)

**Everything else is whole pixels.** The windows, the buttons, the icons, the coins, the letters in the drum are drawn in code with one pixel unit for the whole interface, so nothing has bigger or finer pixels than its neighbour. The typeface is my own, written in the source as rows of `#` and `.`. Nothing from the room is ever drawn in code, and nothing from the interface pretends to be part of the photograph. → [Visual system: a photographic scene under a whole-pixel interface](articles/two-worlds.md)

**The drum is a small physics simulation.** Gravity at the scale of a real 50 cm drum, a wall that drags the letters by friction, three paddles, letters that collide, stack and roll over each other, and a spin fast enough to pin them to the wall. The machine shakes because of its load: when the letters sit off-centre it wobbles, and every drop gives it a knock.

**The sounds are real.** Washing, rinsing, spinning, draining, the door unlocking, the shop bell, and the room itself (two real laundromats, one for the day and a calmer one for the night) are public-domain recordings from Freesound, cut, looped without a click and levelled by a script. Nothing loads before your first click. The radio in the corner plays six real stations and connects to nothing until you switch it on.

The site's code is private. This repository holds the parts meant to be open.

## How the wait is estimated

This took five versions. What the recorded washes showed is that a wash is two waits. First the line, until a volunteer picks up the request: long and unpredictable. Then the work, which is short: the six pictures usually come back within 12 to 33 seconds of each other. And the line follows one thing far better than anything else: how many requests are waiting for that particular model, divided by how many volunteers run it. The Horde's overall queue, often 600 or 700 requests deep, says almost nothing, because each computer only serves the models it has loaded.

```
line   = exp(a + b · ln(1 + requests_for_this_model / volunteers_running_it) + margin)
ritual = the time this machine usually needs for six pictures, plus air and a 12 s spin (35 to 70 s)
wait   = line + ritual
```

`a`, `b` and the margin are refit from the last 40 anonymous washes, because the Horde changes from one day to the next. The margin is set so the announced time lands above the real one about seven times in ten: an estimate that is usually a little pessimistic keeps the promise. On 62 recorded washes, that ratio predicted the real wait at 0.83, against 0.75 for the raw request count and nothing for the global queue.

Once it is running, the countdown keeps three rules:

- **It drops, it does not climb.** If a volunteer picks you up early, the countdown can drop in one go to the ritual's usual length; it never goes back up. If the line is slower than announced, the ritual shrinks to absorb it.
- **When that is not enough, it says so.** "Small delay: +30s", then "+60s", never more than twice, then it holds instead of inventing a time.
- **A big correction comes in steps.** On a machine with only two or three volunteers, anonymous requests wait behind people who hold Horde priority, and a wash announced at 1:28 once waited nine minutes. So from twelve seconds into the line, the clock compares itself with the Horde's own estimate. If the Horde expects much longer, the clock climbs by a minute at most, once every twenty seconds, and the card says "busy line: few volunteers on this machine". Never a jump.

→ The full model and the reasoning behind each rule: [Estimating wait time over a volunteer GPU queue](articles/wait-time.md)

## A wash does not get lost

A wash can take several minutes, and on a phone the browser drops a page as soon as you switch apps. Losing a wash is the worst thing that can happen here, so the site plans for it.

- **It picks up where it was.** As soon as the Horde accepts the six requests, the site writes down what it needs to find them again. If the page closes, the same machine resumes the same wash when you come back, with no new coin, all the way to the door.
- **Your prompt comes back.** If a wash is stopped or fails, its prompt is written back on the floor, ready to send again, and its coin is refunded.
- **It tries again by itself, once.** If no volunteer can take the request, if the Horde loses it, or if all six come back empty, the same prompt goes back in line once, without a new coin.
- **Stragglers don't hold it hostage.** If three pictures or more are back and nobody has picked up the rest for three minutes, the wash finishes with what it has.
- **Private browsing works.** Safari's private mode refuses to store pictures as files, which used to jam the end of every wash; they are now stored as raw bytes and turned back into pictures when read.

## What the site sticks to

- **Nothing runs when you do nothing.** An early version crashed my Mac twice by animating all the time. The room now comes alive through spaced-out events (a car going by outside, a neon flicker), and everything sleeps when the tab is hidden.
- **Every number is measured.** Volunteer counts, queue sizes and wait times come from the Horde; wash times come from washes. When there is nothing reliable to show, the display stays blank.
- **Nothing is for sale.** No ads, no trackers, no scores. Coins exist only to be fair to the volunteers: you start with six, one comes back every hour, a failed wash refunds its coin, and with your own Horde key washing is free.
- **Every picture is labelled.** Downloads carry a small visible "AI · SIXFINGERS" mark and the IPTC metadata that marks them as AI-made (`trainedAlgorithmicMedia`), as the EU AI Act asks.
- **Pictures worth the wait, and fair to the volunteers.** Every machine paints at 512 pixels and 25 steps, a setting chosen in a blind test where the older, lighter one was picked 3 times out of 84. A wash is six separate requests, so several volunteers can share the work. → [Image quality: blind tests and a switched-off AI layer](articles/judged-blind.md)

→ Why these are rules and not features: [Product rules](articles/product-principles.md)

## Phones, tablets and Safari

Most visitors are on a phone, and phones are where a site like this breaks. Every release goes through three checks: a full wash on a desktop and on a phone-sized Chrome (two machines at once, stopping, double clicks, saving the collection, every window), and the whole journey played and filmed in WebKit, Safari's own engine, at iPhone 13 and iPhone SE sizes. The WebKit run is what found the private-browsing jam and the grey tiles. Inside the room nothing uses a blend mode, a mask or a colour filter on a phone, because each forces the browser to redraw every frame, and a device without WebGL falls back to a single lower-resolution image.

Measured with Lighthouse on a simulated mid-range phone:

| | 14 October | 18 October |
|---|---|---|
| Performance score | 36 | 59 to 72 |
| Main thread blocked while loading | 8.2 s | about 0.6 s |
| Room photograph visible | 6.6 s | about 4 s |
| Accessibility, best practices, SEO | | 100, 100, 100 |

## Security and privacy

- **What the page may talk to** is fixed by its Content Security Policy: the site, the AI Horde, the account service and the storage the Horde returns pictures from. Nothing else, so an injected script would have nowhere to send anything. The page also refuses to build HTML from strings (`require-trusted-types-for 'script'`).
- **The database cannot be read from the site.** Anonymous measurements and error reports go in through functions that check and bound every field, cap how many arrive per hour, and delete anything older than three years. All of it can be switched off in the settings.
- **The catalogue is data, never code**, so a stranger's machine cannot run anything. → [Securing a community catalogue](articles/catalogue.md)
- **Nothing offensive in the site's own words**, even with disguised letters. → [A homoglyph-aware word filter](tools/WORD-GUARD.md)
- `/.well-known/security.txt` says where to report a vulnerability.

## Running it

There is no team behind the site. Every real wash reports what happened, anonymously, so the estimates keep learning; errors on visitors' devices and their messages arrive on a private dashboard; and a short list of computed alarms (washes failing, errors rising, a machine with no volunteer or only one, the announced wait not holding) says what needs attention, or stays empty when nothing does. → [Operating a live product alone](articles/running-it.md)

The expensive bugs were the quiet ones, and each left a check behind: every release is compared with production file by file, every write to GitHub is read back, and a leak check confirms that nothing redraws while the screen is at rest. → [Silent failures](articles/silent-failures.md)

## Accessibility

Everything works from the keyboard (Tab, Enter, the arrow keys for machines, Space to hold the door, Escape to go back, M for sound). Reduced motion is respected. A "plain text" setting replaces the pixel font with a standard one. Generated pictures have their prompt as text alternative.

## Little things

- **The clock on the wall** changes the time of day when you tap it.
- **Ideas on the line**: when the prompt line is empty, grey ideas type themselves, about 3,000 of them, including the classics of AI image making ("Will Smith eating spaghetti", "an avocado armchair", "a horse riding an astronaut").
- **Tell us**: a page sends a message (an idea, a problem) straight to me, with the screen size and browser, never a name.
- **Save your collection to a file** and load it in any browser.

## What this repository is

This is the public side of SIXFINGERS. It holds no site code: the articles, the catalogue of picture machines the site knows how to call, the rules a machine has to meet, the tools that check those rules, and the robots that answer proposals.

| Path | What's in it |
|---|---|
| [`articles/`](articles/) | The engineering write-ups listed at the top of this page. |
| [`sources/`](sources/) | The catalogue. Each machine is a small JSON record. [`SCHEMA.md`](sources/SCHEMA.md) explains every field in plain words. |
| `tools/check-source.py` | Checks a record against the same refusals the site applies. |
| `tools/cases.json` | 35 written records and whether each must be accepted. The python checker and the site's own checker are both held to this table. |
| `tools/words.py`, `words.json`, `words-cases.json`, [`WORD-GUARD.md`](tools/WORD-GUARD.md) | The word guard, with a test table that is mostly real names it must leave alone. |
| `tools/read-proposal.py`, `proposal-cases.json` | Reads a proposal pasted into an issue and builds the record from it. |
| `.github/workflows/` | The robot that answers a proposal in about a minute, the check that runs on every pull request, and the one that writes `feed.json`. |
| `feed.json`, `moderation.json` | The feed of community machines and discussions, and a list that can only hide things from it. |
| [`media/`](media/), `art/` | The pictures and animations on this page. |
| [`llms.txt`](llms.txt) | A short guide to this repository for AI assistants. |

Everything runs on the python3 that comes with macOS or Linux, with nothing to install:

```bash
python3 tools/check-source.py sources/*.json
python3 tools/check-cases.py
python3 tools/check-words.py
python3 tools/check-proposals.py
```

### Proposing a machine

The Horde runs well over a hundred image models, all free and without a key. The useful work is deciding which are worth having and describing what they really do. A Horde machine is a few lines:

```json
{
  "spec": 1,
  "kind": "horde",
  "id": "deliberate",
  "name": "Deliberate",
  "set": "Painterly",
  "model": "Deliberate",
  "note": "One sentence, on the object.",
  "what": "What comes back. Not what it promises.",
  "measured": { "on": "2026-08-26", "pack_seconds": 52.0 }
}
```

`measured` is optional and it is the most useful part: if you time a wash, write it down with the date. [Propose one](../../issues/new?template=new-source.yml), or just [say something](../../discussions). You don't have to write the JSON yourself: the form asks the questions and the robot builds the record. [`CONTRIBUTING.md`](CONTRIBUTING.md) has the details.

For now the laundromat ships its seven fixed machines. The community catalogue was built for the Windows XP version and is not plugged into the laundromat yet.

## Thanks

To the volunteers of the [AI Horde](https://aihorde.net), who lend their graphics cards so that strangers can make pictures for free. Every picture on SIXFINGERS was painted on one of their machines. If you have a graphics card that sits idle, you can [lend it too](https://github.com/Haidra-Org/horde-worker-reGen).

To the people who recorded and gave away the sounds of the machine, all under CC0 on [Freesound](https://freesound.org): ilmari_freesound, afnan808, hansfbaier, ohrpilot, somatik7, PhilllChabbb, greatsoundstube, pengo_au and craigsmith.

To the people who trained and shared the seven models. Stable Diffusion 1.5 was developed by Robin Rombach and Patrick Esser. The Horde's pages for the other six don't name their authors, and I'd rather leave a blank than guess: Deliberate, Anything Diffusion, Anything V5, Dreamshaper, AbsoluteReality and ICBINP.

## Support and contact

The site will stay free. If you'd like to help keep the machines running, you can leave a tip on [Ko-fi](https://ko-fi.com/tristanulrich); tips pay for the domain, the hosting if more people come, and later a Horde key for the site itself, so that everyone waits less.

To reach me, [LinkedIn](https://linkedin.com/in/tristan-ulrich), or open an [issue](../../issues) about the site.

## Licence

Copyright (c) 2026 Tristan Ulrich. All rights reserved.

SIXFINGERS is not open source. The site, its code, its artwork, its own sounds, its typeface and its name are not licensed to anyone (the recordings credited above stay in the public domain). This repository is public so that you can read the catalogue and the articles, run the checkers and propose a machine; [`LICENSE`](LICENSE) says exactly what that allows.
