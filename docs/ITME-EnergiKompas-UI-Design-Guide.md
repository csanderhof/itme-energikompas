# ITME EnergiKompas UI Design Guide

> **Historical metadata:**
> This guide originated during the period when ITME EnergiKompas was developed under the former project name **SaveEye**. Historical release metadata is preserved for accuracy.


**Document:** ITME EnergiKompas UI Design Guide
**Version:** 2.0.0
**SaveEye Release:** 1.2
**Status:** Active
**Last Updated:** 2026-08-01

---

# Purpose

This document defines the visual and structural rules used by ITME EnergiKompas
dashboards.

The guide supplements:

- `Dashboard-Design-Language.md`
- `Coding-Structure-Standard.md`
- `Development-Handbook.md`

Its purpose is to keep dashboard views compact, consistent, modular and easy
to maintain.

---

# Core Principles

ITME EnergiKompas dashboards shall follow these principles:

- Information before decoration
- One view, one primary purpose
- Compact desktop-first layout
- Consistent section hierarchy
- Reusable modular card files
- Business logic outside dashboard YAML
- Developer information separated from normal user information
- No duplicated information without a clear operational reason

---

# Dashboard Hierarchy

Information shall normally be presented in this order:

1. Current status
2. Important actions
3. Planning or calculated results
4. Supporting engine data
5. Developer diagnostics
6. Historical information

The most important information should be visible without scrolling on a
1920×1080 desktop display whenever practical.

---

# Grid Standard

## Desktop

Preferred layout:

```text
┌────────────────────────┬────────────────────────┐
│ Primary status         │ Primary planning       │
├────────────────────────┼────────────────────────┤
│ Supporting engine A    │ Supporting engine B    │
├────────────────────────┼────────────────────────┤
│ External data          │ Developer diagnostics  │
└────────────────────────┴────────────────────────┘
```

Rules:

- Use two columns for operational and diagnostic views.
- Use three columns only for dense settings pages.
- Avoid placing one very tall section next to a nearly empty section.
- Group cards so adjacent sections have approximately similar visual weight.
- Avoid isolated full-width buttons when a compact action card is sufficient.

## Tablet and Mobile

- Sections may stack vertically.
- Information hierarchy must remain unchanged.
- No essential function may depend on desktop-only placement.

---

# Modular Card Structure

Every reusable card shall be stored in a separate YAML file.

Example:

```text
dashboard/
├── views/
│   └── 02_diagnostics.yaml
└── cards/
    └── diagnostics/
        ├── mqtt_status.yaml
        ├── ev_plan_overview.yaml
        ├── ev_plan_schedule.yaml
        ├── ev_engine_calculation.yaml
        ├── ev_engine_window.yaml
        ├── ev_nordpool_cache.yaml
        ├── ev_planner_diagnostics.yaml
        └── ev_recalculate.yaml
```

Views shall primarily contain:

- section definitions
- headings
- `!include` references

Views should not contain large embedded card configurations.

---

# Component Types

## Status Card

Purpose:

- Show a small set of current operational states.
- Answer whether a subsystem is ready, active or unavailable.

Recommended content:

- 3–5 entities
- concise labels
- consistent icons

---

## Planning Card

Purpose:

- Show calculated start, end, duration and status.
- Present results from a planning engine.

Recommended content:

- plan status
- planned start
- planned end
- duration
- readiness

---

## KPI Card

Purpose:

- Show numeric values that support a decision.

Examples:

- required energy
- estimated cost
- average price
- available charging time

Recommended content:

- no more than 4–5 related values
- units displayed consistently
- rounded values for presentation

---

## Action Card

Purpose:

- Perform one explicit user action.

Examples:

- Recalculate charging plan
- Refresh source data

Rules:

- Action name must describe the result.
- Use a clear Material Design icon.
- Keep the action close to the information it affects.
- Do not mix unrelated actions in one card.

---

## Engine Card

Purpose:

- Show inputs and outputs from one internal ITME EnergiKompas engine.

Examples:

- EV Calculation Engine
- Charging Window Engine
- Charging Planner

Rules:

- One engine per card.
- Show only values useful for troubleshooting.
- Do not repeat all user-facing values.

---

## Developer Diagnostics Card

Purpose:

- Show internal counters, cache state and calculation metadata.

Rules:

- Keep it outside normal user-facing views.
- Format dictionaries and attributes into readable lines.
- Do not display large raw JSON structures by default.
- Large interval lists remain available in Developer Tools.

---

# Card Density

Recommended maximum:

| Card type | Recommended rows |
|---|---:|
| Status | 4 |
| Planning | 5 |
| KPI | 5 |
| Engine | 5 |
| Developer diagnostics | 8 concise lines |
| Action | 1 primary action |

Longer information shall be split into a separate card.

---

# Headings

Section headings shall:

- use a short functional name
- use one consistent icon
- not repeat the title of the first card unnecessarily

Examples:

- `MQTT Health`
- `EV Charging`
- `EV Engines`
- `Nord Pool & Developer`

---

# Icons

Material Design Icons shall be used consistently.

| Area | Icon |
|---|---|
| MQTT | `mdi:access-point-network` |
| Diagnostics | `mdi:stethoscope` |
| EV | `mdi:car-electric` |
| Charging plan | `mdi:calendar-clock` |
| Calculation engine | `mdi:calculator-variant-outline` |
| Charging window | `mdi:calendar-range` |
| Nord Pool | `mdi:transmission-tower` |
| Developer data | `mdi:code-json` |
| Recalculate | `mdi:refresh` |

Icons communicate function and shall not be used only as decoration.

---

# Status Language

Use short, user-readable states.

Preferred examples:

- Ready
- Waiting for planned start
- Charging period active
- Completed
- Missing price data
- Deadline cannot be reached
- Invalid configuration

Technical status text may be shown in Diagnostics but not as the primary status
on normal user views.

---

# Numeric Presentation

Dashboard values shall be rounded for readability.

Examples:

- Energy: `13.04 kWh`
- Duration: `3 h 37 min`
- Cost: `23.10 DKK`
- Average price: `1.77 DKK/kWh`

Internal calculations may use higher precision than the displayed value.

---

# Developer Data

Large internal attributes such as:

- selected price intervals
- raw Nord Pool periods
- full planner JSON

shall remain available in Home Assistant Developer Tools.

The Diagnostics dashboard shall show only concise summaries such as:

- periods today
- periods tomorrow
- candidate windows
- complete windows
- exact required minutes
- tomorrow cache ready

---

# Responsive Behaviour

- Desktop is the design reference.
- Tablet preserves two-column layouts where space permits.
- Mobile stacks cards vertically.
- No card shall require a fixed pixel width.
- Avoid screen-specific layout hacks.

---

# Review Checklist

Before approving a dashboard change, verify:

- Cards are stored in separate files.
- The view contains mainly headings and includes.
- Information is not duplicated unnecessarily.
- Adjacent sections have balanced visual weight.
- No large raw dictionary is displayed directly.
- Actions are placed near related status information.
- Entity names and icons follow project standards.
- The view remains usable on desktop, tablet and mobile.

---

# UI Cleanup Milestone

A later project milestone named **UI Cleanup & Dashboard Refactoring** shall:

- review all ITME EnergiKompas views
- align spacing and headings
- balance card and section heights
- remove duplicated information
- convert suitable entity lists into status or KPI cards
- standardize icons and terminology
- establish a reusable component library
- verify tablet and mobile behaviour

This milestone shall be completed after the planned Release 1.2 functionality
and before the Release 1.3 user-interface freeze.

---

# Related Documents

- `Dashboard-Design-Language.md`
- `Coding-Structure-Standard.md`
- `Development-Handbook.md`
- `Roadmap.md`

---

# Change History

| Version | Date | Description |
|---|---|---|
| 1.0.0 | 2026-08-01 | Initial SaveEye UI component, grid and modular card standard. |

---

# Dashboard UX v2.0

The shared Dashboard UX v2.0 structure is locked:

```text
Status
Primary information
Supporting status
Actions
```

System Status must contain operational information only. Wi-Fi RSSI, raw MQTT
data, cache internals and developer fields belong in Diagnostics.

# Change History

| Version | Date | Description |
|---|---|---|
| 2.0.0 | 2026-08-03 | Added the locked Dashboard UX v2.0 hierarchy and System Status separation rules. |
