# CHANGELOG

> **Historical note:**
> Releases recorded before ITME EnergiKompas v1.0.0 were developed under the former project name **SaveEye**. Historical names and `saveeye_*` identifiers are preserved in older changelog entries.


All notable changes to the ITME EnergiKompas project are documented in this file.

This project follows the principles of **Semantic Versioning** and keeps
documentation, architecture and implementation synchronized for every release.

---

# [Unreleased]

## Changed

### Diagnostics UX v2.0.2 — 1.17.2

- Removed duplicated System Health from Diagnostics.
- Added technical Data Sources diagnostics.
- Changed to two persistent desktop columns.
- Corrected nested Charging Planner diagnostics values.
- Displayed Charging Window timestamps in local date/time.
- Reduced empty space caused by unequal card heights.


### Diagnostics UX v2.0 — 1.17.0

- Redesigned Diagnostics as a desktop-first two-column service view.
- Consolidated six technical areas into a consistent layout.
- Removed duplicated EV plan and schedule information.
- Combined notification status and details into one component.
- Separated component health, decision logic, lifecycle and planner analysis.
- Added complete Diagnostics UX documentation.


### System Status 1.16.1

- Replaced the System Overview Markdown table with native Home Assistant cards.
- Removed the non-existent `sensor.saveeye_belastningsniveau` dependency.
- Added a notification-delivery sensor to satisfy Home Assistant 2026.5
  trigger-template validation.
- Documented `/config/saveeye/docs/` as the recommended documentation path.


### Dashboard UX v2.0 and System Status 1.16.0

- Locked the common five-second dashboard information hierarchy.
- Redesigned Dashboard 01 as a user-facing operational overview.
- Removed Wi-Fi and raw MQTT diagnostics from System Status.
- Added system overview, current energy, quick status and quick actions modules.
- Added Dashboard UX v2.0 and System Status implementation documentation.


### EV UI Polish 1.15.1

- Simplified lifecycle diagnostics and removed long plan IDs from normal view.
- Improved Planner Diagnostics for active and completed states.
- Clarified latest-notification labels and local time presentation.
- No EV charging or notification logic changed.


### EV Stability Release 1.15.0

- Retained `COMPLETED` lifecycle state until a distinct new plan exists.
- Added completed-plan snapshots for start, end and estimated cost.
- Prevented temporary Planner errors from replacing completed-plan status.
- Stabilized Decision Engine output after charging completion.
- Improved lifecycle diagnostics and local-time presentation.


### EV Charging Planner v2

- Replaced the original Charging Planner core.
- Added independent normalized Nord Pool caches for today and tomorrow.
- Added use of the official tomorrow-price availability binary sensor.
- Added explicit handling when tomorrow's prices are required but unavailable.
- Added global optimization of one continuous charging session.
- Added developer diagnostics to the planned charging-start sensor.
- Preserved existing planner and Planning Summary entity IDs.

---

# [1.2.0] - 2026-07-31

## Release Name

**SaveEye Release 1.2 – Documentation Foundation**

---

## Added

### Documentation

- New GitHub-ready `README.md`
- Initial **Developer Handbook**
- `Project-Architecture.md`
- `Roadmap.md`
- `Dashboard-Design-Language.md`
- `Coding-Structure-Standard.md`
- Initial documentation package structure
- Markdown-first documentation policy

### Dashboard

Added or completed dashboard views:

- System Status
- Diagnostics
- Health
- Energy
- EV
- Settings

### Settings

Added configuration sections for:

- SaveEye
- EV Profile
- EV Source Mapping
- Notification Settings
- Nord Pool Guidance
- System Information

### Energy

Implemented:

- Energy monitoring architecture
- Utility meter integration
- Price calculation framework
- Nord Pool configuration guidance
- Configurable tariffs and taxes

### EV

Implemented:

- Vehicle profile abstraction
- Battery capacity helper
- Maximum AC charging power helper
- Weekly availability schedule
- Required charge percentage
- Charging deadline
- Normalized EV entities

### Notifications

Implemented support for:

- Enable/disable notifications
- Daily report
- High usage warning
- Cheapest charging notification
- Meter offline notification
- Configurable notification service

---

## Changed

### Dashboard UX

- Introduced compact desktop-first layout principles.
- Added progressive disclosure for advanced settings.
- Improved Settings page organization.
- Standardized icon usage.

### Documentation

- Established Markdown as the authoritative documentation format.
- Introduced documentation-first development workflow.
- Added Definition of Done requirements for documentation updates.

### Architecture

- Separated dashboard presentation from business logic.
- Formalized Energy, Health, EV and Notification modules.
- Introduced stable SaveEye entity abstraction.

---

## Planned

The following items are intentionally deferred to Release 1.3:

- Charging Window Calculation
- Cheapest Charging Period Selection
- Automatic EV charging
- Smart Charging Engine
- Dashboard UX Cleanup
- Shared dashboard card library

---

## Known Limitations

Current release limitations include:

- Smart Charging not yet implemented
- Public installer not available
- Public GitHub repository not yet published
- Installation guide pending
- User guide pending
- Administrator guide pending

---

## Migration Notes

This is the first structured documentation release.

No migration steps are required.

---

# Version History

| Version | Date | Description |
|----------|------------|----------------------------------------------|
| 1.2.0 | 2026-07-31 | Initial Documentation Foundation release |
