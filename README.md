# ITME EnergiKompas for Home Assistant

ITME EnergiKompas is a modular energy-monitoring and EV charging intelligence solution
for Home Assistant.

The project integrates real-time electricity consumption from a compatible energy
meter with Home Assistant and adds energy monitoring, configurable electricity
pricing, Nord Pool spot prices, EV charging planning, charging decisions,
notifications, diagnostics, health monitoring, and a dedicated dashboard.

ITME EnergiKompas is designed around a stable internal entity layer so dashboards,
automations, and charging logic can remain independent of the specific external
integrations supplying data.

---

## Features

ITME EnergiKompas currently provides:

### Energy monitoring

- Real-time household power consumption
- Accumulated energy consumption
- Daily, weekly, monthly, and yearly energy statistics
- Historical power and energy views
- ITME EnergiKompas communication and data-quality monitoring

### Electricity pricing

- Nord Pool spot-price integration
- DK1 and DK2 price-area selection
- Hourly or quarter-hour pricing model
- Configurable electricity supplier surcharge
- Configurable local grid tariffs
- Configurable Energinet tariff
- Configurable electricity tax
- VAT calculation
- Calculated current electricity price

### EV integration

ITME EnergiKompas provides a normalized EV abstraction layer for:

- Battery state of charge
- Vehicle connection state
- Charging power

The source entities are configurable, allowing ITME EnergiKompas to work independently
of a specific vehicle or charger integration.

### EV Charging Planner

The EV Charging Planner can calculate:

- Required battery energy
- Required grid energy
- Estimated charging duration
- Charging deadline
- Available charging time
- Planned charging start
- Planned charging end
- Estimated charging cost
- Charging-plan status

The planner uses available Nord Pool price periods to determine an economical
charging period within the configured charging window.

### Charging Decision Engine

The Charging Decision Engine evaluates the active charging plan and exposes a
stable recommendation to Home Assistant.

Typical decision states include:

- `INVALID_PLAN`
- `DEADLINE_IMPOSSIBLE`
- `WAITING_FOR_PLAN`
- `WAITING_FOR_START`
- `CHARGING_RECOMMENDED`
- `PLAN_COMPLETED`

ITME EnergiKompas currently provides charging recommendations and does not directly
control the physical EV charger.

### Intelligent Notifications

ITME EnergiKompas contains a centralized notification architecture supporting:

- Home Assistant Persistent Notifications
- Home Assistant `notify.*` services
- Global notification enable/disable
- Selectable notification categories
- EV charging-plan notifications
- Charging start and stop recommendations
- Deadline warnings
- Missing-price warnings
- Manual charging-plan recalculation notifications

The EV Notification Engine defines the following diagnostic events:

| Event | Description |
|---|---|
| `N1001` | Charging plan calculated |
| `N1002` | Charging should start |
| `N1003` | Charging should stop |
| `N1004` | Charging deadline cannot be reached |
| `N1005` | Tomorrow's prices are unavailable |
| `N1006` | Charging plan manually recalculated |

Notification delivery is centralized through:

```text
script.itme_energikompas_send_notification
```

### Dashboard

ITME EnergiKompas includes a modular YAML dashboard containing six primary views:

1. System Status
2. Diagnostics
3. Health
4. Energy
5. EV
6. Settings

The dashboard is separated from the backend package and communicates with
ITME EnergiKompas through stable ITME EnergiKompas entities.

---

## Architecture

ITME EnergiKompas is divided into several logical layers:

```text
External data sources
        │
        ├── Compatible energy meter / Saveeye data source
        ├── Nord Pool
        └── EV / charger integration
        │
        ▼
Home Assistant integrations
        │
        ▼
ITME EnergiKompas normalization layer
        │
        ▼
ITME EnergiKompas engines
        │
        ├── Energy calculations
        ├── Pricing
        ├── Health monitoring
        ├── EV Charging Window
        ├── EV Charging Calculation
        ├── EV Charging Planner
        ├── EV Plan Lifecycle
        ├── EV Decision Engine
        └── Notification Engine
        │
        ▼
Stable ITME EnergiKompas entities
        │
        ├── Dashboard
        ├── Automations
        └── Notifications
```

The architecture deliberately separates external integrations from ITME EnergiKompas's
internal logic.

For example, an EV integration does not need to expose a specific entity name.
Instead, its entities are mapped to ITME EnergiKompas's normalized EV interface.

Additional architectural documentation is available in
[Project Architecture](docs/Project-Architecture.md).

---

## Requirements

ITME EnergiKompas requires:

- Home Assistant
- MQTT support in Home Assistant
- A compatible electricity meter or telemetry data source
- Nord Pool integration for spot-price functionality

EV functionality additionally requires suitable Home Assistant entities for
the required vehicle or charger data.

The dashboard is YAML-based and uses Home Assistant entities provided by the
ITME EnergiKompas package.

Before installation, review the complete
[Installation Guide](packages/itme_energikompas/INSTALLATION.md).

---

## Quick Start

### 1. Install the ITME EnergiKompas package

Copy:

```text
packages/itme_energikompas/
```

from this repository to:

```text
/config/packages/itme_energikompas/
```

in Home Assistant.

The resulting structure should begin with:

```text
/config/packages/itme_energikompas/
├── itme_energikompas.yaml
├── mqtt.yaml
├── sensor.yaml
├── template.yaml
├── automations.yaml
├── input_boolean.yaml
├── input_button.yaml
├── input_datetime.yaml
├── input_number.yaml
├── input_select.yaml
├── input_text.yaml
├── utility_meter.yaml
└── scripts/
```

### 2. Enable the package

Add the following to `configuration.yaml`:

```yaml
homeassistant:
  packages:
    itme_energikompas: !include packages/itme_energikompas/itme_energikompas.yaml
```

### 3. Configure MQTT

Configure Home Assistant MQTT and the ITME EnergiKompas MQTT source according to the
[Installation Guide](packages/itme_energikompas/INSTALLATION.md).

### 4. Configure Nord Pool

Install and configure the Nord Pool integration in Home Assistant.

ITME EnergiKompas supports:

```text
DK1
DK2
```

Select the appropriate price area through:

```text
input_select.itme_energikompas_nordpool_area
```

The actual Nord Pool source entities are mapped through ITME EnergiKompas configuration
helpers rather than being hard-coded into the dashboard.

### 5. Configure EV sources

If EV functionality is required, configure the source entities for:

```text
input_text.itme_energikompas_ev_batteriniveau_kilde
input_text.itme_energikompas_ev_tilsluttet_kilde
input_text.itme_energikompas_ev_ladeeffekt_kilde
```

### 6. Validate Home Assistant

Run:

```bash
ha core check
```

Resolve any reported configuration errors before restarting Home Assistant.

For the complete installation procedure, use:

[ITME EnergiKompas Installation Guide](packages/itme_energikompas/INSTALLATION.md)

---

## ITME EnergiKompas and MQTT

ITME EnergiKompas receives electricity-meter telemetry through MQTT.

The MQTT layer provides the raw measurement data used by the ITME EnergiKompas energy
monitoring system.

ITME EnergiKompas then exposes normalized Home Assistant entities for use by the
remaining system.

This separation keeps the dashboard and higher-level logic independent of the
raw MQTT payload.

MQTT must therefore be operational before ITME EnergiKompas energy calculations can
function correctly.

Detailed MQTT configuration and validation procedures are documented in the
[Installation Guide](packages/itme_energikompas/INSTALLATION.md).

---

## Energy and Pricing

ITME EnergiKompas calculates the current electricity price from several components.

Conceptually:

```text
Spot price
    +
Electricity supplier surcharge
    +
Local grid tariff
    +
Energinet tariff
    +
Electricity tax
    +
VAT
    =
Current electricity price
```

Relevant configuration helpers include:

```text
input_number.itme_energikompas_energiselskab_tillaeg
input_number.itme_energikompas_energinet_tarif
input_number.itme_energikompas_elafgift
input_select.itme_energikompas_prisberegningsmodel
```

ITME EnergiKompas supports two price-calculation modes:

```text
Kvarter
Time
```

The selected spot price is combined with the configured tariffs and taxes to
produce ITME EnergiKompas's calculated electricity price.

Users are responsible for entering tariffs, taxes, and supplier charges that
match their own electricity agreement and grid area.

---

## Nord Pool

Nord Pool provides the spot-price data used by ITME EnergiKompas's pricing and EV
charging systems.

The configured price area is selected through:

```text
input_select.itme_energikompas_nordpool_area
```

Supported areas are:

```text
DK1
DK2
```

ITME EnergiKompas intentionally avoids hard-coded Nord Pool entity IDs.

Instead, external Nord Pool entities are mapped using:

```text
input_text.itme_energikompas_nordpool_config_entry
input_text.itme_energikompas_nordpool_current_price_source
input_text.itme_energikompas_nordpool_tomorrow_available_source
```

ITME EnergiKompas maintains internal price-data sensors including:

```text
sensor.itme_energikompas_nordpool_prisdata_i_dag
sensor.itme_energikompas_nordpool_prisdata_i_morgen
```

These normalized entities allow the Charging Planner and dashboard to operate
without depending directly on installation-specific Nord Pool entity IDs.

---

## EV Configuration

ITME EnergiKompas uses a configurable abstraction layer between external EV integrations
and its internal EV logic.

Configure the source entities using:

```text
input_text.itme_energikompas_ev_batteriniveau_kilde
input_text.itme_energikompas_ev_tilsluttet_kilde
input_text.itme_energikompas_ev_ladeeffekt_kilde
```

ITME EnergiKompas then exposes normalized entities including:

```text
sensor.itme_energikompas_ev_batteriniveau
binary_sensor.itme_energikompas_ev_tilsluttet
sensor.itme_energikompas_ev_ladeeffekt
```

Vehicle parameters are configured using helpers such as:

```text
input_number.itme_energikompas_ev_batterikapacitet
input_number.itme_energikompas_ev_ladeeffekt
input_number.itme_energikompas_ev_ladeeffektivitet
input_number.itme_energikompas_ev_oplad_med
```

This design means the ITME EnergiKompas charging logic does not need to know whether the
original information comes from a vehicle integration, charger integration, or
another Home Assistant entity.

---

## EV Charging Planner

The Charging Planner combines:

```text
Vehicle configuration
        +
Charging requirement
        +
Charging efficiency
        +
Charging power
        +
Charging window
        +
Charging deadline
        +
Nord Pool price periods
        │
        ▼
Optimized charging plan
```

Important calculated entities include:

```text
sensor.itme_energikompas_ev_noedvendig_batterienergi
sensor.itme_energikompas_ev_noedvendig_netenergi
sensor.itme_energikompas_ev_estimeret_ladetid
sensor.itme_energikompas_ev_ladevarighed

sensor.itme_energikompas_ev_ladevindue_start
sensor.itme_energikompas_ev_ladevindue_slut
sensor.itme_energikompas_ev_ladefrist
sensor.itme_energikompas_ev_tilgaengelig_tid

sensor.itme_energikompas_ev_plan_id
sensor.itme_energikompas_ev_planlagt_ladestart
sensor.itme_energikompas_ev_planlagt_ladeslut
sensor.itme_energikompas_ev_estimeret_ladepris
sensor.itme_energikompas_ev_planstatus
```

The planner calculates a charging period from the available price data while
respecting the configured charging constraints.

More information is available in:

[Charging Planner](docs/Charging-Planner.md)

and:

[EV Plan Lifecycle](docs/EV-Plan-Lifecycle.md)

---

## Decision Engine

The Decision Engine converts the calculated charging plan into a simple
charging recommendation.

Its primary output is:

```text
binary_sensor.itme_energikompas_ev_ladning_anbefalet
```

Additional decision information is exposed through:

```text
sensor.itme_energikompas_ev_beslutning
sensor.itme_energikompas_ev_naeste_statusskift
```

The Decision Engine evaluates the plan in the following priority order:

```text
INVALID_PLAN
DEADLINE_IMPOSSIBLE
WAITING_FOR_PLAN
WAITING_FOR_START
CHARGING_RECOMMENDED
PLAN_COMPLETED
```

The engine evaluates relevant planner changes and periodically reevaluates the
current charging state.

ITME EnergiKompas does not currently use this decision to directly switch a physical
charger. The decision is exposed as a stable Home Assistant entity that can be
used by dashboards, notifications, and future automation layers.

See:

[Charging Decision Engine](docs/Charging-Decision-Engine_v1.1.md)

---

## Intelligent Notifications

ITME EnergiKompas uses a centralized notification delivery script:

```text
script.itme_energikompas_send_notification
```

Global notification control is provided by:

```text
input_boolean.itme_energikompas_notification_enable
```

The delivery method is selected through:

```text
input_select.itme_energikompas_notification_method
```

Supported delivery methods are:

```text
Persistent Notification
Notify Service
```

When `Notify Service` is selected, configure:

```text
input_text.itme_energikompas_notification_service
```

with a valid Home Assistant `notify.*` action.

EV notification categories can be individually enabled or disabled through the
corresponding ITME EnergiKompas notification helpers.

The notification architecture separates:

```text
Event detection
      │
      ▼
Notification policy
      │
      ▼
Delivery method
```

This prevents individual ITME EnergiKompas subsystems from depending directly on a
specific mobile application or notification provider.

Additional documentation:

[Notification Architecture](docs/Notification-Architecture.md)

[Notification Engine](docs/Notification-Engine-v1.24.0-Feature-Complete.md)

---

## Dashboard

The ITME EnergiKompas dashboard is distributed separately from the backend package:

```text
dashboard/
```

Its main entry point is:

```text
dashboard/dashboard.yaml
```

The dashboard currently contains six views:

```text
01_system_status.yaml
02_diagnostics.yaml
03_health.yaml
04_energy.yaml
05_ev.yaml
06_settings.yaml
```

Reusable cards are stored under:

```text
dashboard/cards/
```

The dashboard includes dedicated areas for:

- System status
- Diagnostics
- Health monitoring
- Energy monitoring
- EV charging
- ITME EnergiKompas configuration

The dashboard is designed to consume stable `itme_energikompas_*` entities rather than
installation-specific source entities.

A dashboard release manifest is included:

```text
dashboard/MANIFEST.md
dashboard/manifest-files.txt
dashboard/manifest-sha256.txt
```

The SHA-256 manifest can be validated from the dashboard directory with:

```bash
sha256sum -c manifest-sha256.txt
```

---

## Documentation

The repository contains additional documentation for installation,
configuration, architecture, development, and troubleshooting.

### User documentation

- [Installation](packages/itme_energikompas/INSTALLATION.md)
- [Upgrade](packages/itme_energikompas/UPGRADE.md)
- [Troubleshooting](packages/itme_energikompas/TROUBLESHOOTING.md)

### Project documentation

- [Changelog](docs/CHANGELOG.md)
- [Releases](docs/RELEASES.md)
- [Roadmap](docs/Roadmap.md)
- [Project Architecture](docs/Project-Architecture.md)
- [Development Handbook](docs/Development-Handbook.md)

### EV and notification architecture

- [Charging Planner](docs/Charging-Planner.md)
- [Charging Decision Engine](docs/Charging-Decision-Engine_v1.1.md)
- [EV Plan Lifecycle](docs/EV-Plan-Lifecycle.md)
- [Notification Architecture](docs/Notification-Architecture.md)
- [Notification Engine](docs/Notification-Engine-v1.24.0-Feature-Complete.md)

### Development

Contributions and development guidelines are available in:

[CONTRIBUTING.md](CONTRIBUTING.md)

---

## License

ITME EnergiKompas is released under the MIT License.

See [LICENSE](LICENSE) for the complete license text.

---

## Author

**Casper Sanderhof – IT made Easy**

Copyright (c) 2026 Casper Sanderhof - IT made Easy