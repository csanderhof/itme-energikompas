# ITME EnergiKompas for Home Assistant -- Installation Guide

This guide installs the ITME EnergiKompas Home Assistant package and YAML
dashboard and then configures MQTT, electricity pricing, Nord Pool,
notifications, and the optional EV Charging Planner.

> **Important:** Merge the examples in this guide into your existing
> Home Assistant configuration. Do **not** replace your complete
> `configuration.yaml`.

## Contents

1.  Prerequisites
2.  Install the ITME EnergiKompas files
3.  Configure `configuration.yaml`
4.  First startup
5.  ITME EnergiKompas / MQTT setup
6.  Nord Pool setup
7.  Notification setup
8.  EV / Charging Planner setup
9.  Final validation
10. Troubleshooting
11. Information to include in a GitHub issue

------------------------------------------------------------------------

# 1. Prerequisites

## 1.1 Required

You need:

-   Home Assistant with access to `/config`
-   access to edit YAML files; Studio Code Server / VS Code is
    recommended
-   an MQTT broker
-   the Home Assistant MQTT integration
-   a dedicated MQTT user for ITME EnergiKompas
-   the ITME EnergiKompas mobile app configured to publish telemetry to the broker
-   network connectivity from the phone/ITME EnergiKompas app to the MQTT broker

This guide assumes Home Assistant OS with the Mosquitto broker app. An
external MQTT broker can also be used.

The ITME EnergiKompas package currently expects telemetry on:

``` text
saveeye/telemetry
```

## 1.2 Required for electricity-price and Charging Planner functions

Install and configure the Home Assistant Nord Pool integration if you
want spot-price calculations or the EV Charging Planner.

You will later configure:

-   Nord Pool Config Entry ID
-   price area: `DK1` or `DK2`
-   current-price entity
-   tomorrow-price-available entity

## 1.3 Optional

Depending on the features you want to use:

-   Home Assistant Companion App for push notifications
-   vehicle or charger entities for live EV information
-   EV Charging Planner configuration and weekly schedule

The core ITME EnergiKompas energy-monitoring installation does not require an EV
integration.

------------------------------------------------------------------------

# 2. Install the ITME EnergiKompas files

## 2.1 Back up Home Assistant

Create a Home Assistant backup before changing the configuration.

## 2.2 Copy the repository directories

Copy the repository directories:

``` text
packages/
itme_energikompas/
```

into the Home Assistant `/config` directory.

Do not copy the repository itself as an extra directory level.

Correct:

``` text
/config/packages/itme_energikompas/
/config/itme_energikompas/dashboard/
```

Incorrect:

``` text
/config/ITME EnergiKompas-Home-Assistant/packages/itme_energikompas/
```

## 2.3 Expected package structure

The important package files are:

``` text
/config/packages/itme_energikompas/
├── automations.yaml
├── input_boolean.yaml
├── input_button.yaml
├── input_datetime.yaml
├── input_number.yaml
├── input_select.yaml
├── input_text.yaml
├── mqtt.yaml
├── itme_energikompas.yaml
├── sensor.yaml
├── template.yaml
├── utility_meter.yaml
└── scripts/
    ├── calibrate_meter.yaml
    ├── daily_energy_summary.yaml
    └── send_notification.yaml
```

The dashboard entry point must be:

``` text
/config/itme_energikompas/dashboard/dashboard.yaml
```

with its `views/` and `cards/` directories preserved.

Optional terminal verification:

``` bash
find /config/packages/itme_energikompas -type f | sort
find /config/itme_energikompas/dashboard -type f | sort
```

Do not restart Home Assistant yet.

------------------------------------------------------------------------

# 3. Configure `configuration.yaml`

Open:

``` text
/config/configuration.yaml
```

## 3.1 Enable the ITME EnergiKompas package

If no `homeassistant:` section exists, add:

``` yaml
homeassistant:
  packages:
    itme_energikompas: !include packages/itme_energikompas/itme_energikompas.yaml
```

If `homeassistant:` already exists, add only the `packages:` content
beneath the existing section.

Example:

``` yaml
homeassistant:
  name: Home
  country: DK

  packages:
    itme_energikompas: !include packages/itme_energikompas/itme_energikompas.yaml
```

> Do not create a second `homeassistant:` key.

## 3.2 Register the ITME EnergiKompas dashboard

If no `lovelace:` section exists, add:

``` yaml
lovelace:
  mode: storage

  dashboards:
    itme-energikompas:
      mode: yaml
      title: ITME EnergiKompas
      icon: mdi:meter-electric
      show_in_sidebar: true
      filename: itme_energikompas/dashboard/dashboard.yaml
```

If `lovelace:` or `dashboards:` already exists, merge the ITME EnergiKompas
dashboard into the existing structure. Do not create duplicate YAML
keys.

## 3.3 Validate before restart

Run:

``` bash
ha core check
```

Expected result:

``` text
Processing... Done.

Command completed successfully.
```

Do not restart Home Assistant if the configuration check fails.

------------------------------------------------------------------------

# 4. First startup

Restart Home Assistant after `ha core check` succeeds.

Verify:

-   ITME EnergiKompas appears in the sidebar
-   the dashboard opens without YAML errors
-   the Overview, System Status, Diagnostics, Health, Energy, EV, and Setup views
    load
-   ITME EnergiKompas helpers exist under Developer Tools → States

Useful helper checks include:

``` text
input_number.itme_energikompas_startmaalerstand
input_select.itme_energikompas_nordpool_area
input_text.itme_energikompas_nordpool_config_entry
input_text.itme_energikompas_notification_service
input_button.itme_energikompas_ev_genberegn_ladeplan
```

At this stage, Nord Pool and EV entities may still be `unknown` or
`unavailable`. That does not by itself indicate a failed core
installation.

------------------------------------------------------------------------

# 5. ITME EnergiKompas / MQTT setup

## 5.1 Install and connect MQTT

On Home Assistant OS, install and start the Mosquitto broker app and
ensure that the MQTT integration is connected.

## 5.2 Create a dedicated MQTT user

Create a separate Home Assistant user for ITME EnergiKompas, for example:

``` text
Username: itme_energikompas_mqtt
Password: <strong separate password>
```

Do not grant administrator privileges.

## 5.3 Configure the ITME EnergiKompas app

Enter the MQTT settings in the ITME EnergiKompas app:

``` text
Broker/IP address: <Home Assistant or MQTT broker IP>
Username:          itme_energikompas_mqtt
Password:          <the MQTT user's password>
```

The package expects:

``` text
saveeye/telemetry
```

## 5.4 Verify raw MQTT telemetry

Use the Home Assistant MQTT integration to listen to:

``` text
saveeye/telemetry
```

ITME EnergiKompas should publish JSON containing data used by the package,
including:

``` text
activeActualConsumption.total
activeTotalConsumption.total
wifiRssi
timestamp
saveeyeDeviceSerialNumber
meterType
```

The package creates the MQTT sensors automatically.

The accumulated energy value is converted to kWh by the package, while
current consumption is exposed in W.

The timestamp sensor uses an MQTT expiry timeout. If no new message is
received for 300 seconds, it becomes unavailable; the ITME EnergiKompas
connection-status logic uses this to detect missing telemetry.

## 5.5 Verify Home Assistant entities

Check Developer Tools → States.

Important end-to-end checks include:

``` text
sensor.itme_energikompas_aktuelt_effektforbrug
sensor.itme_energikompas_itme_energikompas_wifi_signal
sensor.itme_energikompas_last_measurement
binary_sensor.itme_energikompas_online
```

A changing numerical value for `sensor.itme_energikompas_aktuelt_effektforbrug`
confirms the basic path:

``` text
ITME EnergiKompas → app → MQTT → Home Assistant → ITME EnergiKompas sensor
```

------------------------------------------------------------------------

# 6. Nord Pool setup

Nord Pool is required for spot-price calculations and the EV Charging
Planner.

Install and configure the Home Assistant Nord Pool integration first.

Then open the ITME EnergiKompas Setup dashboard and configure the Nord Pool
section.

## 6.1 Price area

Select:

``` text
DK1
```

or:

``` text
DK2
```

using:

``` text
input_select.itme_energikompas_nordpool_area
```

Choose the same electricity area used by your Nord Pool configuration.

## 6.2 Nord Pool Config Entry ID

Enter the Config Entry ID of your Nord Pool integration into:

``` text
input_text.itme_energikompas_nordpool_config_entry
```

The ID is installation-specific and is deliberately not hardcoded in
ITME EnergiKompas.

## 6.3 Current Price Source

Enter the current-price entity from your Nord Pool installation into:

``` text
input_text.itme_energikompas_nordpool_current_price_source
```

Typical entity names may look like:

``` text
sensor.nord_pool_dk1_current_price
sensor.nord_pool_dk2_current_price
```

Verify the actual entity name in your own Home Assistant installation.

## 6.4 Tomorrow Available Source

Enter the entity indicating whether tomorrow's prices are available
into:

``` text
input_text.itme_energikompas_nordpool_tomorrow_available_source
```

A typical entity may look like:

``` text
binary_sensor.nord_pool_dk2_tomorrow_price_available
```

Again, use the entity that actually exists in your installation.

## 6.5 Validate Nord Pool

Check:

``` text
sensor.itme_energikompas_spotpris_kvarter
sensor.itme_energikompas_spotpris_time
sensor.itme_energikompas_nordpool_prisdata_i_dag
sensor.itme_energikompas_nordpool_prisdata_i_morgen
```

The two spot-price sensors should contain numerical values when source
data is available.

The cache sensors should contain valid price periods. Do not use an
exact period count as a universal pass/fail condition.

Tomorrow's cache may legitimately be empty before tomorrow's market
prices have been published.

------------------------------------------------------------------------

# 7. Notification setup

Notifications are optional.

Open:

**ITME EnergiKompas → Setup → Notifications**

The important controls are:

``` text
input_boolean.itme_energikompas_notification_enable
input_select.itme_energikompas_notification_method
input_text.itme_energikompas_notification_service
```

## 7.1 Persistent Notification

Use Persistent Notification as the simplest first test. It does not
require a phone.

Test notification delivery through:

``` text
script.itme_energikompas_send_notification
```

Testing through the ITME EnergiKompas script verifies ITME EnergiKompas's notification
abstraction rather than only the underlying Home Assistant service.

## 7.2 Mobile push notification

For mobile notifications:

1.  install and register the Home Assistant Companion App
2.  find the phone's notification action/service
3.  enter it in the ITME EnergiKompas **Notify-service** field
4.  select the Notify Service delivery method
5.  test through `script.itme_energikompas_send_notification`

A mobile notification target typically follows the form:

``` text
notify.mobile_app_<device>
```

Do not hardcode a personal phone service into the ITME EnergiKompas YAML files.

Individual general and EV notification categories can be enabled or
disabled independently. The global notification switch must also be
enabled.

------------------------------------------------------------------------

# 8. EV / Charging Planner setup

EV functionality is optional. The Charging Planner can operate without an external EV
integration, while live telemetry and automatic START/STOP control can be added when required.

## 8.1 Choose the EV integration mode

Use the Setup dashboard to control:

``` text
input_boolean.itme_energikompas_ev_integration_enabled
input_select.itme_energikompas_ev_source_mode
```

The supported modes are:

| Mode | EV telemetry | Required battery energy | Automatic control |
|---|---|---|---|
| External EV integration disabled | unavailable | Manual EnergiKompas calculation | No |
| `Custom` | Configurable Home Assistant entities | Manual EnergiKompas calculation | No |
| `ITME EV Bridge` | Normalized Bridge entities | `sensor.itme_ev_required_energy` | Optional |

Source readiness can be verified with:

``` text
sensor.itme_energikompas_ev_source_status
sensor.itme_energikompas_ev_source_reason
```

A correctly configured active source should normally report `ready` and `none`.

## 8.2 Manual Charging Planner inputs

The manual calculation path uses:

``` text
input_number.itme_energikompas_ev_batterikapacitet
input_number.itme_energikompas_ev_oplad_med
input_number.itme_energikompas_ev_ladeeffektivitet
input_number.itme_energikompas_ev_ladeeffekt
```

`itme_energikompas_ev_oplad_med` means percentage points of configured battery capacity to add;
it is not a target SoC. Required battery energy is therefore battery capacity × charge-by / 100.

This manual required-energy path is used when external EV integration is disabled and in
`Custom` mode. Charging efficiency and configured AC charging power remain downstream planner
inputs regardless of the required-energy source.

## 8.3 Weekly charging schedule

Configure the relevant days and schedule values: day enabled/disabled, available from, available
until, and charged-by/deadline. The planner combines the resulting charging window with the
required charging duration and available Nord Pool price data.

## 8.4 Custom EV source mapping

Select `Custom` when existing Home Assistant vehicle/charger entities should provide live
telemetry. Configure:

``` text
input_text.itme_energikompas_ev_batteriniveau_kilde
input_text.itme_energikompas_ev_ladeeffekt_kilde
input_text.itme_energikompas_ev_tilsluttet_kilde
```

These feed the stable EnergiKompas entities:

``` text
sensor.itme_energikompas_ev_batteriniveau
sensor.itme_energikompas_ev_ladeeffekt
binary_sensor.itme_energikompas_ev_tilsluttet
```

Custom telemetry does not transfer charging-requirement authority or automatic control to the
external integration.

## 8.5 ITME EV Bridge

Select `ITME EV Bridge` when the separately installed Bridge provides the normalized EV contract.
A healthy Bridge supplies telemetry and the required charging energy. Verify, as applicable:

``` text
sensor.itme_ev_bridge_status
binary_sensor.itme_ev_bridge_ready
sensor.itme_ev_required_energy
binary_sensor.itme_ev_plugged_in
binary_sensor.itme_ev_charging
sensor.itme_ev_charging_power
```

EnergiKompas then exposes the selected charging requirement through:

``` text
sensor.itme_energikompas_ev_noedvendig_batterienergi
```

Its `requirement_source` attribute can be used to verify whether the value came from manual
EnergiKompas configuration or ITME EV Bridge.

## 8.6 Required-energy and planner validation

The normalized calculation chain is:

``` text
Required battery energy
        ↓
Charging efficiency
        ↓
Required grid energy
        ↓
AC charging power
        ↓
Estimated charging time
        ↓
Charging window + Nord Pool prices
        ↓
Charging Planner
```

Verify:

``` text
sensor.itme_energikompas_ev_noedvendig_batterienergi
sensor.itme_energikompas_ev_noedvendig_netenergi
sensor.itme_energikompas_ev_estimeret_ladetid
sensor.itme_energikompas_ev_planlagt_ladestart
sensor.itme_energikompas_ev_planlagt_ladeslut
sensor.itme_energikompas_ev_estimeret_ladepris
sensor.itme_energikompas_ev_planstatus
sensor.itme_energikompas_ev_beslutning
binary_sensor.itme_energikompas_ev_ladning_anbefalet
```

## 8.7 Optional automatic START/STOP control

Automatic control requires `ITME EV Bridge` mode and is enabled separately with:

``` text
input_boolean.itme_energikompas_ev_control_enabled
```

EnergiKompas does not call a charger-specific service directly. The control path is:

``` text
Charging Planner → Decision Engine → Control State Machine
        → ITME EV Bridge public control contract → START / STOP
```

Before enabling automatic control, verify:

``` text
sensor.itme_ev_control_status
binary_sensor.itme_ev_control_start_available
binary_sensor.itme_ev_control_stop_available
```

EnergiKompas diagnostics are exposed through:

``` text
sensor.itme_energikompas_ev_control_status
sensor.itme_energikompas_ev_control_reason
```

The helpers below belong to the internal control state machine and should not normally be changed
manually:

``` text
input_select.itme_energikompas_ev_control_ownership
input_select.itme_energikompas_ev_control_fault
```

When EnergiKompas starts a planned charging session it may take ownership while charging and
release ownership after the planned stop. Charging that was already active without EnergiKompas
ownership is treated as manual/external charging rather than automatically claimed.

## 8.8 Recalculate and validate the plan

Use:

``` text
input_button.itme_energikompas_ev_genberegn_ladeplan
```

Then verify the planner and decision entities above. If automatic control is enabled, also verify
that control status/reason agree with the recommendation, plug state, actual charging state, and
Bridge control availability.

------------------------------------------------------------------------

# 9. Final validation

Use this checklist after installation.

## 9.1 ITME EnergiKompas Core Ready

``` text
[ ] ha core check passes
[ ] Home Assistant starts without ITME EnergiKompas YAML errors
[ ] ITME EnergiKompas appears in the sidebar
[ ] ITME EnergiKompas dashboard opens
[ ] MQTT integration is connected
[ ] saveeye/telemetry receives JSON
[ ] sensor.itme_energikompas_aktuelt_effektforbrug is numerical
[ ] sensor.itme_energikompas_last_measurement is valid
[ ] binary_sensor.itme_energikompas_online is on while telemetry is arriving
[ ] Energy dashboard displays ITME EnergiKompas data
```

If all of these pass, the core ITME EnergiKompas installation is ready.

## 9.2 ITME EnergiKompas Energy Ready

For price and cost functions:

``` text
[ ] Energy-company surcharge configured
[ ] Energinet tariff configured
[ ] Electricity tax configured
[ ] Grid tariffs configured
[ ] Nord Pool integration installed
[ ] Correct DK1/DK2 area selected
[ ] Nord Pool Config Entry ID configured
[ ] Current Price Source configured
[ ] Tomorrow Available Source configured
[ ] sensor.itme_energikompas_spotpris_kvarter is numerical
[ ] sensor.itme_energikompas_spotpris_time is numerical
[ ] Today's Nord Pool cache contains price periods
```

When tomorrow's prices are published:

``` text
[ ] Tomorrow's Nord Pool cache contains price periods
```

## 9.3 ITME EnergiKompas Notifications Ready --- optional

``` text
[ ] Global notifications enabled
[ ] Delivery method selected
[ ] script.itme_energikompas_send_notification tested
```

For mobile push:

``` text
[ ] Companion App registered
[ ] Correct notify.mobile_app_* target configured
[ ] Test notification received on phone
```

## 9.4 ITME EnergiKompas EV Ready --- optional

``` text
[ ] Required-energy path selected and numerical
[ ] Charging efficiency configured
[ ] AC charging power configured
[ ] Relevant weekly schedule enabled
[ ] Availability window configured
[ ] Deadline configured
[ ] Nord Pool validation passes
[ ] Required grid energy is numerical
[ ] Estimated charging time is numerical
[ ] Planner produces a meaningful plan/status
[ ] Decision Engine produces a meaningful decision
```

When external EV integration is enabled:

``` text
[ ] EV source mode selected
[ ] sensor.itme_energikompas_ev_source_status = ready
[ ] Battery/charging/connection telemetry is plausible
```

For ITME EV Bridge automatic control:

``` text
[ ] ITME EV Bridge is ready
[ ] Start control is available
[ ] Stop control is available
[ ] Automatic EV control enabled only after validation
[ ] sensor.itme_energikompas_ev_control_status is meaningful
[ ] sensor.itme_energikompas_ev_control_reason is consistent with current state
```

------------------------------------------------------------------------

# 10. Troubleshooting

## 10.1 Recommended troubleshooting order

Always work from the data source forward:

``` text
ITME EnergiKompas
   ↓
MQTT
   ↓
ITME EnergiKompas Core
   ↓
Energy / pricing
   ↓
Nord Pool
   ↓
Charging Planner
   ↓
Notifications
```

## 10.2 Home Assistant configuration fails

Run:

``` bash
ha core check
```

Common causes include:

-   YAML indentation
-   duplicate `homeassistant:` key
-   duplicate `lovelace:` key
-   incorrect `!include` path
-   missing ITME EnergiKompas files

Do not restart until the configuration check succeeds.

## 10.3 ITME EnergiKompas dashboard is missing

Verify:

``` text
/config/itme_energikompas/dashboard/dashboard.yaml
```

and:

``` yaml
filename: itme_energikompas/dashboard/dashboard.yaml
```

If ITME EnergiKompas entities exist but the dashboard does not, troubleshoot the
Lovelace dashboard configuration rather than MQTT.

## 10.4 ITME EnergiKompas entities are completely missing

Verify:

``` text
/config/packages/itme_energikompas/itme_energikompas.yaml
```

and the package include in `configuration.yaml`.

A useful distinction is:

``` text
Entity does not exist
→ package/configuration problem

Entity exists but is unavailable
→ source/runtime problem
```

## 10.5 No MQTT telemetry

Listen to:

``` text
saveeye/telemetry
```

Check:

-   broker is running
-   MQTT integration is connected
-   ITME EnergiKompas MQTT username/password
-   broker IP address in the ITME EnergiKompas app
-   network connectivity
-   correct MQTT topic

## 10.6 MQTT JSON arrives but ITME EnergiKompas sensors do not update

Check that the payload contains the expected fields:

``` text
activeActualConsumption.total
activeTotalConsumption.total
wifiRssi
timestamp
saveeyeDeviceSerialNumber
meterType
```

This isolates the problem to the MQTT sensor/payload layer rather than
broker connectivity.

## 10.7 ITME EnergiKompas goes offline after five minutes

The timestamp MQTT sensor uses:

``` yaml
expire_after: 300
```

No telemetry for 300 seconds therefore makes the source unavailable and
ITME EnergiKompas's connection status can change to offline.

Investigate why telemetry stopped rather than disabling the status
logic.

## 10.8 `sensor.itme_energikompas_spotpris_kvarter` is unavailable

Use Developer Tools → Template:

``` jinja
{% set source =
  states('input_text.itme_energikompas_nordpool_current_price_source') | trim
%}

Source: {{ source }}
Source state: {{ states(source) }}

Valid:
{{
  source not in ['', 'unknown', 'unavailable']
  and states(source) not in ['unknown', 'unavailable', 'none', '']
}}
```

If `Valid` is `False`, verify the configured source entity.

## 10.9 Tomorrow's Nord Pool cache is empty

Check:

``` text
input_text.itme_energikompas_nordpool_tomorrow_available_source
```

Tomorrow's prices may simply not have been published yet.

Troubleshoot in this order:

``` text
Tomorrow Available Source
→ Nord Pool availability
→ nordpool.get_prices_for_date
→ ITME EnergiKompas tomorrow cache
```

## 10.10 Charging Planner produces no plan

Check the calculation chain:

``` text
Battery capacity + Charge by %
        ↓
Required battery energy
        ↓
Charging efficiency
        ↓
Required grid energy
        ↓
AC charging power
        ↓
Estimated charging time
        ↓
Weekly charging window + price data
        ↓
Charging Planner
```

Inspect:

``` text
sensor.itme_energikompas_ev_noedvendig_batterienergi
sensor.itme_energikompas_ev_noedvendig_netenergi
sensor.itme_energikompas_ev_estimeret_ladetid
sensor.itme_energikompas_ev_ladevindue_start
sensor.itme_energikompas_ev_ladefrist
```

## 10.11 Required EV energy looks wrong

Remember that **Charge by** is not target SoC.

For example:

``` text
Battery capacity: 60 kWh
Charge by:        40 %

Required battery energy = 24 kWh
```

## 10.12 EV battery level is unavailable

Check:

``` text
input_text.itme_energikompas_ev_batteriniveau_kilde
```

The source must exist and provide a valid numerical state.

## 10.13 EV is not shown as connected

Check:

``` text
input_text.itme_energikompas_ev_tilsluttet_kilde
```

Accepted connected states are:

``` text
on
connected
plugged_in
plugged in
tilsluttet
true
```

## 10.14 Live EV charging power is wrong

Check the unit of the mapped source entity.

The current ITME EnergiKompas abstraction expects **W**. A source reporting
`3.6 kW` must not be interpreted as `3.6 W`.

## 10.15 Home Assistant notification works but the phone does not

If Persistent Notification works, ITME EnergiKompas's notification engine is
probably functioning.

Then check:

``` text
input_text.itme_energikompas_notification_service
```

and verify that it points to the correct mobile notification
target/action.

------------------------------------------------------------------------

# 11. Information to include in a GitHub issue

Before reporting a problem, collect:

``` text
Home Assistant version:
ITME EnergiKompas version:

ha core check:
PASS / FAIL

ITME EnergiKompas Core:
PASS / FAIL

MQTT telemetry:
PASS / FAIL

Nord Pool:
PASS / FAIL / NOT USED

Charging Planner:
PASS / FAIL / NOT USED

Notifications:
PASS / FAIL / NOT USED

Affected entity:
Entity state:
Relevant Home Assistant log entry:
```

Do **not** post:

-   MQTT passwords
-   Home Assistant access tokens
-   API keys
-   other credentials or secrets

------------------------------------------------------------------------

# Reference documentation

-   Home Assistant configuration packages
-   Home Assistant configuration splitting and `!include`
-   Home Assistant MQTT integration
-   Home Assistant Nord Pool integration
-   Home Assistant Companion App notifications

Use the current official Home Assistant documentation when UI names or
integration behaviour differ from this guide.
