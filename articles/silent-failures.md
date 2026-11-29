# Silent failures: bugs that returned valid results, and the checks that replaced trust

The bugs that cost [SIXFINGERS](https://sixfingers.art) the most time were not the ones that crashed. A crash is loud: something turns red, you read the message, you fix it. The expensive ones returned a result that was perfectly valid and perfectly wrong, and nothing anywhere turned red. An empty wall that looked like a quiet day. A deploy that "succeeded" and changed nothing. A test suite that stayed green while testing the wrong thing.

After the fourth or fifth of these, I stopped treating them as bad luck and started treating them as a category, with its own checks. This is the list, grouped by where they hid, and the habit each one left behind.

## Where the site lives

**The deploy that had lost its address (1 September).** The working copy of the site had quietly lost its link to GitHub. Every session "deployed" and nothing reached production, for several sessions in a row, and nobody saw it because the old site still loaded fine. When it was found, the copy on the laptop and the copy on GitHub turned out to share no common ancestor at all; they had to be merged by hand.
*Habit:* a deploy is checked by comparing fingerprints. After every release, the SHA-256 hash of each changed file on the live site is compared with the local one, file by file. "The push went through" is not evidence; matching hashes are.

**The public repository, 96 commits behind (31 August).** Changes made through GitHub's web interface never come back down to the local copy on their own. The local copy of the public repository was 96 commits out of date and looked perfectly normal.
*Habit:* fetch and check status before touching anything that someone else, or a robot, also writes to.

**The `.gitignore` that almost published 765 MB (11 October).** A pattern in a `.gitignore` file is relative to the folder the file sits in. Written slightly wrong, it let through the full-resolution master images of the laundromat. It was caught before the push, by looking at what was staged rather than trusting the rule.

## What the robots do

**The bot that could no longer read (25 August).** The public repository has a small robot that rebuilds a feed of community posts from GitHub Discussions. I gave it permission to write files with a `permissions: contents: write` block. In GitHub Actions, a permissions block does not add to the defaults; it replaces them. The robot lost the right to read discussions and produced an empty feed, successfully, every hour.
*Habit:* an empty result is suspicious until proven otherwise. An empty wall and a broken wall should not look the same.

**"Clicked create" is not "created" (26 August).** Several GitHub Discussions that had been created through the interface did not exist. Neither did a label that a form promised to apply: GitHub silently applies only labels that already exist.
*Habit:* after writing anything to an outside service, read it back through its API. The write is not done until the read says so.

**The robot that committed for nothing (6 September).** The same feed robot committed every hour, whether or not anything had changed: 233 of the repository's 268 commits at that point, 87 percent of its history, were the robot recounting the same numbers. Nothing was broken, which is exactly why it went unnoticed.
*Habit:* a job that runs on a schedule only writes when there is a difference to write.

## When a rule exists twice

**Two checkers that disagreed (late August).** The rules for what a catalogue entry may contain exist twice: once in Python for the public repository, once in JavaScript inside the site. They drifted apart, and the only real entry in the catalogue at the time was refused by the site. Each checker, on its own, was "working".
*Habit:* when a rule has to live in two places, neither copy is the reference. A written table of cases is: 35 entries, each marked as accepted or refused, and both checkers are held to it on every change. The full story is in [Securing a community catalogue](catalogue.md).

**The test that read a stale copy.** A test page for the word guard stayed green after the guard was rewritten, because it was loading a cached copy of the old list. The raw-file service GitHub uses keeps files for five minutes, and three uploads were redone for nothing before that was understood.
*Habit:* tests import what they test from an address that changes with every version, and the site does the same for its own files: every script and stylesheet carries a version stamp, re-stamped after every edit, so a browser can never mix an old module with a new one.

## In the interface

**The animation that believed it was alive (2 September).** In the Windows version, the opening ritual kept a flag saying "I am running" that only the animation itself could lower. If the browser stopped calling it, for example because the tab was hidden, the flag stayed up forever and the light never came back.
*Habit:* a flag is not proof of life; a timestamp is. If the last frame is more than 400 milliseconds old, the loop is dead, whatever the flag says.

**Styles that win in silence.** Two CSS animations with the same name: the last one in the file wins, whichever one you think you are calling. A transparent element still catches clicks. A class name reused on another screen quietly breaks it.
*Habit:* a class name is a global variable, and is named like one.

**Plates that moved by three pixels (12 October).** The machine names engraved in the room's photograph had been pasted back from a version of the image shifted by three to four pixels, leaving a small step under each plate. Two corrections in a row only moved the defect somewhere else.
*Habit:* when a fix needs a fix, go back to the sources and redo it from there instead of correcting the correction.

**The radio that played forever (13 October).** At half past three in the morning a sound was playing from nowhere, endlessly. It came from invisible browsers that a screenshot tool had launched and left open, tuned to the room's radio.
*Habit:* automated browsers start muted, and are closed by the tool that opened them.

## The checks that came out of it

None of these failures was clever. Each was a small, reasonable assumption that turned out false without saying so. What they have in common is that the system had no way to tell "nothing happened" from "something happened and it was nothing". So the fixes are mostly ways of making silence impossible to mistake for success:

| Silent failure | The check that replaced trust |
|---|---|
| a deploy that changed nothing | file-by-file fingerprint comparison with production |
| a write to GitHub that did not happen | read back through the API after every write |
| two copies of a rule drifting apart | one written table of cases both copies must pass |
| a test reading a cached file | versioned addresses for everything a page loads |
| a loop that thinks it is running | a timestamp, not a flag |
| animation burning the battery at rest | a leak check that confirms nothing redraws while the screen is idle |

The last line deserves a word. An early version of the site crashed my laptop twice by animating constantly, and the rule that came out of it, that nothing runs on every frame while the screen is at rest, is now checked by a tool before every release, alongside a full wash on a desktop and on a phone-sized screen and a run in Safari's own engine.

The broader lesson is the one I now apply to every project: the failure to fear is the one that looks fine. Loud bugs get fixed because they are loud. Quiet ones survive because every individual signal says everything is in order, and the only defence is to decide in advance what "it worked" has to look like, and check for exactly that.

---

*More articles: [Rendering the laundromat on phones](grey-squares.md) · [Securing a community catalogue](catalogue.md) · [Operating a live product alone](running-it.md) · [all articles](README.md)*
