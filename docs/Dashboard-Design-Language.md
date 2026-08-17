# Dashboard Design Language

**Document:** Dashboard Design Language
**Version:** 2.0.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Last Updated:** 2026-07-31

---

# Purpose

This document defines the visual and structural design language for all
ITME EnergiKompas dashboard views. It establishes a consistent user experience and
ensures future dashboard modules follow the same principles.

---

# Design Goals

Every dashboard shall be:

- Easy to understand
- Fast to read
- Consistent
- Compact
- Professional
- Maintainable
- Desktop-first

A user should understand the overall system state within **5 seconds**.

---

# Core Principles

## One View – One Purpose

Each dashboard view has one primary responsibility.

| View | Purpose |
|------|---------|
| System Status | Operational overview |
| Diagnostics | Troubleshooting |
| Health | Health and quality |
| Energy | Consumption and prices |
| EV | Vehicle information |
| Settings | Configuration |

Views should complement—not duplicate—each other.

---

## Information Hierarchy

Every view should answer:

1. What is happening now?
2. Why is it happening?
3. What action is required?
4. How has it changed over time?

---

# Layout Standard

Desktop is the reference platform.

Preferred layout:

```text
┌──────────────────────┬──────────────────────┐
│ Current Status       │ History / Trends     │
├──────────────────────┼──────────────────────┤
│ Indicators           │ Supporting Data      │
├──────────────────────┴──────────────────────┤
│ Additional Information                       │
└──────────────────────────────────────────────┘
```

Use:

- Two columns for operational views.
- Three columns where it improves configuration density (e.g. Settings).

---

# Compact Design

Compact design is preferred over large empty spaces.

Guidelines:

- Group related controls.
- Reduce vertical whitespace.
- Use horizontal tile groups.
- Hide advanced options until needed.
- Avoid duplicate information.
- Prefer concise section titles.

---

# Progressive Disclosure

Advanced settings should only appear when relevant.

Examples:

- Notification settings are only visible when notifications are enabled.
- EV scheduling options appear only when EV charging is enabled.
- Future Smart Charging settings are hidden until supported.

---

# Card Selection

Preferred Home Assistant cards:

- Tile
- Entities
- Gauge
- Statistics
- History Graph
- Conditional
- Markdown (documentation/help only)

Avoid unnecessary custom cards.

---

# Icons

Use Material Design Icons consistently.

| Area | Icon |
|------|------|
| Energy | mdi:lightning-bolt |
| Health | mdi:heart-pulse |
| Diagnostics | mdi:stethoscope |
| EV | mdi:car-electric |
| Settings | mdi:cog |
| Notifications | mdi:bell |
| Timer | mdi:timer-outline |

Icons communicate function, not decoration.

---

# Color Language

| Color | Meaning |
|-------|---------|
| Green | Normal |
| Yellow | Observation |
| Orange | Warning |
| Red | Critical |

Status colors shall have identical meaning across all dashboard views.

---

# Dashboard Rules

- Dashboards present information only.
- Business logic belongs in templates and automations.
- Use normalized ITME EnergiKompas entities.
- Keep navigation consistent.
- Maintain identical spacing and section ordering where practical.

---

# Settings View

Settings are divided into:

1. ITME EnergiKompas
2. EV
3. Notifications
4. Nord Pool
5. System

Only ITME EnergiKompas-owned settings are edited directly.

External integrations should be configured through their own Home Assistant
configuration pages, with guidance provided by ITME EnergiKompas where appropriate.

---

# UX Consistency

Every new dashboard feature should preserve:

- Visual consistency
- Predictable navigation
- Stable terminology
- Compact presentation
- Desktop-first usability

---

# Future UX Roadmap

Planned improvements:

- Shared dashboard card library
- Dashboard UX Cleanup & Compact Style
- Responsive fine-tuning
- Analytics dashboards
- Forecast visualizations

---

# Related Documents

- README.md
- Development-Handbook.md
- Project-Architecture.md
- Coding-Structure-Standard.md
- Roadmap.md
- ADR-003 Dashboard Design Language

---

# Change History

| Version | Date | Description |
|----------|------------|----------------------------------------------|
| 1.2.0 | 2026-07-31 | Updated design language reflecting ITME EnergiKompas Release 1.2 dashboard architecture and compact UX principles. |

---

# Dashboard UX v2.0 Hierarchy

Operational dashboards shall use this order:

1. Status
2. Primary information
3. Supporting status
4. Actions
5. Details or history

Technical diagnostics shall not be placed on the System Status view merely
because the data is available.

# Change History

| Version | Date | Description |
|---|---|---|
| 2.0.0 | 2026-08-03 | Locked Dashboard UX v2.0 and the five-second operational hierarchy. |
