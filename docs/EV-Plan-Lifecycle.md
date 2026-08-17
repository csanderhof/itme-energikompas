# SaveEye EV Plan Lifecycle and Publication

> **Historical document**
> This document was created while ITME EnergiKompas was developed under the former project name **SaveEye**. Historical project names, version numbers and `saveeye_*` entity IDs are preserved for accuracy.


**Version:** 1.0.0
**Release:** SaveEye Release 1.2.1
**Status:** Under test
**Last Updated:** 2026-08-03

## Published Plan locking

The Charging Planner may optimize continuously, but background changes no
longer generate N1001.

The Published Plan changes only when:

- the first valid plan becomes available, or
- manual recalculation produces a different plan.

Manual recalculation always generates N1006. N1001 is generated only when the
Published Plan ID changes.

## Active Plan Lifecycle

```text
IDLE -> PLANNED -> ACTIVE -> COMPLETED -> PLANNED/IDLE
```

When a plan enters `ACTIVE`, SaveEye stores its ID, start and end. The snapshot
is retained until that stored end time is reached, even if the planner has
already calculated the next plan.

N1002 is generated on `ACTIVE`.

N1003 is generated on `COMPLETED`.

## New entities

- `sensor.saveeye_ev_published_plan_id`
- `sensor.saveeye_ev_plan_lifecycle`

## Acceptance criteria

- Background optimization does not generate N1001.
- Manual recalculation always generates N1006.
- Manual recalculation generates N1001 only for a changed plan.
- N1002 and N1003 refer to the same active plan.
- N1003 is generated once at the stored active-plan end.
