# Race Readiness Calculator

A concept lead-magnet tool for [aitrainingplan.app](https://aitrainingplan.app), built in a 25-minute timed exercise.

**Live:** https://kumail786.github.io/race-readiness-calculator/

## What it does

Most race-time calculators stop at the prediction. This one answers the question that actually matters: *will your body show up ready?*

1. **Prediction** — Riegel's endurance model (`T₂ = T₁ × (D₂/D₁)^1.06`) projects a recent race result to the target distance.
2. **Form check** — your last 6 weeks of training hours run through the Banister/Coggan impulse-response approximation: CTL (fitness, 42-day exponentially-weighted average of daily load), ATL (fatigue, 7-day), TSB = CTL − ATL.
3. **Verdict** — the TSB/CTL band produces a readiness verdict (race ready / carrying fatigue / overreached / too fresh / base too thin) with a plain-English explanation, and nudges the prediction by at most ±1.5% — deliberately modest, because form should tint a prediction, not fabricate one.

This mirrors aitrainingplan.app's own vocabulary (CTL/ATL/TSB load tracking, race prediction), so it works as a public teaser for the paid product: the calculator gives the one-shot heuristic, the product does it daily from real Garmin/Strava data.

## Deliberate technical choices

- **Zero dependencies, one file** — a lead magnet must load instantly and be embeddable anywhere; no framework survives that trade-off better than vanilla JS.
- **Weekly hours × intensity → TSS approximation** — real TSS needs power/HR data the visitor doesn't have at hand; hours + a three-level intensity select is the honest fidelity ceiling for a form input, and the copy says so.
- **CTL seeded at week-1 steady state** — with only 6 weeks of input, seeding from zero would systematically understate fitness and mislabel everyone "base too thin".
- **Capped ±1.5% form adjustment** — the tool is labeled an honest heuristic; small nudges keep it defensible.

*Independent concept — not affiliated with aitrainingplan.app.*
