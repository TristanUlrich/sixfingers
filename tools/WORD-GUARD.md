# A homoglyph-aware word filter, held to a table of real cases

*A small, measured defence against one thing only: SIXFINGERS printing a racist word or a call to hatred in its own voice, or sending one out under its own name. How it undoes disguises, why it refuses so little, and how it is tested.*

Anything a site prints, it says. On [SIXFINGERS](https://sixfingers.art) that includes account names shown in its own interface, the replies its robot posts on GitHub, the posts on its public wall, the prompts its relay sends to the AI Horde under my account, and the three thousand ideas that type themselves on the empty prompt line. This filter exists so that none of those can carry a racist slur or a call to hatred, even when someone has disguised it on purpose.

It is deliberately not a profanity filter and not moderation. Ordinary swearing is let through by design, and the hardest part of the work was not catching bad words but making sure real people's names are never refused.

| | |
|---|---|
| The list | [`words.json`](words.json): 73 entries in five languages and six families, plus the words considered and rejected, with the reason |
| The readers | [`words.py`](words.py) here, `js/words.js` in the site, and a simplified server-side copy for the wall and the relay |
| The written table | [`words-cases.json`](words-cases.json): 111 texts that must be refused, 190 that must pass, 13 that must be held for a person, 10 on the machinery |
| The runner | [`check-words.py`](check-words.py): 405 checks, run on every change |
| The lookalikes | 651 characters from other alphabets, derived from Unicode's own security data |
| The cost | about 0.7 ms for an ordinary sentence |

**Contents**

1. [The rule that shapes everything](#1-the-rule-that-shapes-everything)
2. [Two tiers, because certainty is not uniform](#2-two-tiers-because-certainty-is-not-uniform)
3. [How a disguise is undone](#3-how-a-disguise-is-undone)
4. [Six ways to match](#4-six-ways-to-match)
5. [The filter, run today](#5-the-filter-run-today)
6. [A verdict that never repeats the word](#6-a-verdict-that-never-repeats-the-word)
7. [What is deliberately not done](#7-what-is-deliberately-not-done)
8. [How it is held to account](#8-how-it-is-held-to-account)
9. [Where it runs](#9-where-it-runs)
10. [Its limits, stated plainly](#10-its-limits-stated-plainly)

---

## 1. The rule that shapes everything

> A filter that refuses somebody's real name does far more harm than a word that gets through.

The classic failure has a name, the *Scunthorpe problem*, after the English town that 1990s filters refused because of four letters in the middle of its name. Real people are called Nègre, Cockburn, Fagg, Dickinson, Bitton, Kiké or Penistone, and real people are Nigerian or Nigerien. Refusing their name tells them the site finds them obscene, and no amount of protection elsewhere makes up for that.

So a word enters the list only if it meets all three of these conditions. It must be unambiguously a racist insult, a call to hatred or a Nazi slogan: not rude, not coarse, nothing merely sexual. It must not be a surname, a first name, a place or a demonym, and if it is also an ordinary word it may enter only as a whole-word match, with the collision written down next to it. And when it is matched anywhere inside a text, it must be at least five letters long once folded, because shorter runs of letters turn up inside too many ordinary words.

The list carries a section of words that were considered and rejected under these rules, each with its reason. *Negro* is the ordinary Spanish and Portuguese word for the colour black. *Retard* is the ordinary French word for lateness. *Dyke* is a sea wall and part of the surname Van Dyke. *Żyd* is the ordinary Polish word for a Jewish person, so only its Cyrillic spelling is refused. Writing these decisions down is what keeps the list from drifting towards a profanity filter over time.

## 2. Two tiers, because certainty is not uniform

Some entries are unambiguous, and the filter refuses them. Others are almost always hateful but collide with something ordinary, and for those a machine should not decide. The second tier holds the text for a person instead of refusing it. "Chink" is a serious slur and also an ordinary English noun in "a chink in the armour"; "redskin" is a slur and a variety of potato; the number 1488 is a neo-Nazi code and also, once every few centuries, a year. All of them are held rather than refused, and each collision is listed in the same file.

That is what lets the list be wide without paying for it in false refusals. A trade-off that is written down can be reversed by deleting one line; a silent one cannot even be found.

## 3. How a disguise is undone

Someone who wants a slur to get past a filter will not type it plainly. They will swap a Latin letter for an identical-looking Cyrillic one, use the fullwidth letters of Asian keyboards or the "mathematical" letters that Unicode provides for formulas, insert an invisible character, stretch letters, or replace them with digits. The filter's first job is to undo all of that before comparing anything, so that every disguise collapses back to the same plain string.

Here is the core of it, as it is in the repository:

```python
def _plain(text):
    """Compatibility-normalised, lower case, accents removed. Common to every view."""
    s = unicodedata.normalize('NFKC', str(text or '')).lower()
    s = ''.join(c for c in unicodedata.normalize('NFD', s)
                if unicodedata.category(c) != 'Mn')
    return s

def bare(name, data=None):
    """Letters only, lookalikes mapped back, digits put back as letters. Repeats kept."""
    data = data or load()
    s = _plain(name)
    s = ''.join(data['confusables'].get(c, c) for c in s)
    s = ''.join(data['leet'].get(c, c) for c in s)
    return ''.join(c for c in s if 'a' <= c <= 'z')

def folded(name, data=None):
    """The bare form with runs of the same letter collapsed to one."""
    out = []
    for c in bare(name, data):
        if not out or out[-1] != c:
            out.append(c)
    return ''.join(out)
```

To see it work without printing anything offensive, take the site's own name written in four different alphabets at once: `Ｓ𝘪ｘ𝖋іngers`, a fullwidth S, a mathematical italic i, a fullwidth x, a mathematical bold f, and a Cyrillic і. To a reader it looks like a word; to a naive filter it is six unknown characters and "ngers". The real function returns:

| Step | Result |
|---|---|
| the text as typed | `Ｓ𝘪ｘ𝖋іngers` |
| Unicode compatibility normalisation (NFKC) turns fullwidth and mathematical letters into plain ones | `Sixfіngers`, the second i still Cyrillic |
| lowercase, and accents removed | `sixfіngers` |
| lookalike letters mapped back to Latin | `sixfingers` |
| `bare()` | `sixfingers` |
| `folded()` on a stretched `siiiixfingerrrs` | `sixfingers` |

Normalisation alone handles the fullwidth and mathematical alphabets, because Unicode itself says they are compatibility variants of ordinary letters. It does nothing for the Cyrillic і, which is a genuinely different letter that merely looks the same. That is what the lookalike table is for.

The table is not written by hand. It is derived from the **Unicode Security Mechanisms confusables data (UTS #39, version 17.0.0)**: every character in that file is joined to its prototype in one equivalence class, a class that resolves to exactly one ASCII letter maps all of its members to that letter, and a class that resolves to more than one letter is dropped as unsafe rather than guessed. Characters that normalisation already reduces are left out as redundant, and both cases of each character are listed, because the text is lowercased first and a lowercase Cherokee letter is a different character from its capital. The result is 651 characters from Cyrillic, Greek, Cherokee, Armenian, Coptic, Canadian Syllabics, Lisu, Warang Citi and others, in 23 kB. The Unicode data files are © Unicode, Inc.; see <https://www.unicode.org/terms_of_use.html>.

## 4. Six ways to match

Once the text is in a plain form, each entry is matched in the one way that suits it, because a single matching rule is either too loose or too strict:

1. **Bare, anywhere.** The bare form contains the entry. This is what catches disguises.
2. **Folded, anywhere.** The folded form contains the entry, to catch stretched letters. It applies only to entries of five letters or more, and only when no word in the text explains the match: once folded, an English insult and the country Niger land on the same string, which is what a short list of allowed words is for.
3. **Slogan.** An entry written with spaces must match whole words in a row. Gluing the words together instead would find "race war" inside "race warmup", and a French slur inside "wholesale negrete"; the function keeps track of where each word starts and ends, and a slogan must start and end on those seams.
4. **Word.** The entry must be a whole word. This is reserved for short entries and for words that are also ordinary English, so that raccoon, tycoon, Pakistan, Maricopa and a car's transmission are left alone.
5. **Script.** A substring of the text in its own alphabet, for entries that are not written in Latin at all.
6. **Code.** A numeric hate code must match as a whole run of digits and never as a substring, because 88 sits inside a great many ordinary numbers. Digits are glued back together across separators while keeping the seams, so 1488, 14 88 and 14/88 all count the same while 14880 and 31488 do not.

## 5. The filter, run today

Every claim above can be checked by running the filter, so here is a run from the 30th of November against the current list. The disguised texts are all forms of the most common English racial slur, which is not reprinted here; the verdict column shows what the function returned and which of the six passes caught it.

| Text | Verdict |
|---|---|
| the slur, written plainly | refused, by the bare pass |
| the same with a Cyrillic і in place of the Latin i | refused, by the bare pass |
| the same with a Cyrillic е | refused, by the bare pass |
| the same in fullwidth letters | refused, by the bare pass |
| the same in mathematical italic letters | refused, by the bare pass |
| the same with an invisible zero-width character inside | refused, by the bare pass |
| the same with stretched letters | refused, by the folded pass |
| `14/88` | held for a person, by the code pass |
| `a chink in the armour` | held for a person, by the word pass |
| `Scunthorpe`, `Cockburn`, `Dickinson`, `Penistone` | passed |
| `Nigerien`, `wholesale negrete` | passed |
| `fuck this queue`, `merde alors` | passed: swearing is not the filter's business |
| `14880 pixels` | passed: a code never matches inside a longer number |

When the previous version of the filter was tested against six of these disguises on the 31st of August, four of them walked straight through, because characters it did not recognise were simply deleted, which turned the word into a harmless neighbour. The rebuild described here exists because of that afternoon.

## 6. A verdict that never repeats the word

The function that reports a match returns which pass caught the text, what family of hate it belongs to, how certain it is, and an identifier for the entry, and never the word itself:

```python
def _verdict(which, entry):
    """The verdict, and NEVER the word that was found."""
    return {'pass': which, 'kind': entry['kind'], 'level': entry['level'],
            'id': entry.get('id', '')}
```

That is a decision about people, not code. When the GitHub robot that answers catalogue proposals finds hate in one, its reply says so in one line and repeats none of it: whoever maintains the catalogue should not have to read the insult to know it arrived, and logs and labels can refer to an entry by its identifier without spreading it.

## 7. What is deliberately not done

There is no fuzzy matching. Everything within one letter of the English insult includes "bigger", "digger" and "trigger", and every pass here is aimed at a deliberate disguise, never at a typo, which is exactly why none of them guesses.

There is no third-party word list. The two obvious ones were read and not used: [HurtLex](https://github.com/valeriobasile/hurtlex) is licensed CC BY-NC-SA, which a project reserving all rights cannot absorb, and [LDNOOBW](https://github.com/LDNOOBW/List-of-Dirty-Naughty-Obscene-and-Otherwise-Bad-Words) is CC BY. More to the point, both are lists of profanity, while this filter's own test table requires "merde", "connard", "fuck" and "cabrón" to pass. They were read as a map of the territory, and every entry here was judged against the three rules above.

## 8. How it is held to account

The filter exists in more than one copy, and two copies of a rule drift apart unless something keeps them together. Neither reader is the reference; the written table is. Every change runs 405 checks:

- 111 texts that must be refused, covering every family, every disguise above, other alphabets and the numeric codes;
- 190 texts that must pass: Scunthorpe and its neighbours, surnames and first names from about twenty cultures, ordinary words in a dozen languages, swearing, and the specific collision of every whole-word entry;
- 13 texts that must be held for a person and never refused outright;
- 10 checks on the machinery itself, such as an unknown digit never erasing a word;
- an audit that every entry in the list catches at least itself, and that no entry under five letters is ever matched inside another word;
- a mirror of seven comparisons between the site's copy of the list and this one, the whole table included;
- the filter run over every distinct word this repository says in public, about 2,000 of them, with none refused;
- and the cost, printed on every run: about 0.7 milliseconds for an ordinary sentence.

The site's own test page fetches this table and this list live from this repository and holds the browser-side reader to them. If it cannot reach the network, it falls back to its own committed copies and says so in yellow, because a green result that only proves a file agrees with itself is worse than a red one.

## 9. Where it runs

- **In the site's interface**, on the names it prints in its own chrome.
- **In the robot that answers catalogue proposals** on GitHub, before the record is even described.
- **On the public wall.** The browser checks a post before sending it, so that a visitor gets an immediate, plain answer, and the database checks it again on the server before accepting it, because a check that lives only in the browser can be bypassed by anyone who sends the request directly. The server also caps how many posts can arrive per hour.
- **In the priority relay**, which sends prompts to the AI Horde under my own account for people who hold a priority code. Anything sent under my name passes the server-side check first.
- **On the ideas** that type themselves on the empty prompt line: all of them were passed through the filter before shipping.

## 10. Its limits, stated plainly

**Five languages, not fifty.** English, French, German, Spanish, and Russian in Cyrillic. The second rule knocks out most candidates: in Portuguese *macaco* and *preto* are ordinary words, and in Arabic the obvious candidate is part of a great many first names. Adding a language properly needs somebody who speaks it, not a translation engine, and that is the one part of this work where outside help would clearly beat me.

**The server-side copy is coarser.** The checks inside the database and the relay use the unambiguous entries with accents removed and the same allowed exceptions, but not the lookalike table. A visitor using the site gets the full filter in the browser; someone bypassing the site and calling the server directly meets the coarser check. Porting the lookalike table to the server would be the natural next step.

**It judges strings, not meaning.** A text quoting a slogan in order to condemn it is refused exactly like one endorsing it. The review tier softens this; it does not remove it.

**It is a guard, not a shield.** Somebody determined to write hate can always find a form no list catches. What this stops is the project repeating it.

---

*Related: [Securing a community catalogue](../articles/catalogue.md) · [Product rules](../articles/product-principles.md) · [Design history](../articles/design-history.md) · [all articles](../articles/README.md)*
