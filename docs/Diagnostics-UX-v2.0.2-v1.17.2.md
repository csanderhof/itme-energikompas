# SaveEye Diagnostics UX v2.0.2

> **Historical document**
> This document describes the project before the migration to **ITME EnergiKompas**. Legacy `SaveEye` branding and `saveeye_*` entity IDs are intentionally preserved as historical references.


**Implementation version:** 1.17.2
**Dashboard:** 02 Diagnostics
**Status:** Ready for validation
**Last Updated:** 2026-08-03

## Corrections from 1.17.0

- Removed the duplicated System Health section.
- Added a technical Data Sources component.
- Changed the view to two persistent desktop columns.
- Corrected Planner Diagnostics to read the nested
  `developer_diagnostics` dictionary.
- Changed Charging Window timestamps from relative values to local date/time.
- Reduced visual gaps caused by unequal section heights.

## Desktop Layout

```text
Charging Engines       Charging Decision
Notification Engine    Plan Lifecycle
Data Sources           Planner Diagnostics
```

Each desktop column is an independent Home Assistant section. Cards therefore
stack naturally within each column instead of being aligned in artificial rows.

## Data Sources

The Data Sources component uses only known existing entities:

- `binary_sensor.saveeye_online`
- `sensor.saveeye_last_measurement`
- `sensor.saveeye_ev_planlagt_ladestart`
- `binary_sensor.nord_pool_dk1_tomorrow_price_available`
- `sensor.saveeye_ev_notification_delivery`

## Planner Diagnostics

Planner counters are stored under:

```text
sensor.saveeye_ev_planlagt_ladestart
  └── developer_diagnostics
```

The card reads:

- `today_period_count`
- `tomorrow_period_count`
- `window_period_count`
- `candidate_count`
- `evaluated_windows`
- `complete_windows`
- `required_minutes_exact`
- `tomorrow_prices_available`
- `tomorrow_cache_ready`
