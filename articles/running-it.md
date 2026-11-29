# Operating a live product alone: telemetry, alerts and a private dashboard

Building [SIXFINGERS](https://sixfingers.art) was one job. Keeping it working for strangers, on a network of volunteer computers that changes from hour to hour, is another, and there is no team for it: just me, a static site, a hosted database and a few tiny server functions. This article is about that second job. It is the least visible part of the project and, for the kind of work I want to do, probably the most relevant: deciding what to measure, what deserves an alarm, and what to do when a number moves.

## What the site reports about itself

A product you cannot see is a product you are guessing about. SIXFINGERS sends back four kinds of information, all anonymous, all bounded, and all switchable off in the visitor's profile:

- **Every real wash.** The machine, how the wash ended (finished, stopped, failed, timed out), the wait that was announced, the line and the work as they really were, the state of the Horde when it started, and whether it was a phone. No name, no identifier. This is what the wait estimate is refit from; the method is in [Estimating wait time over a volunteer GPU queue](wait-time.md).
- **Errors on visitors' devices.** When the site breaks somewhere, it sends the error, the file and line, and a rough description of the device (system, browser, screen size), at most five times per visit.
- **Messages.** A "tell us" page sends an idea or a problem straight to me, with the screen size and browser, never a name.
- **A diagnostic mode.** Opening the site with `?diagnostic` makes a phone measure itself and send the report. It is how I learned that my own phone drew almost every frame on time and that its bugs were display defects (grey or black squares, flicker) that a laptop does not reproduce, which pointed straight at the GPU work described in [Rendering the laundromat on phones](grey-squares.md).

Everything that arrives goes in through functions that check and bound every field, cap how many rows can arrive per hour, and delete anything older than three years. The database itself cannot be read from the public site at all.

## One page, built around questions

All of that lands on a single private dashboard. I built it around the questions I actually need answered when I open it, in the order I need them:

1. **Is anything wrong right now?**
2. **Is the product doing what it promises?** (Washes finish; the announced wait holds.)
3. **How are people using it?** (When, on what, with which machines and which words.)

The first question gets its own block at the top, and it is computed, not eyeballed. Each line appears only when a rule fires, and each one says where its number comes from:

| Alert | When it fires |
|---|---|
| Washes are failing | fewer than 80 % of washes finish, over at least ten washes, with the previous period shown for comparison |
| Errors are rising | at least five errors, and 50 % more than the previous period, with the most frequent message quoted |
| A machine is down | no volunteer on the Horde is running its model at this moment |
| A machine is fragile | exactly one volunteer is running it, so one person logging off takes it down |
| A post was reported | a post on the public wall has been reported and is still visible |
| New messages | visitors wrote since my last visit, with the start of the latest one |
| The priority code is near its cap | 70 % of the day's allowance is used |
| The promise is not held | the announced wait was met less than half the time, with the median ratio of real to announced |

When nothing fires, the block is empty, and that emptiness means something because the rules are explicit. It is the dashboard version of a rule that runs through the whole site: [nothing is shown that was not measured](product-principles.md).

Below it, the rest of the page answers the other two questions: a live feed of washes and of pictures visitors loved, refreshed every fifteen seconds; activity against the previous period; the path from a visit to a wash to a post on the wall; a card per machine with its success rate, its median queue and how often its announced wait held; the distribution of real against announced waits; the busy hours of the week as a heat map; the most frequent words in prompts, clickable to filter; phone and computer side by side on the same measures; the latest errors and messages; and the wall, with a button to hide or show a post.

## A dashboard is also an attack surface

A private page that reads the whole database with a server-side key is the most valuable target on the site, so it is treated like one:

- **The data is read on the server**, never from the browser with a privileged key.
- **The access code is compared in constant time**, so the response time cannot leak how much of a guess was right, and each address is limited to eight attempts in ten minutes.
- **The page builds every element one by one.** The site forbids turning strings into HTML anywhere (a browser policy called Trusted Types), and the dashboard, which displays text typed by strangers, follows the same rule, so a prompt containing markup is shown as text and never run.
- **Exports neutralise spreadsheet formulas.** A prompt that starts with `=` would otherwise execute when the export is opened in a spreadsheet.

## Priority codes: helping without breaking the model

The site is anonymous by design, and anonymous requests wait behind everyone who holds credits on the Horde. For the people I choose to give them to, there are priority codes. A code is relayed through a small server function that uses a service account's key instead of the anonymous one, so the key never reaches the browser. Each code has a daily allowance stored in the database; when it runs out, washes fall back to the normal queue until midnight, and any refusal falls back to anonymous rather than failing. A single address cannot push more than twenty washes through the relay in ten minutes. The dashboard shows the day's use against the cap, and the alarm above fires before it is reached.

## What the numbers changed

A dashboard only matters if it changes decisions. A few that came straight from it:

- **The wait estimate was rebuilt more than once** because the "promise held" figure was bad, especially on machines with few volunteers. The current version was fitted on 62 recorded washes and the countdown now corrects itself in steps when the Horde's own estimate runs far longer.
- **The "fragile" alert explains evenings when a machine borrows a neighbour's model.** It is a property of a volunteer network, not a bug, and the right response was to make machines borrow gracefully and say so, rather than to chase it.
- **Phones and computers are compared side by side** because most visitors are on a phone, and a success rate that looks fine on average can hide a phone-only failure.

The lesson I take from this part of the project is that operating a product is mostly a question of choosing what to ignore. The page could show a hundred numbers. It shows the ones that lead to an action, puts the ones that need an action first, and states the rule behind every alarm, so that an empty alert block can be trusted as much as a full one.

---

*More articles: [Silent failures](silent-failures.md) · [Estimating wait time over a volunteer GPU queue](wait-time.md) · [Product rules](product-principles.md) · [all articles](README.md)*
