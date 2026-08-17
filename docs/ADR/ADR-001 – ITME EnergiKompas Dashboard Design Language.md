# ADR-001 – ITME EnergiKompas Dashboard Design Language v1.0

| Status | Accepted |
|---------|----------|
| Date | 2026-07-31 |
| Version | 1.0.0 |
| Project | ITME EnergiKompas |
| Supersedes | None |

---

# Context

The ITME EnergiKompas dashboard has grown from a small Home Assistant view into a
complete monitoring platform.

Without a common design language, dashboard pages risk becoming a collection
of unrelated Home Assistant cards with different layouts, colors and
information hierarchy.

A consistent design language improves:

- usability
- readability
- maintenance
- future development

This ADR defines the visual design principles that shall be followed by all
current and future dashboard pages.

---

# Decision

The ITME EnergiKompas dashboard shall follow a common design language.

The design language applies to every dashboard page.

---

# Design Goals

The dashboard shall be:

- Easy to understand
- Fast to read
- Consistent
- Professional
- Scalable
- Maintainable

The user should understand the overall system status in less than **10
seconds**.

---

# Target Platform

Primary platform:

- Desktop (1920×1080)

Secondary platforms:

- Tablet
- Mobile

Desktop layout always has priority.

---

# Dashboard Layout

All dashboard pages shall follow the same overall structure.

```
┌────────────────────────┬────────────────────────┐
│                        │                        │
│  Current Status        │  History              │
│                        │                        │
├────────────────────────┴────────────────────────┤
│                                                 │
│            Supporting Information               │
│                                                 │
└─────────────────────────────────────────────────┘
```

Information flows from top to bottom.

---
# Dashboard Philosophy

Every dashboard page shall have one clearly defined purpose.

The preferred design philosophy is:

- One page = one purpose
- One card = one responsibility
- One entity = one representation

Configuration pages shall not duplicate monitoring information.

Monitoring pages shall not duplicate configuration options unless required for operational awareness.

# Dashboard Modules

The ITME EnergiKompas dashboard is divided into functional modules.

Current modules include:

- System Status
- Diagnostics
- Health
- Energy
- EV
- Settings

Each module owns its own cards and shall remain logically independent.

Information shall only be repeated when required to improve usability or provide operational context.

# Compact Design

Dashboard pages should minimize unused whitespace.

Information density should be increased by:

- using three-column layouts when practical
- grouping related cards
- avoiding unnecessary headings
- avoiding duplicated information
- aligning cards consistently

Compact layouts shall never reduce readability.

Desktop layouts should prioritize efficient use of available screen space while maintaining a clean and professional appearance.

# Settings Pages

Settings pages configure the system.

They shall not duplicate operational dashboards.

Operational values should only be displayed when necessary to support configuration.

Reference information is preferred over duplicated status information.

Configuration guidance may be presented as informational text when configuration is performed through standard Home Assistant integrations.

# Information Hierarchy

Every page shall answer three questions.

## 1.

What is happening now?

## 2.

Why is it happening?

## 3.

How has it developed over time?

---

# Layout Rules

Desktop pages shall use the following layout priority:

1. Three columns (preferred)
2. Two columns
3. Single column (only when necessary)

The layout shall maximize information density while preserving readability.

Large unused whitespace should be avoided.

General layout rule:

Left column

- Primary information
- Current status
- Main indicators

Center column

- Supporting information
- Configuration
- Secondary indicators

Right column

- Historical information
- Trends
- Diagnostics
- Reference information

Bottom

- Detailed graphs
- Analysis
- Supporting diagnostics

# Card Types

Preferred card types:

- Gauge
- Entities
- Tile
- History Graph

Allowed when appropriate:

- Markdown
- Statistics
- Sensor
- Conditional

Avoid unnecessary custom cards.

---

# Color Language

Green

System operating normally.

Yellow

Observation required.

Orange

Warning.

Red

Critical condition.

Status colors shall always have the same meaning.

---

# Icons

Material Design Icons (MDI) shall be used consistently throughout ITME EnergiKompas.

## Standard Icons

| Function | Icon |
|----------|------|
| Health | `mdi:heart-pulse` |
| Diagnostics | `mdi:stethoscope` |
| Communication | `mdi:wifi` |
| Energy | `mdi:lightning-bolt` |
| EV | `mdi:car-electric` |
| Settings | `mdi:cog` |
| Battery Capacity | `mdi:car-battery` |
| Maximum AC Charging Power | `mdi:ev-station` |
| Required Charging Time | `mdi:timer-outline` |
| EV Connected | `mdi:power-plug` |
| Battery Level | `mdi:battery` |
| Electricity Price | `mdi:cash` |
| Nord Pool | `mdi:transmission-tower` |
| Energy Supplier | `mdi:office-building` |
| Energinet Tariff | `mdi:transmission-tower` |
| Electricity Tax | `mdi:bank` |
| Notifications | `mdi:bell` |
| Vehicle Availability | `mdi:car-clock` |

New icons should only be introduced when no suitable standard icon already exists.


# Consistency Rules

Dashboard pages shall use:

- identical heading style
- identical spacing
- identical section ordering
- identical typography where possible

Users should immediately recognize that all pages belong to the same
application.

---

# KISS Principle

If two cards communicate nearly identical information,
one of them should be removed.

The dashboard shall prioritize clarity over quantity.

---

# Responsive Behaviour

Desktop is the design reference.

Tablet shall preserve the overall hierarchy.

Mobile may stack sections vertically.

No dashboard page shall rely on screen-specific hacks.

---

# Future Expansion

This design language is intended to support future pages including:

- Diagnostics
- Health
- Energy
- EV Smart Charging
- Settings

without changing the overall visual identity.

---

# Consequences

Positive:

- Professional appearance
- Faster navigation
- Easier maintenance
- Consistent user experience
- Simpler future development

Negative:

- Slightly less layout freedom
- Requires discipline when adding new dashboard pages

---

# Related Documents

- ITME EnergiKompas Development Handbook
- ITME EnergiKompas Coding & Structure Standard
- ADR Collection

---

# Change History

| Version | Date | Description |
|----------|------|-------------|
| 1.0.0 | 2026-07-31 | Initial version |
| 1.1.0 | 2026-07-31 | Added dashboard philosophy, dashboard modules, compact design principles, improved layout rules, settings page guidelines and official icon standard. |
