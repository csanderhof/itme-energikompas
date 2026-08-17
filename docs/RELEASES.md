# RELEASES

**Project:** ITME EnergiKompas
**Document Version:** 1.2.3
**Maintained Since:** 2026-07-31

---

# Purpose

This document provides a high-level summary of every official ITME EnergiKompas release.

Unlike `CHANGELOG.md`, which records individual changes, this document
describes the overall objectives, scope and outcome of each release.

---

# Release Naming

ITME EnergiKompas follows Semantic Versioning:

```text
MAJOR.MINOR.PATCH
```

Example:

- 1.2.0 — New functionality or documentation milestone
- 1.2.1 — Bug fix or documentation update
- 1.3.0 — New feature set
- 2.0.0 — Major architectural milestone

---

# Release 1.2.0

**Release Name:** Documentation Foundation

**Release Date:** 2026-07-31

## Objectives

- Establish a professional documentation framework.
- Define the project architecture.
- Standardize dashboard design.
- Standardize coding conventions.
- Prepare the EV charging architecture.
- Create a GitHub-ready project structure.

## Major Deliverables

### Documentation

- README.md
- Developer Handbook
- Project Architecture
- Roadmap
- Dashboard Design Language
- Coding & Structure Standard
- CHANGELOG
- RELEASES

### Dashboard

- System Status
- Diagnostics
- Health
- Energy
- EV
- Settings

### EV

- EV profile abstraction
- Required charge percentage
- Weekly availability schedule
- Charging deadline
- Normalized EV entities

### Architecture

- Modular subsystem separation
- Stable ITME EnergiKompas entity abstraction
- Dashboard without business logic
- Markdown-first documentation

## Release Status

**Completed**

---


## Release 1.2.1 — EV Stability Update

**Implementation Version:** 1.15.0
**Date:** 2026-08-03

- Stable completed-plan lifecycle
- Completed-plan snapshot retention
- Consistent post-charge dashboard status
- Stable N1003 completion notification
- Localized lifecycle diagnostics


## ITME EnergiKompas 1.16.0 — System Status UX v2.0

**Date:** 2026-08-03
**Status:** Ready for validation

- Locked Dashboard UX v2.0 design principles
- Complete redesign of Dashboard 01
- Five-second operational overview
- Modular official Home Assistant cards
- No business-logic or entity-ID changes


## ITME EnergiKompas 1.16.1 — System Status Correction

**Date:** 2026-08-03
**Status:** Ready for validation

- Native System Overview cards
- Missing entity removed
- Home Assistant 2026.5 trigger-template compatibility
- Documentation location clarified


## ITME EnergiKompas 1.17.0 — Diagnostics UX v2.0

**Date:** 2026-08-03
**Status:** Ready for validation

- Desktop-first two-column Diagnostics dashboard
- Six focused technical sections
- Consolidated Notification Engine
- Compact Planner Diagnostics
- No changes to charging or notification logic


## ITME EnergiKompas 1.17.2 — Diagnostics UX Polish

**Date:** 2026-08-03
**Status:** Ready for validation

- Persistent desktop columns
- Data Sources diagnostics
- Correct Planner counters
- Local Charging Window timestamps
- No template or engine changes

# Planned Release 1.3.0

**Working Title:** Smart Charging

## Planned Scope

- Charging Window Calculation
- Cheapest Charging Period Selection
- Automatic EV charging
- Smart Charging Engine
- Dashboard UX Cleanup
- Shared dashboard card library

**Status:** Planned

---

# Planned Release 1.4.0

**Working Title:** Advanced Energy

## Planned Scope

- Solar production support
- Forecast engine
- Charging efficiency model
- Advanced analytics
- Historical charging reports

**Status:** Planned

---

# Long-Term Vision

Future major milestones may include:

- Public GitHub repository
- Installation package
- Automated testing
- GitHub Actions CI
- User Guide
- Administrator Guide
- Public documentation website

---

# Release Policy

Every official release shall include:

- Updated implementation
- Updated documentation
- Updated roadmap
- Updated changelog
- Successful Home Assistant validation
- Completed Definition of Done

---

# Related Documents

- README.md
- CHANGELOG.md
- Roadmap.md
- Development-Handbook.md
- Project-Architecture.md

---

# Version History

| Version | Date | Description |
|----------|------------|-------------------------------------------|
| 1.2.0 | 2026-07-31 | Initial release overview document |
