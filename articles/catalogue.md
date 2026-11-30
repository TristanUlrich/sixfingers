# Securing a community catalogue: data-only records against SSRF and injection

In its Windows version, [SIXFINGERS](https://sixfingers.art) had an open side: a catalogue of picture machines that anyone could add to. A machine could be a model on the [AI Horde](https://aihorde.net), or a service with its own address that the site would then call to make pictures. That second kind is the dangerous one. A website that fetches an address a stranger supplied, with parameters a visitor typed, is a textbook surface for server-side request forgery, the attack where a system is tricked into calling addresses it should never reach, and for injection.

This note is about the principle that made it safe to open at all, the eight threats it was designed against, and the specific refusals that enforce it. The laundromat that replaced the Windows site in October has not brought the community catalogue back yet, but everything it needs is still here and still running: the checker, the written table of cases, and the two robots that judge proposals. All of that code is in this repository, in [`tools/`](../tools) and [`.github/workflows/`](../.github/workflows), with no dependencies.

![The Community window of the Windows version of SIXFINGERS on 26 August 2026: a list of machines with one record, ICBINP, described with its measured time, and a side panel explaining that a machine is a record and not a program, with no field for code](../media/design/xp-community-machines.jpg)

*The catalogue as it shipped on 26 August. The side panel says the principle in public: "A machine here is a record, not a program."*

## Contents

- [Eight threats, written down first](#eight-threats-written-down-first)
- [A machine is data, never code](#a-machine-is-data-never-code)
- [The rule set is chosen, never guessed](#the-rule-set-is-chosen-never-guessed)
- [Nothing unknown is ever ignored](#nothing-unknown-is-ever-ignored)
- [A parameter must stand alone](#a-parameter-must-stand-alone)
- [The address is refused before any request is made](#the-address-is-refused-before-any-request-is-made)
- [Thirteen hostile records, judged live](#thirteen-hostile-records-judged-live)
- [The picture that comes back is hostile too](#the-picture-that-comes-back-is-hostile-too)
- [The robots that answer proposals](#the-robots-that-answer-proposals)
- [Two copies, held to a written table](#two-copies-held-to-a-written-table)

## Eight threats, written down first

The site's catalogue module began with a list of what could go wrong, before a single rule was written. Every refusal below answers one line of it.

| Threat | The answer built into the design |
|---|---|
| Running a stranger's code | There is no field for code. A record describes a request; it cannot contain a program. |
| Looking around the visitor's own machine | `https` only, and no address that points at the visitor's computer or home network, refused before any request. |
| Stealing what is already in the browser | A machine is only ever handed the prompt and the size: the request is built from a template whose only fillable values are on a list of five. |
| A picture that is not a picture | SVG refused, the byte count capped, and every image decoded and redrawn through a canvas before it is kept. |
| Lying about who you are | Names normalised, stripped of invisible and direction-changing characters, length-capped, and only ever placed in the page as text. |
| Being slow or enormous on purpose | A deadline on every request, a byte cap while reading, a limit on how many pictures one job may return. |
| Credentials going somewhere they should not | Every request made with cookies omitted, no referrer, and redirects refused; machines that need a key are not accepted at all. |
| A bad record reaching everybody | The shared catalogue is built into the site at deploy time, never fetched while it runs. Nothing a stranger writes reaches another visitor without a human deploying it. |

## A machine is data, never code

The principle is in the schema's first line: **a machine is data, never code.** There is no field for a script, a snippet, a function or a URL to load and run, and there never will be. A record says where to send a request, what the request looks like, and where the picture sits in the answer. Everything below follows from taking that literally, and the most important consequence is that the hardest problem, sandboxing untrusted code, never has to be solved, because untrusted code has nowhere to go.

## The rule set is chosen, never guessed

A record comes in one of two shapes: a name on the Horde (one string, no address, no request) or a machine with its own address (the full surface). Which set of rules judges a record is decided by an explicit `kind` field, never inferred from which fields happen to be present:

```python
def validate_any(raw, taken=()):
    """The one door. `kind` picks the rule set, exactly as the site does."""
    if isinstance(raw, dict) and raw.get('kind') == 'horde':
        return validate_horde(raw)   # names a model: the whole surface is one string
    return validate(raw, taken)      # an address: the full set of refusals
```

That looks like a detail and it is the heart of the design. If the validator guessed the shape from the fields it saw, a submitter could choose which rules apply to their record by choosing which fields to include, and smuggle an address into the lighter path. So the Horde shape refuses, by name, every field that belongs to an address (`endpoint`, `method`, `headers`, `body`, `response` and the rest). The moment a record that calls itself a model carries an address, it is not a model any more, and it is rejected rather than reinterpreted.

## Nothing unknown is ever ignored

Both shapes validate against a closed list of fields. A field that is not on the list is an error, not something quietly dropped:

```python
TOP_KEYS = {'spec', 'id', 'name', 'set', 'note', 'what', 'home', 'endpoint',
            'method', 'headers', 'body', 'query', 'response', 'size', 'count',
            'timeoutMs', 'colour'}

unknown = sorted(set(raw) - TOP_KEYS)
if unknown:
    bad('this site does not understand: ' + ', '.join(unknown[:4]))
```

Ignoring an unknown field is how a system ends up running a record that is not the one anybody reviewed: the field a human read as harmless might be the whole point of the submission, waiting for a future version of the code that does read it. Refusing it means the record that runs is exactly the record that was checked.

## A parameter must stand alone

Inside a request body, the visitor's prompt is placed through a handful of placeholders: `{prompt}`, `{width}`, `{height}`, `{n}` and `{seed}`. A placeholder has to be the entire value, never pasted into the middle of a string:

```python
SOLE = re.compile(r'^\{(\w+)\}$')        # the whole value is {prompt}
ANY_BRACE = re.compile(r'\{[^}]*\}')      # a brace anywhere else

m = SOLE.match(node)
if m:
    return (None if m.group(1) in PLACEHOLDERS
            else '%s is not something this site fills in' % m.group(1))
if ANY_BRACE.search(node):
    return 'a value in braces must stand alone, not sit inside other text'
```

`"prompt": "{prompt}"` is allowed; `"prompt": "a photo of {prompt}"` is refused. A value pasted into the middle of another string is exactly how a template turns into an injection, because the visitor's text then becomes part of a string someone else wrote. Standing alone, the placeholder is replaced by a proper JSON value, so whatever the visitor typed arrives as a string and never as structure, whatever characters it contains. The same walk over the template also caps its depth at six levels and its size at 64 fields, so a record cannot hide anything in sheer volume.

## The address is refused before any request is made

When a record does carry an address, the address itself is checked against the whole family of ways a URL can be turned back on the person running the site:

```python
PRIVATE_HOST = [
    r'^localhost$', r'\.localhost$', r'^127\.', r'^0\.', r'^10\.',
    r'^192\.168\.', r'^172\.(1[6-9]|2\d|3[01])\.', r'^169\.254\.',
    r'^100\.(6[4-9]|[7-9]\d|1[01]\d|12[0-7])\.',
    r'^\[?::1\]?$', r'^\[?fc', r'^\[?fd', r'^\[?fe80',
    r'\.local$', r'\.internal$', r'\.home$', r'\.lan$',
]
```

On top of that list, `check_url` refuses anything that is not `https`, any address carrying a name or password, any address written as a number rather than a name, any host with no dot in it, and any query string or fragment. The reason is stated plainly in the code: a page that may call `http://127.0.0.1:8080` can find out what somebody runs at home, if only by timing the failures. So a generator running on your own computer cannot be plugged in, by design rather than by oversight.

## Thirteen hostile records, judged live

Rules are easiest to judge against attacks. For this note I took the repository's example record and derived thirteen variants from it, each one trying a single trick, then ran them through the checker exactly as a contributor would:

```text
$ python3 tools/check-source.py attacks/*.json
✓ clean-address.json
✗ localhost.json
    the address it is asked at: that address points at your own machine or your home network
✗ private-ip.json
    the address it is asked at: the address must be a name, not a numbered address
✗ ip-literal.json
    the address it is asked at: that address has no domain in it
✗ cloud-metadata.json
    the address it is asked at: the address must be a name, not a numbered address
✗ internal-name.json
    the address it is asked at: that address points at your own machine or your home network
✗ plain-http.json
    the address it is asked at: the address must start with https
✗ credentials-in-url.json
    the address it is asked at: the address must not carry a name or a password
✗ placeholder-inside-text.json
    the request body: a value in braces must stand alone, not sit inside other text
✗ unknown-placeholder.json
    the request body: cookie is not something this site fills in
✗ unknown-field.json
    this site does not understand: onload
✓ horde-clean.json
✗ horde-with-address.json
    this site does not understand: endpoint
    a Horde entry names a model, it does not carry endpoint

at least one source was refused
```

The probes were, in order: `https://localhost:7860` (the default port of a popular local image generator), `https://192.168.1.20`, the same kind of address written as a single decimal number (`https://3232235796`), the cloud metadata address `169.254.169.254` that leaks server credentials on many hosting platforms, `printer.lan`, a plain `http` address, `user:pass@` in the URL, `"a photo of {prompt}"`, a `{cookie}` placeholder, an `onload` field carrying a `fetch()` call, and a Horde record with an `endpoint` slipped in. Two records pass, the clean address and the clean Horde entry, and every refusal says why in words a contributor can act on. The decimal address is a good example of defence in depth: it is not caught by the numbered-address rule, which looks for dots, but by the next one, because a host with no dot in it has no domain.

## The picture that comes back is hostile too

The answer is not trusted either. The type of a picture is decided by its first bytes, never by the label the server puts on it, and only three types exist:

```js
// the Windows version's js/sources.js
function sniff(b) {
  if (b.length > 8 && b[0] === 0x89 && b[1] === 0x50 && b[2] === 0x4e && b[3] === 0x47) return 'image/png';
  if (b.length > 3 && b[0] === 0xff && b[1] === 0xd8 && b[2] === 0xff) return 'image/jpeg';
  if (b.length > 12 && b[8] === 0x57 && b[9] === 0x45 && b[10] === 0x42 && b[11] === 0x50) return 'image/webp';
  return null;
}
```

SVG is refused outright, because it is a document that can carry a script, not a picture. Every image that survives is decoded by the browser and redrawn onto a canvas, then encoded again, so what is stored is pixels the browser has already looked at: no metadata, no colour-profile tricks, no bytes hiding after the end of the file. The decoder is also asked to shrink the image while decoding, and the result is checked against a pixel limit afterwards; the code notes that this is the difference between 1.6 GB of memory and a few megabytes on an image built to explode when opened. The request itself carries nothing of the visitor:

```js
credentials: 'omit',          // no cookies
referrerPolicy: 'no-referrer',
redirect: 'error',            // a redirect is a refusal, not a hop to an address nobody agreed to
cache: 'no-store',
```

## The robots that answer proposals

A machine could be proposed in two ways: as a file in a pull request, or by filling in a form on GitHub. Each has a robot that answers within a minute with the same rules and the same words. The form robot is the more interesting one, because it reads text written by a stranger inside a GitHub Actions workflow, which is a well-known place for things to go wrong. Its header lists what it refuses to do:

- it never runs what was proposed: the record is read by `json.loads` and judged by the checker, and no address it carries is ever called;
- it does not use `pull_request_target`, the trigger that hands a write token to code from a stranger's branch;
- it never puts a stranger's text inside a shell command. The title, body and account name travel as environment variables, and the body is written to disk by Python reading the environment, never by `echo`, so quotes, newlines or a heredoc terminator in a proposal cannot touch the shell;
- it prints nothing a stranger wrote as Markdown, so its comment cannot mention anyone, link anywhere or look like a decision;
- it decides nothing. It says whether the rules pass, and nothing enters `sources/` unless a human merges it.

It also rewrites its own comment when a proposal is edited instead of stacking verdicts, and it recognises that comment by two things at once, an invisible marker and the fact that a bot wrote it, because a marker alone could be pasted into any comment by anyone who wanted the robot to rewrite the verdict for them. The robot is held to its own table of cases:

```text
$ python3 tools/check-proposals.py
...
  ok      a colour that is not a colour: refused with the reason, never quietly dropped

19 of 19 cases: the robot answers the way the table says.
```

## Two copies, held to a written table

The record rules lived twice: in `check-source.py` here, and in the site's own `js/sources.js`, the copy that actually decided what ran. Two rule sets that quietly disagree are worse than one, because the copy people check is not the copy that runs. That is not hypothetical: on 25 August the two copies drifted, and the only real record in the catalogue at the time was refused by the site while the public checker accepted it. So neither copy is the reference. A written table of cases, [`tools/cases.json`](../tools/cases.json), is: records paired with whether each must be accepted and why, and both copies are held to it on every push. Change a rule in one place and the table turns it red.

```text
$ python3 tools/check-cases.py
35 of 35 cases: the python side agrees with the table.
```

The full field reference is in [`sources/SCHEMA.md`](../sources/SCHEMA.md), and the story of that disagreement, with the other failures that looked like successes, is in [Silent failures](silent-failures.md).

## The lesson

Opening something to strangers is a design decision before it is a validation one, and the safe version of that decision is to remove the dangerous thing rather than filter it. There is no code field because a catalogue with a code field could not be opened safely at all. The rule set is chosen by an explicit flag because a guessed one hands the choice to the attacker. Unknown fields are refused because ignoring them runs something unreviewed. The answer is redrawn because a file is a container and pixels are not. And the rules are held to a written table because the only thing worse than one gate is two that disagree. None of it is clever; all of it is the same move, made everywhere: make the thing data, and give the data nowhere to hide.

---

*More engineering notes: [Silent failures](silent-failures.md) · [A homoglyph-aware word filter](../tools/WORD-GUARD.md) · [Operating a live product alone](running-it.md) · [all notes](README.md)*
