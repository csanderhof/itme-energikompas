# ITME EnergiKompas – Troubleshooting Guide

This guide describes how to diagnose and recover a ITME EnergiKompas installation for
Home Assistant.

The troubleshooting strategy is:

> **Observe → Isolate → Correct → Validate → Escalate**

Do not make multiple unrelated changes at the same time.

Always validate YAML before restarting Home Assistant:

```bash
ha core check
```

A failed configuration check should be investigated before restarting.

---

# 1. Troubleshooting principles

ITME EnergiKompas consists of several layers:

```text
Home Assistant
      │
      ├── ITME EnergiKompas package
      │
      ├── MQTT telemetry
      │
      ├── Energy / Recorder / Statistics
      │
      ├── Utility meters
      │
      ├── Nord Pool
      │
      ├── Notifications
      │
      ├── EV source mapping
      │
      ├── Charging Planner / Decision Engine
      │
      └── Dashboard
```

Always identify the failing layer before changing configuration.

Important rules:

1. Diagnose before modifying.
2. Make one change at a time.
3. Run `ha core check` before restart.
4. Preserve existing entity IDs and `unique_id` values.
5. Protect Recorder and long-term statistics.
6. Do not use `_2` entities as a permanent workaround.
7. Do not delete the Recorder database as routine troubleshooting.
8. Do not reset Utility Meters unless the cause is understood.
9. Use rollback only after normal troubleshooting has failed.

---

# 2. Home Assistant / package loading

ITME EnergiKompas must be loaded as a Home Assistant package.

Expected configuration:

```yaml
homeassistant:
  packages:
    itme_energikompas: !include packages/itme_energikompas/itme_energikompas.yaml
```

Check:

```bash
grep -nA5 -B3 'packages:' /config/configuration.yaml
```

Verify the package exists:

```bash
test -f /config/packages/itme_energikompas/itme_energikompas.yaml \
  && echo "PASS: ITME EnergiKompas package exists" \
  || echo "FAIL: ITME EnergiKompas package missing"
```

List package files:

```bash
find /config/packages/itme_energikompas -type f | sort
```

Finally:

```bash
ha core check
```

If Home Assistant cannot load the package, solve this problem before
troubleshooting individual ITME EnergiKompas features.

---

# 3. YAML / configuration errors

Start with:

```bash
ha core check
```

Do not restart Home Assistant while this command reports a configuration error.

Typical causes include:

- YAML indentation errors
- duplicate keys
- invalid `!include`
- missing files
- invalid Home Assistant configuration
- malformed templates

Inspect the reported file and line number.

Example:

```bash
nl -ba /config/packages/itme_energikompas/template.yaml | sed -n '100,140p'
```

After correcting the problem:

```bash
ha core check
```

Expected:

```text
Processing... Done.

Command completed successfully.
```

---

# 4. Missing or duplicate entities

If a ITME EnergiKompas entity is missing, first verify that its YAML definition still
exists.

Search for it:

```bash
grep -Rni 'itme_energikompas_entity_name' \
  /config/packages/itme_energikompas \
  2>/dev/null
```

Check for duplicate `unique_id` values:

```bash
grep -RhoE \
'^[[:space:]]*unique_id:[[:space:]]*[A-Za-z0-9_-]+' \
/config/packages/itme_energikompas \
2>/dev/null \
| sed 's/^[[:space:]]*unique_id:[[:space:]]*//' \
| sort \
| uniq -d
```

Expected result:

```text
(no output)
```

If entities such as:

```text
sensor.itme_energikompas_example
sensor.itme_energikompas_example_2
```

appear, do not simply change dashboards and automations to use `_2`.

Investigate the original entity identity first.

ITME EnergiKompas upgrades should preserve existing entity IDs whenever possible.

---

# 5. MQTT / Saveeye telemetry

ITME EnergiKompas receives Saveeye telemetry through MQTT.

Default topic:

```text
saveeye/telemetry
```

Check the MQTT definitions:

```bash
grep -Rni 'state_topic' \
  /config/packages/itme_energikompas/mqtt.yaml
```

In Home Assistant use:

**Settings → Devices & services → MQTT → Configure → Listen to a topic**

Listen to:

```text
saveeye/telemetry
```

If messages arrive there but ITME EnergiKompas entities do not update, investigate the
ITME EnergiKompas MQTT sensor definitions.

If no messages arrive, investigate:

```text
Saveeye device/app
        ↓
Network
        ↓
MQTT broker
        ↓
Authentication
        ↓
Home Assistant
```

The Saveeye app must use the IP address of the MQTT broker/Home Assistant
installation together with the MQTT username and password configured for the
installation.

Check sensor definitions:

```bash
grep -nE \
'name:|unique_id:|state_topic:|expire_after:|unit_of_measurement:|device_class:|state_class:' \
/config/packages/itme_energikompas/mqtt.yaml
```

Do not modify ITME EnergiKompas templates until raw MQTT telemetry has been verified.

---

# 6. Energy / Recorder / statistics

The main ITME EnergiKompas energy chain is:

```text
MQTT power
    ↓
Integrated energy
    ↓
Calculated energy
    ↓
Utility meters
    ↓
Recorder / statistics
```

Check:

```text
sensor.itme_energikompas_aktuelt_effektforbrug
sensor.itme_energikompas_beregnet_energiforbrug
```

Inspect energy metadata:

```bash
grep -RniE \
'itme_energikompas_integrated_energy|itme_energikompas_calculated_meter_reading|itme_energikompas_total_energy|unit_of_measurement:|device_class:|state_class:' \
/config/packages/itme_energikompas \
2>/dev/null
```

Energy sensors used for long-term statistics must retain compatible:

```text
entity identity
unit
device_class
state_class
```

Do not solve statistics warnings by:

```text
deleting the Recorder database
changing entity IDs
creating replacement *_2 entities
```

First determine why the sensor metadata changed.

---

# 7. Utility meters

ITME EnergiKompas currently uses:

```text
itme_energikompas_energiforbrug_dag
itme_energikompas_energiforbrug_uge
itme_energikompas_energiforbrug_maaned
itme_energikompas_energiforbrug_aar
```

All use:

```text
sensor.itme_energikompas_beregnet_energiforbrug
```

as source.

Check:

```bash
cat /config/packages/itme_energikompas/utility_meter.yaml
```

and:

```bash
grep -nE \
'^[[:space:]]*[A-Za-z0-9_]+:|source:|cycle:' \
/config/packages/itme_energikompas/utility_meter.yaml
```

If all Utility Meters stop changing, verify the source sensor first.

Expected cycles:

```text
daily
weekly
monthly
yearly
```

A Utility Meter resetting at the beginning of a new period is normal.

Do not manually reset Utility Meters as the first troubleshooting action.

Utility Meter keys are part of the ITME EnergiKompas compatibility contract and should
not be renamed during normal upgrades.

---

# 8. Nord Pool

The ITME EnergiKompas Nord Pool chain is:

```text
Nord Pool integration
        ↓
Config Entry
        ↓
DK1 / DK2
        ↓
Current price source
        ↓
Tomorrow available source
        ↓
ITME EnergiKompas price caches
        ↓
Charging Planner
```

Check these helpers in Developer Tools → States:

```text
input_select.itme_energikompas_nordpool_area
input_text.itme_energikompas_nordpool_config_entry
input_text.itme_energikompas_nordpool_current_price_source
input_text.itme_energikompas_nordpool_tomorrow_available_source
```

Check ITME EnergiKompas price sensors:

```text
sensor.itme_energikompas_spotpris_kvarter
sensor.itme_energikompas_spotpris_time
sensor.itme_energikompas_nordpool_prisdata_i_dag
sensor.itme_energikompas_nordpool_prisdata_i_morgen
```

Inspect configuration:

```bash
grep -RniE \
'itme_energikompas_nordpool_config_entry|itme_energikompas_nordpool_area|itme_energikompas_nordpool_current_price_source|itme_energikompas_nordpool_tomorrow_available_source' \
/config/packages/itme_energikompas \
2>/dev/null
```

Check Nord Pool actions:

```bash
grep -Rni 'nordpool.get_prices_for_date' \
/config/packages/itme_energikompas \
2>/dev/null
```

If tomorrow's cache is empty, first check whether tomorrow's prices have
actually become available.

An empty tomorrow cache is therefore not automatically an error.

Do not hardcode DK1 or DK2 into runtime templates.

---

# 9. Notifications

Notification flow:

```text
ITME EnergiKompas event
     ↓
Notification Engine
     ↓
script.itme_energikompas_send_notification
     ↓
Notification configuration
     ↓
Home Assistant notification service
     ↓
Device
```

Check:

```text
input_boolean.itme_energikompas_notification_enable
input_select.itme_energikompas_notification_method
input_text.itme_energikompas_notification_service
```

The notification service must match a service available in the local Home
Assistant installation.

Do not hardcode a personal:

```text
notify.mobile_app_*
```

service into the ITME EnergiKompas package.

Check:

```bash
grep -RniE \
'itme_energikompas_notification_enable|itme_energikompas_notification_method|itme_energikompas_notification_service' \
/config/packages/itme_energikompas \
2>/dev/null
```

Check for accidental hardcoding:

```bash
grep -RniE \
'notify\.mobile_app_' \
/config/packages/itme_energikompas \
2>/dev/null
```

If direct notification delivery works but an automatic ITME EnergiKompas notification
does not, investigate the event/category/duplicate-protection layer instead.

EV notification categories include:

```text
input_boolean.itme_energikompas_notify_n1001_ladeplan_beregnet
input_boolean.itme_energikompas_notify_n1002_opladning_start
input_boolean.itme_energikompas_notify_n1003_opladning_stop
input_boolean.itme_energikompas_notify_n1004_deadline_umulig
input_boolean.itme_energikompas_notify_n1005_mangler_morgendagens_priser
input_boolean.itme_energikompas_notify_n1006_ladeplan_genberegnet
```

Duplicate protection uses:

```text
input_text.itme_energikompas_ev_intelligent_notification_last_id
input_text.itme_energikompas_ev_intelligent_notification_last_plan_start
```

Do not clear these values before recording them for troubleshooting.

---

# 10. EV integration, source health and required energy

Start with the integration selectors:

```text
input_boolean.itme_energikompas_ev_integration_enabled
input_select.itme_energikompas_ev_source_mode
```

Then inspect:

```text
sensor.itme_energikompas_ev_source_status
sensor.itme_energikompas_ev_source_reason
```

Expected behaviour:

```text
Integration disabled → source_status = disabled
Healthy selected source → source_status = ready
```

When integration is disabled, normalized live telemetry becoming unavailable is intentional. The
manual Charging Planner can continue to calculate required energy.

## 10.1 Custom mode

Custom mode maps:

```text
input_text.itme_energikompas_ev_batteriniveau_kilde
input_text.itme_energikompas_ev_tilsluttet_kilde
input_text.itme_energikompas_ev_ladeeffekt_kilde
```

into:

```text
sensor.itme_energikompas_ev_batteriniveau
binary_sensor.itme_energikompas_ev_tilsluttet
sensor.itme_energikompas_ev_ladeeffekt
```

If a source entity ID changes, update the helper instead of modifying the normalized templates.
Verify units as well as numerical values.

## 10.2 ITME EV Bridge mode

Check the Bridge contract before modifying EnergiKompas:

```text
sensor.itme_ev_bridge_status
binary_sensor.itme_ev_bridge_ready
sensor.itme_ev_required_energy
binary_sensor.itme_ev_plugged_in
binary_sensor.itme_ev_charging
sensor.itme_ev_charging_power
```

If Bridge readiness is unhealthy, solve the Bridge/source problem first.

## 10.3 Required EV energy

Always inspect:

```text
sensor.itme_energikompas_ev_noedvendig_batterienergi
```

and its `requirement_source` and `source_entity` attributes.

Expected authority is:

```text
External EV disabled / Custom → Manual EnergiKompas
ITME EV Bridge ready          → sensor.itme_ev_required_energy
```

A difference between the manual battery-capacity/charge-by calculation and
`sensor.itme_ev_required_energy` is therefore not automatically an error. It can indicate that
different requirement authorities are being compared.

# 11. Charging Planner / Decision Engine / automatic control

Troubleshoot from the bottom up:

```text
Required battery energy
       ↓
Required grid energy
       ↓
Estimated charging time
       ↓
Charging window / deadline
       ↓
Nord Pool prices
       ↓
Charging Planner
       ↓
Decision Engine
       ↓
Optional control state machine
       ↓
ITME EV Bridge control contract
```

Check planner entities:

```text
sensor.itme_energikompas_ev_noedvendig_batterienergi
sensor.itme_energikompas_ev_noedvendig_netenergi
sensor.itme_energikompas_ev_estimeret_ladetid
sensor.itme_energikompas_ev_ladevindue_start
sensor.itme_energikompas_ev_ladefrist
binary_sensor.itme_energikompas_ev_ladeplan_gyldig
binary_sensor.itme_energikompas_ev_ladeplan_klar
sensor.itme_energikompas_ev_planstatus
sensor.itme_energikompas_ev_beslutning
binary_sensor.itme_energikompas_ev_ladning_anbefalet
```

A valid `DEADLINE_IMPOSSIBLE` decision is not itself a planner failure.

## 11.1 Automatic control prerequisites

Automatic control requires:

```text
input_boolean.itme_energikompas_ev_integration_enabled = on
input_select.itme_energikompas_ev_source_mode = ITME EV Bridge
input_boolean.itme_energikompas_ev_control_enabled = on
sensor.itme_energikompas_ev_source_status = ready
```

Also check the Bridge control contract:

```text
sensor.itme_ev_control_status
binary_sensor.itme_ev_control_start_available
binary_sensor.itme_ev_control_stop_available
```

## 11.2 EnergiKompas control diagnostics

Inspect:

```text
sensor.itme_energikompas_ev_control_status
sensor.itme_energikompas_ev_control_reason
```

Interpret status and reason together. For example, a recommendation to charge while the vehicle
is unplugged can legitimately produce a waiting state with a reason such as
`vehicle_not_plugged_in`; repeated START attempts should not be used to hide that prerequisite.

Useful related states are:

```text
binary_sensor.itme_ev_plugged_in
binary_sensor.itme_ev_charging
sensor.itme_ev_charging_power
binary_sensor.itme_energikompas_ev_ladning_anbefalet
```

## 11.3 Ownership and manual charging

The internal ownership helper is:

```text
input_select.itme_energikompas_ev_control_ownership
```

Do not normally change it manually. `owned_charging` means EnergiKompas owns the automatic
charging session and may stop it according to the plan. Charging that is already active while
ownership is `not_owned` is treated as manual/external charging and should not be claimed merely
because automatic control is enabled.

## 11.4 Fault / retry protection

Check:

```text
input_select.itme_energikompas_ev_control_fault
sensor.itme_energikompas_ev_control_status
sensor.itme_energikompas_ev_control_reason
```

`input_select.itme_energikompas_ev_control_fault` is internal state-machine data and should not
normally be changed manually. Diagnose the source, plug state, Bridge control availability, and
actual charging state before clearing or modifying control state.

Do not bypass retry/failure protection by creating additional START/STOP automations outside the
control architecture.

---

# 12. Dashboard

Dashboard chain:

```text
configuration.yaml
      ↓
ITME EnergiKompas dashboard registration
      ↓
dashboard.yaml
      ↓
views/*.yaml
      ↓
cards/**/*.yaml
      ↓
ITME EnergiKompas entities
```

Expected dashboard registration:

```yaml
lovelace:
  dashboards:
    itme-energikompas:
      mode: yaml
      title: ITME EnergiKompas
      icon: mdi:meter-electric
      show_in_sidebar: true
      filename: itme_energikompas/dashboard/dashboard.yaml
```

Verify:

```bash
grep -nA12 -B3 \
'itme-energikompas' \
/config/configuration.yaml
```

Check files:

```bash
find /config/itme_energikompas/dashboard -type f | sort
```

Check includes:

```bash
grep -Rni '!include' \
/config/itme_energikompas/dashboard \
2>/dev/null
```

If one card reports an unavailable entity, check the entity in Developer Tools
before modifying the dashboard.

If the entity itself is unavailable, troubleshoot the relevant backend layer.

Do not change dashboard references to `_2` entities as a workaround.

---

# 13. Diagnostic command collection

The following commands are read-only and can be used when requesting support.

```bash
echo "===== SAVEYE DIAGNOSTICS ====="

echo
echo "=== CONFIG CHECK ==="
ha core check

echo
echo "=== PACKAGE FILES ==="
find /config/packages/itme_energikompas -type f | sort

echo
echo "=== PACKAGE ROOT ==="
cat /config/packages/itme_energikompas/itme_energikompas.yaml

echo
echo "=== VERSION ==="
grep -RniE \
'itme_energikompas_version|ITME EnergiKompas Version' \
/config/packages/itme_energikompas \
2>/dev/null

echo
echo "=== MQTT ==="
grep -Rni 'state_topic' \
/config/packages/itme_energikompas/mqtt.yaml

echo
echo "=== UTILITY METERS ==="
grep -nE \
'^[[:space:]]*[A-Za-z0-9_]+:|source:|cycle:' \
/config/packages/itme_energikompas/utility_meter.yaml

echo
echo "=== DUPLICATE UNIQUE IDS ==="
grep -RhoE \
'^[[:space:]]*unique_id:[[:space:]]*[A-Za-z0-9_-]+' \
/config/packages/itme_energikompas \
2>/dev/null \
| sed 's/^[[:space:]]*unique_id:[[:space:]]*//' \
| sort \
| uniq -d

echo
echo "===== END SAVEYE DIAGNOSTICS ====="
```

Do **not** publish or include the following in support reports:

```text
secrets.yaml
.storage/
MQTT passwords
access tokens
OAuth credentials
full configuration.yaml containing credentials
```

Review diagnostic output for sensitive information before publishing it.

---

# 14. Recovery / rollback

Use the least invasive recovery method possible.

Recovery levels:

```text
LEVEL 0 – Troubleshooting
        ↓
LEVEL 1 – Single-file recovery
        ↓
LEVEL 2 – ITME EnergiKompas package rollback
        ↓
LEVEL 3 – Home Assistant backup restore
```

## Level 0 – Troubleshooting

Use when:

```text
Home Assistant starts
ha core check passes
problem can be isolated
```

Continue troubleshooting the affected subsystem.

## Level 1 – Single-file recovery

Use when the problem began after modifying one known ITME EnergiKompas file.

Restore only that file from the previous known-working version.

Then:

```bash
ha core check
```

## Level 2 – ITME EnergiKompas package rollback

Use when:

- several ITME EnergiKompas components fail after an upgrade
- the previous ITME EnergiKompas release was known to work
- Home Assistant itself still functions

Restore the matching ITME EnergiKompas package release.

If the release also changed dashboard files, restore the corresponding
dashboard version.

Do not mix package and dashboard files from incompatible ITME EnergiKompas releases.

Run:

```bash
ha core check
```

before restarting Home Assistant.

## Level 3 – Home Assistant backup restore

Use only when file/package recovery cannot safely restore the installation.

Examples include problems affecting:

```text
Entity Registry
Recorder/statistics
integration configuration
other Home Assistant configuration
```

A complete Home Assistant restore should be considered the last recovery
level, not routine YAML troubleshooting.

---

# 15. Post-recovery validation

After any significant recovery or rollback verify:

```text
Home Assistant configuration
ITME EnergiKompas version
MQTT telemetry
Energy sensors
Recorder/statistics
Utility meters
Nord Pool
Notifications
EV source mapping
Charging Planner
Dashboard
```

Start with:

```bash
ha core check
```

Verify:

```text
sensor.itme_energikompas_version
```

matches the expected release.

Also verify that existing entity IDs were preserved and that no unexpected:

```text
*_2
```

entities were created.

---

# 16. ITME EnergiKompas recovery rules

1. Diagnose before rollback.
2. Use the least invasive recovery level.
3. Take a backup before major recovery.
4. Restore one file instead of the whole package when possible.
5. Roll back ITME EnergiKompas before restoring all of Home Assistant.
6. Preserve `unique_id` and existing entity IDs.
7. Protect Recorder and long-term statistics.
8. Never use `_2` entities as an upgrade workaround.
9. Do not mix files from different ITME EnergiKompas releases.
10. Run `ha core check` before restarting.
11. Validate the complete ITME EnergiKompas installation after recovery.

---

# 17. Support checklist

When requesting support, provide:

```text
ITME EnergiKompas version
Home Assistant version
Result of ha core check
Affected ITME EnergiKompas feature
Whether the problem started after an upgrade
Relevant entity states
Relevant Home Assistant log entries
Output from the ITME EnergiKompas diagnostic commands
```

Do not provide passwords, tokens or other credentials.

A useful problem description should answer:

```text
What should happen?
What actually happens?
When did it start?
What changed immediately before the problem?
Which ITME EnergiKompas components still work?
```

This makes it much easier to identify the failing layer without making
unnecessary changes to the installation.