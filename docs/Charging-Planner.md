# SaveEye EV Charging Planner v2

> **Historical document**
> This document was created while ITME EnergiKompas was developed under the former project name **SaveEye**. Historical project names, version numbers and `saveeye_*` entity IDs are preserved for accuracy.


**Document:** Implementation Guide
**Version:** 2.0.0
**SaveEye Release:** 1.2
**Status:** Under test
**Last Updated:** 2026-08-01

---

## Purpose

The EV Charging Planner selects the cheapest continuous charging period inside
the configured availability window and before the charging deadline.

The planner produces a plan only. It does not control the EV charger.

---

## Design Decision

SaveEye Release 1.2 uses one continuous charging session:

```text
Start once -> charge continuously -> stop once
```

Split charging periods are outside the scope of this release.

---

## Architecture

```text
Nord Pool Integration
        |
        +--> Today Price Cache
        |
        +--> Tomorrow Price Cache
                    |
                    v
            Charging Planner Core v2
                    |
                    v
              Planner Outputs
                    |
                    v
          Planning Summary Engine
```

---

## Nord Pool Price Caches

Two independent trigger-based template sensors are used:

- `sensor.saveeye_nordpool_prisdata_i_dag`
- `sensor.saveeye_nordpool_prisdata_i_morgen`

Tomorrow's prices are fetched only when:

```text
binary_sensor.nord_pool_dk1_tomorrow_price_available = on
```

Each cache preserves the actual interval start and end timestamps returned by
Nord Pool. No fixed interval length is assumed.

---

## Planner Core v2

The planner:

1. Reads the normalized price caches.
2. Filters periods to the effective charging window.
3. Adds configured tariffs, taxes, surcharge and VAT.
4. Calculates the required continuous charging duration.
5. Evaluates all relevant start candidates.
6. Selects the global minimum cost.

### Candidate Boundaries

Nord Pool prices are constant inside each price interval. The cost of a fixed
continuous charging duration therefore changes linearly between interval
boundaries.

A minimum can occur at:

- the effective charging-window start
- a Nord Pool interval boundary
- the latest possible start

Testing these candidates is sufficient to find the global minimum without
assuming hourly or 15-minute prices.

---

## Tomorrow-Price Handling

If the charging deadline crosses into tomorrow, tomorrow's cache is required.

Possible states include:

- `Mangler morgendagens priser`
- `Morgendagens priser er markeret klar, men prisdata mangler`
- `Ladeplanen er beregnet`

This prevents the planner from silently choosing an incomplete plan based only
on today's prices.

---

## Outputs

- `sensor.saveeye_ev_planlagt_ladestart`
- `sensor.saveeye_ev_planlagt_ladeslut`
- `sensor.saveeye_ev_estimeret_ladepris`
- `sensor.saveeye_ev_gennemsnitlig_ladepris`
- `binary_sensor.saveeye_ev_ladeplan_klar`

The existing Planning Summary Engine continues to provide:

- `sensor.saveeye_ev_planstatus`
- `sensor.saveeye_ev_ladevarighed`
- `sensor.saveeye_ev_ladeomkostning_nu`

---

## Developer Diagnostics

`sensor.saveeye_ev_planlagt_ladestart` exposes:

- selected price intervals
- cost of charging immediately
- number of today periods
- number of tomorrow periods
- number of periods inside the charging window
- number of candidate starts
- number of evaluated windows
- number of complete windows
- tomorrow-price availability
- tomorrow-cache readiness

These attributes are intended for development and troubleshooting rather than
the normal user dashboard.

---

## Validation Checklist

- Both price caches contain periods.
- Tomorrow cache is populated after the official availability sensor turns on.
- Planned start is inside the availability window.
- Planned end is no later than the charging deadline.
- Selected intervals are continuous.
- Selected intervals cover the full estimated charging duration.
- The selected total cost is lower than or equal to every other evaluated
  continuous candidate.
- Planning Summary Engine reflects the planner result.

---

## Change History

| Version | Date | Description |
|---|---|---|
| 2.0.0 | 2026-08-01 | Added independent price caches, robust tomorrow-price handling, continuous-window optimizer and developer diagnostics. |
