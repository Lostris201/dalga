# Contributing to Dalga

Thanks for wanting to help. Dalga is a small project with a few strict rules, because the session log is meant to be a trustworthy long-term record that someone might take to their neurologist.

## Before you start

1. Read `docs/superpowers/specs/2026-07-11-dalga-design.md`. It is the source of truth for every constant, schema and screen.
2. For anything larger than a small fix, open an issue first so we can agree on the approach.

## Rules that protect the data

These are not style preferences. A pull request that breaks one won't be merged.

- **DeviceMotion, never Accelerometer.** Everything is in m/s². Accelerometer reports g's and silently breaks every tuned constant.
- **Tuned constants don't change without discussion.** Gravity EMA α=0.02, envelope rise 0.25 / fall 0.06, turbulence `min(1,(env/sens)^0.8)`, breath 4/2/7.5 s. They were tuned against real tremor. If you think one is wrong, open an issue with your evidence.
- **Recording is unconditional.** When sensors work, every session is recorded in every mode. Modes change only what is shown.
- **No caps, ever.** No row limits, no pruning, no "keep the last N".
- **Schema changes go through a new numbered migration.** Never edit an existing one.
- **No network calls.** No analytics, crash reporting or remote config. All data stays on the device.
- **No medical claims.** Copy says "companion" and "relaxation". Never "treats", "reduces tremor", "therapy" or "diagnosis".
- **English and Turkish** for every user-facing string.

## Code

- Signal modules in `src/signal/` are pure TypeScript with tests. Write the failing test first.
- `npm test` and `npx tsc --noEmit` must pass.
- Check anything sensor-, Skia- or audio-related on a real device (`npx expo run:android`) and say in the PR what you tested on.
- One focused change per pull request.

## Licensing of contributions

Dalga is licensed under GPL-3.0. By opening a pull request you agree that your contribution is licensed under GPL-3.0 too. Sign off each commit to confirm you have the right to submit it ([Developer Certificate of Origin](https://developercertificate.org/)):

```bash
git commit -s -m "your message"
```

## Testing on real hands

If you live with tremor and want to help test, open an issue titled "Tester". Testing on real hands is the most valuable contribution the project can get. Please don't post health details publicly; say only what you're comfortable sharing.
