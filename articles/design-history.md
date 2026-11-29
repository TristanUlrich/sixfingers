# Design history: from a Windows XP desktop to a laundromat

*August to October 2026. One engine, three interfaces, a hundred and twelve icons, and the reasoning behind every change between them.*

The engine of [SIXFINGERS](https://sixfingers.art) was settled on its first night: a static site that sends a sentence to the [AI Horde](https://aihorde.net), a network of volunteers who lend their graphics cards, and gets pictures back for free. Almost nothing about that engine changed afterwards. What changed, three times in two months, was everything a visitor actually sees and touches, and each change was an answer to the one question that turned out to be the real design problem of the whole project:

**how do you make people enjoy waiting for something they cannot speed up?**

A free picture on volunteer machines takes anywhere from forty seconds to several minutes. That wait is not a flaw to hide. It is the main thing a visitor experiences. This article goes through every interface the site has had and the iterations inside each one: the mark, the folders, every icon on the desktop, the opening ritual, the windows, the laundromat's room, its panel, its coins, its buttons, its motion. Most of the pictures below are not old screenshots. They are the real files and the real code of the time, rendered again from the project's history and laid out so the iterations can be read side by side.

It is long on purpose. The details are the point.

**Contents**

1. [The problem underneath: designing a wait](#1-the-problem-underneath-designing-a-wait)
2. [Version one: a terminal and a dial](#2-version-one-a-terminal-and-a-dial)
3. [The mark: from a seven-fingered mascot to a hand in a porthole](#3-the-mark-from-a-seven-fingered-mascot-to-a-hand-in-a-porthole)
4. [Version two: a Windows XP desktop](#4-version-two-a-windows-xp-desktop)
5. [A hundred and twelve icons](#5-a-hundred-and-twelve-icons)
6. [The ritual: from a foil pack to a supernova](#6-the-ritual-from-a-foil-pack-to-a-supernova)
7. [Why the desktop had to go](#7-why-the-desktop-had-to-go)
8. [Version three: the laundromat](#8-version-three-the-laundromat)
9. [The two interfaces side by side](#9-the-two-interfaces-side-by-side)
10. [The constants, and what I would carry elsewhere](#10-the-constants-and-what-i-would-carry-elsewhere)

---

## 1. The problem underneath: designing a wait

There is a well-known paper on this, written about queues in banks and restaurants long before image models existed: David Maister's *The Psychology of Waiting Lines* (1985). Its observations hold up uncomfortably well for a website:

- **Occupied time feels shorter than unoccupied time.** A wait with something to watch or do passes faster than an empty one.
- **Uncertain waits feel longer than known, finite waits**, and **unexplained waits feel longer than explained ones.**
- **Anxiety makes waits feel longer.** Not knowing whether you have been forgotten is worse than the wait itself.
- **The more valuable the outcome, the longer people will wait for it.**

Every version of SIXFINGERS is an attempt at the same four answers: give the wait something to watch, put an honest number on it, never let the visitor wonder whether anything is happening, and make the moment the pictures arrive feel worth the time. The versions differ in how they answered, and the answers got better each time.

## 2. Version one: a terminal and a dial

*13 to 15 August*

<img src="../media/design/00-prototype-dial.jpg" width="820" alt="The first screen: a dark terminal-style page with a year dial set to 2021, labelled VQGAN + CLIP, a sentence field reading will smith eating spaghetti, and an abstract placeholder texture in place of a picture.">

<sub>The first screen, before any real model was connected: a dial of years, a sentence, and a placeholder texture standing in for a picture.</sub>

The first idea was historical. A dark, console-styled page with a dial you could drag from 2021 to 2024: the same sentence would come back from older and newer models, and you could watch the pictures get better. A "lineup" mode sent one sentence to nine models at once, side by side.

It was a good demonstration and a poor product, for three reasons that shaped everything after it:

- **It was a tool for looking, not an experience.** You compared, you nodded, you left. There was no reason to come back tomorrow.
- **The wait was a spinner.** Nine pictures loading in a grid is nine progress bars. Maister's first rule, give the wait something to do, was not met at all.
- **The strangeness was the subject but not the feeling.** The page explained that early models were weird. It did not make you feel the "what will come out this time?" that made them fun.

What survived was everything underneath: free, no server, no key, the Horde, and the first real measurement (Stable Diffusion 1.5 answered "Will Smith eating spaghetti" in 13.5 seconds). And one small thing that would outlive everything: a hand.

## 3. The mark: from a seven-fingered mascot to a hand in a porthole

<img src="../media/design/hand-iterations.png" width="900" alt="Six stages of the SIXFINGERS hand: a pixel mascot with seven fingers, a seven-fingered Windows cursor favicon, hands drawn in code, the real cursor traced with a sixth finger, the real cursor file used as is, and the laundromat icon with the hand inside a porthole.">

The name came from the most famous failure of image models: hands. Ask an early model for a person waving and the hand comes back with six fingers, or seven, or a thumb on the wrong side. The project was first called SevenFingers, and its first mascot was a pixel hand with seven fingers, drawn in two states: at rest, and *crumbling* while you waited, pixels falling away and one extra finger flickering into view for a second. Even at that stage the mascot was a picture of the wait.

When the site became a Windows desktop, the mark had to become the Windows hand cursor, the little white glove that has meant "you can click here" for twenty-five years. That is where the iterations began, and where I learned the lesson the rest of the project kept proving.

- **A seven-fingered cursor, as a favicon.** The first attempt kept the old name and drew the Windows hand with seven fingers, in pixels, as the tab icon.
- **Hands drawn in code.** When the name became six, new hands were drawn from scratch, five times: fused capsules, an index finger that read as a thumbs up, a gardening glove, a mitten. Each was carefully made, and each was slightly wrong in a way you feel before you can name it.
- **The real cursor, traced, with a sixth finger inserted.** Closer, and still wrong. A cursor is one of the most looked-at images in computing; everyone carries its exact shape in memory, and any redrawing is measured against that memory and loses.
- **My own cursor file, used exactly as it is.** I supplied the file and asked for it to be used everywhere, unmodified: no redrawing, no sixth finger. It is rendered at double size so the steps of its diagonal stay crisp, and its index finger presses down when you click. The joke of six fingers moved into the name and the pictures. The mark stayed honest.
- **In October, the hand inside a porthole.** When the site became a laundromat, the same hand went into the round window of a washing machine. The app icon on a phone's home screen is that: the cursor you know, behind glass, about to be washed.

The pattern that started with the cursor and never stopped: **the real thing beats a drawn imitation of it.** It comes back with the desert photograph, the laundromat, the radio, the sounds.

## 4. Version two: a Windows XP desktop

*16 August to 17 September*

Two days after the terminal, the brief changed completely. The reference was the pack-opening mechanic of digital card games: you do not receive a picture, you receive a sealed pack and open it. And the stage was an operating system from the era these strange pictures belong to: a faithful Windows XP desktop.

The reasoning was sound. A pack turns the wait into anticipation, the most valuable kind of occupied time: you are not waiting for a result, you are waiting to *open* something. And an old desktop gave the site a world instead of a page.

<table>
<tr>
<td width="50%"><img src="../media/design/xp-welcome.jpg" alt="An XP-style welcome screen in Luna blue: sixfingers on the left, make yourself an account to begin, and Create a new account on the right."></td>
<td width="50%"><img src="../media/design/xp-desktop-tour.jpg" alt="The XP desktop on a desert photograph with three icons, New pack, My packs and Community, and a yellow tour bubble pointing at New pack: Start here, type a phrase, get six pictures."></td>
</tr>
<tr>
<td><sub>The welcome screen. Accounts are local: "no account anywhere, no password, nothing sent".</sub></td>
<td><sub>The desktop, with the guided tour pointing at the real object instead of explaining it in a box.</sub></td>
</tr>
</table>

<sub>Both captured from the original XP code of 17 September, restored from the project's history and run again.</sub>

### 4.1 Fidelity: structure borrowed, colour invented

The first XP version, on the morning of 17 August, was XP "as people remember it": glossy bubbles, glass, the green hill wallpaper, and three colour themes to choose from. It looked like a mood board. Three themes is a demonstration of themes, not a product with an identity.

The rule that replaced it held for the rest of the XP era: **everything structural is exactly Windows XP, and only the palette is invented.** The heights of the title bars, the bevels, the scrollbars, the two-column Start menu were taken from real measurements, in the source code of Wine (the open-source reimplementation of Windows) and in Microsoft's own interface guidelines. The colours came from a photograph.

The reason is about how an illusion works. A half-faithful copy of a familiar interface reads as parody, and parody keeps you at a distance. A faithful one is accepted without thinking, and once it is accepted, every small departure (a coloured folder, a light leaking out of a file) reads as magic instead of as a bug.

<table>
<tr>
<td width="50%"><img src="../media/design/xp-start-menu.jpg" alt="The XP Start menu open over the desert desktop: the user tile with the cursor as avatar, New pack, packs you made lately, All my packs, and a right column with Liked pictures, Community, User Accounts, Display Properties, What is this site, Show me around, Log Off and Turn Off Computer."></td>
<td width="50%"><img src="../media/design/xp-my-packs.jpg" alt="The My packs window styled like Windows Explorer, with the address C:\Documents and Settings\Tristan\My Packs, a search pane, filters, a pack waiting to be opened, and on the desktop the My packs safe icon drawn open."></td>
</tr>
<tr>
<td><sub>The Start menu, in XP's two columns. Every entry leads somewhere; the duplicates were cut.</sub></td>
<td><sub>My packs as an Explorer window. On the desktop, its safe icon is drawn <i>open</i> while the window is open.</sub></td>
</tr>
</table>

Look at the details. The Start menu has your account at the top with the cursor as your avatar, the action you came for ("New pack, six pictures from one prompt"), your recent packs, and a right column of places. My packs is an Explorer window down to the address bar, `C:\Documents and Settings\Tristan\My Packs`, with collapsible task panes and a status bar counting packs and pictures. A Recycle Bin sits in the corner, and you can drag a pack into it. None of this was decoration. It was the price of the illusion, and the illusion is what made the folder's magic land.

### 4.2 The wallpaper and the first thing removed

The wallpaper was a desert, as a nod to XP's famous green hill. It was drawn in code (it looked like folded paper), then generated as a starry night, and finally replaced by a real photograph of a desert that I supplied.

<img src="../media/design/03-xp-rarity-card.jpg" width="330" align="right" alt="An opened card from the first XP version, a generated party photo, with a small rarity badge reading OFF under it.">

The first XP version also graded every picture as it came out of its pack, on a five-step scale measured from the pixels: Plain, Off, Wrong, Cursed, Unspeakable. It was clever and it worked, and I removed it the same afternoon. A grade attached to a random outcome is a variable reward, the mechanism of a slot machine. It moves attention from the picture to the label: you stop looking at what came out and start checking what rank it got. For a site whose whole point is looking at a strange picture, that is a direct conflict. The full set of features removed for reasons like this one is in [Removed features and why](what-i-took-out.md).

<br clear="right">

### 4.3 One folder per machine

Each model, called an "extension" in the XP era, got its own folder. Not a logo on a folder, not a letter or a pattern printed on it: a **material**. The base model's folder is amber with a faint sunburst; the photographic model's is grey with film grain; the illustration model's is sage with the texture of drawing paper; a sharp, modern model's is blue with a hard glint. A machine added by the community could arrive frosted, or with a soft sheen.

<img src="../media/design/folders.png" width="900" alt="Six folder skins at four sizes each on Windows blue: Standard amber with a sunburst, Photographic grey with film grain, Illustrated sage like drawing paper, Sharpened blue with a glint, Cold frosted and cross-hatched, Odd rose with a sheen; and below, sealed and opened versions of three of them.">

<sub>The folder skins, re-rendered from the site's own drawing code.</sub>

Two rules made it work. The texture stops below 40 pixels, because at desktop-icon size a texture stops being a material and becomes dirt; below that, only the colour distinguishes one machine from another. And every hue was judged on the background it would live on, the desktop blue, not on white: the illustration folder moved from tan to sage because two brown folders could not be told apart at a glance. A sealed folder leaks a little light through its opening. An opened one goes quiet.

## 5. A hundred and twelve icons

The desktop had four icons that mattered: **New pack** (where you make one), **My packs** (where they live), **Community** (other people's machines) and the icon of **a machine** itself. At first, all four were the same amber folder, which meant none of them said anything. Over two days, the 31st of August and the 1st of September, seven series of proposals were drawn: **112 distinct icons**. Each was judged at the three sizes it would really be seen at (64, 48 and 32 pixels), on the desktop's blue and on a window's grey.

Every icon below is the real drawing, extracted from the history of the project and shown pixel for pixel at double size. They are worth looking at slowly; most of the reasoning is visible in the pixels.

### 5.1 The rule that made them a family: the folder is the atom

The second series started from one decision: **every icon contains the real folder of the site**, with its colour and its material, imported from the same code that draws it on the desktop, instead of an imitation. A toaster has a pack coming out of it. A safe has packs on its shelves. A screen has a folder on it. The globe has packs in orbit. That single rule turned four unrelated pictures into a family, and it made every icon explain itself: whatever the object is, it is about packs.

### 5.2 New pack: what object makes a pack?

<img src="../media/design/icons-new-pack.png" width="900" alt="A board of New pack icon proposals in three rows: objects that produce (a folder, a dispenser, a screen, a folder leaving a screen, a printer, a magic wand), six toasters, and six versions of the red toaster, the first one ringed as chosen.">

The question was literal: which object, in everyone's head, *makes* something when you ask it? A dispenser was too abstract. A screen with a blinking cursor said "type", not "receive". A printer was closer, since in Windows the printer is the object that pushes something out, but a printed sheet is not a pack. A magic wand is Windows's own idiom for "it does itself", and it said nothing about what you get.

The toaster won because of one gesture everyone knows: you put something in, you wait, and it pops out. That is exactly a wash. Then the toaster itself went through six versions in an evening. Seen three-quarters, you see the top, so you really see the slot and the pack coming out at an angle. With the pack as the hero, the appliance shrinks to the bottom third and the pack fills the rest, which is what still reads at 16 pixels. An apple-green one was the most cheerful against the blue and beige of the desktop.

I asked for red, and the final one is red, but **built like the green one**: a varnished side, a chrome plate, and a real dial instead of a dot. One detail decided whether it worked at all: a lip of metal is drawn over the bottom of the pack. Without it the pack looks *placed on* the toaster; with it, the pack is *coming out of* it. Variants with two slots ("it says there could be more, without writing anything"), a dial in the middle, a chrome front and a deeper burgundy were drawn alongside, so the choice was made by comparison, not by default.

### 5.3 My packs: where do your packs live?

<img src="../media/design/icons-my-packs.png" width="900" alt="A board of My packs icon proposals: containers (a box, a drawer, a binder, archive boxes, a tied stack, a trunk, a record crate), eight new ideas (a slide carousel, a Rolodex, a photo album, a backpack, a suitcase with stickers, a safe, a person with packs), three finalists drawn again, and the final safe closed and open.">

This one took the longest, because "a place where things are kept" has a hundred answers and most of them are furniture. The first series were containers: a box with tabs sticking out, a drawer, a binder, archive boxes on a plank, a crate in the grammar of XP's My Documents. All honest, all forgettable.

The fourth series threw out the furniture and asked what *your* collection feels like: a slide carousel, a Rolodex (the most recognisable office object there is), a photo album with photo corners, a backpack ("it does not say storage, it says mine"), a suitcase covered in stickers where every sticker is a machine ("two people will never have the same suitcase"), a safe, and a figure holding its packs, the exact opposite of Community's crowd.

Three finalists were then redrawn again and again: the bag, the suitcase and the safe, in different colours, with and without contents. **The safe won**, and the last two passes were about making it unmistakably a safe. A dial with graduations was removed: on a safe it read as a clock. What stayed is what a real safe has, a spoked wheel in the middle. And the decisive idea: **one drawing, two states.** The same body, the same feet, the same hinges, the same wheel; only the door moves. Closed, it is the desktop at rest. While the My packs window is open, the icon on the desktop is drawn open, with four packs on two shelves, leaning, at different heights. The shelf passes in front of the lower packs and behind the upper ones, which is what makes them *sit on* it instead of floating. In the fourth series, the safe's dial was the toaster's dial, on purpose, so the two would belong to the same world of appliances; in the last pass that dial went, because the wheel says "safe" on its own and the dial only made it read as a clock.

### 5.4 Community: an image for strangers

<img src="../media/design/icons-community.png" width="900" alt="A board of Community icon proposals: places where things are shared (three rounded squares, a shelf, a cork board, a counter with a bell, a sharing hand, a shop window, two screens), people then the planet (three people, a crowd, two people and a pack, a conversation, a room in a bubble, a pinned globe, packs in orbit), and four colour versions of the globe with packs in orbit, the first chosen.">

The starting point was three rounded squares, which I found terrible, rightly. The first ideas were places where things are shared: a shelf (the project already called its catalogue "the open shelf"), a cork board with pinned notes, a counter with a bell, Windows's own sharing hand under an object, a shop window, two connected screens.

Then people. The figures were redrawn with smaller heads, broader shoulders and a white outline around each one, which is exactly the trick XP used to keep its user icons readable at 16 pixels. A crowd, two people sharing a pack, a conversation, a whole room inside one speech bubble. And then the planet: a globe with people around it, a globe with pins and a dotted arc, and finally **a globe with packs in orbit**, the one that says most clearly "other people's packs arrive from the world".

The last pass was about depth. The ring now passes **behind** the planet and then **in front** of it, which is what makes it a ring and not a halo, and the continents became shapes instead of green dots. Four colour pairs were tried for the two packs: cherry and turquoise (the most contrast), turquoise and plum (calmer), and amber and sage, "the two colours already on the shelf, so the most honest".

### 5.5 A machine: telling two models apart at 32 pixels

<img src="../media/design/icons-machine.png" width="900" alt="A board of icon proposals for a machine: something you slot in (a cartridge, three coloured cartridges, a camera, a film box, a folder on a screen, a half-ejected folder, a tower), eight real appliances (a whole computer, a CRT in three-quarter view, a washing machine, a capsule, a jukebox, a vending machine, a gumball machine), and the refined screen, the glowing version chosen.">

The hardest one, because a machine is a model, and two of them on the same shelf must be told apart at a glance. A cartridge was the first idea, an object you *slide into* a machine, its label in the machine's colour. A camera was pretty but two models quickly looked alike; a film box was superb for the photographic model and wrong for the drawing one.

The third series tried eight real appliances. Two of them came from my own suggestions, redrawn properly: an arcade cabinet became **a jukebox**, with an arched top and tubes of light, and a porthole became **a washing machine**, with a control panel, dials and a chrome door. That washing machine is from the 31st of August. It lost. Six weeks later the whole site became one.

The winner was the simplest: **a beige screen with the machine's folder lit on it**. Three retouches and no fantasy: a glow behind the folder, because the screen is *on*; glass with rounded corners; and a base with real thickness instead of two bars. The case never changes colour, only the folder on its screen does. Coloured cases were tried and turned the desktop into a toy.

## 6. The ritual: from a foil pack to a supernova

A pack had to be opened, and the opening had to be worth the wait. It went through three generations.

### 6.1 A foil pack, then a folder in a dark room

<img src="../media/design/07-xp-foil-pack.jpg" width="330" align="right" alt="A glossy rainbow foil pack in the middle of a dark XP window, with a hand cursor on it.">

The first ritual copied card games literally: a shiny 3D foil pack, torn open with a finger, in a darkened room. It was beautiful and it was a foreign object dropped into the desktop.

Overnight it was replaced by a better idea: **a pack is a Windows folder**, the most ordinary object on the desktop, made to do something it never does. You click it; it comes to the middle of the screen; the room goes dark. A line appears under it: *knock on the folder, three times.* With each knock the folder compresses a little. On the third, light breaks out of it.

<br clear="right">

<img src="../media/design/xp-ritual.gif" width="600" alt="The XP folder ritual: the folder rises from the desert desktop, the screen goes black, rings of light close in on the folder as it is knocked, it implodes into a supernova, and a painting of an astronaut on a horse forms in the light and settles, with a row of six empty slots below it.">

<sub>The ritual, filmed on the original code restored from the project's history. The picture coming out is a recent wash; the original demonstration pictures showed a real person and are not shown here.</sub>

The copy was written like stage directions, short and a little dry, and it carried as much of the ritual as the light did:

> *It landed sealed. Something inside is brighter than the room.*
> *Knock on the folder, three times.*
> *Click anywhere to keep it.*
> *Nothing happens until you touch it.*
> *That is one.*
> *Go on, knock.*
> *Do that again.*

The details are where it became good. The light is painted once as an image, not computed on every frame. Each beam starts from its own point and curves; the colours add up like real light; and every burst is drawn at random, so no two openings look alike. A closed folder on the desktop leaks light through its opening and **trembles now and then, as if there were something alive inside**, which answered a design question without a single word: how do you show that a folder is unopened? A red badge with a "6" and then a yellow sticker had been tried first, and both were removed. They were notes stuck on the interface to explain it. The trembling made them unnecessary. And the folder talks under itself during the ceremony, with a few rare lines hidden in the mix ("the folder is Not Responding").

### 6.2 "Too cheap": the supernova

On the 1st of September I judged the ritual too cheap. Four playable openings were built to choose from, then variants of the chosen one. The **supernova** won, and then a stronger version of it: the whole folder explodes into light, with no visible pieces, and the picture is not thrown out of the folder but **forms inside the light**, first as a line with no height, then opening like a screen being switched on. It is what the explosion leaves behind. Three variants were kept, a rainbow, a spiral and a hatching, and the hatching was removed the next day: three detonations in a row read as repetition, not variety.

<table>
<tr>
<td width="33%"><img src="../media/design/opening-rainbow.gif" alt="The rainbow supernova: a folder breathes, implodes, and bursts into a ring of rainbow light from which a picture forms."></td>
<td width="33%"><img src="../media/design/opening-spiral.gif" alt="The spiral variant: light winds into the folder before the burst."></td>
<td width="33%"><img src="../media/design/opening-hatch.gif" alt="The hatching variant: the folder cracks open with light before the picture forms."></td>
</tr>
<tr>
<td><sub>The rainbow.</sub></td>
<td><sub>The spiral.</sub></td>
<td><sub>The hatching, removed the next day.</sub></td>
</tr>
</table>

<sub>All three filmed from the opening lab exactly as it was on 1 September.</sub>

Two details mattered more than the explosion itself. The particle engine stops the moment there is nothing left to draw, and lowers its own number of sparks when the computer struggles, so the climax never stutters. And a 30-millisecond white flash was added at the very start, after we found the flash existed in the code with no style at all. **An explosion is read by its attack, not by its length**; without that flash, the most important moment of the site felt soft. The sound was redone to match, in a "cinema" palette, after an end sound I found genuinely unpleasant.

### 6.3 A crash that became a design rule

On the 17th of August the site crashed and restarted my laptop, twice. Three animated hands were recalculating their drawing and outline sixty times a second, and the background was repainted with thousands of gradients thirty times a second, at full screen.

The fix became the firmest rule in the project, and it is as much a design rule as a technical one: **nothing runs on every frame while the screen is at rest.** It forced a motion language. Life in the interface comes from spaced-out events (a folder that trembles once in a while, later a car passing outside the laundromat, a neon that flickers), never from a loop. A screen at rest is actually at rest, which is why the site is gentle on a phone battery, and it is checked by a tool before every release.

### 6.4 The usability problem, measured before it was solved

By the 23rd of August I could see the site was hard for anyone who had not grown up with Windows. Before anything was proposed, the friction was measured: dialog buttons of **82 by 23 pixels** with text at **11 pixels**, **seven gestures** before a first-time visitor saw a first picture, and fifteen menu entries, several of them duplicates or leading nowhere.

Six "easier" redesign directions were then prototyped side by side, including a step-by-step assistant. I rejected all six. They solved the friction by removing the identity, and the identity was the reason anyone would remember the site. Instead the existing design was made larger and simpler: the taskbar from 40 to 48 pixels, icons from 32 to 40 (redrawn at that size, not scaled), text from 11 to 13, dialog buttons from 82 by 23 to 96 by 28, fifteen menu entries down to seven, and a guided tour that pointed at the real objects with a halo instead of explaining them in a box. The first pass of enlargement had forgotten the buttons themselves; the measurement is what showed it.

<img src="../media/design/xp-new-pack.jpg" width="820" alt="The New pack window over the desert desktop: Six pictures from one prompt, Standard, Stable Diffusion 1.5, 2022, a note that this one arrives in seconds, a line to type in, an idea suggestion, and the tour bubble One line is enough, this one is already typed, yours can be anything.">

<sub>The New pack window after the simplification: one line to type, one suggestion, one button, and the tour saying "one line is enough".</sub>

**When something is hard to use, fix the friction and keep the identity.** A redesign that makes a product easier by making it generic has solved the wrong problem.

## 7. Why the desktop had to go

On the 17th of September I announced that the site needed a visual overhaul before it could be promoted. Three and a half weeks later it was replaced entirely. Looking back with the laundromat in front of me, the reasons are clearer than they were at the time, and none of them is "it looked bad". The XP site looked good. It was the wrong shape for the problem.

- **The metaphor required prior knowledge.** A desktop only feels familiar if you used one in the 2000s. For a large share of potential visitors (younger people, people who grew up on phones) the knowing wink became a puzzle. A metaphor that has to be learned is not doing its job.
- **Everything was a window.** Packs, collection, community, settings: each opened a window, and windows had to be moved, stacked and closed. On a phone, where most visitors are, the first test showed windows taking the whole screen and ceremonies stacking on top of each other when someone tapped quickly.
- **There was nowhere for the eye to rest.** A desktop is many things at once by design. During a wait, exactly when attention should settle on one thing, the icons, the taskbar and the windows all competed for it.
- **The ritual was beautiful and disconnected.** Knocking on a folder had no relationship to what was actually happening, a volunteer's graphics card painting your picture. The ceremony was layered on top of the wait instead of being a picture of it.
- **Fidelity limited the ergonomics.** XP's real dimensions mean small targets and small text. Making everything bigger helped, but every step away from the original weakened the illusion that made it work.
- **The aesthetic was borrowed.** Retro operating systems are a recognisable style. Fidelity is impressive; it is not distinctive.

What I kept from it, deliberately, was the list of things it got right: a ritual makes the wait worth having; one familiar object doing one impossible thing beats an unfamiliar object; the real artefact beats the drawn one; and measured friction is fixed without sacrificing identity.

## 8. Version three: the laundromat

*From 11 October*

The instruction I gave myself on the 11th of October was short: keep everything that works, change the whole skin. Only the name and the six-fingered hand survived. The idea was a retro laundromat: you write a sentence, it goes into a washing machine, and the pictures come out.

### 8.1 Why a laundromat answers the problem

Measured against Maister's rules and against the failures of the desktop, the laundromat is unusually well fitted:

- **It is a place built for waiting.** Nobody expects a washing machine to be instant. The wait is the expected state, not a malfunction.
- **The progress is visible.** A drum turning is the oldest progress bar there is, and it has a cycle (soak, wash, rinse, spin) that maps onto the phases of a real generation.
- **Everyone already knows how it works.** Coin, machine, door. No prior knowledge of any software is needed, in any country.
- **The metaphor is about transformation.** You put something in, you watch it go round, you get it back changed. That is a fair description of what these models do to a sentence.
- **One wall, seen from the front, is one focus.** The decision that made the design possible came that afternoon: a single wall of machines facing you, like a stage. The eye always knows where to look.

### 8.2 The room is a photograph, and the instructions are on its wall

Four master photographs of the room were generated. I chose the fourth, the one where the machines were less dirty: lived-in enough to feel real, not so grubby that you would not put your clothes in. Then three retouches. The neon would read "sixfingers". The cork board would go, leaving a pale trace and two nail holes. And the yellow sign on the wall would read INSTRUCTIONS:

> 1. WRITE YOUR PROMPT
> 2. CHOOSE A MACHINE
> 3. WAIT FOR THE SPIN
> 4. HOLD THE DOOR TO OPEN
>
> NOT RESPONSIBLE FOR EXTRA FINGERS

That sign is the onboarding. The four steps of the product are written in the world, on an object that belongs in a laundromat, where a visitor reads them without feeling instructed. The real brand names the generator had painted on the machines were removed; the sticky notes were made legible and given small stories ("NO DYES", "KICK IF STUCK", "DOOR STICKS", and one on the anime machine saying it is the regulars' favourite).

<table>
<tr>
<td width="36%"><img src="../media/design/20-laundromat-four-candidates.jpg" alt="Four generated laundromat scenes stacked vertically, each a single wall of coloured washing machines."></td>
<td width="64%"><img src="../media/room-day.jpg" alt="The final laundromat by day: seven coloured machines with their names engraved, the yellow INSTRUCTIONS sign, the pink sixfingers neon."></td>
</tr>
<tr>
<td><sub>The four candidates. I chose the bottom one.</sub></td>
<td><sub>The room as it is served today, by day.</sub></td>
</tr>
</table>

The photograph is then cut into layers so it can move: the wall with the machines removed (showing the pipes they hid), each drum without its door, each door on its own hinge, and an out-of-order version of every machine, each with its own handwritten sign. At rest, a machine is exactly the background, pixel for pixel. The room exists at three times of day, following the visitor's own clock. How that photograph is drawn on a phone without breaking is its own article: [Rendering the laundromat on phones](grey-squares.md).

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

### 8.3 The first pass, and why most of it went the same day

<table>
<tr>
<td width="50%"><img src="../media/design/23-laundromat-first-pass-box.jpg" alt="The first pass of the laundromat: the room with a cream rounded text box laid over the floor, reading write a phrase."></td>
<td width="50%"><img src="../media/design/24-laundromat-instant-photos.jpg" alt="Six blank instant photos lying on the tiled floor in front of the machines, with the words tap a photo to develop it."></td>
</tr>
<tr>
<td><sub>A cream text box floating on the tiles: competent, generic, from neither world.</sub></td>
<td><sub>Instant photos to develop: charming, and a second wait after the first.</sub></td>
</tr>
</table>

The first pass had a cream rounded box to type in, instant photos that fell on the floor and developed slowly when tapped, a clothesline to hang them on, and the reflection of car headlights sweeping across the room. Before giving my own feedback that evening, I asked for a critical review of the pass. It said the site gave nothing back after a wash, that the show happened in miniature, and that four machines out of seven could not be reached on a phone. My own list matched it almost entirely.

Each rejected element failed for a reason worth naming. **The cream box** belonged to no world: it was not part of the photograph and not made of the interface's pixels, so it looked like a default. **The developing photos** added a second wait after the first, delaying the very moment the whole wait was for. **The clothesline and the headlights** were charming and were not in the photograph; drawn objects next to a real photograph read as fake instantly. The rule that came out of this, a strict separation between the photograph and the pixel interface, is its own article: [Visual system: a photographic scene under a whole-pixel interface](two-worlds.md).

### 8.4 Arriving: a threshold in the dark

<img src="../media/design/laundromat-arrival.jpg" width="820" alt="The laundromat in near darkness, the machines barely visible, with the words click to come in at the bottom.">

The site opens in the dark: "click to come in". On the click, the fluorescent tubes come on with a stutter, the room's sound rises, and a shop bell rings over the door. It is a threshold: you enter somewhere. It also hides a real technical cost, because the large photograph has time to load behind the dark. And it respects people who come back: if you visited in the last hour, the arrival is skipped.

### 8.5 Writing without a box

The prompt line has no box. A pink chevron and your letters, written on the tiles of the floor. When the line is empty, grey ideas type themselves one after another, and the Tab key takes the one on screen. There were 1,572 ideas at launch, now about 3,000, from the classics of AI image making to absurd little scenes, all passed through the [word filter](../tools/WORD-GUARD.md).

This answers the blank-page problem, the hardest moment for any generator: an empty field and no idea what to type. The ideas show what is possible and what tone the site has, without a single line of instruction. They stop after two minutes without a gesture, because a page that keeps moving when nobody is there is burning someone's battery.

### 8.6 The machine panel, in five versions

Clicking a machine does not start anything. The camera walks up to it and a panel opens beside it; Escape steps back. Choosing is confirmed and reversible, because a coin is at stake.

The panel is the most iterated object in the laundromat. It started as a ticket showing the visitor's position in the Horde's global queue, "position 147 in the line". That number was real and misleading: it counted every request for every model, and it was removed.

<table>
<tr>
<td width="40%"><img src="../media/design/25-laundromat-ticket-position.jpg" alt="An early wash ticket in pixel style for the Standard machine: in line, position 147 in the line, 7 machines in the world can take it, a stop button."></td>
<td width="60%"><img src="../media/design/laundromat-panel-live.jpg" alt="The current machine panel for High Gloss beside its machine: Dreamshaper 2023, a short description, three measured numbers (wait 2:00, 3 ahead, 3 helpers) and a Generate button with a coin, with the neighbouring machines and arrows on either side."></td>
</tr>
<tr>
<td><sub>11 October: a ticket with the global queue position. True, and the wrong story.</sub></td>
<td><sub>Today, live: the same skeleton before and during a wash.</sub></td>
</tr>
</table>

The final version follows rules that each came from a specific problem:

- **One skeleton, two states.** Title; one line (the model, or the current step during a wash); the middle (the description, cut at the last full line with a "more" to unfold it, or during a wash the sentence and the six squares); three numbers in boxes; the button at the bottom. The numbers sit in exactly the same place before and during a wash, so the eye never searches for them twice.
- **No intermediate state.** Stop and Step back are there from the moment the coin drops.
- **The panel takes the colour of its machine** and covers exactly the neighbouring machine, so it reads as belonging to the one you chose.
- **"Wash" became "Generate".** This is the one place where the metaphor deliberately gives way. The world can be a laundromat; the button that spends your coin must say exactly what it does. In the same pass, "painting" became "generating" everywhere. **Metaphor in the scenery, plain language on the controls.**
- **The three numbers are all measured**: how long a wash would take now, how many requests are ahead, how many volunteers are running the model. Never a guess shown as a fact.

### 8.7 Coins: a quota made physical

<img src="../media/design/laundromat-coins.png" width="560" align="right" alt="The Coins window: six gold pixel coins, 6 coins ready, 1 coin a wash, plus 1 every 60 minutes, jams refunded, and a section Wash without coins explaining how to use a free Horde key in three steps.">

A free site on volunteers' machines needs a limit, and the honest form of a limit is a quota. The design question was how to make a quota feel fair instead of stingy.

The answer was coins. You arrive with six, the same number as the pictures in a wash. One wash costs one coin. One coin comes back every hour; it was every six hours at first, which felt punitive. A wash that fails, or that you stop, gives its coin back ("jams refunded"). If you bring your own free Horde key, washing costs nothing, and the window explains how in three steps. The coins are gold, the heart for loved pictures is red, and yellow is used nowhere else, so gold always means "coin".

Then the coin was made physical, because an abstract counter going from 6 to 5 feels like a deduction and a coin you drop into a slot feels like a choice. The coin grows as it travels, spins in the air, lands on its edge against the machine's real coin slot (measured for each of the seven machines in the photograph), knocks, bounces back, and slides in. The red display blinks and the machine gives a small jolt.

Coins are never a currency to buy more of. Nothing is for sale. The window next to it, "Keep it running", says so in its first line: the site is free, with no ads and nothing to sell, one person makes it, and if you would like to help it keep running, you can leave a tip or lend a graphics card to the volunteers.

<br clear="right">

### 8.8 Windows in whole pixels

Every window of the laundromat follows the same grammar, and each piece of it was fought for:

- **One pixel unit** for the whole interface, computed once from the screen, so no element has finer or coarser pixels than its neighbour. On a phone it is counted in real device pixels.
- **Three kinds of frame**: a window (rounded in steps of pixels, never a smooth curve), a button (in relief), and a hollow (a pressed-in area). Nothing else.
- **Everything centred, one big thing per window, few words**, and never "a title on the left and text on the right", which was the layout of every first draft and reads as a settings page.
- **Pink for titles, warm grey for text, everywhere**, from the 13th of October, so that every window reads the same way.
- **Controls that answer the hand**: buttons that lift and press, icons that hop, toggles that slide with a small bounce, a close cross that pivots, and the cursor's index finger that pushes down on click. The close cross was made bigger and given its pivot, because it is the control people reach for most and it has to feel solid under the finger.
- **Capital letters only at the start of a sentence**, never on a visitor's own words.

<table>
<tr>
<td width="50%"><img src="../media/design/laundromat-how-it-works.png" alt="The How it works window: a laundromat for prompts, five square vignettes numbered Write, Pick, Pay, Wait, Hold, and the start of the list of the seven machines."></td>
<td width="50%"><img src="../media/design/laundromat-profile.png" alt="The Profile window: three counters (washes, pictures, favourite machine), Keep it everywhere with Google, GitHub and e-mail buttons, and settings with a sound toggle and a volume slider."></td>
</tr>
<tr>
<td><sub>How it works: five steps as five pictures, no paragraph.</sub></td>
<td><sub>The profile: three numbers, one optional sign-in, settings as toggles.</sub></td>
</tr>
<tr>
<td width="50%"><img src="../media/design/laundromat-collection-empty.png" alt="The empty Collection window: a search field, a heart filter, tabs Newest, Oldest, Machine, the words Nothing washed yet and a pink button Write a prompt."></td>
<td width="50%"><img src="../media/design/27-laundromat-icon-sheet.jpg" alt="A sheet of pixel icons drawn with a one-pixel line: coins, heart, sound, profile, arrows, download, share."></td>
</tr>
<tr>
<td><sub>An empty state that points to the one thing to do next.</sub></td>
<td><sub>The icons: one line weight, one grid, the same family as the typeface.</sub></td>
</tr>
</table>

### 8.9 Motion: weight, water, and one thing that shakes

The motion went through more rounds than anything else, mostly because it is impossible to judge in a still image, and the first test browser froze animations when hidden, so early versions were literally never seen moving. A recording tool was built so every change could be watched. What came out:

- **The words are sucked in one by one**, each letter aiming for its own point in the drum and clipped by the lip of the door as it passes.
- **The drum is a small physics simulation** at the scale of a real 50 cm drum: gravity, a wall that drags the letters by friction, three paddles, letters that collide and stack. **The water was kept** after I saw it: under water a letter weighs four times less, the current carries it, small eddies lift it off the bottom.
- **Only the machine shakes, never the room**, and less shaking, more rotation. A whole screen that shakes is a gimmick; a machine that wobbles because its load is off-centre is physics.
- **The end is a glow inside the porthole**, like a chest about to be opened in a video game, replacing the rays and sparks of the first versions. It says "ready" without a word.
- **Holding the door** builds pressure in four steps: the machine trembles, the door bulges, a gauge fills on the red display, the edges of the screen darken, the metal groans, and the phone vibrates. Then the door slams open on its spring, without tearing off, steam escapes, and the pictures arrive like the front page of a newspaper spinning into view in an old film: four turns at constant speed, growing, and a hard stop.

You can watch all of it in the [video at the top of the project page](../README.md).

### 8.10 The phone, from "terribly bad" to the main target

My verdict on the first phone version was blunt: everything too big, the keyboard opening at every tap, no way to move between machines. The rebuild changed the framing rather than shrinking the desktop: the pixel unit counted in real screen pixels, the machine at 80 percent of the width with its neighbours peeking in at the sides, the panel as a drawer on the floor, a swipe to the next machine, the prompt above the keyboard, and the field no longer grabbing focus (and opening the keyboard) on its own. Most visitors are on a phone, so the phone is now designed first and checked in Safari's own engine before every release. The tutorial darkens the whole room except the one thing to touch, with two lines of text and no frame, and offers the first wash for free so a first visitor sees the whole cycle in seconds; it was measured at 36 seconds from start to finish.

### 8.11 Names, a seam, a radio and a display

<table>
<tr>
<td width="50%"><img src="../media/design/33-laundromat-plates-reengraved.jpg" alt="The name plates of two machines at several times of day, re-engraved to read BRUSHWORK and SKETCH."></td>
<td width="50%"><img src="../media/design/28-laundromat-plate-seam.jpg" alt="A magnified strip of the machine plates showing a small vertical step where two versions of the image were joined."></td>
</tr>
<tr>
<td><sub>Plates re-engraved so the names say what the machines do.</sub></td>
<td><sub>A three-pixel seam under the plates: once you see it, you cannot stop seeing it.</sub></td>
</tr>
<tr>
<td width="50%"><img src="../media/design/35-laundromat-ten-radios.jpg" alt="A sheet of ten different real radios inserted into the photograph of the laundromat floor."></td>
<td width="50%"><img src="../media/design/32-laundromat-led-displays.jpg" alt="Five red seven-segment displays showing waits: 10 minutes, 4 minutes, 0:40, 12 minutes and 1:10."></td>
</tr>
<tr>
<td><sub>Ten radios tried in place on the floor; the boombox won.</sub></td>
<td><sub>The displays: only measured numbers, the fastest machine in green.</sub></td>
</tr>
</table>

- **The engraved names** were playful at first (Cold Snap, Inkwell, Merge of Merges) and told a visitor nothing. They were re-engraved in the photograph, at every time of day, to say what the machines do: BRUSHWORK, SKETCH, CINEMATIC. SKETCHBOOK was tried first and collided with a sock lying on top of the machine.
- **A seam of three to four pixels** under the plates, from names pasted back from a slightly shifted version of the image. "When you see it, you can't stop seeing it." Two corrections only moved it; it was fixed by rebuilding the strip from the original sources.
- **The radio** began as a pixel drawing; then ten real radios were placed into the photograph of the floor to choose from. The boombox won because it looks the most like a radio and stands out against the tiles. Then it seemed to float, so it was set down with a redrawn shadow and reflection. It plays six real stations and connects to nothing until you turn it on.
- **The red seven-segment display** on each machine went through four meanings: the number of volunteers, then a measured time in minutes and seconds, then the estimated wait, with the fastest machine lit in green. When nothing reliable is available, it spins its dashes rather than show a guess. How the estimate is built is in [Estimating wait time over a volunteer GPU queue](wait-time.md).
- **The collection icon** went through fourteen proposals (a basket, a pile of laundry, a clothesline, polaroids, a sock) before I asked for it to start from the porthole of a machine: the one shape that already means "where your pictures come from".

## 9. The two interfaces side by side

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

The climax barely changed in spirit: a physical gesture, held until something gives way. Everything around it moved closer to the actual thing happening. That, more than any visual choice, is the difference between the two.

## 10. The constants, and what I would carry elsewhere

Reading all of my feedback across both eras, the same few judgments come back every time, and they are the closest thing I have to a design method:

- **One big thing.** Few words, no button that is useless or repeated, no frame around everything.
- **Counter-current.** A sober, realistic setting with an exaggerated ritual inside it. The contrast is what makes each half work.
- **Coherence.** One pixel grain, one typeface, one palette, and on the desktop, one atom (the folder) inside every icon. The moment one of them is relaxed, the whole thing starts to look like a template with a theme on top.
- **The real over the drawn.** My own cursor, my own desert photograph, a real laundromat, real radios, real recorded sounds.
- **Sensation.** Sound, vibration, the weight of objects: the coin, the door, the letters.
- **Judged by comparison, in motion, on the device.** A hundred and twelve icons side by side at their real sizes, four openings played one after the other, and nothing approved from a still image or without having been played on a phone.

And three lessons that are not about this site at all:

1. **Find the real problem before designing the screen.** For SIXFINGERS it was never "an image generator"; it was "a wait people enjoy". Once the problem was named, the laundromat was almost obvious, and a washing machine had already been on the table, as an icon, six weeks earlier.
2. **Metaphors are for the world, not for the controls.** Let the scenery carry the story and let every button say exactly what it does.
3. **Fix friction without spending identity.** Measure what blocks people, solve exactly that, and refuse the redesign that makes something easier by making it forgettable.

---

*Related: [Removed features and why](what-i-took-out.md) · [Visual system: a photographic scene under a whole-pixel interface](two-worlds.md) · [Rendering the laundromat on phones](grey-squares.md) · [all articles](README.md)*

*Reference: David H. Maister, "The Psychology of Waiting Lines", in* The Service Encounter, *Lexington Books, 1985.*
