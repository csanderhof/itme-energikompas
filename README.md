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

ITME EnergiKompas can optionally turn charging recommendations into automatic START/STOP
control when ITME EV Bridge is selected as the EV source and automatic EV control is enabled.
Physical charger/vehicle control remains behind the ITME EV Bridge public control contract.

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

ITME EnergiKompas includes a modular YAML dashboard containing seven primary views:

1. Overview
2. System Status
3. Diagnostics
4. Health
5. Energy
6. EV
7. Settings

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

### 5. Configure EV integration

EV integration is optional. In the Setup dashboard, enable external EV integration and select:

```text
ITME EV Bridge
Custom
```

`Custom` uses the configurable source helpers. `ITME EV Bridge` uses the normalized Bridge
contract and can additionally provide required-energy data and optional automatic charging control.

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

External EV integration is optional and is controlled by:

```text
input_boolean.itme_energikompas_ev_integration_enabled
input_select.itme_energikompas_ev_source_mode
```

The supported operating modes are:

| Mode | EV telemetry | Required battery energy | Automatic control |
|---|---|---|---|
| External EV integration disabled | Unavailable | Manual EnergiKompas calculation | No |
| `Custom` | Configurable Home Assistant entities | Manual EnergiKompas calculation | No |
| `ITME EV Bridge` | Normalized ITME EV Bridge entities | `sensor.itme_ev_required_energy` | Optional |

Custom mode maps sources through:

```text
input_text.itme_energikompas_ev_batteriniveau_kilde
input_text.itme_energikompas_ev_tilsluttet_kilde
input_text.itme_energikompas_ev_ladeeffekt_kilde
```

Both Custom and Bridge modes expose the stable EnergiKompas telemetry interface:

```text
sensor.itme_energikompas_ev_batteriniveau
binary_sensor.itme_energikompas_ev_tilsluttet
sensor.itme_energikompas_ev_ladeeffekt
```

Source readiness is exposed through:

```text
sensor.itme_energikompas_ev_source_status
sensor.itme_energikompas_ev_source_reason
```

When external EV integration is disabled, telemetry becomes unavailable by design while the
manual Charging Planner remains usable.

In Custom mode, required battery energy continues to use the configured battery capacity and
`input_number.itme_energikompas_ev_oplad_med`. In ITME EV Bridge mode, a healthy Bridge supplies
the charging requirement through `sensor.itme_ev_required_energy`. EnergiKompas normalizes both
paths as `sensor.itme_energikompas_ev_noedvendig_batterienergi`, so the downstream planner does
not need to know which source supplied the requirement.

Automatic charging control is available only through the ITME EV Bridge control contract and is
enabled separately with:

```text
input_boolean.itme_energikompas_ev_control_enabled
```

The control path is:

```text
Charging Planner
      ↓
Decision Engine
      ↓
binary_sensor.itme_energikompas_ev_ladning_anbefalet
      ↓
EnergiKompas Control State Machine
      ↓
ITME EV Bridge public control contract
      ↓
START / STOP
```

EnergiKompas therefore remains independent of a specific charger or vehicle control integration.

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

The decision is exposed as a stable Home Assistant entity for dashboards and notifications.
When ITME EV Bridge automatic control is enabled, the control state machine also consumes this
decision and requests START/STOP through the Bridge public control contract. EnergiKompas does
not directly depend on a charger-specific control service.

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

The dashboard currently contains seven views:

```text
01_overview.yaml
02_system_status.yaml
03_diagnostics.yaml
04_health.yaml
05_energy.yaml
06_ev.yaml
07_settings.yaml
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