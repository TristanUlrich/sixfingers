# Design history: from a Windows XP desktop to a laundromat

*August to October 2026. One engine, three interfaces, and the reasoning behind every change between them.*

The engine of [SIXFINGERS](https://sixfingers.art) was settled on its first night: a static site that sends a sentence to the [AI Horde](https://aihorde.net), a network of volunteers who lend their graphics cards, and gets pictures back for free. Almost nothing about that engine changed afterwards. What changed, three times in two months, was the interface around it, and each change was a decision about one question that turned out to be the real design problem of the whole project:

**how do you make people enjoy waiting for something they cannot speed up?**

A free picture on volunteer machines takes anywhere from forty seconds to several minutes. That wait is not a flaw to hide. It is the main thing a visitor experiences. This article goes through every interface the site has had, the iterations inside each one down to the coins and the buttons, what each was trying to do, why it was kept or thrown away, and what I took from it. It is long on purpose; the details are the point.

**Contents**

1. [The problem underneath: designing a wait](#1-the-problem-underneath-designing-a-wait)
2. [Version one: a terminal and a dial](#2-version-one-a-terminal-and-a-dial-13-to-15-august)
3. [Version two: a Windows XP desktop](#3-version-two-a-windows-xp-desktop-16-august-to-17-september)
4. [Why the desktop had to go](#4-why-the-desktop-had-to-go)
5. [Version three: the laundromat](#5-version-three-the-laundromat-from-11-october)
6. [The two interfaces side by side](#6-the-two-interfaces-side-by-side)
7. [The constants, and what I would carry elsewhere](#7-the-constants-and-what-i-would-carry-elsewhere)

---

## 1. The problem underneath: designing a wait

There is a well-known paper on this, written about queues in banks and restaurants long before image models existed: David Maister's *The Psychology of Waiting Lines* (1985). Its observations hold up uncomfortably well for a website:

- **Occupied time feels shorter than unoccupied time.** A wait with something to watch or do passes faster than an empty one.
- **Uncertain waits feel longer than known, finite waits**, and **unexplained waits feel longer than explained ones.**
- **Anxiety makes waits feel longer.** Not knowing whether you have been forgotten is worse than the wait itself.
- **The more valuable the outcome, the longer people will wait for it.**

Every version of SIXFINGERS is an attempt at the same four answers: give the wait something to watch, put an honest number on it, never let the visitor wonder whether anything is happening, and make the moment the pictures arrive feel worth the time. The versions differ in how they answered, and the answers got better each time.

## 2. Version one: a terminal and a dial (13 to 15 August)

<img src="../media/design/00-prototype-dial.jpg" width="820" alt="The first screen: a dark terminal-style page with a year dial set to 2021, labelled VQGAN + CLIP, a sentence field reading will smith eating spaghetti, and an abstract placeholder texture in place of a picture.">

<sub>The first screen, before any real model was connected: a dial of years, a sentence, and a placeholder texture standing in for a picture.</sub>

The first idea was historical. A dark, console-styled page with a dial you could drag from 2021 to 2024: the same sentence would come back from older and newer models, and you could watch the pictures get better. A "lineup" mode sent one sentence to nine models at once, side by side.

It was a good demonstration and a poor product. Three things were wrong with it, and they shaped everything after:

- **It was a tool for looking, not an experience.** You compared, you nodded, you left. There was no reason to come back tomorrow.
- **The wait was a spinner.** Nine pictures loading in a grid is nine progress bars. Maister's first rule, give the wait something to do, was not met at all.
- **The strangeness was the subject but not the feeling.** The page explained that early models were weird. It did not make you feel the "what will come out this time?" that made them fun.

What survived was everything underneath: free, no server, no key, the Horde, and the first real measurement (Stable Diffusion 1.5 answered "Will Smith eating spaghetti" in 13.5 seconds). The interface went.

## 3. Version two: a Windows XP desktop (16 August to 17 September)

Two days later the brief changed completely. The reference was the pack-opening mechanic of digital card games: you do not receive a picture, you receive a sealed pack and open it. And the stage was an operating system from the era these strange pictures belong to: a faithful Windows XP desktop.

The reasoning was sound on paper. A pack turns the wait into anticipation, which is the most valuable kind of occupied time: you are not waiting for a result, you are waiting to *open* something. And an old desktop gave the site a world instead of a page.

### 3.1 Fidelity: the rule that structure is borrowed and colour is invented

The first version that morning was XP "as people remember it": glossy bubbles, glass, the green hill wallpaper, and three colour themes to choose from. It looked like a mood board. Three themes is a demonstration of themes, not a product with an identity.

The rule that replaced it held for the rest of the XP era: **everything structural is exactly Windows XP, and only the palette is invented.** The heights of the title bars, the bevels, the scrollbars, the two-column Start menu were taken from real measurements (the open-source reimplementation of Windows, Wine, and Microsoft's own interface guidelines). The colours were taken from a photograph.

The reason is about how an illusion works. A half-faithful copy of a familiar interface reads as parody, and parody keeps you at a distance. A faithful one is accepted without thinking, and once it is accepted, every small departure from it (a coloured folder, a light leaking out of a file) reads as magic instead of as a bug.

### 3.2 The mark: five drawn hands, then the real one

The logo was meant to be the Windows hand cursor with an extra finger. Five versions were drawn in code: fused capsules, an index finger that read as a thumbs up, a gardening glove, a mitten, and the real cursor with a sixth finger inserted.

<table>
<tr>
<td width="50%"><img src="../media/design/04-xp-drawn-hands.jpg" alt="Hand cursors drawn in code on a blue background, at several sizes: rounded, soft, slightly wrong."></td>
<td width="50%"><img src="../media/design/05-xp-cursor-mark.jpg" alt="The final mark: a pixel-exact hand cursor, cut from Tristan's own file and enlarged, on Windows blue."></td>
</tr>
<tr>
<td><sub>Drawn in code: each one slightly wrong in a way you feel before you can name it.</sub></td>
<td><sub>The final mark: my own cursor file, unmodified, enlarged pixel for pixel.</sub></td>
</tr>
</table>

None of them worked, and the reason is instructive. A cursor is one of the most looked-at images in computing; everyone carries its exact shape in memory. Any redrawing is measured against that memory and loses. I provided my own cursor file and asked for it to be used exactly as it was, everywhere, with no modification, not even the sixth finger. It is drawn at double size so that the steps of its diagonal stay crisp, and its index finger presses down on click. The joke of six fingers moved to the name and the pictures; the mark stayed honest.

The same thing happened with the wallpaper. A desert drawn in code looked like folded paper. A generated night sky was tried. What stayed was a real photograph of a desert that I supplied.

<img src="../media/design/06-xp-desert-desktop.jpg" width="820" alt="The XP desktop on the desert photograph, with the New pack window open showing the seven extensions as coloured tiles.">

<sub>The desktop on the real desert photograph, with the New pack window and its seven "extensions" (the models, later called machines).</sub>

**The pattern that started here and never stopped: the real thing beats a drawn imitation of it.** It comes back with the laundromat photograph, the radio, the sounds.

### 3.3 The first thing removed: a rarity rank

<img src="../media/design/03-xp-rarity-card.jpg" width="360" align="right" alt="An opened card from the first XP version, a generated party photo, with a small rarity badge reading OFF under it.">

The first XP version graded every picture as it came out of its pack, on a five-step scale measured from the pixels: Plain, Off, Wrong, Cursed, Unspeakable. It was clever and it worked, and I removed it the same afternoon.

The psychology is the reason. A grade attached to a random outcome is a variable reward, the mechanism of a slot machine. It moves attention from the picture to the label: you stop looking at what came out and start checking what rank it got. For a site whose whole point is looking at a strange picture, that is a direct conflict. The full set of features removed for reasons like this one is in [Removed features and why](what-i-took-out.md).

<br clear="right">

### 3.4 The ritual: from a foil pack to a folder in a dark room

The first ritual copied card games literally: a shiny 3D foil pack, torn open with a finger, in a darkened room.

<table>
<tr>
<td width="50%"><img src="../media/design/07-xp-foil-pack.jpg" alt="A glossy rainbow foil pack in the middle of a dark XP window, with a hand cursor on it."></td>
<td width="50%"><img src="../media/design/08-xp-folder-light.jpg" alt="A Windows folder in the middle of a black room, rainbow light pouring out of its top edge, with the words click it to turn it over."></td>
</tr>
<tr>
<td><sub>The foil pack: borrowed from card games, and foreign to the desktop around it.</sub></td>
<td><sub>The folder: an object that already belongs to the world, made to do something it never does.</sub></td>
</tr>
</table>

Overnight it was replaced by a better idea: **a pack is a Windows folder.** You click it; it comes to the middle of the screen; the room goes dark; you knock on it three times, and it compresses a little with each knock; on the third, a prismatic light breaks out of its top edge, the picture jumps out, turns over and lands large. Click, and it files itself into a row of six. When all six are out, they go back into the folder through the top, the dark lifts, and the folder returns to its place.

The foil pack was a foreign object dropped into the desktop. The folder was the most ordinary object on it, made to do something it never does. That is a much stronger effect, and it is the same principle as the faithful XP: familiarity first, then one impossible thing.

The details are where it became good:

- **The light is painted once**, as an image, not computed on every frame. Each beam starts from its own point and curves; the colours add up like real light; and every explosion is drawn at random, so no two openings look alike.
- **Closed folders leak light through their opening and tremble now and then**, organically, as if there were something alive inside. That was the answer to a design question: how do you show that a folder is unopened without writing it on the folder?
- **The labels that explained were removed.** A red badge with "6" on it, then a yellow sticker, were tried first. Both were notes stuck on the interface to explain it. The trembling folder made them unnecessary.
- **An opened folder shows three small photos sticking out of it**, in three by three colours, so its contents are recognisable at fourteen pixels wide.
- **The folder talks under itself during the ceremony**, with a few rare lines hidden in the mix ("the folder is Not Responding").

<table>
<tr>
<td width="50%"><img src="../media/design/10-xp-light-beams.jpg" alt="Three different bursts of prismatic light rising from the bottom of a black screen."></td>
<td width="50%"><img src="../media/design/09-xp-folder-icons.jpg" alt="Desktop folder icons: a sealed one still carrying a red badge with a 6, and opened ones with small photos sticking out."></td>
</tr>
<tr>
<td><sub>Three bursts: each knock draws a different one.</sub></td>
<td><sub>Folders on the desktop. The red "6" on the sealed one was removed: the folder now trembles instead.</sub></td>
</tr>
</table>

### 3.5 A crash that became a design rule

On 17 August, the site crashed and restarted my laptop, twice. Three animated hands were recalculating their drawing and outline sixty times a second, and the background was repainted with thousands of gradients thirty times a second, at full screen.

The fix became the firmest rule in the project, and it is as much a design rule as a technical one: **nothing runs on every frame while the screen is at rest.** It forced a motion language. Life in the interface comes from spaced-out events (a folder that trembles once in a while, later a car passing outside the laundromat, a neon that flickers), never from a loop. A screen at rest is actually at rest. It is the reason the site is gentle on a phone battery, and it is checked by a tool before every release.

### 3.6 The usability problem, measured before it was solved

By 23 August I could see the site was hard for anyone who had not grown up with Windows. Before proposing anything, the friction was measured:

<img src="../media/design/11-xp-easier-proposals.jpg" width="820" alt="An internal working page titled SIXFINGERS, en plus facile, listing measured blockers: buttons of 82 by 23 pixels, text of 11 pixels, seven gestures before the first picture, followed by proposed directions.">

<sub>The internal working page (in French): what blocked, measured, and the directions proposed.</sub>

- dialog buttons of **82 by 23 pixels**, with text at **11 pixels**;
- **seven gestures** before a first-time visitor saw a first picture;
- fifteen menu entries, several of them duplicates or leading nowhere.

Six "easier" redesign directions were then prototyped side by side, including a step-by-step assistant. I rejected all six. They solved the friction by removing the identity, and the identity was the reason anyone would remember the site.

Instead, the existing design was made larger and simpler: the taskbar from 40 to 48 pixels, icons from 32 to 40 (redrawn at that size, not scaled), text from 11 to 13, dialog buttons from 82 by 23 to 96 by 28, fifteen menu entries down to seven, a guided tour that pointed at the real objects with a halo, and a grid on the desktop. The first pass of enlargement had forgotten the buttons themselves; it was the measurement that showed it.

The lesson I keep from that week: **when something is hard to use, fix the friction and keep the identity.** A redesign that makes a product easier by making it generic has solved the wrong problem.

### 3.7 The icon workshop

<img src="../media/design/12-xp-icon-workshop.jpg" width="820" alt="A working sheet of icon proposals in several series, toasters, boxes and screens, each shown at four sizes on light and dark backgrounds.">

<sub>One series of the icon workshop: every proposal at the four sizes it would actually be seen at, on light and on dark.</sub>

Seven series of icons were drawn in one day and judged at the four sizes they would really be used at, on light and on dark backgrounds. My criticism through most of it was the same: shapes that were random and rectangular, with no idea behind them. The ones that won each had an idea:

- **New pack is a red toaster.** You put something in, a pack comes out. The detail that made it work: a lip of metal is drawn over the bottom of the pack, otherwise the pack looks *placed on* the toaster instead of *coming out of* it.
- **Community is a globe with two packs in orbit**, the ring passing behind the planet and then in front of it.
- **A machine is a beige screen with the folder lit inside it.** The case never changes colour, only the folder. Coloured cases were tried and turned the desktop into a toy.
- **My packs is a safe that opens while its window is open**, with four packs on two shelves, set at different angles and heights. The mess is designed, not random, because random mess reads as a bug.

### 3.8 The opening, rebuilt: the supernova

On 1 September I judged the ritual "too cheap". Four playable openings were built to choose from, then variants of the chosen one. The **supernova** won, and then a stronger version of it: the whole folder explodes into light, with no visible pieces. Three variants were kept (rainbow, spiral, hatching), and the hatching was removed the next day, because three detonations in a row read as repetition rather than variety.

Two details mattered more than the explosion itself. The particle engine stops the moment there is nothing left to draw, and lowers its own number of sparks when the computer struggles, so the climax never stutters. And a 30-millisecond white flash was added at the start, after we found the flash existed in the code with no style at all. An explosion is read by its attack, not by its length; without that flash the most important moment of the site felt soft. The sound was redone to match, in a "cinema" palette, after an end sound I found extremely unpleasant.

### 3.9 The desktop becomes a place

Through late August the desktop grew the things a real operating system has. **Accounts**, local and without a password, chosen on a welcome screen like XP's. A **community wall** drawn as Facebook looked in 2007, with no infinite feed and no view counters. Each model got **its own folder material** (film grain, drawing paper, frost), never a pattern or a letter, and below forty pixels only its colour. Deliberate's folder moved from tan to sage because two brown folders could not be told apart.

<table>
<tr>
<td width="50%"><img src="../media/design/16-xp-welcome-accounts.jpg" alt="An XP-style welcome screen in blue with the sixfingers name on the left and an account to choose on the right."></td>
<td width="50%"><img src="../media/design/17-xp-knock-folder.jpg" alt="A closed yellow folder alone in a black room, with a small line of text inviting you to knock on it."></td>
</tr>
<tr>
<td width="50%"><img src="../media/design/18-xp-wall.jpg" alt="The community wall: an XP window on the desert desktop showing posts in the style of an early social network."></td>
<td width="50%"><img src="../media/design/19-xp-open-pack.jpg" alt="An opened pack in an XP window: six generated photos of a birthday party in a grid."></td>
</tr>
<tr>
<td colspan="2"><sub>The finished XP site, captured playing it for real on 26 August: the welcome screen, the folder waiting to be knocked on, the community wall, an opened pack of six.</sub></td>
</tr>
</table>

## 4. Why the desktop had to go

On 17 September I announced that the site needed a visual overhaul before it could be promoted. Three and a half weeks later it was replaced entirely. Looking back with the laundromat in front of me, the reasons are clearer than they were at the time, and none of them is "it looked bad". The XP site looked good. It was the wrong shape for the problem.

- **The metaphor required prior knowledge.** A desktop only feels familiar if you used one in the 2000s. For a large share of potential visitors (younger people, people who grew up on phones) the knowing wink became a puzzle. A metaphor that has to be learned is not doing its job.
- **Everything was a window.** Packs, collection, community, settings: each one opened a window, and windows had to be moved, stacked and closed. That overhead is tolerable with a mouse on a large screen. On a phone, where most visitors are, the first test showed windows taking the whole screen and ceremonies stacking on top of each other when someone tapped quickly.
- **There was nowhere for the eye to rest.** A desktop is many things at once by design. During a wait, which is exactly when attention should settle on one thing, the icons, the taskbar and the windows all competed for it.
- **The ritual was beautiful and disconnected.** Knocking on a folder had no relationship to what was actually happening: a volunteer's graphics card painting your picture. The ceremony was layered on top of the wait instead of being a picture of it.
- **Fidelity limited the ergonomics.** XP's real dimensions mean small targets and small text. Making everything bigger helped, but every step away from the original weakened the illusion that made it work.
- **The aesthetic was borrowed.** Retro operating systems are a recognisable style that many sites use. Fidelity is impressive; it is not distinctive.

What I kept from it, deliberately, was the list of things it got right: a ritual makes the wait worth having; one familiar object doing one impossible thing is stronger than an unfamiliar object; the real artefact beats the drawn one; and measured friction is fixed without sacrificing identity.

## 5. Version three: the laundromat (from 11 October)

The instruction I gave myself on 11 October was short: keep everything that works, change the whole skin. Only the name and the six-fingered hand survived. The idea was a retro laundromat: you write a sentence, it goes into a washing machine, and the pictures come out.

### 5.1 Why a laundromat answers the problem

Measured against Maister's rules and against the failures of the desktop, the laundromat is unusually well fitted:

- **It is a place built for waiting.** Nobody expects a washing machine to be instant. The wait is the expected state, not a malfunction.
- **The progress is visible.** A drum turning is the oldest progress bar there is, and it has a cycle (soak, wash, rinse, spin) that maps onto the phases of a real generation.
- **Everyone already knows how it works.** Coin, machine, door. No prior knowledge of any software is needed, in any country.
- **The metaphor is about transformation.** You put something in, you watch it go round, you get it back changed. That is a fair description of what these models do to a sentence.
- **One wall, seen from the front, is one focus.** The decision that made the design possible came that afternoon: a single wall of machines facing you, like a stage. The eye always knows where to look.

### 5.2 The room is a photograph, and the instructions are on its wall

Four master photographs of the room were generated. I chose the fourth, the one where the machines were less dirty: lived-in enough to feel real, not so grubby that you would not put your clothes in. Then three retouches. The neon would read "sixfingers". The cork board would go, leaving a pale trace and two nail holes. And the yellow sign on the wall would read INSTRUCTIONS:

> 1. WRITE YOUR PROMPT
> 2. CHOOSE A MACHINE
> 3. WAIT FOR THE SPIN
> 4. HOLD THE DOOR TO OPEN
>
> NOT RESPONSIBLE FOR EXTRA FINGERS

That sign is the onboarding. The four steps of the product are written in the world, on an object that belongs in a laundromat, where a visitor reads them without feeling instructed. Real brand names on the machines (the generator had added some) were removed; the sticky notes were made legible and given small stories ("NO DYES", "KICK IF STUCK", "DOOR STICKS", and one on the anime machine saying it is the regulars' favourite).

<table>
<tr>
<td width="38%"><img src="../media/design/20-laundromat-four-candidates.jpg" alt="Four generated laundromat scenes stacked vertically, each a single wall of coloured washing machines."></td>
<td width="62%"><img src="../media/room-day.jpg" alt="The final laundromat by day: seven coloured machines with their names engraved, the yellow INSTRUCTIONS sign, the pink sixfingers neon."></td>
</tr>
<tr>
<td><sub>The four candidates. I chose the bottom one.</sub></td>
<td><sub>The room as it is served today, by day.</sub></td>
</tr>
</table>

The photograph is then cut into layers so it can move: the wall with the machines removed (showing the pipes they hid), each drum without its door, each door on its own hinge, and an out-of-order version of every machine, each with its own sign. At rest, a machine is exactly the background, pixel for pixel. The room exists at three times of day, following the visitor's own clock. How that photograph is drawn on a phone without breaking is its own article: [Rendering the laundromat on phones](grey-squares.md).

<table>
<tr>
<td width="50%"><img src="../media/design/21-laundromat-layer-wall.jpg" alt="The tiled wall of the laundromat with every machine removed, showing the pipes and hoses behind them."></td>
<td width="50%"><img src="../media/design/22-laundromat-layer-broken.jpg" alt="The row of machines in their out-of-order versions, each with a different handwritten sign."></td>
</tr>
<tr>
<td><sub>The wall behind the machines, revealed when one shakes.</sub></td>
<td><sub>Out of order, each in its own way.</sub></td>
</tr>
</table>

### 5.3 The first pass, and why most of it went the same day

<table>
<tr>
<td width="50%"><img src="../media/design/23-laundromat-first-pass-box.jpg" alt="The first pass of the laundromat: the room with a cream rounded text box laid over the floor, reading write a phrase."></td>
<td width="50%"><img src="../media/design/24-laundromat-instant-photos.jpg" alt="Six blank instant photos lying on the tiled floor in front of the machines, with the words tap a photo to develop it."></td>
</tr>
<tr>
<td><sub>A cream text box floating on the tiles: competent, generic, and from neither world.</sub></td>
<td><sub>Instant photos to develop: charming, and too slow, a second wait after the first.</sub></td>
</tr>
</table>

The first pass had a cream rounded box to type in, instant photos that fell on the floor and developed slowly when tapped, a clothesline to hang them on, and the reflection of car headlights sweeping across the room. Before giving my own feedback that evening, I asked for a critical review of the pass. It said the site gave nothing back after a wash, that the show happened in miniature, and that four machines out of seven could not be reached on a phone. My own list matched it almost entirely.

Each rejected element failed for a reason worth naming:

- **The cream box** belonged to no world. It was not part of the photograph and not made of the interface's pixels. It looked like a default.
- **The developing photos** added a second wait after the first. Maister would have objected: the valuable moment had arrived, and the design delayed it.
- **The clothesline and the headlights** were charming ideas that were not in the photograph. Drawn objects next to a real photograph read as fake instantly.

The rule that came out of this, a strict separation between the photograph and the pixel interface, is its own article: [Visual system: a photographic scene under a whole-pixel interface](two-worlds.md).

### 5.4 Arriving: a threshold in the dark

The site opens in the dark. A line says "click to come in". On the click, the fluorescent tubes come on with a stutter, the room's sound rises, and a shop bell rings. It is a threshold: you enter somewhere. It also solves a real technical problem, because the large photograph has time to load behind the dark. And it respects people who come back: if you visited in the last hour, the arrival is skipped.

### 5.5 Writing without a box

The prompt line has no box. A pink chevron and your letters, written on the tiles of the floor. When the line is empty, grey ideas type themselves, one after another, and the Tab key takes the one on screen. There were 1,572 ideas at launch, now about 3,000, all passed through the [word guard](../tools/WORD-GUARD.md).

This is an answer to the blank-page problem, the hardest moment for a generator: an empty field and no idea what to type. The ideas show what is possible and what tone the site has, without a single line of instruction. They stop after two minutes without a gesture, because a page that keeps moving when nobody is there is burning someone's battery.

### 5.6 Choosing a machine, and the panel that took five versions

Clicking a machine does not start anything. The camera walks up to it and a panel opens beside it; Escape steps back. Choosing is confirmed and reversible, because a coin is at stake.

The panel is the most iterated object in the laundromat. It started as a ticket showing the visitor's position in the Horde's global queue, "position 147 in the line". That number was real and misleading: it counted every request for every model, and it was removed.

<table>
<tr>
<td width="50%"><img src="../media/design/25-laundromat-ticket-position.jpg" alt="An early wash ticket in pixel style for the Standard machine: in line, position 147 in the line, 7 machines in the world can take it, a stop button."></td>
<td width="50%"><img src="../media/design/31-laundromat-panel-final.jpg" alt="The final machine panel for Brushwork: Deliberate 2023, a short description, three measured numbers in boxes, and a Generate button with a coin."></td>
</tr>
<tr>
<td><sub>11 October: a ticket with the global queue position. True, and the wrong story.</sub></td>
<td><sub>13 October: the final skeleton. Same layout before and during a wash.</sub></td>
</tr>
</table>

The final version follows rules that each came from a specific problem:

- **One skeleton, two states.** Title; one line (the model, or the current step during a wash); the middle (the description, cut at the last full line with a "more" to unfold it, or during a wash the sentence and the six squares); three numbers in boxes; the button at the bottom. The numbers sit in exactly the same place before and during a wash, so the eye never has to search for them again.
- **No intermediate state.** Stop and Step back are available from the moment the coin drops.
- **The panel takes the colour of its machine** and covers exactly the neighbouring machine, so it reads as belonging to the one you chose.
- **"Wash" became "Generate".** This is the one place where the metaphor deliberately gives way. The world can be a laundromat; the button that spends your coin must say exactly what it does. In the same pass, "painting" became "generating" everywhere. Metaphor in the scenery, plain language on the controls.
- **The three numbers are all measured**: how long a wash would take now, how many requests are ahead, how many volunteers are running the model. Never a guess shown as a fact.

### 5.7 Coins: a quota made physical

A free site on volunteers' machines needs a limit, and the honest version of a limit is a quota. The design question was how to make a quota feel fair instead of stingy.

The answer was coins. You arrive with six, the same number as the pictures in a wash. One wash costs one coin. One coin comes back every hour (it was every six hours at first, which felt punitive). A wash that fails, or that you stop, gives its coin back. If you bring your own Horde key, washing costs nothing. The coins are gold, the heart for loved pictures is red, and yellow is used nowhere else, so gold always means "coin".

Then the coin was made physical, because an abstract counter going from 6 to 5 feels like a deduction and a coin you drop into a slot feels like a choice. The coin grows as it travels, spins in the air, lands on its edge against the machine's real coin slot (measured for each of the seven machines in the photograph), knocks, bounces back, and slides in. The red display blinks and the machine gives a small jolt. The coin window was redrawn several times, from a pocket with a gauge to a shop of illustrated cases, and finally to a single line of rules and the few things you can do: bring a key, lend a graphics card, keep the site running.

Coins are never a currency to buy more of. Nothing is for sale. They exist to keep things fair for the volunteers whose electricity pays for every picture, and the design makes that visible rather than hiding it.

### 5.8 Buttons, frames and the pixel grammar

Everything that is not the photograph is drawn in whole pixels, and over five versions in two days it settled into a small grammar:

- **One pixel unit** for the whole interface, computed once from the screen, so no element has finer or coarser pixels than its neighbour. On a phone it is counted in real device pixels.
- **Three kinds of frame**: a window (rounded in steps of pixels), a button (in relief), and a hollow (a pressed-in area). Nothing else.
- **Buttons that lift and press**, icons that hop, a close cross that pivots, and the cursor's index finger that pushes down on click. Every control answers the hand.
- **Icons drawn with a one-pixel line**, the same weight as the letters, so text and icons read as one family.
- **Everything centred, one big thing per window, few words**, and never "a title on the left and text on the right", which was the layout of every first draft and reads as a settings page.
- **Capital letters only at the start of a sentence**, never on a visitor's own words.

<img src="../media/design/27-laundromat-icon-sheet.jpg" width="820" alt="A sheet of pixel icons drawn with a one-pixel line: coins, heart, sound, profile, arrows, download, share.">

<sub>The icon sheet: one line weight, one grid, the same family as the typeface.</sub>

### 5.9 Motion: weight, water and one thing that shakes

The motion went through more rounds than anything else, mostly because it is impossible to judge in a still image, and the first test browser froze animations when hidden, so early versions were literally never seen moving. A recording tool was built so that every change could be watched. What came out:

- **The words are sucked in one by one**, each letter aiming for its own point in the drum and clipped by the lip of the door as it passes.
- **The drum is a small physics simulation** at the scale of a real 50 cm drum: gravity, a wall that drags the letters by friction, three paddles, letters that collide and stack. **The water was kept** after I saw it: under water a letter weighs four times less, the current carries it, small eddies lift it off the bottom.
- **Only the machine shakes, never the room**, and less shaking, more rotation. A whole screen that shakes is a gimmick; a machine that wobbles because its load is off-centre is physics.
- **The end is a glow inside the porthole**, like a chest about to be opened in a video game, replacing the rays and sparks of the first versions. It says "ready" without a word.
- **Holding the door** builds pressure in four steps: the machine trembles, the door bulges, a gauge fills on the red display, the edges of the screen darken, the metal groans, and the phone vibrates. Then the door slams open on its spring, without tearing off, steam escapes, and the pictures arrive like the front page of a newspaper spinning into view in old films: four turns at constant speed, growing, and a hard stop.

You can watch all of it in the [video at the top of the project page](../README.md).

### 5.10 The phone, from "terribly bad" to the main target

My verdict on the first phone version was blunt: everything too big, the keyboard opening at every tap, no way to move between machines. The rebuild changed the framing rather than shrinking the desktop: the pixel unit counted in real screen pixels, the machine at 80 percent of the width with its neighbours peeking in at the sides, the panel as a drawer on the floor, a swipe to the next machine, the prompt above the keyboard, and the field no longer grabbing focus (and opening the keyboard) on its own. Most visitors are on a phone, so the phone is now designed first and checked in Safari's own engine before every release.

### 5.11 The first wash is a spotlight, not a manual

The tutorial darkens the whole room except the one thing to touch, with two lines of text and no frame around them, and offers the first wash for free with pre-generated pictures so that a first visitor sees the whole cycle in seconds instead of waiting for the queue. It was later measured: 36 seconds from start to finish for a visitor who reacts within a second.

### 5.12 Names, seams, a radio and an icon

The smallest details took some of the longest:

<table>
<tr>
<td width="50%"><img src="../media/design/33-laundromat-plates-reengraved.jpg" alt="The name plates of two machines at several times of day, re-engraved to read BRUSHWORK and SKETCH."></td>
<td width="50%"><img src="../media/design/28-laundromat-plate-seam.jpg" alt="A magnified strip of the machine plates showing a small vertical step where two versions of the image were joined."></td>
</tr>
<tr>
<td><sub>Plates re-engraved so the names say what the machines do.</sub></td>
<td><sub>A three-pixel seam under the plates: once you see it, you cannot stop seeing it.</sub></td>
</tr>
</table>

- **The names engraved on the machines** were playful at first (Cold Snap, Inkwell, Merge of Merges) and told a visitor nothing. They were re-engraved in the photograph, at every time of day, to say what the machines do: BRUSHWORK, SKETCH, CINEMATIC. SKETCHBOOK was tried and collided with a sock lying on top of the machine.
- **A seam of three to four pixels** under the plates, from pasting names back from a slightly shifted version of the image. "When you see it, you can't stop seeing it." Two corrections only moved it; it was fixed by rebuilding the strip from the original sources.
- **The radio** began as a pixel drawing, then ten real radios were inserted into the photograph of the floor to choose from. The boombox won because it looks the most like a radio and stands out against the tiles. Then it seemed to float, so it was set down with a redrawn shadow and reflection. It plays six real stations and connects to nothing until you turn it on.
- **The collection icon** went through fourteen proposals (a basket, a pile of laundry, a clothesline, polaroids, a sock) before I asked for it to start from the porthole of a machine, the one shape that already means "where your pictures come from".

<table>
<tr>
<td width="50%"><img src="../media/design/35-laundromat-ten-radios.jpg" alt="A sheet of ten different real radios inserted into the photograph of the laundromat floor."></td>
<td width="50%"><img src="../media/design/34-laundromat-collection-icons.jpg" alt="A working sheet of fourteen pixel icon proposals for the collection, with labels in French."></td>
</tr>
<tr>
<td><sub>Ten radios tried in place on the floor.</sub></td>
<td><sub>Fourteen collection icons; the answer was the porthole.</sub></td>
</tr>
</table>

### 5.13 Displays that tell the truth

The small red seven-segment display on each machine went through four meanings: the number of volunteers, then a measured time in minutes and seconds, then the estimated wait, with the fastest machine lit in green. The rule that settled it is the one that runs through the whole site: a number on the screen was measured, and when nothing reliable is available the display stays blank or spins its dashes. How the estimate is built is in [Estimating wait time over a volunteer GPU queue](wait-time.md).

<img src="../media/design/32-laundromat-led-displays.jpg" width="620" alt="Five red seven-segment displays showing waits: 10 minutes, 4 minutes, 0:40, 12 minutes and 1:10.">

## 6. The two interfaces side by side

| | Windows XP desktop | Laundromat |
|---|---|---|
| **What you need to know first** | how a 2000s desktop works | nothing: coin, machine, door |
| **Where the eye goes during a wait** | everywhere: icons, taskbar, windows | one machine, turning |
| **What the wait looks like** | a copy dialog, then a ritual afterwards | the drum itself, in phases that follow the real generation |
| **Onboarding** | a guided tour with a halo | four steps written on a sign in the room, and a spotlight on the first wash |
| **The climax** | knocking on a folder until it explodes | holding a door until it bursts |
| **On a phone** | windows at full screen, ceremonies stacking up | designed first: one machine, a drawer, a swipe |
| **The quota** | packs | coins dropped into a real slot |
| **Identity** | a faithful copy of a famous interface | a place that exists nowhere else |

The climax barely changed in spirit, a physical gesture held until something gives way. Everything around it moved closer to the actual thing happening. That, more than any visual choice, is the difference between the two.

## 7. The constants, and what I would carry elsewhere

Reading all of my feedback across both eras, the same few judgments come back every time, and they are the closest thing I have to a design method:

- **One big thing.** Few words, no button that is useless or repeated, no frame around everything.
- **Counter-current.** A sober, realistic setting with an exaggerated ritual inside it. The contrast is what makes each half work.
- **Coherence.** One pixel grain, one typeface, one palette. The moment one of them is relaxed, the whole thing starts to look like a template with a theme on top.
- **The real over the drawn.** My own cursor, my own desert photograph, a real laundromat, real radios, real recorded sounds.
- **Sensation.** Sound, vibration, the weight of objects: the coin, the door, the letters.
- **Judged in motion, on the device.** Nothing is approved from a still image, and nothing is approved without having been played on a phone.

And three lessons that are not about this site at all:

1. **Find the real problem before designing the screen.** For SIXFINGERS it was never "an image generator"; it was "a wait people enjoy". Once the problem was named, the laundromat was almost obvious.
2. **Metaphors are for the world, not for the controls.** Let the scenery carry the story and let every button say exactly what it does.
3. **Fix friction without spending identity.** Measure what blocks people, solve exactly that, and refuse the redesign that makes something easier by making it forgettable.

---

*Related: [Removed features and why](what-i-took-out.md) · [Visual system: a photographic scene under a whole-pixel interface](two-worlds.md) · [Rendering the laundromat on phones](grey-squares.md) · [all articles](README.md)*

*Reference: David H. Maister, "The Psychology of Waiting Lines", in* The Service Encounter, *Lexington Books, 1985.*
