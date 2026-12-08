# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of GO Transit (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-11-19

### Added

- First version: next departures of up to 6 GO Transit stations (minutes to wait, line, delay or
  cancellation, platform, one-line board), service alerts of the watched lines, from the official
  GO API of Metrolinx with the user's own key.
- Scene triggers "GO departure delayed" and "New GO service alert", dashboard widget "GO
  departures", "Test the key" and "Find a stop" buttons.
- Limits kept for the key: one call at a time, 450 calls per hour, pause on 429/5xx/timeout,
  refusal kept without the key.
- `countries: ["CA"]` in the manifest (requires Gladys 5.3.0 or later).

[Unreleased]: https://github.com/LM1LC3N7/gladys-go-transit/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-go-transit/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-go-transit/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-go-transit/releases/tag/v0.1.1
