# 01 – Front Matter

**Document:** ITME EnergiKompas Developer Handbook
**Version:** 1.2.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Owner:** ITME EnergiKompas Project
**Last Updated:** 2026-07-31

---

# Purpose

The **ITME EnergiKompas Developer Handbook** is the primary technical reference for the
ITME EnergiKompas project.

It describes the project's architecture, development philosophy, coding
principles, documentation standards and engineering workflow.

This handbook is the authoritative reference for developers contributing to
ITME EnergiKompas.

---

# Audience

This document is intended for:

- ITME EnergiKompas developers
- Contributors
- Advanced Home Assistant users
- Technical reviewers
- Future maintainers

---

# Documentation Philosophy

ITME EnergiKompas follows a **Markdown-first** documentation strategy.

Markdown files are the authoritative source for all documentation.

Derived formats (Word/PDF) are generated from Markdown when needed.

---

# Documentation Hierarchy

```text
README.md
    │
    ├── Development-Handbook.md
    │      │
    │      ├── Coding & Structure Standard
    │      ├── Dashboard Design Language
    │      ├── Roadmap
    │      ├── ADR Collection
    │      └── Implementation Guides
    │
    └── CHANGELOG
```

---

# Project Values

ITME EnergiKompas is built around these core values:

- Documentation First
- Official Home Assistant Components
- Stable Architecture
- Modular Design
- Clear Separation of Responsibility
- Desktop-first Dashboard Design
- Maintainability over Complexity

---

# Semantic Versioning

ITME EnergiKompas uses Semantic Versioning.

```
MAJOR.MINOR.PATCH
```

Examples:

- 1.2.0 – New functionality
- 1.2.1 – Documentation improvements
- 1.3.0 – New subsystem

---

# Change History

| Version  | Date       | Description                  |
|----------|------------|------------------------------|
| 1.2.0    | 2026-07-31 | Initial Markdown edition     |

---

# 02 – Project Overview

**Document:** ITME EnergiKompas Developer Handbook
**Chapter:** 02 – Project Overview
**Version:** 1.2.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Last Updated:** 2026-07-31

---

# Purpose

This chapter introduces the ITME EnergiKompas project, its objectives, guiding
principles and long-term vision. It explains *why* ITME EnergiKompas exists and the
engineering philosophy behind its architecture.

---

# Vision

ITME EnergiKompas is a modular Home Assistant project that combines:

- Energy monitoring
- Electricity price awareness
- System diagnostics
- Health monitoring
- EV charging preparation
- Clear and maintainable dashboards

The long-term goal is to provide an operational layer on top of Home
Assistant that presents complex energy information in a simple and
actionable way.

---

# Project Goals

## Functional Goals

- Monitor household energy consumption.
- Present current and historical electricity usage.
- Integrate Nord Pool electricity prices.
- Prepare intelligent EV charging.
- Detect communication and data quality problems.
- Provide reusable dashboard modules.

## Technical Goals

- Modular architecture.
- Stable entity abstraction.
- Official Home Assistant components whenever practical.
- YAML-first configuration.
- Markdown-first documentation.
- Clear separation between configuration, logic and presentation.

---

# Project Philosophy

ITME EnergiKompas follows a number of core principles.

## Documentation First

Architecture and design decisions should be documented before or together
with implementation.

## Simplicity

Choose the simplest solution that fulfils the requirements.

## Modularity

Each module should have one clearly defined responsibility.

## Separation of Concerns

Configuration, business logic, dashboards and documentation are maintained
independently to reduce coupling.

## Long-Term Maintainability

Readable code and documentation are prioritised over short-term shortcuts.

---

# Scope

ITME EnergiKompas is responsible for:

- Dashboard presentation
- User configuration
- Template entities
- Health evaluation
- Notification logic
- EV charging planning
- Documentation

ITME EnergiKompas is **not** intended to replace:

- Home Assistant Energy Dashboard
- EV charger firmware
- Electrical safety mechanisms
- Vendor-specific integrations

---

# Target Platform

Primary platform:

- Home Assistant

Primary development platform:

- Desktop (1920×1080)

Supported dashboard layouts:

- Desktop
- Tablet
- Mobile

Desktop is the reference design.

---

# Project Documentation

Project documentation is organised into the following groups:

```text
README
│
├── Developer Handbook
├── Coding & Structure Standard
├── Dashboard Design Language
├── Roadmap
├── ADR Collection
└── Implementation Guides
```

Markdown is the authoritative documentation format.

---

# Development Workflow

Each feature follows the same lifecycle:

1. Design
2. Architecture review
3. Implementation
4. Testing
5. Dashboard update
6. Documentation update
7. Roadmap update
8. Changelog update
9. Approval

---

# Success Criteria

A successful ITME EnergiKompas release should provide:

- Consistent dashboards
- Reliable calculations
- Predictable configuration
- Comprehensive documentation
- Stable architecture
- Easy future expansion

---

# Related Documents

- README.md
- 01-Front-Matter.md
- Coding-Structure-Standard.md
- Dashboard-Design-Language.md
- Roadmap.md

---

# 03 – Architecture

**Document:** ITME EnergiKompas Developer Handbook
**Chapter:** 03 – Architecture
**Version:** 1.2.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Last Updated:** 2026-07-31

---

# Purpose

This chapter defines the high-level architecture of ITME EnergiKompas. It explains how
the project is divided into independent modules, why those modules exist, and
how data flows from Home Assistant source entities to dashboards and future
automations.

---

# Architectural Principles

ITME EnergiKompas follows these architectural principles:

- Documentation First
- Modular Design
- Separation of Concerns
- Stable Entity Abstraction
- Official Home Assistant Components
- Reusable Dashboard Modules
- Predictable File Structure

---

# High-Level Architecture

```text
                    Home Assistant
                           │
      ┌────────────────────┴────────────────────┐
      │                                         │
 Source Integrations                    Home Assistant Helpers
      │                                         │
      └────────────────────┬────────────────────┘
                           │
                     ITME EnergiKompas Core
                           │
      ┌─────────────┬────────────┬─────────────┐
      │             │            │             │
  Energy        Health        EV Engine   Notifications
      │             │            │             │
      └─────────────┴────────────┴─────────────┘
                           │
                     Dashboard Layer
                           │
                  System Status / Energy /
               Diagnostics / Health / EV /
                      Settings Views
```

---

# Layers

## Layer 1 – Source Data

External integrations provide raw entities.

Examples:

- ITME EnergiKompas MQTT
- Nord Pool
- Vehicle integrations
- Home Assistant sensors

Raw entities must not be used directly by dashboards when a normalized
ITME EnergiKompas entity exists.

---

## Layer 2 – ITME EnergiKompas Core

The Core layer normalizes source data.

Responsibilities:

- calculate values
- normalize entity names
- expose stable interfaces
- isolate hardware-specific differences

Dashboards and automations should consume normalized ITME EnergiKompas entities.

---

## Layer 3 – Functional Modules

### Energy

Responsible for:

- power
- energy
- tariffs
- taxes
- electricity prices

### Health

Responsible for:

- communication quality
- data quality
- health score
- diagnostics

### EV Engine

Responsible for:

- battery capacity
- required charge percentage
- charging power
- availability schedule
- charging deadline

### Notification Engine

Responsible for generating user notifications.

It does **not** calculate business logic.

---

## Layer 4 – Presentation

The dashboard layer only presents information.

Responsibilities:

- display
- navigation
- configuration

It must never contain business logic.

---

# Entity Abstraction

ITME EnergiKompas separates entities into three categories.

## Source Entities

Provided by integrations.

Example:

```text
sensor.nordpool_current_price
```

## ITME EnergiKompas Entities

Stable project entities.

Example:

```text
sensor.itme_energikompas_current_price
```

## User Helpers

Configuration values.

Examples:

```text
input_number.itme_energikompas_ev_batterikapacitet
input_number.itme_energikompas_ev_oplad_med
input_boolean.itme_energikompas_notification_enable
```

---

# Data Flow

```text
Integration
      │
      ▼
Template Entity
      │
      ▼
ITME EnergiKompas Sensor
      │
      ├── Dashboard
      ├── Statistics
      └── Automation
```

---

# Dashboard Independence

Dashboards should only depend on ITME EnergiKompas entities.

Changing a hardware integration should not require dashboard changes.

---

# Automation Independence

Automations should consume normalized entities rather than vendor-specific
entities.

This makes automations portable and easier to test.

---

# Repository Responsibility

| Folder | Responsibility |
|--------|----------------|
| dashboard/ | UI and presentation |
| packages/ | Helpers and templates |
| automations/ | Business workflows |
| scripts/ | Utility scripts |
| docs/ | Documentation |
| adr/ | Architectural decisions |
| implementation/ | Technical implementation guides |

---

# Design Rules

- One module = one responsibility.
- One dashboard view = one purpose.
- One helper = one configuration value.
- One template = one normalized output.
- One automation = one workflow.

---

# Future Architecture

Planned additions include:

- Smart Charging Engine
- Forecast Engine
- Analytics Engine
- Public installation package
- Automated validation

---

# Related Documents

- 02-Project-Overview.md
- Coding-Structure-Standard.md
- Dashboard-Design-Language.md
- ADR Collection

---

# 04 – Dashboard Architecture

**Document:** ITME EnergiKompas Developer Handbook
**Chapter:** 04 – Dashboard Architecture
**Version:** 1.2.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Last Updated:** 2026-07-31

---

# Purpose

This chapter defines the architectural rules for all ITME EnergiKompas dashboards.

The objective is to ensure every dashboard view follows the same visual,
technical and structural principles regardless of future expansion.

---

# Design Objectives

Every dashboard shall be:

- Easy to understand
- Consistent
- Compact
- Fast to navigate
- Modular
- Maintainable
- Desktop-first

Users should understand the system state within **10 seconds**.

---

# Dashboard Philosophy

The dashboard is divided into independent views.

Each view has **one primary purpose**.

| View | Purpose |
|------|---------|
| System Status | Operational overview |
| Diagnostics | Troubleshooting |
| Health | System quality |
| Energy | Consumption and prices |
| EV | Vehicle status and charging |
| Settings | Configuration |

Views should not duplicate each other.

---

# Information Hierarchy

Every dashboard should answer:

1. What is happening now?
2. Why is it happening?
3. What should I do?
4. How has it changed over time?

Current operational information must always be presented before historical data.

---

# Layout Standard

Desktop is the reference layout.

```text
┌────────────────────┬────────────────────┐
│ Current Status     │ History            │
├────────────────────┼────────────────────┤
│ Indicators         │ Trends             │
├────────────────────┴────────────────────┤
│ Supporting Information                  │
└─────────────────────────────────────────┘
```

Whenever practical, use two columns.

Three columns may be used for compact settings pages.

---

# Card Selection

Preferred Home Assistant cards:

- Tile
- Entities
- Gauge
- History Graph
- Statistics
- Conditional
- Markdown (documentation only)

Avoid custom cards unless there is a significant functional benefit.

---

# Compact Design Rules

ITME EnergiKompas follows a compact design language.

Guidelines:

- Prefer horizontal tile groups.
- Minimize unused whitespace.
- Group related settings.
- Hide advanced settings until needed.
- Use Conditional cards where appropriate.
- Avoid duplicated information.

---

# Conditional Visibility

Configuration pages should only show relevant settings.

Example:

```text
Notifications Enabled
        │
        ├── Yes → Show notification settings
        └── No  → Hide advanced notification settings
```

The same principle applies to EV availability and future Smart Charging options.

---

# Icon Standard

Material Design Icons shall be used consistently.

| Area | Icon |
|------|------|
| Energy | mdi:lightning-bolt |
| Health | mdi:heart-pulse |
| Diagnostics | mdi:stethoscope |
| EV | mdi:car-electric |
| Settings | mdi:cog |
| Timer | mdi:timer-outline |
| Notifications | mdi:bell |

Icons should communicate purpose rather than decoration.

---

# Settings Pages

Settings are divided into logical sections:

1. ITME EnergiKompas
2. EV
3. Notifications
4. Nord Pool
5. System

Only ITME EnergiKompas-owned settings are edited directly.

Third-party integrations should instead provide guidance to their own configuration pages.

---

# Dashboard Independence

Dashboard views must never contain business logic.

Responsibilities:

- Present information
- Navigate between views
- Edit helper values
- Display calculated entities

Business logic belongs in template entities and automations.

---

# UX Principles

The dashboard follows these principles:

- KISS (Keep It Simple)
- Progressive disclosure
- Consistency
- Readability
- Stable navigation
- Predictable behaviour

---

# Future Expansion

Future dashboard improvements include:

- Dashboard UX Cleanup & Compact Style
- Shared card library
- Additional analytics views
- Forecast visualisation
- Smart Charging dashboard

The architecture should allow these additions without redesigning existing views.

---

# Related Documents

- Dashboard-Design-Language.md
- 03-Architecture.md
- Coding-Structure-Standard.md
- ADR-003 Dashboard Design Language

---

# 05 – Energy and EV Architecture

**Document:** ITME EnergiKompas Developer Handbook
**Chapter:** 05 – Energy and EV Architecture
**Version:** 1.2.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Last Updated:** 2026-07-31

---

# Purpose

This chapter describes the logical architecture of the Energy and EV modules
within ITME EnergiKompas. It defines responsibilities, module boundaries and data flow
used for monitoring household energy and preparing intelligent EV charging.

---

# Design Principles

The Energy and EV architecture follows these principles:

- Modular responsibility
- Stable ITME EnergiKompas entities
- Vendor-independent dashboards
- Dashboard without business logic
- Configuration through Home Assistant helpers
- Automation separated from calculations

---

# Module Overview

```text
                ITME EnergiKompas Core
                     │
      ┌──────────────┴──────────────┐
      │                             │
 Energy Engine                EV Engine
      │                             │
 Prices / Tariffs             EV Profile
 Consumption                  Availability
 Statistics                   Charge Planning
      │                             │
      └──────────────┬──────────────┘
                     │
              Notification Engine
                     │
                Dashboard Layer
```

---

# Energy Engine

The Energy Engine is responsible for:

- Current power
- Accumulated energy
- Daily, weekly, monthly and yearly statistics
- Electricity prices
- Tariffs
- Taxes
- Estimated energy cost
- Normalized energy sensors

The Energy Engine never controls charging equipment.

---

# Electricity Price Model

ITME EnergiKompas separates electricity cost into configurable components.

```text
Electricity Price
        │
        ├── Nord Pool Spot Price
        ├── Supplier Surcharge
        ├── Energinet Tariff
        ├── Electricity Tax
        └── Optional Local Tariffs
```

Each component is maintained independently to simplify future changes.

---

# EV Engine

The EV Engine is responsible for:

- Vehicle profile
- Battery capacity
- Maximum AC charging power
- Source entity mapping
- Availability schedule
- Required charge percentage
- Charging deadline
- Charging calculations

The EV Engine does not communicate directly with a charger.

---

# Normalized EV Entities

Dashboards and automations should use ITME EnergiKompas entities instead of vendor-specific
entity IDs.

Typical normalized entities include:

- sensor.itme_energikompas_ev_batteriniveau
- sensor.itme_energikompas_ev_ladestatus
- sensor.itme_energikompas_ev_ladeeffekt

This abstraction allows changing integrations without redesigning dashboards.

---

# Vehicle Profile

The vehicle profile defines static information such as:

- Battery capacity (kWh)
- Maximum AC charging power
- Charging efficiency (future)
- Vehicle name (optional)

These values rarely change and are configured by the user.

---

# Weekly Availability

Vehicle availability is configured for each weekday.

Each day contains:

- Active
- Available From
- Available Until
- Charged Before

Example:

```text
Monday

Available:
17:00 – 06:30

Charged before:
06:30
```

Availability defines when charging is allowed.

---

# Required Charge Percentage

ITME EnergiKompas Release 1.2 uses a percentage-based charging request.

The user specifies:

```text
Charge by:
30 %
```

This replaces manual charging duration.

ITME EnergiKompas calculates:

- Required energy
- Estimated charging time

Internally using:

- Battery capacity
- Maximum charging power

---

# Charging Window

The Charging Window module determines:

1. Whether charging is allowed today.
2. The valid charging interval.
3. The latest possible charging completion time.

This calculation is independent of electricity prices.

---

# Cheapest Charging

A future Smart Charging module will:

- Evaluate Nord Pool prices
- Respect the charging window
- Respect the charging deadline
- Select the cheapest valid charging period

If insufficient cheap hours remain, ITME EnergiKompas shall prioritise reaching the
required charge percentage over minimising cost.

---

# Notification Engine

The Notification Engine consumes outputs from the Energy and EV engines.

Possible notifications include:

- Meter offline
- High energy usage
- Cheapest charging period available
- Charging deadline cannot be achieved
- Charging completed

Notification logic must not duplicate calculation logic.

---

# Dashboard Responsibilities

The dashboard presents:

- Current energy values
- Historical consumption
- Electricity prices
- EV status
- Required charge percentage
- Estimated charging duration

Calculations belong to the engines, not to dashboard cards.

---

# Future Development

Planned additions:

- Charging efficiency model
- Solar integration
- Forecast engine
- Battery degradation estimation
- Dynamic charging strategies

These enhancements should extend existing modules rather than replace them.

---

# Related Documents

- 03-Architecture.md
- 04-Dashboard-Architecture.md
- Dashboard-Design-Language.md
- Roadmap.md

---

# 06 – Development Workflow

**Document:** ITME EnergiKompas Developer Handbook
**Chapter:** 06 – Development Workflow
**Version:** 1.2.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Last Updated:** 2026-07-31

---

# Purpose

This chapter defines the standard workflow for developing new functionality in
ITME EnergiKompas. The objective is to ensure that architecture, implementation,
documentation and testing remain synchronized throughout the project.

---

# Development Lifecycle

Every feature follows the same lifecycle:

1. Requirement
2. Design
3. Architecture Review
4. Implementation
5. Validation
6. Dashboard Update
7. Documentation Update
8. Roadmap Update
9. Changelog Update
10. Release

No implementation should skip these stages.

---

# Feature Workflow

```text
Idea
 │
 ▼
Design
 │
 ▼
Architecture Review
 │
 ▼
Implementation
 │
 ▼
Testing
 │
 ▼
Dashboard
 │
 ▼
Documentation
 │
 ▼
Approval
 │
 ▼
Release
```

---

# Documentation First

Major architectural decisions should be documented before or together with the
implementation.

The preferred documentation order is:

1. ADR (if required)
2. Developer Handbook
3. Implementation Guide
4. Roadmap
5. CHANGELOG

---

# Implementation Rules

Each feature should:

- solve one problem
- have one primary responsibility
- minimize dependencies
- reuse existing ITME EnergiKompas entities
- avoid duplicated logic

---

# Dashboard Workflow

Dashboard development follows this sequence:

1. Define information to present.
2. Verify required entities exist.
3. Create or update template entities if needed.
4. Build YAML cards.
5. Test on desktop.
6. Verify tablet and mobile layout.
7. Review compactness and consistency.

Business logic must never be placed in dashboard cards.

---

# Entity Workflow

Before introducing a new entity:

- Check whether a normalized ITME EnergiKompas entity already exists.
- Prefer template entities over direct vendor entities.
- Use consistent naming.
- Update documentation.

---

# Testing Strategy

Every change should be tested in Home Assistant.

Minimum validation:

- Configuration check passes.
- Home Assistant restarts successfully.
- Entities update correctly.
- Dashboard renders correctly.
- Automations execute as expected.
- No unnecessary log warnings.

---

# Definition of Done

A feature is complete only when all applicable items are satisfied.

## Architecture

- Design reviewed.
- Module responsibility defined.

## Implementation

- YAML completed.
- Entity IDs verified.
- Naming follows project standard.

## Dashboard

- View updated.
- Icons verified.
- Compact layout reviewed.

## Documentation

- Developer Handbook updated.
- Implementation Guide updated.
- Roadmap updated.
- CHANGELOG updated.
- ADR updated when required.

## Validation

- Tested in Home Assistant.
- User approved.

---

# Version Control

Project documentation and implementation should evolve together.

Documentation is not a post-development activity.

---

# Branching Recommendation

For future Git usage:

```text
main
 ├── release/*
 ├── feature/*
 ├── fix/*
 └── docs/*
```

Documentation changes may be developed independently but should be merged with
the corresponding feature whenever possible.

---

# Release Workflow

A release is prepared by:

1. Completing all planned features.
2. Updating documentation.
3. Updating roadmap status.
4. Updating CHANGELOG.
5. Verifying dashboard consistency.
6. Creating the release tag.

---

# Review Checklist

Before approving a feature ask:

- Is the architecture still modular?
- Does this duplicate existing functionality?
- Can the dashboard be simplified?
- Is documentation complete?
- Are future extensions easier because of this change?

---

# Related Documents

- 03-Architecture.md
- 04-Dashboard-Architecture.md
- 05-Energy-and-EV-Architecture.md
- Roadmap.md
- Coding-Structure-Standard.md

---

# 07 – Documentation Standards

**Document:** ITME EnergiKompas Developer Handbook
**Chapter:** 07 – Documentation Standards
**Version:** 1.2.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Last Updated:** 2026-07-31

---

# Purpose

This chapter defines the documentation standards used throughout the ITME EnergiKompas
project. The objective is to ensure that every document follows the same
structure, terminology and maintenance process.

---

# Documentation Philosophy

ITME EnergiKompas adopts a **Markdown-first** documentation strategy.

Markdown files are the authoritative source for all project documentation.

Derived formats such as Microsoft Word and PDF may be generated for
distribution, teaching or review, but must never become the primary source.

---

# Documentation Hierarchy

```text
README.md
│
├── docs/
│   ├── Development-Handbook.md
│   ├── Project-Architecture.md
│   ├── Coding-Structure-Standard.md
│   ├── Dashboard-Design-Language.md
│   ├── Roadmap.md
│   └── Contributing.md
│
├── adr/
├── implementation/
├── CHANGELOG.md
└── RELEASES.md
```

---

# Document Metadata

Every document shall begin with:

- Document title
- Version
- ITME EnergiKompas release
- Status
- Last updated
- Purpose

---

# Standard Document Structure

Recommended section order:

1. Purpose
2. Scope
3. Audience (when relevant)
4. Main content
5. Related documents
6. Change history

---

# Naming Conventions

Use descriptive names.

Examples:

```text
Development-Handbook.md
Dashboard-Design-Language.md
Coding-Structure-Standard.md
Energy-Engine.md
```

Avoid spaces and ambiguous abbreviations.

---

# Markdown Style

## Headings

Use ATX headings (`#`).

```markdown
# Chapter
## Section
### Subsection
```

## Lists

Use unordered lists for collections.

Use numbered lists only for ordered workflows.

## Code Blocks

Always specify the language where appropriate.

````markdown
```yaml
sensor:
```
````

---

# Mermaid Diagrams

Mermaid diagrams should be used for:

- Architecture
- Data flow
- Workflow
- State diagrams

Keep diagrams simple and readable.

---

# Tables

Use tables for:

- Responsibilities
- Comparisons
- Version history
- Entity mappings

Avoid large tables that reduce readability.

---

# Images

Store images under:

```text
docs/images/
```

Use relative paths.

Provide descriptive alternative text.

---

# Cross References

Use relative links between documents whenever possible.

Example:

```markdown
See [Developer Handbook](Development-Handbook.md).
```

Avoid duplicated documentation.

---

# Documentation Workflow

Documentation is updated together with implementation.

Preferred order:

1. ADR (if required)
2. Developer Handbook
3. Implementation Guide
4. Dashboard documentation
5. Roadmap
6. CHANGELOG

---

# Versioning

All documentation follows Semantic Versioning.

Each document maintains its own version while remaining aligned with the
overall ITME EnergiKompas release.

---

# Review Checklist

Before approving documentation verify:

- Structure is consistent.
- Terminology matches the project.
- Links are valid.
- Examples are correct.
- Version metadata updated.
- Related documents listed.
- Change history updated.

---

# Related Documents

- README.md
- Development-Handbook.md
- Coding-Structure-Standard.md
- Dashboard-Design-Language.md
- Roadmap.md

---
# 08 – Coding Guidelines

**Document:** ITME EnergiKompas Developer Handbook
**Chapter:** 08 – Coding Guidelines
**Version:** 1.2.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Last Updated:** 2026-07-31

---

# Purpose

This chapter defines the coding conventions used throughout the ITME EnergiKompas
project. The goal is to produce readable, maintainable and predictable code
across YAML, templates, automations and scripts.

---

# General Principles

- Readability before cleverness.
- One responsibility per file.
- Prefer composition over duplication.
- Keep business logic out of dashboards.
- Reuse normalized ITME EnergiKompas entities.

---

# Repository Layout

```text
dashboard/
packages/
automations/
scripts/
docs/
implementation/
adr/
```

Each directory has a single, clearly defined purpose.

---

# Naming Conventions

## Entities

Use the `itme_energikompas_` prefix for all project-owned entities.

Examples:

```text
sensor.itme_energikompas_current_price
sensor.itme_energikompas_health_score
binary_sensor.itme_energikompas_online
input_number.itme_energikompas_ev_batterikapacitet
```

## Files

Use descriptive names with hyphens.

Examples:

```text
energy-dashboard.yaml
ev-settings.yaml
notification-engine.yaml
```

---

# YAML Style

- Two-space indentation.
- No tabs.
- Group related entities together.
- Add section comments for larger files.
- Keep line lengths reasonable.

Example:

```yaml
##############################################################################
# EV Settings
##############################################################################

input_number:
  itme_energikompas_ev_batterikapacitet:
```

---

# Comments

Explain **why**, not **what**.

Good:

```yaml
# Normalize charger power to provide a stable interface
```

Poor:

```yaml
# Set variable
```

---

# Template Entities

Template entities should:

- expose stable interfaces
- avoid vendor-specific names
- perform one calculation only
- have meaningful names

---

# Automations

Each automation should have one purpose.

Recommended structure:

1. Trigger
2. Conditions
3. Variables
4. Actions
5. Notifications

Avoid combining unrelated workflows into one automation.

---

# Scripts

Scripts should encapsulate reusable behaviour.

Use scripts when identical action sequences are needed by multiple automations.

---

# Dashboard Rules

Dashboard YAML should:

- contain presentation only
- avoid calculations
- use normalized entities
- follow the Dashboard Design Language

---

# Helper Entities

User-configurable values belong in helpers.

Examples:

- input_number
- input_boolean
- input_select
- input_datetime
- input_text

---

# Error Handling

Validate assumptions whenever possible.

Prefer graceful failure over hidden errors.

Examples:

- Check entity availability.
- Handle unavailable states.
- Use default values where appropriate.

---

# Reuse

Before creating:

- a new template
- a new helper
- a new automation

verify that an equivalent component does not already exist.

---

# Code Review Checklist

Before merging:

- Naming follows project standard.
- File location is correct.
- Comments explain intent.
- YAML validates.
- Dashboard still renders.
- Documentation updated.
- CHANGELOG updated if required.

---

# Related Documents

- 07-Documentation-Standards.md
- Coding-Structure-Standard.md
- Dashboard-Design-Language.md
- Development-Handbook.md

---

# 09 – Release Management

**Document:** ITME EnergiKompas Developer Handbook
**Chapter:** 09 – Release Management
**Version:** 1.2.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Last Updated:** 2026-07-31

---

# Purpose

This chapter defines how ITME EnergiKompas versions, releases and maintains the project.
A predictable release process ensures that source code, dashboards,
documentation and architecture remain synchronized.

---

# Release Philosophy

A ITME EnergiKompas release is more than a software version.

Each release represents a consistent snapshot containing:

- Implemented functionality
- Updated documentation
- Dashboard changes
- ADR updates
- Roadmap status
- CHANGELOG entries

No release should contain undocumented features.

---

# Semantic Versioning

ITME EnergiKompas follows Semantic Versioning.

```text
MAJOR.MINOR.PATCH
```

Examples:

| Version | Meaning |
|---------|---------|
| 1.2.0 | New functionality or architecture |
| 1.2.1 | Bug fixes or documentation improvements |
| 1.3.0 | New subsystem or feature set |
| 2.0.0 | Breaking architectural change |

---

# Documentation Release

Documentation is versioned together with the project.

Typical release contents:

```text
README.md
Development-Handbook.md
Roadmap.md
Coding-Structure-Standard.md
Dashboard-Design-Language.md
ADR Collection
CHANGELOG.md
RELEASES.md
```

---

# Release Checklist

Before creating a release verify:

- Features completed
- YAML validated
- Home Assistant tested
- Dashboard reviewed
- Documentation updated
- ADRs updated
- Roadmap updated
- CHANGELOG updated
- Version numbers updated

---

# CHANGELOG

The CHANGELOG records user-visible changes.

Each entry should include:

- Added
- Changed
- Fixed
- Removed (if applicable)

---

# RELEASES

RELEASES.md summarizes each project release.

Example:

```text
Release 1.2
------------
• Documentation Pack
• Dashboard Architecture
• EV Preparation
• Required Charge Percentage
```

---

# Backward Compatibility

Whenever practical:

- Preserve entity IDs.
- Preserve helper names.
- Avoid unnecessary dashboard changes.
- Deprecate before removing.

---

# Deprecation Policy

Deprecated functionality should:

1. Be documented.
2. Remain supported for at least one release when practical.
3. Provide a migration path.

---

# Documentation Synchronization

A feature is not considered released until:

- Implementation is complete.
- Documentation matches implementation.
- Roadmap reflects status.
- CHANGELOG contains the change.

---

# Related Documents

- CHANGELOG.md
- RELEASES.md
- Roadmap.md
- Development-Handbook.md

---

# 10 – Appendices

**Document:** ITME EnergiKompas Developer Handbook
**Chapter:** 10 – Appendices
**Version:** 1.2.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Last Updated:** 2026-07-31

---

# Purpose

This appendix contains supporting reference material used throughout the
ITME EnergiKompas project. It includes terminology, abbreviations, project conventions,
recommended resources and future development ideas.

---

# Glossary

| Term | Description |
|------|-------------|
| ADR | Architecture Decision Record |
| Dashboard | Home Assistant user interface for ITME EnergiKompas |
| EV | Electric Vehicle |
| Helper | Home Assistant `input_*` entity used for configuration |
| Normalized Entity | Stable ITME EnergiKompas entity independent of vendor-specific integrations |
| Smart Charging | Planned automation that optimizes charging based on electricity prices and user-defined constraints |
| Template Entity | Entity derived from one or more source entities using Home Assistant templates |

---

# Common Abbreviations

| Abbreviation | Meaning |
|-------------|---------|
| AC | Alternating Current |
| API | Application Programming Interface |
| DoD | Definition of Done |
| EV | Electric Vehicle |
| MQTT | Message Queuing Telemetry Transport |
| SoC | State of Charge |
| UI | User Interface |
| UX | User Experience |
| YAML | YAML Ain't Markup Language |

---

# Project Conventions

The following conventions apply throughout ITME EnergiKompas:

- Markdown is the authoritative documentation format.
- YAML is the preferred configuration format.
- Entity IDs use the `itme_energikompas_` prefix for project-owned entities.
- Dashboard logic belongs in templates and automations, not in dashboard cards.
- Every architectural decision with long-term impact should be documented in an ADR.

---

# Recommended Folder Structure

```text
ITME EnergiKompas/
│
├── README.md
├── CHANGELOG.md
├── RELEASES.md
├── docs/
├── adr/
├── implementation/
├── dashboard/
├── packages/
├── automations/
└── scripts/
```

---

# External Dependencies

ITME EnergiKompas currently relies on or integrates with:

- Home Assistant
- MQTT
- Nord Pool Integration
- Material Design Icons

Additional integrations may be added without changing the core architecture.

---

# Documentation Set

The Release 1.2 documentation package consists of:

- README.md
- Developer Handbook
- Roadmap
- Dashboard Design Language
- Coding & Structure Standard
- ADR Collection
- Implementation Guides
- CHANGELOG
- RELEASES

---

# Future Documentation

Planned documentation includes:

- Installation Guide
- User Guide
- Administrator Guide
- API Reference
- Troubleshooting Guide
- Migration Guide
- Testing Guide

---

# Future Technical Roadmap

Long-term technical goals include:

- Smart Charging Engine
- Solar production support
- Energy forecasting
- Public installation package
- Automated validation tooling
- Integration test framework
- GitHub Actions pipeline
- Public documentation website

---

# References

Recommended primary references:

- Home Assistant Documentation
- Home Assistant Developer Documentation
- Material Design Icons
- Markdown Guide
- Mermaid Documentation

---

# Closing Statement

ITME EnergiKompas is intended to be a maintainable, well-documented and modular Home
Assistant project.

Documentation is considered an integral part of the implementation rather than
an afterthought. Every release should leave the project in a state where both
code and documentation accurately describe the same architecture and behaviour.

---

# End of Developer Handbook

This concludes the Developer Handbook for **ITME EnergiKompas Release 1.2**.

Subsequent releases should extend this handbook while preserving its overall
structure and version history.

