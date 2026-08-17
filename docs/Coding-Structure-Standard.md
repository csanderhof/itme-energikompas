# Coding & Structure Standard

**Document:** Coding & Structure Standard
**Version:** 1.2.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Last Updated:** 2026-07-31

---

# Purpose

This document defines the coding conventions, repository structure and
configuration standards used throughout the ITME EnergiKompas project.

Its purpose is to ensure that all project components remain readable,
consistent, maintainable and easy to extend.

---

# Guiding Principles

All implementation should follow these principles:

- Documentation First
- One Feature – One Responsibility
- Official Home Assistant Components
- Stable ITME EnergiKompas Entity Abstraction
- Dashboard Without Business Logic
- Readability Before Cleverness
- Reuse Before Duplication

---

# Repository Structure

```text
ITME EnergiKompas/
│
├── README.md
├── CHANGELOG.md
├── RELEASES.md
├── LICENSE
│
├── docs/
├── adr/
├── implementation/
├── dashboard/
├── packages/
├── automations/
├── scripts/
└── tests/
```

Each directory has a single, well-defined responsibility.

---

# Naming Standards

## Files

Use lowercase filenames with hyphens.

Examples:

```text
energy-dashboard.yaml
ev-settings.yaml
notification-engine.yaml
```

Markdown documents use Title-Case where appropriate:

```text
Development-Handbook.md
Project-Architecture.md
Roadmap.md
```

---

## Entity IDs

Project-owned entities use the `itme_energikompas_` prefix.

Examples:

```text
sensor.itme_energikompas_current_price
sensor.itme_energikompas_health_score
binary_sensor.itme_energikompas_online
input_number.itme_energikompas_ev_batterikapacitet
input_number.itme_energikompas_ev_oplad_med
input_boolean.itme_energikompas_notification_enable
```

Do not expose vendor-specific entities directly to dashboards when a
normalized ITME EnergiKompas entity exists.

---

# YAML Standards

## Formatting

- UTF-8 encoding
- Two-space indentation
- No tab characters
- Consistent key ordering
- Group related configuration together

## Section Headers

Large YAML files should use banner comments.

Example:

```yaml
##############################################################################
# EV Settings
##############################################################################
```

---

# Template Entities

Template entities should:

- Provide a stable interface.
- Perform one calculation.
- Use meaningful names.
- Avoid unnecessary dependencies.

Templates are the preferred abstraction layer between integrations and
dashboards.

---

# Dashboard Standards

Dashboard YAML shall:

- Contain presentation only.
- Use normalized ITME EnergiKompas entities.
- Avoid embedded calculations.
- Follow Dashboard Design Language v1.2.
- Prefer compact layouts.
- Use Conditional cards for progressive disclosure.

---

# Automation Standards

Each automation should implement one workflow.

Recommended structure:

1. Trigger
2. Conditions
3. Variables
4. Actions
5. Notifications

Complex workflows should be decomposed into multiple automations.

---

# Script Standards

Scripts encapsulate reusable behaviour.

Use scripts whenever identical action sequences are required by more than one
automation.

Scripts should be documented with:

- Purpose
- Inputs
- Outputs
- Side effects

---

# Helper Standards

Home Assistant helper entities are the preferred mechanism for user
configuration.

Supported helper types include:

- input_boolean
- input_datetime
- input_number
- input_select
- input_text

Each helper should represent exactly one configurable value.

---

# Comments

Comments explain **why**, not **what**.

Good:

```yaml
# Normalize charger power to provide a stable interface.
```

Poor:

```yaml
# Set sensor value.
```

---

# Error Handling

Implementation should:

- Validate entity availability.
- Handle unavailable states gracefully.
- Use sensible default values where appropriate.
- Avoid hidden failures.

---

# Code Reuse

Before adding:

- a new template
- a new helper
- a new automation
- a new script

verify that equivalent functionality does not already exist.

---

# Review Checklist

Before merging changes verify:

- Naming follows project conventions.
- File placement is correct.
- YAML validates.
- Dashboard renders correctly.
- Documentation updated.
- Roadmap updated (if applicable).
- CHANGELOG updated (if applicable).
- Definition of Done satisfied.

---

# Related Documents

- README.md
- Development-Handbook.md
- Project-Architecture.md
- Dashboard-Design-Language.md
- Roadmap.md
- CHANGELOG.md

---

# Change History

| Version | Date | Description |
|----------|------------|--------------------------------------------------------------|
| 1.2.0 | 2026-07-31 | Updated coding and repository standards for ITME EnergiKompas Release 1.2. |
