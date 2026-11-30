# Product rules: measured numbers, no dark patterns, AI labelling, privacy

The other notes in this [notebook](README.md) are about how parts of [SIXFINGERS](https://sixfingers.art) are built. This one is about how it is run: a short set of rules the whole product is held to. They are the part I would defend in a room, because they are not code but judgment, and judgment is what a product is made of once the code works. Each rule below is dated, explained, and shown where it is enforced, because a principle that only lives in a document is a wish.

## Contents

- [The rules at a glance](#the-rules-at-a-glance)
- [Every number on the screen is measured](#every-number-on-the-screen-is-measured)
- [No dark patterns, on purpose](#no-dark-patterns-on-purpose)
- [Labelled as AI, by law and by choice](#labelled-as-ai-by-law-and-by-choice)
- [Private by default](#private-by-default)
- [Usable by everyone](#usable-by-everyone)
- [Kind to the machines that run it](#kind-to-the-machines-that-run-it)
- [Safe to open, safe to read](#safe-to-open-safe-to-read)
- [What this part is](#what-this-part-is)

## The rules at a glance

| Rule | Since (2026) | Where it is enforced |
|---|---|---|
| A number on screen is a number that was measured | 14 August | the wait model, the machine cards, the dashboard alerts |
| No rarity, no score, no ranking | 17 August | removed from the code; nothing on the site is scored |
| Nothing runs on every frame while the screen is at rest | 17 August | a leak check before every release |
| No ads, nothing for sale, nothing unlocked | 16 August | there is no payment code in the site |
| Every downloaded picture is labelled as AI | October | the export function, visible mark and file metadata |
| The page talks only to declared hosts | from the first deploy | the Content Security Policy sent with every page |
| Anonymous by default, data switchable off | October | a settings toggle, server-side caps, scheduled deletion |
| All rights reserved, never an open licence | 16 August | the licence file of every repository |

## Every number on the screen is measured

This is the oldest rule, and it was born from a single number. On 14 August, in the first working version, the AI Horde announced a wait of 1,464 seconds for a picture that arrived in 60. Showing that figure would have been accurate, in the sense that the Horde really said it, and completely wrong for the person waiting. The rule written that day is that the site never prints a figure nobody measured: no progress bar that moves on a timer, no "several minutes" filler, no model author guessed from a name.

In practice, volunteer counts and queue sizes come live from the Horde; wait times come from a model fitted on real washes and refit from the latest ones; and when there is nothing reliable to show, the display stays blank rather than guessing. The rule then proved stricter than it sounds, because a measured number can still mislead: the visitor's place in the Horde's global queue was real and was removed because it counted every model on the network. The whole story of the estimate is in [Estimating wait time over a volunteer GPU queue](wait-time.md), and the numbers that were true and still wrong are in [Removed features and why](what-i-took-out.md).

## No dark patterns, on purpose

Nothing is for sale. There are no ads, no trackers, no scores, no streaks and no artificial scarcity, and no feature is unlocked by paying. The coins look like a currency and are deliberately not one. You start with six, one comes back every hour, a wash that fails or that you stop gives its coin back, and with your own Horde key a wash costs no coin at all. The refill period was six hours at first; on 13 October it became sixty minutes, with the reasoning written next to the constant:

```js
// js/laverie/jetons.js
/* one coin every 60 minutes (13 October: "six hours is enormous; write sixty
   minutes, six is the house number") */
export const PERIODE = 60 * 60 * 1000;
export const MAX = 6;
```

The coins exist for one reason, which is to keep the queue fair for the volunteers whose computers do the work and for everyone waiting in it. That reason is also what removed features that worked. A measured rarity rank, shipped on 17 August, was gone the same evening because it invented a hierarchy the pictures did not have; a loyalty card that paid a free coin after ten washes was removed after a day because it rewarded volume, which is exactly what the volunteers pay for. The site accepts tips through Ko-fi, and the support window says plainly where they go: the domain, the hosting if more people come, and later a Horde key for the site itself so that everyone waits less.

## Labelled as AI, by law and by choice

Every picture that leaves the site carries two labels, as Article 50 of the EU AI Act asks of generated images: a discreet visible mark in a corner, and a machine-readable label inside the file. The second one is an XMP block written into the JPEG with the IPTC's standard code for a picture made by an AI model, `trainedAlgorithmicMedia`. To show it as it really is, I ran the site's own export function on a real High Gloss picture of "an astronaut riding a horse" and read the resulting file back byte by byte.

![A 1024-pixel picture of an astronaut riding a horse statue, exported by the site, with the pixel mark "AI · SIXFINGERS" in the bottom-right corner, shown enlarged three times beside it](../media/design/export-ai-label.jpg)

*The file exactly as a visitor's download produces it: 1024 by 1024 pixels, 101,831 bytes, the mark drawn in the site's own typeface.*

The metadata starts two bytes into the file, in the segment where image software looks for it:

```xml
<rdf:Description rdf:about=""
 Iptc4xmpExt:DigitalSourceType="http://cv.iptc.org/newscodes/digitalsourcetype/trainedAlgorithmicMedia"
 xmp:CreatorTool="SIXFINGERS (sixfingers.art) via the AI Horde">
<dc:title><rdf:Alt><rdf:li xml:lang="x-default">an astronaut riding a horse</rdf:li></rdf:Alt></dc:title>
<dc:description><rdf:Alt><rdf:li xml:lang="x-default">AI-generated image. &quot;an astronaut riding a horse&quot;,
  machine High Gloss, 1 of 6, made on SIXFINGERS with the AI Horde.</rdf:li></rdf:Alt></dc:description>
</rdf:Description>
```

Writing it took a small function that splices an APP1 segment after the JPEG header, with the visitor's prompt escaped before it goes into the XML. It would have been less work to skip all of this. Labelling generated images honestly is the kind of thing a product should do before it is forced to, and it protects whoever ends up holding the picture later, long after it has left the site.

## Private by default

The page may only talk to a short, declared list of hosts, enforced by the Content Security Policy sent with every response, so an injected script would have nowhere to send anything:

```text
default-src 'none'; script-src 'self'; style-src 'self';
connect-src 'self' https://aihorde.net https://<project>.supabase.co https://*.r2.cloudflarestorage.com https://*.r2.dev;
object-src 'none'; frame-src 'none'; worker-src 'none'; base-uri 'none'; form-action 'none';
frame-ancestors 'none'; require-trusted-types-for 'script'; trusted-types 'none'
```

Everything else follows the same direction. The public site cannot read the database at all; it can only call write functions that check every field and cap how many rows arrive per hour. The anonymous wash records that improve the estimates carry no name and no identifier, and are deleted after three years, the figure announced on the privacy page. Error reports are capped at five per visit. A single toggle in the settings, "share anonymous wash data", turns the wash records, the error reports and the shared favourites off. Signing in is optional and exists only so that a collection can follow you to another device. The default is the private one, not the other way round. How the data is used once it arrives is in [Operating a live product alone](running-it.md).

## Usable by everyone

Most of the interface is drawn in pixels on canvases, which a screen reader cannot read, so every piece of pixel text is doubled by real text hidden from the eye, and the canvas is hidden from assistive technology instead:

```js
// js/laverie/pixel.js: a piece of pixel text that screen readers can read
const cv = el('canvas', '', box);
cv.setAttribute('aria-hidden', 'true');     // the drawing is invisible to a screen reader
const sr = el('span', 'sr', box);
sr.textContent = contenu;                   // the words are invisible to the eye, not to the reader
```

The same care runs through the rest. Every button has a spoken label, the room can be used from the keyboard (arrows to move between machines, Enter to choose, Escape to step back), and motion follows either the operating system's "reduce motion" setting or a "less motion" switch in the settings, checked in 25 places across the code. A "plain text" switch replaces the pixel typeface in pages and cards with the system font, for anyone who finds pixel letters tiring to read. None of this was required, and all of it is cheaper to build in from the start than to add later.

## Kind to the machines that run it

Every picture on SIXFINGERS is drawn on a stranger's graphics card, lent for free. That makes cost a moral question as much as a technical one, and the answer has changed once, on purpose. The site began with small pictures and few steps, 384 pixels and 14 steps, to ask as little as possible of the volunteers. A blind test at the end of October showed that the pictures looked unfinished at that size, because these models were trained on 512-pixel images. The site now asks for 512 pixels and 25 steps, about three times the work per picture, measured at 10 to 20 seconds on well-served machines; the trade-off is written in the code, and the test itself is in [Judged blind](judged-blind.md).

What did not change is how the work is shared. Each wash is six separate requests of one picture, so that several volunteers can split it instead of one carrying all of it. Machines with three volunteers or fewer also accept slower computers, so that more people can help. And the support window asks visitors to lend their own graphics card to the Horde, so that the site gives back some of what it takes.

## Safe to open, safe to read

Two of the harder problems here are safety problems, and both are solved with written tables rather than good intentions. [A homoglyph-aware word filter](../tools/WORD-GUARD.md) keeps the site from ever printing a slur, catches lookalike characters, and is careful never to refuse a real person's name. [Securing a community catalogue](catalogue.md) is how strangers could add machines that the site would then call, without that becoming a request-forgery or injection hole. In both, the rules exist in two copies and are held to a written set of cases, so the copy that is checked cannot drift from the copy that runs.

## What this part is

SIXFINGERS is a static site with almost no server: the pages are served as they are, with no build step and no dependencies, accounts and measurements sit on a hosted database, and three small functions do the rest. It costs very little to run and has few moving parts to rot. But the reason this note exists is the list above. The hard calls in a product like this are rarely technical. They are what you refuse to do, no ads, no scores, no invented numbers, no slur, no unlabelled output, and what you take on when nobody makes you: the accessibility, the AI label, the deleting of data, and the honesty about what volunteers are being asked to give. That is the part of the work I own the most.

---

*More notes: [Removed features and why](what-i-took-out.md) · [Operating a live product alone](running-it.md) · [Estimating wait time over a volunteer GPU queue](wait-time.md) · [Securing a community catalogue](catalogue.md) · [all notes](README.md)*
