# SaveEye Notification Engine v1.24.0

> **Historical document**
> This document describes the project before the migration to **ITME EnergiKompas**. Legacy `SaveEye` branding and `saveeye_*` entity IDs are intentionally preserved as historical references.


**Status:** Feature Complete
**Phase:** Intelligent EV Notification – Phase 1

## Fixed

- Removed floating-point decimals from the time-until-start field.
- Changed the label from `Tid til start` to `Starter om`.
- Guaranteed integer hours and minutes.
- Preserved all lifecycle, planner and notification fixes from v1.23.x.

## Deferred to later phases

- Reliable vehicle home/away status
- Plugged/unplugged status
- Actual charging state
- State of charge
- Direct charger or vehicle API integration
