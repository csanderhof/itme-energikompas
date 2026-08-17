# Roadmap

**Document:** ITME EnergiKompas Roadmap
**Version:** 1.2.8
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active Development
**Last Updated:** 2026-08-03

---

# Purpose

This roadmap describes the planned evolution of the ITME EnergiKompas project. It is a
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

## EV Automation Engine

In progress:

- Charging Window Calculation
- Charging Planner (single continuous charging session)
- Automatic Start Logic
- Automatic Stop Logic
- Deadline Validation
- Notification Integration

---



## 7.13.5.3.6 — EV Notifications

Status: **Under test**

Scope:

- Selectable notification types N1001–N1006
- Notification preferences on the Settings dashboard
- Robust detection of newly calculated or changed charging plans
- Duplicate-resistant event handling
- Persistent Home Assistant notifications
- Diagnostics for latest event, reason and pending status
- Mobile push transport deferred until a configurable notify target is selected



# Milestone — EV Stability Release 1.15.0

Status: **Under test**

- Stable `COMPLETED` lifecycle
- Completed-plan start, end and cost snapshot
- Stable post-charge Planning Summary
- Stable post-charge Decision Engine
- N1003 single-event completion handling
- Local-time lifecycle diagnostics

---


# Milestone — Dashboard UX v2.0

Status: **In progress**

- [x] Common design principles locked
- [x] 01 System Status — v1.16.1 approved
- [ ] 02 Diagnostics — v1.17.2 delivered, validation pending
- [ ] 03 Health
- [ ] 04 Energy
- [ ] 05 EV
- [ ] 06 Settings

---

# Milestone — UI Cleanup & Dashboard Refactoring

**Timing:** After completion of Release 1.2 functionality and before the
Release 1.3 UI freeze.

Planned work:

- Review every ITME EnergiKompas dashboard view.
- Apply `ITME EnergiKompas-UI-Design-Guide.md`.
- Standardize section spacing, headings and icons.
- Balance card and section heights.
- Remove duplicated information.
- Convert suitable entity lists into reusable status and KPI cards.
- Establish a shared dashboard component library.
- Verify desktop, tablet and mobile layouts.

Status: **Planned**

---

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
| 1.2.4 | 2026-08-01 | Added EV Notifications roadmap scope, robust N1001 detection and persistent Home Assistant delivery. |
| 1.2.3 | 2026-08-01 | Added ITME EnergiKompas UI Design Guide and UI Cleanup & Dashboard Refactoring milestone. |
| 1.2.2 | 2026-08-01 | Added Charging Planner v2 price caches, global continuous-window optimization and developer diagnostics. |
| 1.2.1 | 2026-08-01 | Replaced Cheapest Charging Engine with Charging Planner and selected one continuous charging session. |
| 1.2.0 | 2026-07-31 | Initial roadmap for ITME EnergiKompas Release 1.2 |


## Notification Settings Consolidation

Status: **Completed**

- Shared notification delivery settings for all ITME EnergiKompas modules
- Separate general ITME EnergiKompas and EV notification categories
- Cheapest charging moved to EV settings
- EV notifications routed through `script.itme_energikompas_send_notification`
