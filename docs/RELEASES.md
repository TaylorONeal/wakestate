# Release record

One row per build that reached a store console: version, build number, source commit, date and state. Add the row when you upload, with the commit you built from. If a fact isn't known, write "unknown" rather than guess.

Build numbers and states below were read in App Store Connect and Play Console on Dec 24, 2026. Dates are the consoles' own, in US Central time.

## iPhone (App Store)

| Version (build) | Uploaded | Source commit | State |
| --- | --- | --- | --- |
| 1.0.3 (4) | Oct 13, 2026 | Not confirmed. `main` was set to 1.0.3 (4) at `4fc7504`. | Live |
| 1.0.2 (3) | Oct 12, 2026 | `ab0f92c` | Replaced by 1.0.3 |
| 1.0.1 (2) | Oct 8, 2026 | `0acb214` | Replaced |
| 1.0.0 (1) | Oct 6, 2026 | Unknown | Replaced |

## Android (Google Play)

| Version (code) | Last updated | Source commit | State |
| --- | --- | --- | --- |
| 1.0.1 (2) | Oct 18, 2026 | Unknown | Internal testing only |
| 1.0.0 (1) | Oct 17, 2026 | Not confirmed. A signed bundle was built from `c1cb68b`. | Live |

## Next numbers

- iPhone: 1.0.4 (5) or higher.
- Android: `versionCode` 3 or higher. Play already has code 2, but `android/app/build.gradle` still says 1, so raise it before the next bundle.

Evidence for each release is in [LAUNCH.md](LAUNCH.md).
