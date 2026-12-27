# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/), bumped by the Release workflow.

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.12] - 2026-12-27

### Fixed

- Memory growth: the date formatters are now reused instead of being created again for every date, which could fill the memory of the container over time.

## [0.1.11] - 2026-12-22

- Maintenance release, no functional change.

## [0.1.10] - 2026-12-21

- Docs: « Gas contract (Gazpar) » section: why the coefficient must stay fixed —
  Gladys counts a rise of the index in full and ignores a drop, so the gaps of a
  moving coefficient add up instead of cancelling out.

## [0.1.9] - 2026-12-20

- Docs: « Gas contract (Gazpar) » section: « No recent value » shows after
  Gladys' « Time to expiry of a state » (48 h by default, adjustable in
  Settings > System), not after a fixed 48 h.

## [0.1.8] - 2026-12-19

- Docs: « Gas contract (Gazpar) » section: run the scene on a daily
  scheduled trigger and read the Gazpar index with « Get device value ».
  Gazpar publishes dated values, and Gladys starts no scene for a dated
  value, so a « changes value » trigger never fired.

## [0.1.7] - 2026-12-17

- Docs: the gas conversion coefficient depends on the town and on the gas
  supplied (about 10.7 to 12.8 with H gas, 9.5 to 10.5 with B gas): take it
  from your bill or your GRDF customer area.

## [0.1.6] - 2026-12-17

- Docs: new « What the calculation covers » section: the costs are an
  estimate to follow the consumption, not a tool to check the bills; what is
  covered and what is not.

## [0.1.5] - 2026-12-16

- Docs: « Gas contract (Gazpar) » section: type the conversion coefficient
  into the formula instead of taking the one the Gazpar integration
  publishes, and explain that a value counts on the day it reaches Gladys
  (GRDF data often comes two days late).

## [0.1.4] - 2026-11-28

- Docs: new « Gas contract (Gazpar) » section: use a Base template for a
  fixed-price gas offer, and feed a kWh MQTT index from the Gazpar m³ index
  with a scene.
- Docs: new « Price change » section explaining how to apply a TotalEnergies
  price change, retroactive included (end the old contract, start a new one).

## [0.1.3] - 2026-11-16

- Maintenance release, no functional change.

## [0.1.2] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [0.1.1] - 2026-11-16

- Maintenance release, no functional change.

## [0.1.0] - 2026-10-25

### Added

- Store catalog: search keywords (Heures Eco, Charge'Heures, Fixe 2 ans, Direct Énergie,
  heures creuses…) and the country (France), so the integration is easier to find and is
  listed for French installations.

### Changed

- Gladys 5.3.0 or later is now required (keywords and countries in the store catalog).
- Gladys integration SDK 0.16.

## [0.0.2] - 2026-10-23

- Maintenance release, no functional change.

## [0.0.1] - 2026-10-16

### Added

- TotalEnergies contract templates in the Gladys energy monitoring (Energy >
  Contracts): Access, Heures Eco and Fixe 2 ans (Base and HP/HC),
  Charge'Heures (HP/HC/HSC), Heures Eco+ (HP/HC/HV with Éclair days), and a
  Base and an HP/HC template for any other offer. Prices pre-filled from the
  1 October 2026 grid (9 kVA, incl. taxes), editable per contract.
- The `eclair-days` tariff calendar: the Éclair days of Heures Eco+, declared
  from the Configuration screen, a scene or the dashboard, read by Gladys to
  price the vigilance hours.
- One device per contract with its current kWh price and tariff period.
- Scene triggers: tariff period changed, vigilance hours soon, Éclair day
  announced. Scene actions: read the current tariff, declare an Éclair day.
- Dashboard widgets: TotalEnergies tariff (period, price, next change, next
  24 hours) and Éclair days (season count, declare, cancel).
- Configuration actions: show my contracts, declare and cancel an Éclair day.
- English, French, German and Spanish texts and documentation.
- CI (format, lint, tests on Node 22 and 24, Docker build, store checks), the
  Release workflow, multi-arch image build, GitHub Releases, Dependabot.
- `SECURITY.md`, `CLAUDE.md`.

[Unreleased]: https://github.com/prohand/gladys-totalenergies/compare/v0.1.12...HEAD
[0.1.12]: https://github.com/prohand/gladys-totalenergies/compare/v0.1.11...v0.1.12
[0.1.11]: https://github.com/prohand/gladys-totalenergies/compare/v0.1.10...v0.1.11
[0.1.10]: https://github.com/prohand/gladys-totalenergies/compare/v0.1.9...v0.1.10
[0.1.9]: https://github.com/prohand/gladys-totalenergies/compare/v0.1.8...v0.1.9
[0.1.8]: https://github.com/prohand/gladys-totalenergies/compare/v0.1.7...v0.1.8
[0.1.7]: https://github.com/prohand/gladys-totalenergies/compare/v0.1.6...v0.1.7
[0.1.6]: https://github.com/prohand/gladys-totalenergies/compare/v0.1.5...v0.1.6
[0.1.5]: https://github.com/prohand/gladys-totalenergies/compare/v0.1.4...v0.1.5
[0.1.4]: https://github.com/prohand/gladys-totalenergies/compare/v0.1.3...v0.1.4
[0.1.3]: https://github.com/prohand/gladys-totalenergies/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/prohand/gladys-totalenergies/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/prohand/gladys-totalenergies/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/prohand/gladys-totalenergies/compare/v0.0.2...v0.1.0
[0.0.2]: https://github.com/prohand/gladys-totalenergies/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/prohand/gladys-totalenergies/releases/tag/v0.0.1
