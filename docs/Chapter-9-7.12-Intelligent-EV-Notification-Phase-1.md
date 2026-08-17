# SaveEye Intelligent EV Notification – Phase 1

> **Historical document**
> This document was created while ITME EnergiKompas was developed under the former project name **SaveEye**. Historical project names, version numbers and `saveeye_*` entity IDs are preserved for accuracy.


**Version:** 1.22.0
**Status:** Initial implementation
**Complete scenario testing:** Deferred to Phase 2/3

## Architecture

Phase 1 reuses the existing:

- Charging Planner
- Charging Decision Engine
- Plan Lifecycle
- shared notification adapter

It does not require reliable vehicle-presence or plug-state information.

## Recommendation states

- `CHARGE_NOW`
- `WAIT`
- `NO_PLAN`
- `NO_PRICE_DATA`

Only `CHARGE_NOW` and `WAIT` create notifications.

## Duplicate protection

A stable recommendation identity is stored in:

```text
input_text.saveeye_ev_intelligent_notification_last_id
```

Examples:

```text
CHARGE_NOW
WAIT|2026-08-04T01:00:00+02:00
```

The same recommendation is not sent repeatedly.

## Deferred tests

Complete tests involving vehicle home/away, connected/disconnected, charging
state and SOC are deliberately deferred until those signals are reliable.
