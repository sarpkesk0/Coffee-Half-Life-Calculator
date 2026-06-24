# ☕ Coffee Half-Life Calculator

> See exactly how long caffeine stays in your system — and whether you'll actually be able to sleep tonight.

**[Live Demo](https://your-username.github.io/coffee-halflife/)**

---

## What it does

Enter when you had coffee and how much. The app models caffeine pharmacokinetics and shows you:

- 📈 **A real-time graph** of caffeine levels in your body over the day
- 🌙 **Bedtime analysis** — exactly how much caffeine you'll have at your planned bedtime
- ⚡ **Current level** — mg in your bloodstream right now
- ⏱️ **Clearance time** — when you'll drop below the sleep-safe threshold
- 💬 **Plain-English recommendation** — should you cut off caffeine now? Push bedtime later?

## Features

- ☕ Add multiple coffees throughout the day — they stack correctly
- 🔢 Built-in library of common drinks with preset mg values (coffee, espresso, energy drinks, tea, matcha...)
- ⚗️ Custom mg entry for supplements, pre-workout, etc.
- 🧬 Adjustable metabolism speed (fast / average / slow / pregnancy)
- 📊 Interactive chart with hover tooltips
- ✅ No sign-up, no tracking, runs entirely in your browser

## The science

Caffeine follows **first-order kinetics** — it decays exponentially over time.

```
C(t) = dose × 0.5^(t / halfLife)
```

- **Half-life:** ~5.7 hours (average adult). Range: 1.5–9.5 hours depending on genetics, medications, and other factors.
- **Absorption:** Caffeine peaks in plasma ~45 minutes after consumption (modeled as a linear rise).
- **Sleep threshold:** Research suggests caffeine above ~50–100 mg reduces sleep quality for most people. The app highlights the <50 mg "sleep-safe" zone.

> ⚠️ This is an estimate. Individual metabolism varies significantly. CYP1A2 gene variants, hormonal contraceptives, smoking, and liver function all affect caffeine clearance rate.

## Running locally

```bash
git clone https://github.com/your-username/coffee-halflife
cd coffee-halflife
open index.html   # or just double-click it
```

No build step, no npm install. Pure HTML/CSS/JS + Chart.js via CDN.

## Deploying to GitHub Pages

1. Push to a GitHub repo
2. **Settings → Pages → Source: main branch / root**
3. Live at `https://your-username.github.io/coffee-halflife/`

## Tech

- **Vanilla JS** — zero frameworks
- **[Chart.js 4](https://www.chartjs.org/)** — via CDN for the caffeine decay graph
- **Custom chart plugins** — vertical "Now" and "Bedtime" marker lines, safe-zone fill

## Caffeine reference

| Drink | Caffeine |
|-------|---------|
| Drip coffee 8 oz | ~95 mg |
| Drip coffee 12 oz | ~150 mg |
| Espresso (1 shot) | ~63 mg |
| Double latte | ~126 mg |
| Red Bull 8.4 oz | ~80 mg |
| Monster 16 oz | ~160 mg |
| Matcha latte | ~70 mg |
| Black tea 8 oz | ~47 mg |
| Green tea 8 oz | ~28 mg |
| Cola 12 oz | ~34 mg |

## Possible improvements

- [ ] Local storage to remember today's coffees across page refreshes
- [ ] Shareable URL with encoded coffee data
- [ ] Alarm/notification when you're approaching a safe bedtime window
- [ ] Sensitivity quiz to personalize half-life estimate
- [ ] Export to image / share card

---

MIT License · Sources: [Caffeine pharmacokinetics review (PMID 11583562)](https://pubmed.ncbi.nlm.nih.gov/11583562/)
