# Silent failures: bugs that returned valid results, and the checks that replaced trust

The bugs that cost [SIXFINGERS](https://sixfingers.art) the most time were not the ones that crashed. A crash is loud: something turns red, you read the message, you fix it. The expensive ones returned a result that was perfectly valid and perfectly wrong, and nothing anywhere turned red. An empty wall that looked like a quiet day. A deploy that "succeeded" and changed nothing. A test that stayed green while testing an old copy of the code.

After the fourth or fifth of these, I stopped treating them as bad luck and started treating them as a category with its own checks. This note is that catalogue. It starts with the one I found while writing it, because it had been running in this very repository for three months and is the best illustration of the whole family.

## Contents

- [The robot that was still committing](#the-robot-that-was-still-committing)
- [Where the site lives](#where-the-site-lives)
- [What the robots do](#what-the-robots-do)
- [When a rule exists twice](#when-a-rule-exists-twice)
- [In the interface](#in-the-interface)
- [A check that failed while I wrote this](#a-check-that-failed-while-i-wrote-this)
- [The checks that replaced trust](#the-checks-that-replaced-trust)

## The robot that was still committing

This public repository has a small robot, a GitHub Actions workflow, that rebuilds `feed.json` from the catalogue records and from GitHub Discussions. The Windows version of the site read that file to show the community's proposals and their votes; the laundromat has not brought the community catalogue back yet, but the feed is kept up to date for when it does. In early September I noticed that the robot committed every hour whether or not anything had changed, and fixed it. The earlier version of this note told that story as finished.

Checking the note against the repository's real history on 30 November said otherwise. The robot had kept going for another week at 24 commits a day, and was still committing several times a day when I looked. Out of 844 commits in the repository, 765 were the robot writing `feed: recompte`, and the real changes were buried underneath.

![A bar chart of commits per day in the public repository from 24 August to 30 November 2026: pink bars for the robot reach 24 a day from late August to mid-September, then 2 to 7 a day until the end of November; blue bars for people are short and sparse; markers show the permissions fix on 26 August, the first fix on 6 September and the final fix on 30 November](../media/feed-robot-commits.png)

*Counted from the repository's own history. The drop in mid-September is not a fix: every pink bar after it is the same loop.*

There were actually two loops, one inside the other. The first, fixed on 6 September, was a timestamp. The workflow already refused to commit a file identical to the previous one, but the file began with a `generated` field holding the current time, so it was never identical, and the guard never fired. Excluding that field from the comparison was the right fix, and it was not enough.

The second loop was in how each record gets its author and date. The robot asks git who last touched each record file:

```python
who  = subprocess.check_output(['git', 'log', '-1', '--format=%an', '--', str(f)]).decode().strip()
when = subprocess.check_output(['git', 'log', '-1', '--format=%aI', '--', str(f)]).decode().strip()
```

That is correct on a normal clone. But `actions/checkout` downloads a single commit by default, to be fast, and in a clone that has only one commit, the answer to "which commit last touched this file" is always that one commit: the latest, which was usually the robot's own previous run. So every run saw a new author and a new date on every record, wrote a "changed" file, committed it, and handed the next run a new latest commit. The loop fed itself, and it had a visible symptom nobody had noticed: in the feed, every catalogue record was credited to `sixfingers-bot` instead of the person who wrote it.

The fix is one line, and the comment above it records why:

```yaml
# The full history, not the default single commit. Each record's `by` and `at`
# come from `git log -1 -- <file>`, and in a shallow clone that answers with the
# only commit there is: the latest one, usually this robot's own previous run.
- uses: actions/checkout@v4
  with:
    fetch-depth: 0
```

It was verified the way every fix to a silent failure has to be verified, by checking the outcome rather than the absence of an error. The first run after the change committed once, restoring the real authors and the August dates of the records. The second run, a minute later, printed this and committed nothing:

```text
rien n a bouge : feed.json est laisse tel quel
rien n'a bougé
```

"Nothing has moved, feed.json is left as it is." The guard written in August finally does what its comment always said it did.

## Where the site lives

**The deploy that had lost its address (1 September).** The working copy of the site had quietly lost its link to GitHub. Every session "deployed" and nothing reached production, for several sessions in a row, and nobody saw it because the old site still loaded fine. When it was found, the copy on the laptop and the copy on GitHub turned out to share no common ancestor at all, and they had to be merged by hand.
*Habit:* a deploy is checked by comparing fingerprints. After every release, the SHA-256 hash of each changed file on the live site is compared with the local one, file by file. "The push went through" is not evidence; matching hashes are.

**The public repository, 96 commits behind (31 August).** Changes made through GitHub's web interface never come back down to the local copy on their own. The local copy of this repository was 96 commits out of date and looked perfectly normal.
*Habit:* fetch and check status before touching anything that someone else, or a robot, also writes to. Every commit to this repository is preceded by a `git pull --rebase` for exactly that reason.

**The `.gitignore` that almost published 765 MB (11 October).** A pattern in a `.gitignore` file is relative to the folder the file sits in. Written slightly wrong, it let through the full-resolution master images of the laundromat. It was caught before the push, by looking at what was staged rather than trusting the rule.

**The tool that lived in a temporary folder (26 August).** The only script able to take screenshots of the site lived in a temporary directory, which the system emptied without warning.
*Habit:* a tool that only exists in a temporary folder does not exist. Every tool now lives in the repository, under `tools/`.

## What the robots do

**The bot that could no longer read (25 August).** The same feed robot was given permission to write files with a `permissions: contents: write` block. In GitHub Actions, a permissions block does not add to the defaults; it replaces them. The robot lost the right to read Discussions, its query failed, an exception handler caught the failure, and it produced a perfectly valid feed with zero posts and zero votes, every hour.
*Habit:* an empty result is suspicious until proven otherwise. An empty wall and a broken wall must not look the same.

**"Clicked create" is not "created" (26 August).** Several GitHub Discussions that had been created through the interface did not exist. Neither did a label that a proposal form promised to apply: GitHub silently applies only labels that already exist.
*Habit:* after writing anything to an outside service, read it back through its API. The write is not done until the read says so.

## When a rule exists twice

**Two checkers that disagreed (late August).** The rules for what a catalogue record may contain exist twice: once in Python for this repository, once in JavaScript inside the site. They drifted apart, and the only real record in the catalogue at the time was refused by the site. Each checker, on its own, was "working".
*Habit:* when a rule has to live in two places, neither copy is the reference. A written table of cases is, and both copies are held to it on every change. Run today:

```text
$ python tools/check-cases.py
35 of 35 cases: the python side agrees with the table.
```

The full story is in [Securing a community catalogue](catalogue.md).

**The test that read a stale copy.** A test page for the word filter stayed green after the filter was rewritten, because it was loading a cached copy of the old list. GitHub's raw-file service keeps files for five minutes, and three uploads were redone for nothing before that was understood. The site had the same problem in August, when a browser served an old module alongside a new one and reported an error on a line that no longer existed.
*Habit:* every script and stylesheet the site loads carries a version stamp in its address, re-stamped by a one-line tool after every edit, so a browser can never mix an old module with a new one. Tests import what they test the same way.

## In the interface

**The animation that believed it was alive (2 September).** In the Windows version, the opening ritual kept a flag saying "I am running" that only the animation itself could lower. If the browser stopped calling it, for example because the tab was hidden, the flag stayed up forever and the light never came back.
*Habit:* a flag is not proof of life; a timestamp is. If the last frame is more than 400 milliseconds old, the loop is dead, whatever the flag says.

**Styles that win in silence.** Two CSS animations with the same name: the last one in the file wins, whichever one you think you are calling. An inline style beats a stylesheet. A transparent element still catches clicks. A class name reused on another screen quietly breaks it.
*Habit:* a class name is a global variable, and is named like one.

**Plates that moved by three pixels (12 October).** The machine names engraved in the room's photograph had been pasted back from a version of the image shifted by three to four pixels, leaving a small step under each plate. Two corrections in a row only moved the defect somewhere else, first as a step and then as a little S-shaped kink.
*Habit:* when a fix needs a fix, go back to the sources and redo it from there instead of correcting the correction.

**The radio that played forever (13 October).** In the middle of the night a sound was playing from nowhere, endlessly. It came from invisible browsers that a screenshot tool had launched and left open, tuned to the room's radio.
*Habit:* automated browsers start muted, and are closed by the tool that opened them.

## A check that failed while I wrote this

Habits only count if they survive a change of setting, and the fingerprint check gave a small demonstration on the day this note was rewritten. The project moved from a Mac to a Windows machine at the end of November. Run as written, the check reported that production differed from the local copy on every file:

```text
DIFF js/laverie/main.js   bf50a6f66379 / 6570b2fa0b0c
DIFF css/laverie.css      3e76f9f6ae3c / 6a1194d03e70
DIFF js/laverie/pixel.js  d8c6ce17d49c / fcb6a7416c61
```

Nothing was wrong with the site. Git on Windows had checked the files out with Windows line endings, so the local bytes were not the committed bytes, and a hash compares bytes. Hashing the files with their line endings normalised gave identical fingerprints on all three:

```text
js/laverie/main.js   local 6570b2fa0b0c   live 6570b2fa0b0c
css/laverie.css      local 6a1194d03e70   live 6a1194d03e70
js/laverie/pixel.js  local fcb6a7416c61   live fcb6a7416c61
```

This one failed loudly, which is the good direction: a false alarm costs a minute, while a false all-clear can cost weeks. It is also a reminder that a check is itself code with assumptions, here that the bytes on disk are the bytes in the repository, and that those assumptions belong in the check's documentation.

## The checks that replaced trust

None of these failures was clever. Each was a small, reasonable assumption that turned out false without saying so: that a timestamp field was harmless, that a checkout contains history, that a permission adds to the others, that a click creates something. What they share is that the system had no way to tell "nothing happened" from "something happened and it was nothing". So the fixes are mostly ways of making silence impossible to mistake for success.

| Silent failure | The check that replaced trust |
|---|---|
| a deploy that changed nothing | file-by-file fingerprint comparison with production |
| a robot committing its own reflection | compare only meaningful content, read the full history, and verify that the next run writes nothing |
| a write to GitHub that did not happen | read back through the API after every write |
| two copies of a rule drifting apart | one written table of cases both copies must pass |
| a test reading a cached file | versioned addresses for everything a page loads |
| a loop that thinks it is running | a timestamp, not a flag |
| animation burning the battery at rest | a leak check that confirms nothing redraws while the screen is idle |

The last line deserves a word. An early version of the site crashed my laptop twice by animating constantly: three animated hands recomputed 60 times a second and a background repainted 30 times a second. The rule that came out of it, that nothing runs on every frame while the screen is at rest, is the firmest rule in the project. It is checked by a tool that runs several washes in a row and then counts the animation frames requested per second while the page sits idle, alongside a full wash on a desktop and on a phone-sized screen and a run in Safari's own engine before every release.

The broader lesson is the one I now apply to every project: the failure to fear is the one that looks fine. Loud bugs get fixed because they are loud. Quiet ones survive because every individual signal says everything is in order, and the only defence is to decide in advance what "it worked" has to look like, and then check for exactly that. The robot above is the proof: a fix that was believed for three months, and an hour of reading the history that showed it was not finished.

---

*More articles: [Rendering the laundromat on phones](grey-squares.md) · [Securing a community catalogue](catalogue.md) · [Operating a live product alone](running-it.md) · [all articles](README.md)*
