# Project Architecture

**Document:** Project Architecture
**Version:** 1.2.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Last Updated:** 2026-07-31

---

# Purpose

This document provides a high-level overview of the ITME EnergiKompas software
architecture and explains how the major subsystems interact.

It complements the Developer Handbook by focusing on architectural structure
rather than development workflow.

---

# Architectural Goals

- Modular design
- Separation of concerns
- Stable entity abstraction
- Dashboard independence
- Documentation-first development
- Official Home Assistant components whenever practical

---

# System Overview

```text
                 Home Assistant
                        │
        ┌───────────────┴───────────────┐
        │                               │
 Source Integrations            User Configuration
        │                               │
        └───────────────┬───────────────┘
                        │
                  ITME EnergiKompas Core
                        │
      ┌─────────┬──────────┬──────────┬──────────┐
      │         │          │          │
   Energy    Health       EV    Notifications
      │         │          │          │
      └─────────┴──────────┴──────────┘
                        │
                  Dashboard Layer
```

---

# Core Modules

## Energy Engine

Responsible for energy measurements, prices, tariffs and statistics.

## Health Engine

Responsible for diagnostics, communication quality and health scoring.

## EV Engine

Responsible for EV profile, charging calculations, availability schedules and
future Smart Charging.

## Notification Engine

Responsible for user-facing notifications generated from normalized ITME EnergiKompas
entities.

---

# Dashboard Layer

The dashboard is divided into dedicated operational views:

- System Status
- Diagnostics
- Health
- Energy
- EV
- Settings

The dashboard presents information only. Business logic belongs to templates
and automations.

---

# Data Flow

```text
Integration
      │
      ▼
Template Entity
      │
      ▼
Normalized ITME EnergiKompas Entity
      │
 ┌────┴─────────────┐
 ▼                  ▼
Dashboard      Automation
```

---

# Design Decisions

- Stable ITME EnergiKompas entity names shield dashboards from integration changes.
- Configuration is stored in Home Assistant helper entities.
- Documentation evolves together with implementation.
- Features are completed according to the Definition of Done.

---

# Related Documents

- README.md
- Development-Handbook.md
- Dashboard-Design-Language.md
- Coding-Structure-Standard.md
- Roadmap.md
