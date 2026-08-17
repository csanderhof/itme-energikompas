# SaveEye EV Stability Release

> **Historical document**
> This document describes the project before the migration to **ITME EnergiKompas**. Legacy `SaveEye` branding and `saveeye_*` entity IDs are intentionally preserved as historical references.


**Version:** 1.15.0
**Release:** SaveEye Release 1.2.1
**Status:** Under test
**Last Updated:** 2026-08-03

## Purpose

Version 1.15.0 stabilizes the transition from an active charging plan to a
completed plan.

## Lifecycle

```text
IDLE -> PLANNED -> ACTIVE -> COMPLETED
```

`COMPLETED` remains authoritative until a distinct new Planner Plan ID exists.

This prevents the dashboard from immediately replacing a completed plan with
`unknown`, `unavailable` or a temporary Planner error.

## Completed Plan Snapshot

When an active plan reaches its stored end time, SaveEye retains:

- completed plan ID
- completed start
- completed end
- completed estimated cost

The charging-plan cards continue to show these values while lifecycle is
`COMPLETED`.

## Decision and Notification Behaviour

- Decision Engine reports `PLAN_COMPLETED`.
- N1003 is generated once when lifecycle enters `COMPLETED`.
- The next plan does not overwrite the completed-plan display until it has a
  distinct valid plan ID.
- Background Planner errors are not presented as the status of the completed
  plan.

## Acceptance Criteria

- Active plan remains visible through its stored end.
- Completed start, end and cost remain visible after completion.
- Plan status reads `Planlagt opladning afsluttet`.
- Decision status remains `PLAN_COMPLETED`.
- N1003 is generated once.
- A distinct new plan changes lifecycle to `PLANNED`.
