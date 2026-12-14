# Dalga

**A night sea that moves with your hand, and goes still when you breathe.**

Dalga ("wave" in Turkish) is a free, open-source companion app for people with essential tremor. The phone's motion sensor measures your tremor in real time and turns it into a night sea: the more your hand shakes, the rougher the water. A moon guides slow, extended-exhale breathing (4 s in, 2 s hold, 7.5 s out), and as you settle, the sea settles with you.

Every session is saved on your phone as a long-term log: how strong the tremor was, what time of day it was, what you tagged (coffee, stress, sleep, and so on) and how long it had been since your last dose. You can export the log as CSV or PDF and take it to your neurologist.

> **Dalga is not a medical device.** It does not diagnose, treat, cure or reduce tremor, and it is not a substitute for medical care. It is a relaxation companion and a personal log. Talk to your doctor about your treatment.

## Status

Pre-alpha. Not on any store yet.

| Milestone | What | State |
|---|---|---|
| M1 | Expo scaffold, signal pipeline (envelope follower, turbulence, calibration, shake detector), DeviceMotion bridge | Done, not yet checked on a device |
| M2 | Skia sea scene, breath clock, session start/end | First pass done, unreviewed |
| M3 | Feedback modes, calibration flow, shake-to-launch | — |
| M4 | Audio engine | — |
| M5 | SQLite session and dose log, charts, CSV/PDF export | — |
| M6 | Onboarding, settings, full Turkish, polish | — |

Target: a Google Play closed test, Android first.

## Principles

- **Your data stays on your phone.** No account, no server, no analytics. Nothing leaves the device unless you export it yourself.
- **Recording never depends on the mode.** Whatever you choose to see (Mirror, Soft Mirror or Companion), the sensor log is always the same honest record.
- **No caps.** The log is never pruned. It is meant to grow for years.
- **Free forever.** The full app is free. A later one-time supporter purchase may unlock extra visual and sound themes. There are no subscriptions and no ads.

## Build

Requires Node 20+ and an Android phone with USB debugging (or Xcode for iOS). Skia and the audio engine aren't included in Expo Go, so you need a development build.

```bash
npm install
npm test               # unit tests for the signal modules
npx tsc --noEmit       # type check
npx expo run:android   # build and install a dev client on a USB-connected phone
```

Start with `docs/superpowers/specs/2026-07-11-dalga-design.md`, which is the full design and the source of every constant. `reference/dalga-prototype.jsx` is the web prototype the constants were tuned on.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). People who live with tremor are especially welcome: testing on real hands matters more than anything else here.

## License

The code is licensed under the **GNU General Public License v3.0** ([LICENSE](LICENSE)). You may use, study, change and share it. If you distribute a modified version, it must stay open under the same license.

Supporter themes (music stems, extra sea palettes and so on) are not part of this repository and are not covered by the GPL. See [ASSETS.md](ASSETS.md).

---

**Türkçe:** Dalga, esansiyel tremoru olan insanlar için ücretsiz ve açık kaynaklı bir eşlikçi uygulama. Telefonun hareket sensörü titremeyi gece denizine dönüştürür; nefesin yavaşladıkça deniz durulur. Tüm kayıtlar telefonunda kalır ve istersen nöroloğunla paylaşabilirsin. Tıbbi bir cihaz değildir; tedavi etmez, teşhis koymaz.
