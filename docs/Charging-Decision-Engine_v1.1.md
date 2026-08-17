# SaveEye EV Charging Decision Engine

> **Historical document**
> This document describes the project before the migration to **ITME EnergiKompas**. Legacy `SaveEye` branding and `saveeye_*` entity IDs are intentionally preserved as historical references.


**Document:** Implementation Guide
**Version:** 1.1.0
**SaveEye Release:** 1.2
**Status:** Under test
**Last Updated:** 2026-08-01

---

# Purpose

The Charging Decision Engine converts the calculated EV charging plan into a
current operational recommendation.

Its primary question is:

> Should EV charging be active right now?

The engine provides a recommendation only. It does not control a physical
charger in SaveEye Release 1.2.

---

# Architecture

```text
Charging Window Engine
        |
EV Calculation Engine
        |
Charging Planner v2
        |
Planning Summary Engine
        |
Charging Decision Engine
        |
Recommendation and notifications
```

---

# Responsibilities

The engine shall:

- validate that the charging plan is usable
- compare the current time with planned start and end
- recommend whether charging should be active
- expose a readable decision
- expose the next expected state-change timestamp
- provide diagnostic reasoning

The engine shall not:

- calculate electricity prices
- calculate energy demand
- calculate the charging window
- communicate with a physical charger
- determine whether the vehicle is actually charging

---

# Inputs

- `binary_sensor.saveeye_ev_ladeplan_klar`
- `binary_sensor.saveeye_ev_ladeplan_gyldig`
- `binary_sensor.saveeye_ev_kan_naa_deadline`
- `sensor.saveeye_ev_planlagt_ladestart`
- `sensor.saveeye_ev_planlagt_ladeslut`
- `sensor.saveeye_ev_ladefrist`
- `input_button.saveeye_ev_genberegn_ladeplan`

---

# Outputs

## Charging Recommendation

```text
binary_sensor.saveeye_ev_ladning_anbefalet
```

`on` means that the current time is inside the valid planned charging period.

It does not mean that a physical charger is active.

## Readable Decision

```text
sensor.saveeye_ev_beslutning
```

Possible values:

- `Ladeplanen er ugyldig`
- `Deadline kan ikke nås`
- `Venter på gyldig ladeplan`
- `Venter på planlagt start`
- `Opladning anbefalet`
- `Planlagt opladning afsluttet`

## Next Status Change

```text
sensor.saveeye_ev_naeste_statusskift
```

This timestamp represents:

- planned charging start while waiting
- planned charging end while charging is recommended
- unavailable when no future transition is currently defined

---

# State Model

```text
INVALID_PLAN
      |
DEADLINE_IMPOSSIBLE
      |
WAITING_FOR_PLAN
      |
WAITING_FOR_START
      |
CHARGING_RECOMMENDED
      |
PLAN_COMPLETED
```

Error states have higher priority than normal operational states.

---


# Stable Status Codes

| Code | Internal state | Meaning |
|---:|---|---|
| 1001 | `INVALID_PLAN` | The charging plan is invalid. |
| 1002 | `DEADLINE_IMPOSSIBLE` | The charging target cannot be completed before the deadline. |
| 1003 | `WAITING_FOR_PLAN` | The planner has not produced a usable plan. |
| 1004 | `WAITING_FOR_START` | A valid plan exists, but its start time has not been reached. |
| 1005 | `CHARGING_RECOMMENDED` | The current time is inside the planned charging period. |
| 1006 | `PLAN_COMPLETED` | The planned charging end has passed. |

The stable status code is exposed as the `statuskode` attribute. The internal
state is exposed as the `tilstand` attribute.

# Decision Priority

| Priority | Condition | Result |
|---:|---|---|
| 1 | Charging plan invalid | `INVALID_PLAN` |
| 2 | Deadline cannot be reached | `DEADLINE_IMPOSSIBLE` |
| 3 | Planner not ready | `WAITING_FOR_PLAN` |
| 4 | Current time before planned start | `WAITING_FOR_START` |
| 5 | Current time between planned start and end | `CHARGING_RECOMMENDED` |
| 6 | Current time after planned end | `PLAN_COMPLETED` |

---

# Update Behaviour

The engine recalculates:

- when Home Assistant starts
- every minute
- when planner readiness changes
- when plan validity changes
- when deadline feasibility changes
- when planned start or end changes
- when the manual recalculation button is pressed

---

# Diagnostics

The engine exposes:

- decision code
- readable decision
- reason
- planned start
- planned end
- deadline
- evaluation timestamp
- next expected state change

These values are displayed through modular Diagnostics cards.

---

# Release Boundaries

## Release 1.2

- Recommendation only
- No physical charger control
- Notifications consume the decision output

## Release 1.3

A charger adapter may consume:

```text
binary_sensor.saveeye_ev_ladning_anbefalet
```

Physical control remains outside the Decision Engine.

---

# Validation Checklist

- Invalid plan produces `Ladeplanen er ugyldig`.
- Impossible deadline produces `Deadline kan ikke nås`.
- Before planned start, recommendation is `off`.
- During planned period, recommendation is `on`.
- After planned end, recommendation is `off`.
- Next status change matches planned start or end.
- Manual recalculation updates the engine.
- No physical charger service is called.

---

# Change History

| Version | Date | Description |
|---|---|---|
| 1.1.0 | 2026-08-01 | Added stable status codes, standardized state attributes and localized Diagnostics timestamps. |
| 1.0.0 | 2026-08-01 | Initial Charging Decision Engine specification and implementation. |
