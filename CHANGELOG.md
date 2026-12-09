# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Trademark notice (owner named, unofficial, not affiliated; no logo on the cover)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Fixed

- Test helper: certificate serial numbers are always valid DER (a test failed about once in 100 runs).

## [0.1.1] - 2026-10-29

### Added

- First version: an SMA EV Charger or eCharger read over its local web API
  (HTTPS, certificate pinned at the first connection): state, charging mode,
  power, current and voltage per phase, energy index (guarded) and energy of
  the session, charge current limit.
- "Stop charging" always available; "Start charging", the charging mode and
  the charging current behind an option, off by default.
- "Test the connection", "Accept the held index" and "Trust the new
  certificate" buttons.
- A stop not applied (charger unreachable, 429 or 5xx, refused credentials)
  is kept and sent again every 30 seconds until the charger takes it.

[Unreleased]: https://github.com/LM1LC3N7/gladys-sma-ev-charger/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-sma-ev-charger/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-sma-ev-charger/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-sma-ev-charger/releases/tag/v0.1.1
