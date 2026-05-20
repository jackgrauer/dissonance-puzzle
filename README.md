# Consonance / Dissonance Puzzle

A two-phase puzzle that exploits the asymmetry of trained musical perception.

**Live:** https://jackgrauer.github.io/dissonance-puzzle/

## What it is

Two halves of the same task, side by side:

- **Phase 1** — arrange 8 familiar 12-TET pitches into the most *consonant* sequence.
- **Phase 2** — arrange 8 microtonal pitches (irregular non-12-TET spacings) into the most *dissonant* sequence.

Scoring is Plomp–Levelt sensory roughness (Sethares 1993) summed over the first 5 harmonic partials of each tone, then summed over every adjacent pair in the arrangement. The optimal score for each phase is brute-forced across all 8! = 40 320 permutations and displayed.

## Why two phases

Trained western ears develop *categorical pitch perception* — every incoming pitch is auto-rounded to the nearest familiar 12-TET note. That makes you fast at Phase 1 (the consonance task) and slow at Phase 2, because the most-dissonant pitches live in the cracks *between* familiar notes — and your auto-rounding hides them from you.

The gap between your Phase 2 score and the computed maximum is a literal measurement of how much your training is blinding you.

## Run locally

Open `index.html` in any browser. No build, no dependencies.

## License

Public domain / do whatever.
