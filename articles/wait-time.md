# Estimating wait time over a volunteer GPU queue

*How SIXFINGERS puts an honest number on a wait nobody controls: what predicts it, the model and how it is refit, and the rules that govern the countdown once a wash is running.*

The pictures on [SIXFINGERS](https://sixfingers.art) are painted by the [AI Horde](https://aihorde.net), a network of volunteers who run image models on their own graphics cards for free. That makes the site free, and it makes the wait unpredictable: a wash can take forty seconds or nine minutes depending on who happens to be online and which models they have loaded. Most sites cover a wait like that with a spinner. I wanted the wait to be a readable part of the experience instead, which meant putting a real number on something genuinely uncertain and being honest about how uncertain it is.

The constraint I set was simple to state and hard to meet: a number on the screen is a promise. A countdown should behave like the one on a real washing machine, reaching zero when the machine stops, and it must never invent a figure it cannot stand behind. Everything below follows from taking that seriously over a queue nobody controls. It is a problem with no correct answer, only better and worse ways of being wrong, and choosing which way to be wrong turned out to be a product decision before it was a statistical one.

**Contents**

1. [Two waits, not one](#1-two-waits-not-one)
2. [What predicts the line, and what does not](#2-what-predicts-the-line-and-what-does-not)
3. [The model, and why it is refit every day](#3-the-model-and-why-it-is-refit-every-day)
4. [Five versions to get there](#4-five-versions-to-get-there)
5. [Rules for a countdown that does not lie](#5-rules-for-a-countdown-that-does-not-lie)
6. [The same code, replayed](#6-the-same-code-replayed)
7. [The other numbers on the card](#7-the-other-numbers-on-the-card)
8. [What it learns from every wash](#8-what-it-learns-from-every-wash)
9. [Choosing which way to be wrong](#9-choosing-which-way-to-be-wrong)

---

## 1. Two waits, not one

The first thing the recorded washes showed is that "the wait" is two different things with different behaviour, and treating them as one number is why the early versions felt dishonest.

There is the **line**: the time until a volunteer picks the request up. It is long, it varies enormously, and it is almost the whole wait, anywhere from forty seconds to two minutes on a normal evening and far longer when few volunteers are online. Then there is the **work**: once a request is picked up, the six pictures of a wash come back within twelve to thirty-three seconds of each other. The work is short and fairly stable, because each picture is a separate request and different volunteers paint them in parallel.

So a machine estimates the two separately and adds them. The work becomes a fixed "ritual" of thirty-five to seventy seconds (the model's usual render time measured on this machine, eight seconds of air, and a twelve-second spin), and all the real modelling goes into the line.

## 2. What predicts the line, and what does not

The obvious signal is the wrong one. The Horde publishes a global queue, often six or seven hundred requests deep, and reading it suggests that hundreds of people are ahead of you. They are not, because each volunteer serves only the models they have loaded, so most of that queue is waiting for other machines entirely. On the evenings I recorded, the global queue predicted the real wait about as well as a coin.

The number of volunteers running a model is misleading in a different way: a volunteer with a hundred models loaded counts once for each of them, but serves the most requested ones first. What predicts the line is the combination of the two at the level of one model: **the number of requests waiting for this model, divided by the number of volunteers running it.** Seven requests against two computers is a long wait; seven against eight is quick. Measured across 62 real anonymous washes, that ratio correlated with the actual line at 0.83, against 0.75 for the raw request count, and essentially nothing for the Horde's global queue or its throughput.

## 3. The model, and why it is refit every day

The line grows faster than linearly as requests back up onto few volunteers, so the estimate is a regression on the logarithm of that ratio:

```js
// queued = requests waiting for this model; workers = volunteers running it.
// R = { a, b, margin }, refit from recent washes; line = the estimated wait in line, in seconds.
const r = (v.queued || 0) / Math.max(1, v.workers);
let line = Math.exp(R.a + R.b * Math.log(1 + r) + Math.max(0, Math.min(1.2, R.margin)));
line = Math.max(12, Math.min(900, line));    // at least time to be picked up, at most 15 minutes announced
return { line, ritual, total: line + ritual };
```

<img src="../media/wait-model.png" width="900" alt="A chart of the announced wait in line against the number of requests waiting for a model per volunteer running it. The announced curve rises steeply from about 20 seconds at zero to the 15-minute cap at about four requests per volunteer; a second, lower curve shows the median without the safety margin. A marked point shows 3 requests and 4 volunteers giving 1:17.">

<sub>The default rule, measured on 21 October (a = 2.656, b = 2.242, margin = 0.431), drawn from the site's own formula.</sub>

The coefficients are not constants baked into the code. The Horde is a different place from one day to the next, so `a`, `b` and the margin are refit by the database from the last forty anonymous washes and handed back to the site, with the measured default above to fall back on when fewer than fifteen recent washes are available or the fit looks implausible. The margin is the honest part. It is set so that the announced time lands above the real one roughly seven times in ten, because an estimate that is usually a little pessimistic keeps its promise and one that is usually optimistic breaks it. The chart shows what that costs: at three requests for four volunteers the card announces 1:17, while the median wait would be closer to a minute. Those twenty seconds are the price of being believed.

## 4. Five versions to get there

The current model is the fifth, and the earlier ones are worth listing because each failed in a way that taught something:

| Version | What it announced | Why it was replaced |
|---|---|---|
| 1 | The Horde's own estimate, as given | Once announced 1,464 seconds for a picture that took 60. The provider's estimate was off by a factor of twenty in the worst case recorded. |
| 2 | Work in the queue divided by the speed of the computers running the model, plus a learned factor per machine | High Gloss announced 30 seconds and washed for over three minutes: speed is not availability. |
| 3 | Half the model's queue, half the Horde's global queue, corrected by washes measured on this machine | The global queue said almost nothing, and correcting a bad signal with measurements only half fixes it. |
| 4 | An additive rule with per-machine floors and multipliers | Typical error of 2.5 times the real wait; the floors and multipliers stacked caution on caution. |
| 5 | The log-ratio regression above, refit daily | Typical error of about 1.9 times, measured before it shipped, with the per-machine corrections removed. |

## 5. Rules for a countdown that does not lie

A good estimate is half of it. The estimate will often be wrong, so the other half is how the countdown behaves when it is, and the whole promise lives there.

**While in line, it descends at the speed of a real clock.** If the line runs slower than announced, the ritual is allowed to compress towards its 35-second floor to absorb the slack without the number moving the wrong way. If the clock reaches that floor and no volunteer has picked the request up, the site does not silently invent a new number. It says so, adding thirty seconds and then sixty seconds at most, each time with a line on the card ("small delay: +30s"), never more than twice, and then it holds on "any moment" rather than guessing again:

```js
// still in line, and the clock has run down to the ritual's floor:
// name the delay, once or twice at most, then hold rather than invent a figure.
const floor = now + e.ritualMin * 1000;
if (e.end <= floor) {
  if (e.delays < 2) { const plus = e.delays ? 60 : 30; e.delays++; e.end = floor + plus * 1000; e.added = plus; }
  else e.end = floor;                       // hold on "any moment" instead of a made-up time
}
```

**From twelve seconds into the line, the clock listens to the Horde.** It compares its own estimate with the Horde's estimate for the first of the six requests, the one that starts the wash. If the Horde expects less time, the clock eases down towards it smoothly. If the Horde expects much more, the clock climbs, but only in steps of at most a minute, one step every twenty seconds, each announced on the card ("busy line: few volunteers on this machine"), never in one jump. That correction exists because of a specific failure: a machine with only two or three volunteers behind it breaks the model, since anonymous requests are served after people who hold Horde priority, and on the 19th of October a High Gloss wash announced at 1:28 waited nine minutes in line. The difference between a jump and a step is the difference between a clock people distrust and one they forgive.

**When a volunteer takes the request, the ritual takes over, and the number can only fall.** The ritual takes its usual duration plus ten seconds, capped by what the clock was already showing, so being picked up early makes the countdown drop at once and never makes it rise:

```js
// a volunteer has taken the request: the ritual takes its usual length (+10 s),
// never more than what the clock was showing. The number may drop in one go; it never climbs.
serve(now) {
  e.served = now;
  const left = (e.end - now) / 1000;
  const wanted = Math.min(left, (e.ritual || RITUAL_MIN) + 10);
  e.end = now + Math.max(e.ritualMin, Math.min(RITUAL_MAX, wanted)) * 1000;
}
```

The six pictures are then spread across whatever time remains, and the clock reaches 0:00 exactly as the spin ends and the machine stops. The one thing that can freeze it is a picture that genuinely has not arrived when it is due, and a clock frozen while waiting for a real event is honest in a way that a moving clock inventing progress is not. If all six pictures arrive early, the remaining time shrinks to what it takes to show them and spin.

## 6. The same code, replayed

The countdown is a small module whose every function takes the current time as an argument, so it can be replayed exactly on a simulated clock. The chart below is that: the site's real countdown, run on three scenarios, against the real time left.

<img src="../media/wait-countdown.png" width="900" alt="Three panels comparing what the visitor sees with the real time left. In the first, a wash announced at 2:30 is picked up at 0:40; the countdown drops at once and then descends to zero with the real time. In the second, a wash announced at 1:30 waits until 3:50: the countdown announces +30 seconds, then +60 seconds, then holds on any moment until a volunteer takes it. In the third, on a machine with few volunteers, the countdown climbs in announced steps of one minute until it meets the Horde's estimate of about nine minutes, then descends with it.">

<sub>Replayed with the site's own module (`compteur` in `js/laverie/attente.js`) on a simulated clock; the scenarios are constructed, the behaviour is the code's.</sub>

Each panel shows one rule at work. In the first, the volunteer arrives early and the number drops in one go, then follows the real time down. In the second, the line is far slower than announced and the Horde gives no help; the clock spends its two announced delays and then holds rather than invent anything, which is visibly less precise than the real time but never pretends. In the third, the Horde knows the wait will be long, and the clock climbs to meet it in announced steps instead of jumping from 1:28 to nine minutes in front of the visitor.

## 7. The other numbers on the card

The panel of each machine shows three numbers before a wash, and each follows the same rule of being measured rather than guessed. **"Wait"** is the estimate above. **"Helpers"** is the number of volunteers running the model right now. **"Ahead"** is the most deceptive of the three to get right, because the Horde reports a place in its own queue, which mixes every model: a visitor could read "300 ahead" and be served after 90. Only the requests for this machine's model stand between the visitor and its volunteers, so the site keeps the share of the queue that belongs to it:

```js
// "Ahead": the Horde's place in ITS queue, which mixes every model, scaled by this
// model's share of that queue. It never goes up during a wash.
export function ahead(place, jobsForModel, hordeQueue) {
  if (place == null || !(hordeQueue > 0)) return null;
  return Math.max(0, Math.round(place * Math.min(1, (jobsForModel || 0) / hordeQueue)));
}
```

On the wall of the room, each machine's small red seven-segment display shows the same estimate, with the fastest machine lit in green, and spins its dashes whenever nothing reliable is available.

## 8. What it learns from every wash

None of these numbers would stay right on their own, so after every real wash the site sends back what actually happened, with no identifier: the machine, how the wash ended, the time it had announced, the line and the work as they really were, and the state of the Horde when it started. That record is what the daily refit learns from. The estimate is not a formula tuned once; it is re-derived from the most recent washes, so when the Horde's population shifts the margin moves with it. The parts of the system that could drift are exactly the parts wired back into their own measurements, and the private dashboard shows how often the announced wait held, which is the number that decides whether the model needs work. That loop is described in [Operating a live product alone](running-it.md).

## 9. Choosing which way to be wrong

The interesting part of this was not the regression. It was accepting that an estimate over something you do not control is a product decision before it is a mathematical one, and that the decision is which way to be wrong. A number that is usually a little pessimistic and climbs only in announced steps reads as trustworthy even when it is a minute off; a number that is accurate on average but sometimes doubles without warning reads as a lie. Every rule here, the high-set margin, the clock that holds rather than guesses, the stepped correction, the drop that is allowed and the rise that is not, is a choice to spend accuracy on trust.

Two lessons I would carry to another project. Measure the thing itself rather than trusting the provider's estimate of it, which here was wrong by a factor of twenty in the worst case recorded. And decide in advance how a number is allowed to behave when it is wrong, because that behaviour, more than the average error, is what people actually feel.

---

*Related: [Operating a live product alone](running-it.md) · [Design history](design-history.md) · [Silent failures](silent-failures.md) · [all articles](README.md)*
