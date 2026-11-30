# Operating a live product alone: telemetry, alerts and a private dashboard

Building [SIXFINGERS](https://sixfingers.art) was one job. Keeping it working for strangers, on a network of volunteer computers that changes from hour to hour, is another, and there is no team for it: one person, a static site, a hosted database and a few small server functions. This note is about that second job. It is the least visible part of the project and, for the kind of work I want to do, probably the most relevant one: deciding what to measure, what deserves an alarm, and what to do when a number moves.

The dashboard described here exists because of one sentence. On 24 October, a few weeks into the laundromat's life, I wrote in the project log that I was flying blind: people were using the site and I had no way to see how. The dashboard was built that day and kept growing over the following week.

![The overview section of the private dashboard: three alert cards at the top (errors rising, a reported post, the priority code near its daily cap), a row of key figures with sparklines, a thirty-day activity chart against the previous period, and a funnel from visit to wash to wall](../media/dashboard-overview.jpg)

*The real dashboard page and its real server code, rendered locally on sample data generated for this capture. The live page shows visitors' prompts and messages, which stay private. The interface is in French because its only user is me.*

## Contents

- [What the site reports about itself](#what-the-site-reports-about-itself)
- [Every field is bounded at the door](#every-field-is-bounded-at-the-door)
- [One page, built around three questions](#one-page-built-around-three-questions)
- [Alerts that state their own rule](#alerts-that-state-their-own-rule)
- [Machines, promises and busy hours](#machines-promises-and-busy-hours)
- [A dashboard is also an attack surface](#a-dashboard-is-also-an-attack-surface)
- [Priority codes without breaking the model](#priority-codes-without-breaking-the-model)
- [What the numbers changed](#what-the-numbers-changed)

## What the site reports about itself

A product you cannot see is a product you are guessing about. SIXFINGERS sends back four kinds of information. All of it is anonymous, all of it is bounded, and the wash data can be switched off in the settings with a toggle labelled "share anonymous wash data".

- **Every real wash.** The machine, how the wash ended (finished, stopped, failed or timed out), the wait that was announced, the queue and the work as they really were, the number of pictures and of blocked pictures, whether it was a phone, and the prompt. No name and no identifier. This is the data the wait estimate is refit from; the method is in [Estimating wait time over a volunteer GPU queue](wait-time.md).
- **Errors on visitors' devices.** When the site breaks somewhere, it sends the error message, the file and line, and a rough description of the device (system, browser, screen size), at most five times per visit.
- **Messages.** A "tell us something" page sends an idea or a problem straight to me, with the screen size and browser and never a name. Because the visitor writes it on purpose, it is sent even when wash sharing is off.
- **A diagnostic mode.** Opening the site with `?diagnostic` makes a phone run through the main gestures by itself, measure its own frame times and memory, and send the report like a message. It is how I learned that my own phone drew almost every frame on time and that its visible bugs were display defects (grey or black squares, flicker) that a laptop never reproduces, which pointed straight at the GPU work described in [Rendering the laundromat on phones](grey-squares.md).

## Every field is bounded at the door

Anonymous data from the open internet is also an open door, so nothing arrives as free text into an open table. Every table has type and range checks written into the schema, every write goes through a function that caps how many rows can arrive per hour, and old rows are deleted on a schedule. The table behind the first version of the wait correction is a good example of the pattern:

```sql
-- laverie/supabase/schema.sql (13 October 2026)
-- After each real wash: the machine, the announced wait and the real wait, in seconds; no identifier.
-- Nobody reads the table; only the median correction per machine is public.
-- Kept fourteen days, at most 300 measurements per hour (against spam).
create table if not exists public.mesures (
  id bigint generated always as identity primary key,
  modele text not null check (char_length(modele) between 1 and 20),
  estime integer not null check (estime between 5 and 7200),
  reel integer not null check (reel between 5 and 7200),
  cree_le timestamptz not null default now()
);
```

The richer wash table that replaced it follows the same rules, with a retention of three years, which is the figure announced on the privacy page. The public site holds only a publishable key that can call those write functions; it cannot read a single row back.

## One page, built around three questions

Everything that arrives lands on one private page. I built it around the questions I actually need answered when I open it, in the order I need them:

1. **Is anything wrong right now?**
2. **Is the product doing what it promises?** Washes finish, and the announced wait holds.
3. **How are people using it?** When, on what device, with which machines and which words.

The page follows that order from top to bottom. A live section comes first: today's visits and washes, the volunteers and the queue on the Horde at this moment, the day's use of the priority code, and a feed of washes and of pictures visitors loved, refreshed every fifteen seconds while the tab is visible. That feed came from a second request on 27 October, to see what people were doing as they did it. Then the alerts, then the overview of the period against the previous one, then the machines, then the people, and at the bottom the things to read: errors grouped by message, visitors' messages, and the public wall with a button to hide or show a post. Every number can be switched between seven, thirty and ninety days, always compared with the period before.

## Alerts that state their own rule

The first question gets its own block, and it is computed rather than eyeballed. Each card appears only when a rule fires, says where its number comes from, and links to the section that explains it. These are the rules as they stand in the page's code:

```js
// js/tableau.js, alertes(): each line is one rule (messages shortened)
if (L.n >= 10 && taux < 0.8)                       alert('red',    'Only N % of washes finish', 'previous period: M %');
if (errors >= 5 && errors > errorsBefore * 1.5)    alert('red',    'Errors are rising', 'most frequent: "..."');
if (machine has no volunteer)                      alert('red',    'Machine X is down right now');
else if (machine has exactly one volunteer)        alert('yellow', 'Machine X: a single volunteer', 'if they leave, it goes down');
if (reported wall posts still visible)             alert('yellow', 'N reported posts on the wall');
if (messages since my last visit)                  alert('blue',   'N new messages', first 90 characters);
if (todayRelay > dailyCap * 0.7)                   alert('yellow', 'Priority code: N of 600 images today');
if (finished >= 10 && onTime < 0.5)                alert('yellow', 'The announced wait holds only N % of the time', 'median real / announced');
```

| Alert | When it fires |
|---|---|
| Washes are failing | fewer than 80 % of washes finish, over at least ten washes, with the previous period shown for comparison |
| Errors are rising | at least five errors, and 50 % more than the previous period, with the most frequent message quoted |
| A machine is down | no volunteer on the Horde is running its model at this moment |
| A machine is fragile | exactly one volunteer is running it, so one person logging off takes it down |
| A post was reported | a post on the public wall has been reported and is still visible |
| New messages | visitors wrote since my last visit, with the start of the latest one |
| The priority code is near its cap | more than 70 % of the day's allowance is used |
| The promise is not held | the announced wait was met less than half the time, with the median ratio of real to announced |

The thresholds are deliberately conservative and each one needs a minimum sample, because an alert that fires on three washes teaches you to ignore alerts. When nothing fires, the block shows a single green card saying that washes finish, machines are running and nobody has reported anything, and that green card means something precisely because the rules are written down. It is the dashboard version of a rule that runs through the whole site: [nothing is shown that was not measured](product-principles.md).

## Machines, promises and busy hours

The second question, whether the product keeps its promises, is answered per machine. Each of the seven machines has a card in its own colour with its live volunteers and queue from the Horde, a thirty-day sparkline, its washes, its success rate, its median queue and work time, how often its announced wait held, and how many pictures the safety filter blocked.

![The machines section of the dashboard: one card per machine with live volunteers and queue, a sparkline and six figures; below, a histogram of real against announced waits and a heat map of washes by weekday and hour](../media/dashboard-machines.jpg)

*Sample data again. The histogram buckets each finished wash by its real time divided by the announced time; the heat map is in the viewer's local time.*

Below the cards, the histogram is the most useful chart on the page. It sorts every finished wash into six buckets by the ratio of real to announced time, from "much shorter" (under half) to "much longer" (over twice), with "on time" meaning within five per cent. A healthy estimate is not one where every wash lands on time, which is impossible on a volunteer network, but one where the mass sits on the short side and the long tail stays empty. The heat map next to it shows when people actually come, which is when a machine with a single volunteer matters most.

The third question, how people use the site, gets the rest of the page: the most frequent words in prompts (clickable to filter the wash list), prompt length and repetition, devices, sources and languages, the use of the priority code over the period, and phone against computer on the same measures. That last comparison exists because most visitors are on a phone, and a success rate that looks fine on average can hide a failure that only happens on phones.

## A dashboard is also an attack surface

A private page that reads the whole database with a server-side key is the most valuable target on the site, so it is treated like one. It also went through a dedicated security review on 27 October, which is where two of the measures below come from.

**The data is read on the server.** The page itself holds no key. It posts an access code to a server function, which reads the database with the service key stored in the hosting platform's environment and returns only the aggregates the page needs.

**The access code is compared in constant time.** A naive string comparison stops at the first wrong character, so its response time can leak how much of a guess was right. Both sides are hashed first and compared with Node's constant-time function, and each address is limited to eight wrong codes in ten minutes:

```js
// api/tableau.js
const crypto = require('crypto'), empreinte = (x) => crypto.createHash('sha256').update(String(x)).digest();
if (!crypto.timingSafeEqual(empreinte(corps.code || ''), empreinte(process.env.TABLEAU_CODE))) {
  noter(ip); res.status(403).json({ message: 'wrong code' }); return;
}
```

**The page never turns strings into HTML.** The whole site is served with a content security policy that ends in `require-trusted-types-for 'script'; trusted-types 'none'`, which makes the browser refuse any attempt to inject a string as markup. The dashboard displays text typed by strangers (prompts, messages, wall posts), so it builds every element one by one through a tiny helper, and a prompt containing a `<script>` tag is shown as text and never run.

**Exports neutralise spreadsheet formulas.** The wash list can be exported as CSV. A prompt that starts with `=`, `+`, `-` or `@` would otherwise be executed as a formula when the file is opened in a spreadsheet, a known attack called CSV injection, so such cells are prefixed with an apostrophe:

```js
// js/tableau.js, exporter()
let v = String(x[c] ?? '');
if (/^[=+\-@\t\r]/.test(v)) v = "'" + v;      // a cell starting with = + - @ is never read as a formula
return `"${v.replace(/"/g, '""')}"`;
```

## Priority codes without breaking the model

The site is anonymous by design, and anonymous requests wait behind everyone who holds credits on the Horde. For the people I choose to give one to, there are priority codes. A code is relayed through a small server function that submits the request with a service account's key instead of the anonymous one, so the key never reaches a browser. The code itself is never stored in clear: the database only knows its hash, and counts its use per day.

```js
// api/horde.js: each code passes at most HORDE_PLAFOND_JOUR image requests a day (600 by default, a hundred washes)
const h = crypto.createHash('sha256').update('sixfingers:' + code).digest('hex');
const r = await fetch(`${url}/rest/v1/rpc/relais_passer`, { method: 'POST', body: JSON.stringify({ h, plafond }) /* ... */ });
return Number(await r.json()) > 0;        // a silent database means no: refuse, out of caution
```

The failure modes were designed before the happy path. When a code reaches its daily cap, or the relay does not answer, that wash simply leaves through the anonymous queue like everyone else's, and the code stays valid for the next day; a priority code can make a wash faster but can never make it fail. A single address cannot push more than 120 image requests, or twenty washes, through the relay in ten minutes. Prompts sent through the relay go out under my account, so the relay runs the same word filter as the database before forwarding anything. The dashboard shows the day's use against the cap, and the alert fires at 70 % so that I hear about a busy code before its holder does.

## What the numbers changed

A dashboard only matters if it changes decisions. A few that came straight from it:

- **The wait estimate was rebuilt more than once** because the "promise held" figure was bad, especially on machines with few volunteers. The current model was tested against 62 real washes, is refit by the database from the last 40, and the countdown now corrects itself in announced steps when the Horde's own estimate runs far longer.
- **The "fragile" alert explained evenings when a machine borrowed a neighbour's model.** That is a property of a volunteer network, not a bug, and the right response was to make machines borrow gracefully and say so on the card, rather than to chase it.
- **Phones are compared with computers on every measure**, which is how phone-only problems surface as numbers instead of as one person's video.
- **Errors are grouped by message, with the devices that produced them.** A single error repeated on one browser reads very differently from a spread across all of them, and the grouping is what turned a list of messages into a list of bugs to fix.

The lesson I take from this part of the project is that operating a product is mostly a question of choosing what to ignore. The page could show a hundred numbers. It shows the ones that lead to an action, puts the ones that need an action first, and states the rule behind every alarm, so that an empty alert block can be trusted as much as a full one.

---

*More articles: [Silent failures](silent-failures.md) · [Estimating wait time over a volunteer GPU queue](wait-time.md) · [Product rules](product-principles.md) · [all articles](README.md)*
