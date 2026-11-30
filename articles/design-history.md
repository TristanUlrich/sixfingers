# Design history: from a Windows XP desktop to a laundromat

*How the interface of SIXFINGERS was designed between August and October 2026, what each decision was answering, and what it cost to make it run on a phone.*

The engine of [SIXFINGERS](https://sixfingers.art) was settled on its first night: a static site that sends a sentence to the [AI Horde](https://aihorde.net), a network of volunteers who lend their graphics cards, and gets pictures back for free. Almost nothing about that engine changed afterwards. What changed, twice in two months, was everything a visitor sees and touches, and each change was a better answer to the question that turned out to be the real design problem of the project: how do you make people enjoy waiting for something they cannot speed up?

This article starts with the interface that exists today, a laundromat, because that is where the design thinking went furthest: the room, the machine panel, the coins, the motion, and the performance work that made all of it possible on a phone. It then goes back to the Windows XP desktop that came before, and keeps from that period what it actually taught. Most of the images are the real files and the real code of the time, rendered again from the project's history, and the animations were filmed on the live site.

**Contents**

1. [Designing for a wait](#1-designing-for-a-wait)
2. [Why a laundromat](#2-why-a-laundromat)
3. [A room built from one photograph](#3-a-room-built-from-one-photograph)
4. [A prompt line without a box](#4-a-prompt-line-without-a-box)
5. [The machine panel](#5-the-machine-panel)
6. [Coins as a fair quota](#6-coins-as-a-fair-quota)
7. [Motion with weight](#7-motion-with-weight)
8. [Sound](#8-sound)
9. [Making the animation affordable on a phone](#9-making-the-animation-affordable-on-a-phone)
10. [The pixel interface and the phone](#10-the-pixel-interface-and-the-phone)
11. [Small problems that took the longest](#11-small-problems-that-took-the-longest)
12. [Before the laundromat: the Windows XP desktop](#12-before-the-laundromat-the-windows-xp-desktop)
13. [Why the desktop was replaced](#13-why-the-desktop-was-replaced)
14. [What carries over](#14-what-carries-over)

---

## 1. Designing for a wait

A free picture on volunteer machines takes anywhere from forty seconds to several minutes, depending on who happens to be online. That wait cannot be engineered away, so it had to become part of the experience rather than something to apologise for. The most useful framework I found for thinking about it predates image models by forty years: David Maister's paper *The Psychology of Waiting Lines* (1985), written about banks and restaurants. Its main observations transfer almost word for word to a website. Occupied time feels shorter than unoccupied time; an uncertain or unexplained wait feels longer than a known one; anxiety stretches every minute; and people will wait longer for something they value.

Read as a brief, that gives four requirements, and every version of SIXFINGERS is an attempt at all four: give the wait something to watch, put an honest number on it, never let the visitor wonder whether anything is happening, and make the moment the pictures arrive feel worth the time. The first version, a dark terminal page with a dial that compared models year by year, met none of them; it was a tool for looking, and its wait was a spinner. The second, a Windows XP desktop, met the first and the last with a lot of charm and struggled with the rest. The third is the laundromat.

## 2. Why a laundromat

On the 11th of October I decided to keep everything that worked and change the entire skin. The idea was a retro laundromat: you write a sentence, it goes into a washing machine, and the pictures come out of the door. Measured against Maister's requirements, it fits unusually well, and that fit is the reason the design held together where the desktop had not.

A laundromat is a place built for waiting, so nobody expects a washing machine to be instant and the wait reads as the normal state rather than a malfunction. Its progress is visible, since a turning drum is the oldest progress bar there is, and its cycle of soaking, washing, rinsing and spinning maps naturally onto the phases of a real generation. Everyone already knows how to use one, in any country and at any age, without having learned a piece of software first. And the metaphor is about transformation: you put something in, watch it go round, and get it back changed, which is a fair description of what an image model does to a sentence.

The constraint that made the design possible came the same afternoon: a single wall of machines, seen from the front, like a stage. The eye always knows where to look, which is exactly what a wait needs.

## 3. A room built from one photograph

The room is one photograph, generated and then retouched area by area. Four master scenes were generated first, and I chose the fourth: the machines in it were lived-in enough to feel real without being so grubby that you would hesitate to put your clothes in them. Three retouches then turned a generic laundromat into this one. The neon was changed to read "sixfingers", a cork board was removed (leaving a pale trace and two nail holes), and the yellow sign on the wall was rewritten:

> 1. WRITE YOUR PROMPT
> 2. CHOOSE A MACHINE
> 3. WAIT FOR THE SPIN
> 4. HOLD THE DOOR TO OPEN
>
> NOT RESPONSIBLE FOR EXTRA FINGERS

That sign is the onboarding. The four steps of the product are written into the world, on an object that belongs in a laundromat, where a visitor reads them without feeling instructed. The brand names the generator had painted on the machines were removed, and the sticky notes were made legible and given small stories of their own ("NO DYES", "KICK IF STUCK", "DOOR STICKS", and a note on the anime machine saying it is the regulars' favourite).

<table>
<tr>
<td width="36%"><img src="../media/design/20-laundromat-four-candidates.jpg" alt="Four generated laundromat scenes stacked vertically, each a single wall of coloured washing machines."></td>
<td width="64%"><img src="../media/room-day.jpg" alt="The final laundromat by day: seven coloured machines with their names engraved, the yellow INSTRUCTIONS sign, the pink sixfingers neon."></td>
</tr>
<tr>
<td><sub>The four candidate scenes; the bottom one was kept.</sub></td>
<td><sub>The room as it is served today, by day.</sub></td>
</tr>
</table>

A photograph cannot move, so this one was cut into layers that let it pretend to: the wall with every machine removed, which reveals the pipes they were hiding; each drum without its door; each door on its own hinge; and an out-of-order version of every machine, each with its own handwritten sign. At rest a machine is exactly the background, pixel for pixel, and its layers are composited back only while it shakes, opens or washes. The same work was repeated for day, sunset and night, which follow the visitor's own clock.

<table>
<tr>
<td width="50%"><img src="../media/design/21-laundromat-layer-wall.jpg" alt="The tiled wall of the laundromat with every machine removed, showing the pipes and hoses behind them."></td>
<td width="50%"><img src="../media/design/22-laundromat-layer-broken.jpg" alt="The row of machines in their out-of-order versions, each with a different handwritten sign."></td>
</tr>
<tr>
<td><sub>The wall behind the machines, revealed whenever one of them shakes.</sub></td>
<td><sub>Every machine has its own way of being out of order.</sub></td>
</tr>
</table>

<table>
<tr>
<td width="50%"><img src="../media/room-sunset.jpg" alt="The laundromat at sunset, warm orange light across the floor and the machines."></td>
<td width="50%"><img src="../media/room-night.jpg" alt="The laundromat at night, blue and dim, the pink neon doing most of the work."></td>
</tr>
<tr>
<td><sub>Sunset: the same photograph, relit, every layer redone to match.</sub></td>
<td><sub>Night: the neon carries the room, and the out-of-order signs are relit too.</sub></td>
</tr>
</table>

The first evening also produced a few ideas that did not survive the night, and they were useful precisely because they defined the rule that everything else follows. A cream text box for typing, instant photos that developed slowly on the floor, a clothesline to hang them on and the reflection of passing headlights were all charming, but none of them belonged either to the photograph or to the pixel interface drawn on top of it, and a drawn object next to a real photograph reads as fake immediately. From then on the room and the interface were kept strictly apart, which is described in [Visual system: a photographic scene under a whole-pixel interface](two-worlds.md). The developing photos had a second problem worth naming: they added a wait after the wait, delaying the very moment the whole experience exists for.

## 4. A prompt line without a box

The most intimidating moment in any generator is the empty field: a blinking cursor and no idea what to type. SIXFINGERS has no text box at all. The prompt is written directly on the tiles of the floor, after a pink chevron, in the same pixel typeface as the rest of the interface. When the line is empty, ideas type themselves in grey, one after another, as if someone were thinking out loud, and the Tab key takes the one on screen.

<img src="../media/design/prompt-ideas.gif" width="900" alt="The bottom of the laundromat at sunset: on the floor, after a pink chevron, grey ideas type themselves letter by letter, are erased and replaced by the next one.">

<sub>Filmed on the live site: ideas typing themselves on the floor while the line is empty.</sub>

There were 1,572 ideas at launch and there are about 3,000 now, sorted into families (animals, food, cinema, games, places, art history, and the classics of AI image making such as "Will Smith eating spaghetti" or "an avocado armchair"), some written for one machine in particular, and all passed through the [word filter](../tools/WORD-GUARD.md) before shipping. They solve the blank page without a single line of instruction: a newcomer sees what is possible and what tone the site has before typing anything. They also stop after two minutes without a gesture, because a page that keeps animating when nobody is looking is spending someone's battery for nothing.

## 5. The machine panel

Clicking a machine does not start anything. The camera walks up to it and a panel opens beside it, and Escape steps back again, so that choosing is a deliberate, reversible act before any coin is spent. The panel is the most iterated object in the laundromat, and the version on the right below is its fifth.

<table>
<tr>
<td width="40%"><img src="../media/design/25-laundromat-ticket-position.jpg" alt="An early wash ticket in pixel style for the Standard machine: in line, position 147 in the line, 7 machines in the world can take it, a stop button."></td>
<td width="60%"><img src="../media/design/laundromat-panel-live.jpg" alt="The current machine panel for High Gloss beside its machine: Dreamshaper 2023, a short description, three measured numbers (wait 2:00, 3 ahead, 3 helpers) and a Generate button with a coin."></td>
</tr>
<tr>
<td><sub>11 October: a ticket showing the position in the Horde's global queue.</sub></td>
<td><sub>Today: one structure for before and during a wash, with three measured numbers.</sub></td>
</tr>
</table>

The first version was a ticket that showed the visitor's position in the Horde's global queue, "position 147 in the line". The number was real, and it told the wrong story, because the global queue counts every request for every model, most of which have nothing to do with the machine you chose. It was replaced by the queue for that machine's model alone.

The final panel follows a handful of rules, each of which came from a specific problem. It has a single structure for both states: a title, one line that shows the model before a wash and the current step during it, a middle area that holds the description (cut at the last full line, with a "more" to unfold it) or, during a wash, the sentence and six squares that fill as the pictures arrive, then three numbers in boxes and the button at the bottom. Because the numbers sit in exactly the same place before and during a wash, the eye never has to look for them twice, and because there is no intermediate state, Stop and Step back are available from the moment the coin drops. The panel takes the colour of its machine and covers exactly the neighbouring machine, so it visibly belongs to the one you chose. The three numbers are all measured: how long a wash would take now, how many requests are ahead, and how many volunteers are running the model. How the first of them is estimated is the subject of [Estimating wait time over a volunteer GPU queue](wait-time.md).

<img src="../media/design/squares-filling.gif" width="460" align="right" alt="The High Gloss panel during a wash, sped up: the status changes from Your turn to generating to Last picture to Spinning, the six squares fill one by one with small pixelated previews of the real pictures, and the countdown falls from 0:59 to 0:04.">

During a wash, the six squares are where the wait becomes legible. Each picture is requested separately, so the squares fill one by one as volunteers actually finish them, each showing a tiny 8 by 8 pixel preview of the real picture: dark while waiting, flickering in the machine's colour while being painted, filled when done. The status line moves from "Your turn" to "generating" to "Last picture" to "Spinning", and the countdown only ever goes down. The clip on the right is a real wash, sped up about eleven times.

This is Maister's anxiety rule applied literally. At no point does the visitor have to wonder whether anything is happening, because every change on the panel corresponds to something that really happened on a volunteer's computer.

<br clear="right">

One decision on this panel captures a principle I now apply everywhere. The button was first labelled "Wash", which suited the world, and it was changed to "Generate". The scenery can be a laundromat, but the control that spends your coin has to say exactly what it does; in the same pass, "painting" became "generating" throughout the site. Metaphor belongs to the world, and plain language belongs to the controls.

## 6. Coins as a fair quota

A free site running on volunteers' machines needs a limit, and the honest form of a limit is a quota. The design problem was making that quota feel fair rather than stingy. The answer was coins, and each of their rules was chosen with that feeling in mind: you arrive with six, the same number as the pictures in a wash; one wash costs one coin; one coin comes back every hour (it was every six hours at first, which felt punitive); and a wash that fails, or that you stop, gives its coin back. Bringing your own free Horde key removes the cost entirely, and the coin window explains how in three steps. The coins are gold, the heart for loved pictures is red, and yellow is used nowhere else in the interface, so gold always means "coin".

<img src="../media/design/coin-drop.gif" width="640" alt="A coin leaves the counter at the top of the screen, spins through the air into the slot of the High Gloss machine; the door swings open and the letters of the prompt a cat wearing a tiny hat are pulled into the drum one by one while the panel switches to Coin in.">

<sub>Filmed on the live site: the coin travels to the machine's real slot, the door opens and the words are pulled in.</sub>

The coin was then made physical, because an abstract counter going from six to five feels like a deduction, whereas a coin you watch drop into a slot feels like a choice. It leaves the counter at the top of the screen, grows and spins as it travels, lands on its edge against the machine's coin slot (whose position was measured for each of the seven machines in the photograph), knocks, bounces back and slides in, while the red display blinks and the machine gives a small jolt. None of this is for sale. The window beside the coins says so in its first line: the site is free, with no ads and nothing to sell, and if you want to help it keep running you can leave a tip or lend a graphics card to the volunteers.

## 7. Motion with weight

Motion went through more rounds than anything else, partly because it cannot be judged from a still image, and partly because the first test browser froze animations whenever it was hidden, so the earliest versions were literally never seen moving. A recording tool was built so that every change could be watched at full speed, and the result is a set of movements that all obey the same idea: objects in the room move like real objects, with weight, and the pixel interface moves in clean steps.

The words of the prompt are pulled into the drum one by one, each letter aiming for its own point inside and clipped by the lip of the door as it passes. The drum itself is a small physics simulation at the scale of a real 50 cm drum, with gravity, a wall that drags the letters by friction, three paddles, and letters that collide and stack. The water was a later addition that I kept as soon as I saw it: under water a letter weighs four times less, the current carries it, and small eddies lift it off the bottom. Only the machine ever shakes, never the room, and with less shaking and more rotation than in the first versions, because a screen that shakes is a gimmick whereas a machine that wobbles because its load is off-centre is simply physics.

<table>
<tr>
<td width="33%"><img src="../media/design/drum-water.gif" alt="The High Gloss porthole: pixel letters float in a layer of water at the bottom of the drum, then a burst of spin lifts them up the wall."></td>
<td width="33%"><img src="../media/design/drum-sketch.gif" alt="The pink Sketch porthole: the letters tumble and roll over each other as the drum turns one way and then the other."></td>
<td width="33%"><img src="../media/design/drum-daydream.gif" alt="The green Daydream porthole: the water tilts with the rotation and carries the letters round before they fall back."></td>
</tr>
<tr>
<td><sub>High Gloss: floating, then a burst of spin.</sub></td>
<td><sub>Sketch: turning one way, then the other.</sub></td>
<td><sub>Daydream: the water tilting with the drum.</sub></td>
</tr>
</table>

<sub>Three machines filmed on the live site. Each wash draws its own programme of turns, rocking, pauses and short spins, so no two drums move alike.</sub>


The water is a few lines of physics applied to every letter on every step, and it is what makes the letters float and fall back instead of piling up against the wall. Here is the part that decides how a letter behaves under the surface (identifiers translated from French; the logic is as it runs):

```js
const g = 9.8 * (R / 0.25);              // gravity at the scale of a 50 cm drum, in pixels per second squared

const under = water.level > 0.03 && L.y > surfaceY + L.x * water.slope;
if (under) {
  L.vy += g * dt * 0.25;                 // under water a letter weighs four times less
  const d = Math.hypot(L.x, L.y) || 1, tx = -L.y / d, ty = L.x / d;
  const vt = L.vx * tx + L.vy * ty, current = spin * d * 0.4;
  L.vx += tx * (current - vt) * 1.6 * dt; // the drum's current carries it round
  L.vy += ty * (current - vt) * 1.6 * dt;
  const brake = 1 - Math.min(0.5, 2.4 * dt);
  L.vx *= brake; L.vy *= brake;          // the water slows it down
  L.vx += (Math.random() - 0.5) * R * 1.6 * dt;   // small eddies lift it off the pile
  L.vy += (Math.random() - 0.5) * R * 1.6 * dt;
} else {
  L.vy += g * dt;                        // in the air, full weight
}
```

The water level itself follows the cycle (higher while soaking and washing, lower while rinsing, gone during the spin) and tilts with the drum's rotation, so the surface moves the way water does.


The end of a wash is announced by a glow inside the porthole, like a chest about to be opened in a video game, which replaced the rays and sparks of the early versions and says "ready" without a word. Holding the door then builds pressure in four steps, with the machine trembling, the door bulging, a gauge filling on the red display, the edges of the screen darkening, the metal groaning and the phone vibrating, until the door slams open on its spring, steam escapes, and the pictures arrive like the front page of a newspaper spinning into view in an old film. The whole sequence is in the [video at the top of the project page](../README.md).

<img src="../media/design/door-hold.gif" width="600" alt="Holding the door of the glowing High Gloss machine at night: the porthole glows, the door bursts open and a painted picture of a cat in a tiny hat in front of a sunset flies out and settles in the middle of the screen.">

<sub>Filmed on the live site at night: the glow, the held door, and the first of the six pictures.</sub>

## 8. Sound

Sound is half of what makes the room feel like a room, and the same rule applied to it as to the picture: real recordings rather than synthesised imitations. The washing, the rinsing, the spin, the draining and filling, the door unlocking, the shop bell, and the ambience of the room itself, recorded in two real laundromats (a busier one for the day and a calmer one for the night), are public-domain recordings from Freesound, credited by name in the legal notice. A script cuts them, loops them without an audible click and levels them all to the same loudness, so that nothing jumps out when a machine starts. Only the small interface sounds, the clicks and coins, are synthesised, because they belong to the pixel layer rather than to the room.

Two constraints shaped how sound is loaded. Nothing plays, or even loads, before the visitor's first gesture, which browsers require anyway and which avoids greeting anyone with noise. And sounds are decoded one by one after that first gesture rather than all at once, because decoding every recording in one go was enough to freeze the first zoom onto a machine on a phone. The radio in the corner plays six real stations and connects to nothing until you switch it on, has its own volume, and falls silent with the rest of the site when you press M.

## 9. Making the animation affordable on a phone

Everything in the previous section has a cost, and on a mid-range phone that cost appeared as stutters, as grey or black rectangles where the room should have been, and as a site that got slower the longer it was used. Most visitors are on a phone, so the motion was only finished once it was cheap enough to run there, and getting it there was a sequence of measurements rather than guesses.

The firmest rule came from an early crash, when the XP version of the site restarted my laptop twice by animating constantly: nothing runs on every frame while the screen is at rest. Life in the room comes from spaced-out events, a car passing outside or a neon that flickers, never from a loop, and everything goes to sleep when the tab is hidden. That rule is checked by a tool before every release.

The rest came from measuring what the browser was actually doing during a wash, mostly at the size and density of a real Android phone:

| What was measured | Before | After | What changed |
|---|---|---|---|
| Graphics layers stacked during a wash | 8.1 screens | 3.3 screens | small status lights drawn above the doors instead of under them, so the doors and plates stop becoming layers of their own |
| GPU work during 8 seconds of washing | 4.8 s | 1.3 s | glows, the neon tube and halos exist only while their effect runs; no filters on cards, pages or flying pictures |
| Compute time with three machines washing | 33 % | 22 % | a machine out of frame stops simulating; a porthole under 140 points on screen runs at 30 frames per second with lighter physics |
| Time spent repainting while holding the door | 41 % | 13 % | the hold effect rebuilt to cost a third as much |
| Tile memory for the room at phone size | 136 MB at rest, 290 MB moving between machines | 71 MB and 137 MB | the photograph uploaded once as a WebGL texture instead of a page element the browser tiles |
| Layers in the collection window | 59 | 13 | icons drawn once into images instead of each being a live canvas |
| Zooming onto a machine | frozen for 0.6 to 1.6 s | smooth at 60 frames per second | the room drawn once at the largest scale instead of re-decoded at each zoom level |

Most of these changes are small decisions inside the animation loops. This is the loop that runs a drum, reduced to its decisions (identifiers translated):

```js
const frame = (t) => {
  const dt = Math.min(1 / 30, (t - last) / 1000); last = t;
  // seen from afar, a porthole under 140 points on screen: 30 fps and lighter physics, the eye sees no difference
  const far = porthole.radius * 2 * scene.scale < 140;
  skip = far ? !skip : false;
  if (!skip && !document.hidden && !fullPageOpen() && scene.inFrame(i)) {
    const steps = far ? 2 : Math.abs(spin) > 7 ? 8 : 4;  // more sub-steps when spinning fast, so the physics holds
    for (let s = 0; s < steps; s++) step((far ? Math.min(1 / 15, dt * 2) : dt) / steps);
    draw();
    if (mode === 'rest' && settledFor(0.5)) { alive = false; return; }   // nothing moves any more: the loop ends
  }
  raf = requestAnimationFrame(frame);
};
```

Every condition in that `if` is a measured saving: a hidden tab, a full-screen page covering the room and a machine outside the camera's frame all skip the work entirely, a distant porthole runs at half the rate, and once the letters have settled the loop does not idle, it stops. Inside `step`, the collisions between letters are resolved in five passes on a computer and three on a phone, a change made after an Android benchmark showed the collision passes taking half the time of a whole wash.

The memory problem was the hardest and the most instructive, because the symptom (grey squares on a phone) never appeared on a laptop and every correct-looking optimisation changed nothing until the construction of the room itself was changed. It has its own article: [Rendering the laundromat on phones](grey-squares.md).

## 10. The pixel interface and the phone

Everything that is not the photograph is drawn in whole pixels, and over five versions in two days it settled into a small grammar. There is one pixel unit for the whole interface, computed once from the screen and counted in real device pixels on a phone, so that no element has finer or coarser pixels than its neighbour. There are three kinds of frame and no others: a window, rounded in steps of pixels rather than with a smooth curve; a button in relief; and a hollow, pressed-in area. Windows are centred, show one main thing, use few words, and never fall back on the "title on the left, text on the right" layout that every first draft reached for and that reads as a settings page. Titles are pink and text is a warm grey in every window, and capital letters appear only at the start of a sentence, never on a visitor's own words.

The controls are built to answer the hand. Buttons lift and press, icons hop, toggles slide with a small bounce, the close cross was made bigger and pivots when pressed because it is the control people reach for most, and the cursor's index finger pushes down on every click. The icons are drawn with a one-pixel line, the same weight as the letters of the typeface, so that text and icons read as one family.

<table>
<tr>
<td width="50%"><img src="../media/design/laundromat-how-it-works.png" alt="The How it works window: a laundromat for prompts, five square vignettes numbered Write, Pick, Pay, Wait, Hold, and the start of the list of machines."></td>
<td width="50%"><img src="../media/design/27-laundromat-icon-sheet.jpg" alt="A sheet of pixel icons drawn with a one-pixel line: coins, heart, sound, profile, arrows, download, share."></td>
</tr>
<tr>
<td><sub>"How it works" explains the product in five pictures and no paragraph.</sub></td>
<td><sub>The icon set shares its line weight and grid with the typeface.</sub></td>
</tr>
</table>

The phone version is the one that matters most, and its first draft was bad: everything too big, the keyboard opening at every tap, no way to move between machines. The rebuild changed the framing rather than shrinking the desktop layout. The machine takes 80 percent of the width with its neighbours peeking in at the sides, the panel becomes a drawer on the floor, a swipe moves to the next machine, the prompt sits above the keyboard, and the text field no longer grabs focus on its own. The first visit is a guided wash that darkens the whole room except the one thing to touch, with two lines of text and no frame, and lets a newcomer see the whole cycle in about 36 seconds.

<table>
<tr>
<td width="56%"><img src="../media/design/laundromat-first-visit.jpg" alt="The first visit: the whole laundromat darkened except the orange Standard machine, with the words Pick this machine on the floor and a Skip link in the corner."></td>
<td width="22%"><img src="../media/phone-machine.jpg" alt="The High Gloss machine on a phone, framed at 80 percent of the width with its panel below."></td>
<td width="22%"><img src="../media/phone-washing.jpg" alt="The High Gloss machine washing on a phone, with the countdown in the panel."></td>
</tr>
<tr>
<td><sub>The first visit: one machine lit, one line of instruction, a way to skip.</sub></td>
<td colspan="2"><sub>On a phone: one machine, its panel as a drawer, a swipe to the next.</sub></td>
</tr>
</table>

## 11. Small problems that took the longest

Some of the most satisfying work in the room was on details that most visitors will never consciously notice.

<table>
<tr>
<td width="50%"><img src="../media/design/33-laundromat-plates-reengraved.jpg" alt="The name plates of two machines at several times of day, re-engraved to read BRUSHWORK and SKETCH."></td>
<td width="50%"><img src="../media/design/28-laundromat-plate-seam.jpg" alt="A magnified strip of the machine plates showing a small vertical step where two versions of the image were joined."></td>
</tr>
<tr>
<td><sub>Plates re-engraved in the photograph so the names describe the machines.</sub></td>
<td><sub>A seam of three to four pixels under the plates, magnified.</sub></td>
</tr>
<tr>
<td width="50%"><img src="../media/design/35-laundromat-ten-radios.jpg" alt="A sheet of ten different real radios inserted into the photograph of the laundromat floor."></td>
<td width="50%"><img src="../media/design/32-laundromat-led-displays.jpg" alt="Five red seven-segment displays showing waits: 10 minutes, 4 minutes, 0:40, 12 minutes and 1:10."></td>
</tr>
<tr>
<td><sub>Ten real radios tried in place on the floor.</sub></td>
<td><sub>The machines' displays, which only ever show measured numbers.</sub></td>
</tr>
</table>

The machines first had playful names engraved on their plates (Cold Snap, Inkwell, Merge of Merges) that told a visitor nothing about what they did. They were re-engraved in the photograph itself, at every time of day, to read BRUSHWORK, SKETCH and CINEMATIC, which meant retouching and relighting the image and renaming the files so that browsers would not keep showing the old plates from their cache for a week. SKETCHBOOK was tried first and collided with a sock lying on top of the machine.

A seam of three to four pixels ran under the plates, left by names pasted back from a slightly shifted version of the image. It was nearly invisible, and once you had seen it you could not stop seeing it. Two corrections in a row only moved the defect somewhere else, and it was finally fixed by rebuilding the whole strip from the original sources, which became a habit: when a fix needs a fix, go back to the source.

The radio began as a pixel drawing, which looked wrong in a photograph, so ten real radios were generated directly into the photograph of the floor and compared in place. The boombox won because it reads most immediately as a radio and stands out against the tiles, and when it then seemed to float, it was set down properly with a redrawn shadow and reflection. It plays six real stations and connects to nothing until you switch it on. The small red seven-segment display on each machine went through four meanings, from the number of volunteers to a measured time and finally to the estimated wait, with the fastest machine lit in green and dashes instead of a number whenever nothing reliable is available.

## 12. Before the laundromat: the Windows XP desktop

The laundromat replaced a very different interface. From the 16th of August until the 12th of October, SIXFINGERS was a faithful Windows XP desktop on which pictures arrived as sealed packs that you opened, borrowing the pack-opening ritual of digital card games. It was the right instinct, since a pack turns the wait into anticipation, which is the most valuable kind of occupied time, and it produced several of the ideas the laundromat still uses.

The mark of the project dates from that period. The site needed the Windows hand cursor, the small white glove that has meant "you can click here" for twenty-five years, with the joke of the extra finger. Redrawn versions never looked right, because a cursor is one of the most looked-at images in computing and every redrawing is measured against a shape everyone carries in memory. The answer was to stop redrawing and use my own cursor file exactly as it is, rendered at double size so the steps of its diagonal stay crisp, with an index finger that presses down on click. The extra finger moved into the name and the pictures, and the cursor is still the mark today.

### Fidelity as a design rule

<table>
<tr>
<td width="50%"><img src="../media/design/xp-desktop-tour.jpg" alt="The XP desktop on a desert photograph with three icons, New pack, My packs and Community, and a yellow tour bubble pointing at New pack: Start here, type a phrase, get six pictures."></td>
<td width="50%"><img src="../media/design/xp-start-menu.jpg" alt="The XP Start menu open over the desert desktop: the user tile with the cursor as avatar, New pack, recent packs, All my packs, and a right column with Liked pictures, Community, User Accounts, Display Properties, What is this site and Show me around."></td>
</tr>
<tr>
<td><sub>The desktop, with the guided tour pointing at the real object.</sub></td>
<td><sub>The Start menu, in XP's two columns.</sub></td>
</tr>
</table>

<sub>Both captured from the original code of 17 September, restored from the project's history and run again.</sub>

The rule that made the desktop work was strict: everything structural was exactly Windows XP, and only the palette was invented. Title bar heights, bevels, scrollbars and the two-column Start menu were taken from real measurements in the source of Wine (the open-source reimplementation of Windows) and from Microsoft's interface guidelines, while the colours came from a photograph of a desert. The reasoning was about how an illusion works. A half-faithful copy of a familiar interface reads as parody and keeps you at a distance, whereas a faithful one is accepted without thinking, and once it is accepted, every small departure from it, such as a coloured folder or a light leaking out of a file, reads as magic rather than as a bug. My packs was an Explorer window down to its address bar, `C:\Documents and Settings\Tristan\My Packs`, and the Recycle Bin in the corner accepted packs dragged into it.

### The folder ritual

The ritual is the part of the desktop I am proudest of. A pack was a Windows folder, the most ordinary object on the screen, made to do something it never does. You clicked it, it came to the middle of the screen, the room went dark, and a line appeared beneath it asking you to knock on it three times. With each knock it compressed a little, and on the third, light broke out of it and the picture formed inside the light.

<img src="../media/design/xp-ritual.gif" width="600" alt="The XP folder ritual: the folder rises from the desert desktop, the screen goes black, rings of light close in on the folder as it is knocked, it implodes into a supernova, and a painting of an astronaut on a horse forms in the light and settles above a row of six empty slots.">

<sub>The ritual, filmed on the original code restored from the project's history. The picture shown is a recent wash; the original demonstration pictures depicted a real person and are not reproduced here.</sub>

The copy carried as much of the ritual as the light did, written like stage directions, short and a little dry: *"It landed sealed. Something inside is brighter than the room."*, then *"Knock on the folder, three times"*, *"Click anywhere to keep it"*, *"Nothing happens until you touch it"*, *"That is one"*, *"Go on, knock"*. An unopened folder on the desktop leaked light through its opening and trembled now and then, as if something alive were inside, which answered the question of how to mark a folder as unopened without printing anything on it; a red badge and then a yellow sticker had been tried first and removed, because they were notes explaining the interface rather than the interface explaining itself. The light was painted once as an image rather than computed on every frame, each burst was drawn at random so no two openings looked alike, and when the explosion felt soft a 30-millisecond white flash was added at its very start, on the principle that an explosion is read by its attack rather than its length.

### A family of icons

The desktop had four icons that mattered, and at first they were all the same amber folder, which meant none of them said anything. Over two days, the 31st of August and the 1st of September, seven series of proposals were drawn, 112 icons in all, each judged at the three sizes it would really be seen at and on both the desktop's blue and a window's grey.

<img src="../media/design/icons-explored.png" width="900" alt="A board with four rows, New pack, My packs, Community and A machine, each showing four explored icons at real size and then the chosen icon enlarged: a red toaster, a safe closed and open, a globe with packs in orbit, and a beige screen with a lit folder.">

<sub>Four of the explorations for each icon, at their real size, and the icon that was kept. All are the original drawings, extracted from the project's history.</sub>

One decision turned four unrelated drawings into a family: every icon contains the real folder of the site, with its colour and material, drawn by the same code that draws it on the desktop. A toaster has a pack coming out of it, a safe holds packs on its shelves, a globe has packs in orbit, a screen shows a folder, and whatever the object is, it is visibly about packs.

New pack became a toaster because everyone knows its gesture: you put something in, you wait, and it pops out, which is exactly a wash. The detail that made it work was a lip of metal drawn over the bottom of the pack, without which the pack looks placed on the toaster rather than coming out of it. My packs became a safe drawn as one object with two states, the same body, feet and hinges with only the door moving: closed while the desktop is at rest, and drawn open, with four packs leaning on two shelves, while its window is open, the shelf passing in front of the lower packs and behind the upper ones so that they sit on it rather than float. Community became a globe with packs in orbit, the ring passing behind the planet and then in front of it, which is what makes it read as a ring rather than a halo. The icon for a machine was the hardest, since two models on the same shelf must be told apart at 32 pixels; it became a beige screen with the machine's folder lit on it, the case never changing colour so that only the folder distinguishes one machine from another.

One of the rejected proposals for that last icon is worth mentioning. On the 31st of August, a washing machine was drawn, from my own suggestion of a porthole, with a control panel, dials and a chrome door. It lost to the lit screen. Six weeks later, the whole site became one.

## 13. Why the desktop was replaced

On the 17th of September I decided the site needed a new visual direction before it could be promoted, and three and a half weeks later it was replaced. The desktop looked good; it was the wrong shape for the problem, for reasons that are clearer in hindsight than they were at the time. Its metaphor required prior knowledge, since a 2000s desktop only feels familiar to people who used one, and for younger visitors and people who grew up on phones the knowing wink became a puzzle. Every feature opened a window that had to be moved, stacked and closed, which on a phone meant windows taking the whole screen. During a wait, precisely when attention should settle on one thing, the icons, the taskbar and the windows competed for it. The ritual was beautiful but disconnected from what was actually happening, a volunteer's graphics card painting the picture, so it sat on top of the wait instead of showing it. And XP's real dimensions mean small targets and small text, so every step towards comfort weakened the illusion that made it work.

Before that decision, the friction had been measured once already. On the 23rd of August, dialog buttons of 82 by 23 pixels with 11-pixel text and seven gestures before a newcomer saw a first picture had led to six simplified redesigns, all of which I rejected because they removed the identity along with the friction. The existing design was enlarged instead, with the taskbar going from 40 to 48 pixels, icons from 32 to 40, text from 11 to 13 and fifteen menu entries down to seven. That decision, fix the friction and keep the identity, was the right one for the desktop, and the laundromat later applied it more completely by choosing a world that needs no prior knowledge at all.

| | Windows XP desktop | Laundromat |
|---|---|---|
| What you need to know first | how a 2000s desktop works | nothing beyond coin, machine and door |
| Where the eye goes during a wait | icons, taskbar and windows at once | one machine, turning |
| What the wait looks like | a copy dialog, with the ritual afterwards | the drum itself, in phases that follow the real generation |
| Onboarding | a guided tour with a halo | four steps written on a sign in the room, and a guided first wash |
| The climax | knocking on a folder until it explodes | holding a door until it bursts |
| On a phone | windows at full screen | designed first: one machine, a drawer, a swipe |

## 14. What carries over

Reading my own feedback across both interfaces, the same judgments come back each time, and they are the closest thing I have to a design method: one main thing per screen, with few words and no repeated controls; a sober, realistic setting with an exaggerated ritual inside it, because the contrast makes each half work; strict coherence in the pixel grain, the typeface and the palette, since relaxing any one of them makes the whole look like a template; the real artefact preferred over a drawn imitation, from my own cursor to a photographed laundromat and real recorded sounds; and every decision judged by comparison, in motion, on the device where it will be used.

Three lessons from this project apply well beyond it. The first is to find the real problem before designing the screen: SIXFINGERS was never really an image generator, it was a wait that people enjoy, and once that was named the laundromat was almost obvious. The second is that metaphors belong to the world and plain language belongs to the controls. The third is that friction should be fixed without spending identity, by measuring exactly what blocks people and solving that, rather than accepting a redesign that makes a product easier by making it forgettable.

---

*Related: [Rendering the laundromat on phones](grey-squares.md) · [Visual system: a photographic scene under a whole-pixel interface](two-worlds.md) · [Removed features and why](what-i-took-out.md) · [all articles](README.md)*

*Reference: David H. Maister, "The Psychology of Waiting Lines", in* The Service Encounter, *Lexington Books, 1985.*
