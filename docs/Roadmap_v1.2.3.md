# Roadmap

> **Historical document**
> This document describes the project before the migration to **ITME EnergiKompas**. Legacy `SaveEye` branding and `saveeye_*` entity IDs are intentionally preserved as historical references.


**Document:** SaveEye Roadmap
**Version:** 1.2.3
**Release:** SaveEye Release 1.2
**Status:** Active Development
**Last Updated:** 2026-08-03

---

# Purpose

This roadmap describes the planned evolution of the SaveEye project. It is a
living document that tracks completed work, current development and planned
future milestones.

---

# Guiding Principles

- Documentation First
- Modular Architecture
- Official Home Assistant Components
- Desktop-first Dashboard Design
- Stable Entity Abstraction
- Incremental Releases

---

# Release 1.2 — Documentation Foundation

## Completed

### Documentation

- README.md
- Developer Handbook
- Project Architecture
- Dashboard Design Language (v1.2 planned update)
- Coding & Structure Standard (v1.2 planned update)

### Dashboard

- System Status
- Diagnostics
- Health
- Energy
- EV
- Settings

### Energy

- Current consumption
- Historical statistics
- Utility meters
- Price calculation framework
- Nord Pool guidance

### EV

- EV profile
- Battery capacity
- Maximum AC charging power
- Weekly availability schedule
- Required charge percentage
- Charging deadline
- Normalized EV entities

### Notifications

- Enable/disable notifications
- Daily report
- High usage
- Cheapest charging
- Meter offline
- Notification service selection

---

# Current Development

## Dashboard UX v2.0 — Stable Release

Completed and user-approved:

- 01 System
- 02 Diagnostics
- 03 Health
- 04 Energy
- 05 EV
- 06 Settings

Status:

- Stable release
- Cosmetic changes frozen
- Future changes limited to defects or explicitly approved features

## Chapter 7.16 — Daily Energy Summary

Completed in SaveEye v1.21.2:

- 7.16.1 Today's consumption
- 7.16.2 Current electricity price
- 7.16.3 Cheapest continuous 3-hour period
- 7.16.4 Cheapest continuous 5-hour period
- 7.16.5 Most expensive continuous 3-hour period
- 7.16.6 Context-aware EV section
- Scheduled delivery through the shared SaveEye notification adapter

Approved notification content includes:

- today's consumption
- current total electricity price
- cheapest 3-hour window
- cheapest 5-hour window
- most expensive 3-hour window
- active EV plan or a clear explanation when no active plan exists

### Deferred improvement

The current calculation evaluates the complete calendar day. A future revision
may optionally limit the cheapest and most expensive windows to periods that
have not yet passed when the summary is generated later in the day.

# Planned for Release 1.3

## Smart Charging

- Fully automatic charging schedule
- Dynamic price optimization
- Deadline-aware scheduling
- Manual override
- Charger state monitoring

## Dashboard UX

- Compact layout improvements
- Shared card library
- Improved responsiveness
- Dashboard cleanup

---

# Planned for Release 1.4

- Solar production support
- Forecast engine
- Charging efficiency model
- Advanced analytics
- Historical charging reports

---

# Long-Term Vision

Future milestones include:

- Public GitHub repository
- Installation package
- Automated testing
- GitHub Actions CI
- User Guide
- Administrator Guide
- Troubleshooting Guide
- Public documentation website

---

# Definition of Done

A roadmap item is complete only when:

- Architecture approved
- Implementation complete
- Dashboard updated
- Documentation updated
- CHANGELOG updated
- Tested in Home Assistant
- User approved

---

# Related Documents

- README.md
- Development-Handbook.md
- Project-Architecture.md
- Dashboard-Design-Language.md
- Coding-Structure-Standard.md
- CHANGELOG.md
- RELEASES.md

---

# Change History

| Version | Date | Description |
|----------|------------|----------------------------------------------|
| 1.2.3 | 2026-08-03 | Marked Dashboard UX v2.0 as stable, completed Chapter 7.16 Daily Energy Summary v1.21.2, and added a deferred future-period-only calculation improvement. |
| 1.2.2 | 2026-08-01 | Added Charging Planner v2 price caches, global continuous-window optimization and developer diagnostics. |
| 1.2.1 | 2026-08-01 | Replaced Cheapest Charging Engine with Charging Planner and selected one continuous charging session. |
| 1.2.0 | 2026-07-31 | Initial roadmap for SaveEye Release 1.2 |
