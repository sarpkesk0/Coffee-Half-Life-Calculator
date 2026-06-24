# Coffee Half-Life Calculator

**[Live Demo](https://your-username.github.io/coffee-halflife/)**

I kept reading that caffeine has a half-life of around 5-6 hours, meaning if you have a coffee at 3pm you still have a meaningful amount in your system at 9pm. I wanted to actually see that — like, put in my specific coffees for the day and see the curve, see what's left at bedtime.

Couldn't find a tool that did exactly that so I built one.

You enter when you had coffee and how much, set your bedtime, and it shows you a graph of caffeine levels over the day. It also tells you how much you'll have in your system when you try to sleep and whether that's likely to be a problem.

---

## How it works

Caffeine decays exponentially with a half-life of ~5.7 hours (average — it varies a lot person to person). The model adds a ~45 minute absorption rise to peak before the decay starts. If you had multiple coffees they stack.

```
C(t) = dose × 0.5^(t / halfLife)
```

The "sleep safe" zone on the chart is below 50 mg — that's roughly where most people stop noticing it. Above 100 mg at bedtime and you'll probably feel it.

It's an estimate. Genetics, medications, and a bunch of other things affect how fast you actually clear caffeine. The adjustable metabolism setting helps if you know you're on the faster or slower end.

## Just an HTML file

No install, no build step. Open `index.html` in a browser and it works. Chart.js loads from CDN.

```bash
git clone https://github.com/your-username/coffee-halflife
open coffee-halflife/index.html
```

## GitHub Pages

Push to a repo, go to Settings → Pages, set source to main branch / root. Done.

---

MIT License
