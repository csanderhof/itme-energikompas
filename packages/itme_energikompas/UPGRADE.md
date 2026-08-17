# ITME EnergiKompas Upgrade Guide

**Document:** `UPGRADE.md`\
**Baseline release:** SaveEye v1.24.0\
**Purpose:** Safe upgrades while preserving entity identities, user
configuration, Recorder/statistics continuity, utility meters, and
optional module configuration.

------------------------------------------------------------------------

## 1. Upgrade principles

A normal ITME EnergiKompas upgrade must preserve existing entity identities, user
configuration, and historical/statistical continuity.

Treat the following as migration-sensitive:

-   `unique_id`
-   `default_entity_id`
-   existing entity IDs
-   helper keys
-   utility-meter keys
-   script keys
-   automation IDs
-   `unit_of_measurement`
-   `device_class`
-   `state_class`
-   integration sources
-   utility-meter sources and cycles

Do not rename these merely to improve naming. If an identity or
statistics-critical property must change, the release must provide an
explicit migration procedure and document the change as
migration-sensitive or breaking.

If unexpected `_2` entities appear after an upgrade, do not adapt the
dashboard to them. Treat this as a migration error and investigate or
roll back.

------------------------------------------------------------------------

## 2. Backup before upgrading

Before changing ITME EnergiKompas files:

1.  Note the currently installed ITME EnergiKompas version.
2.  Create a **full Home Assistant backup**.
3.  Give the backup a clear name, for example
    `ITME EnergiKompas-v1.24.0-before-v1.25.0`.
4.  Verify that the backup completed successfully.
5.  Create an optional file-level backup outside `/config/packages/`.

Recommended file-level backup:

``` bash
mkdir -p /config/itme_energikompas_upgrade_backup

cp -a /config/packages/itme_energikompas \
      /config/itme_energikompas_upgrade_backup/package

cp -a /config/itme_energikompas/dashboard \
      /config/itme_energikompas_upgrade_backup/dashboard
```

The file-level copy supplements, but does not replace, the full Home
Assistant backup.

Before upgrading, note representative states such as:

``` text
sensor.itme_energikompas_aktuelt_effektforbrug
sensor.itme_energikompas_beregnet_energiforbrug
sensor.itme_energikompas_beregnet_malerstand
```

If EV support is used, also note representative EV states.

------------------------------------------------------------------------

## 3. Identify the installed ITME EnergiKompas version

The authoritative runtime version is:

``` text
sensor.itme_energikompas_version
```

Example:

``` text
Current version: 1.24.0
Target version:  1.25.0
```

The version entity uses the persistent identity:

``` yaml
default_entity_id: sensor.itme_energikompas_version
unique_id: itme_energikompas_version
```

Only its state changes between releases.

Individual YAML files may retain their own module version numbers. These
are separate from the overall ITME EnergiKompas release version.

------------------------------------------------------------------------

## 4. Migrating an older pre-package installation

This section applies to installations that previously loaded ITME EnergiKompas
YAML files directly rather than through the current Home Assistant
package.

### 4.1 Copy the new package

Install the new package under:

``` text
/config/packages/itme_energikompas/
```

Do not delete the old installation yet.

### 4.2 Enable the package

The existing `homeassistant:` section in `configuration.yaml` must
contain:

``` yaml
homeassistant:
  packages:
    itme_energikompas: !include packages/itme_energikompas/itme_energikompas.yaml
```

Merge `packages:` into an existing `homeassistant:` section; do not
create duplicate top-level `homeassistant:` keys.

### 4.3 Disable old ITME EnergiKompas includes

Before restarting, remove or disable old top-level includes that load
the same ITME EnergiKompas definitions.

Never load old and new copies of the same ITME EnergiKompas YAML definitions
simultaneously.

### 4.4 Remove duplicate old ITME EnergiKompas scripts

If old ITME EnergiKompas scripts remain in a globally included `/config/scripts/`
directory, move or disable them before restart if the new package
already provides the same scripts.

### 4.5 Dashboard

The dashboard may remain separately under:

``` text
/config/itme_energikompas/dashboard/
```

and can continue to be registered from `configuration.yaml`.

### 4.6 Validate before restart

Run:

``` bash
ha core check
```

Restart only if the configuration check succeeds.

After restart, verify that existing entity IDs were preserved and that
no unexpected `_2` entities were created.

Only remove obsolete pre-package runtime files after successful
validation.

------------------------------------------------------------------------

## 5. Upgrading from one package release to another

### 5.1 Check the current version

Read:

``` text
sensor.itme_energikompas_version
```

### 5.2 Read the release notes

Check for:

-   breaking changes
-   migration instructions
-   new required integrations or dependencies
-   new helpers
-   deprecated entities
-   configuration changes

Release-specific migration instructions take precedence over this
generic procedure.

### 5.3 Back up

Follow Section 2.

### 5.4 Replace ITME EnergiKompas-distributed files

Replace the complete ITME EnergiKompas package with the new release rather than
manually copying only selected changed YAML files. This prevents
obsolete files from remaining behind.

Update distributed dashboard files as required by the release.

Never replace the user's complete `/config` directory or complete
`configuration.yaml`.

### 5.5 Validate

Run:

``` bash
ha core check
```

Restart only after a successful result.

### 5.6 Verify the release

After restart:

``` text
sensor.itme_energikompas_version
```

must show the target version.

Then perform the post-upgrade validation in Section 10.

------------------------------------------------------------------------

## 6. Protect entity identities

SaveEye v1.24.0 establishes an identity baseline.

Existing values in these categories are persistent identities:

-   MQTT entity `unique_id`
-   Template entity `unique_id`
-   `default_entity_id`
-   helper keys
-   utility-meter keys
-   script keys
-   automation IDs

A normal release must not rename them.

### Duplicate unique-ID release check

A release candidate can be checked with:

``` bash
grep -RhoE \
'^[[:space:]]*unique_id:[[:space:]]*[A-Za-z0-9_-]+' \
/config/packages/itme_energikompas \
2>/dev/null \
| sed 's/^[[:space:]]*unique_id:[[:space:]]*//' \
| sort \
| uniq -d
```

Expected result:

``` text
(no output)
```

### Protected utility-meter keys

The v1.24.0 baseline includes:

``` text
itme_energikompas_energiforbrug_dag
itme_energikompas_energiforbrug_uge
itme_energikompas_energiforbrug_maaned
itme_energikompas_energiforbrug_aar
```

These keys must not be renamed in a normal release.

------------------------------------------------------------------------

## 7. Protect Recorder, statistics, and utility meters

The ITME EnergiKompas energy chain is migration-sensitive.

### MQTT power

``` text
unique_id: itme_energikompas_current_power
unit: W
device_class: power
state_class: measurement
```

### MQTT internal energy counter

``` text
unique_id: itme_energikompas_total_energy
unit: kWh
device_class: energy
state_class: total_increasing
```

### Integrated energy

``` text
unique_id: itme_energikompas_integrated_energy
source: sensor.itme_energikompas_aktuelt_effektforbrug
```

### Calculated meter reading

``` text
unique_id: itme_energikompas_calculated_meter_reading
unit: kWh
device_class: energy
state_class: total_increasing
```

### Utility meters

The daily, weekly, monthly, and yearly utility meters use:

``` text
source: sensor.itme_energikompas_beregnet_energiforbrug
```

A normal release must not silently change:

-   energy entity identity
-   units
-   `device_class`
-   `state_class`
-   integration source
-   utility-meter key
-   utility-meter source
-   utility-meter cycle

After an upgrade, verify that historical data remains visible, utility
meters retain continuity, and no new statistics warnings appear.

------------------------------------------------------------------------

## 8. Helpers and configuration values

Persistent user configuration and persistent internal ITME EnergiKompas state must
survive normal Home Assistant restarts and ITME EnergiKompas upgrades.

For YAML-defined persistent helpers, ITME EnergiKompas therefore avoids `initial:`
where restoration of the previous state is required.

This includes user configuration such as:

-   notification preferences
-   daily summary time
-   EV battery capacity
-   EV charging power
-   EV charging efficiency

It also includes persistent internal notification state used for
duplicate protection.

Recommended first-installation values may be documented, but should not
be forced on every restart using `initial:`.

When a release adds a new helper:

1.  document its purpose;
2.  document whether the user must configure it;
3.  provide a recommended first-installation value where appropriate;
4.  do not overwrite an existing user's stored value during a normal
    upgrade.

------------------------------------------------------------------------

## 9. YAML validation and first restart

Before restart:

``` text
[ ] New ITME EnergiKompas package files are in place
[ ] Old duplicate ITME EnergiKompas definitions are not loaded
[ ] configuration.yaml still loads the ITME EnergiKompas package
[ ] ha core check succeeds
```

Run:

``` bash
ha core check
```

If it fails:

``` text
STOP
Do not restart
Correct the problem or restore the previous files
Run ha core check again
```

After a successful check:

``` bash
ha core restart
```

After restart, verify:

``` text
sensor.itme_energikompas_version
sensor.itme_energikompas_aktuelt_effektforbrug
sensor.itme_energikompas_beregnet_energiforbrug
sensor.itme_energikompas_beregnet_malerstand
binary_sensor.itme_energikompas_online
```

Also verify that representative helper values survived the restart.

------------------------------------------------------------------------

## 10. Post-upgrade validation

An upgrade is successful only when the installed ITME EnergiKompas modules operate
correctly.

### 10.1 Version

``` text
[ ] sensor.itme_energikompas_version shows the target release
[ ] No unexpected sensor.itme_energikompas_version_2 exists
```

### 10.2 MQTT / ITME EnergiKompas

Verify representative entities including:

``` text
sensor.itme_energikompas_aktuelt_effektforbrug
sensor.itme_energikompas_intern_energitaeller
sensor.itme_energikompas_itme_energikompas_wifi_signal
sensor.itme_energikompas_seneste_maling
binary_sensor.itme_energikompas_online
```

Confirm that **new MQTT measurements** arrive after the upgrade rather
than relying only on restored states.

### 10.3 Energy and statistics

Verify:

``` text
sensor.itme_energikompas_beregnet_energiforbrug
sensor.itme_energikompas_beregnet_malerstand
```

and daily, weekly, monthly, and yearly utility meters.

Check:

``` text
[ ] Historical data remains available
[ ] Calculated meter reading continues correctly
[ ] Utility meters were not unexpectedly replaced/reset
[ ] No unexpected _2 energy entities
[ ] No new ITME EnergiKompas statistics warnings
[ ] Energy Dashboard still receives ITME EnergiKompas data if configured
```

### 10.4 User configuration

Verify representative configuration helpers, for example:

``` text
input_select.itme_energikompas_nordpool_area
input_text.itme_energikompas_notification_service
input_number.itme_energikompas_ev_batterikapacitet
input_number.itme_energikompas_ev_ladeeffekt
input_number.itme_energikompas_ev_ladeeffektivitet
```

They should retain the user's pre-upgrade values.

### 10.5 Nord Pool - if configured

Verify:

``` text
sensor.itme_energikompas_spotpris_kvarter
sensor.itme_energikompas_spotpris_time
sensor.itme_energikompas_nordpool_prisdata_i_dag
sensor.itme_energikompas_nordpool_prisdata_i_morgen
```

Check that:

``` text
[ ] Selected Nord Pool area is used
[ ] Current-price source is valid
[ ] Today's cache contains valid data
[ ] Tomorrow's cache works when tomorrow's prices are available
[ ] No hardcoded DK1 dependency has been reintroduced
```

Do not require tomorrow's cache to contain data before Nord Pool has
published those prices.

### 10.6 Notifications - if configured

Verify:

``` text
script.itme_energikompas_send_notification
```

and confirm that the service configured in:

``` text
input_text.itme_energikompas_notification_service
```

is used.

Check:

``` text
[ ] Persistent notification path works
[ ] Mobile notification works when configured
[ ] No installation-specific notify.mobile_app_* service has been reintroduced
```

### 10.7 EV / Charging Planner - if configured

Verify representative EV source and planner entities:

``` text
binary_sensor.itme_energikompas_ev_tilsluttet
sensor.itme_energikompas_ev_batteriniveau
sensor.itme_energikompas_ev_ladeeffekt
sensor.itme_energikompas_ev_noedvendig_netenergi
sensor.itme_energikompas_ev_estimeret_ladetid
sensor.itme_energikompas_ev_planstatus
sensor.itme_energikompas_ev_beslutning
sensor.itme_energikompas_ev_plan_lifecycle
```

Trigger a recalculation with:

``` text
input_button.itme_energikompas_ev_genberegn_ladeplan
```

The planner must produce a logically valid result from the currently
available inputs. It does not have to recommend charging at the time of
the test.

### 10.8 Dashboard

Open the ITME EnergiKompas dashboard and inspect all installed views.

Check for missing entities and especially messages such as:

``` text
Entity not available
```

### Final post-upgrade checklist

``` text
[ ] New ITME EnergiKompas version is active
[ ] No unexpected _2 entities
[ ] New MQTT data arrives
[ ] ITME EnergiKompas Online works
[ ] Energy calculations work
[ ] Historical/statistical continuity is preserved
[ ] Utility meters are preserved
[ ] Helper settings are preserved
[ ] Nord Pool works if configured
[ ] Notifications work if configured
[ ] EV sources work if configured
[ ] Charging Planner recalculates if configured
[ ] Dashboard contains no unexpected missing entities
[ ] Home Assistant reports no new ITME EnergiKompas-related errors
```

------------------------------------------------------------------------

## 11. Rollback

Do not delete, rename, or manually repair existing ITME EnergiKompas entities
immediately after a failed upgrade. Preserve the entity registry and
statistics whenever possible.

### 11.1 Failure before restart

If `ha core check` fails:

1.  Do not restart.
2.  Move the failed package out of the active location.
3.  Restore the previous package files.
4.  Run `ha core check` again.

Example:

``` bash
mv /config/packages/itme_energikompas \
   /config/itme_energikompas_failed_upgrade

cp -a /config/itme_energikompas_upgrade_backup/package \
      /config/packages/itme_energikompas

ha core check
```

If the new configuration was never loaded, a full Home Assistant restore
is normally unnecessary.

### 11.2 Failure after restart

If the new release starts but fails functional validation:

Do **not** immediately:

``` text
- rename _2 entities
- delete old entities
- reset utility meters
- modify statistics manually
- delete Recorder data
```

First attempt a ITME EnergiKompas file rollback.

Restore the previous package and, when applicable, the previous
dashboard:

``` bash
mv /config/packages/itme_energikompas \
   /config/itme_energikompas_failed_upgrade

cp -a /config/itme_energikompas_upgrade_backup/package \
      /config/packages/itme_energikompas

rm -rf /config/itme_energikompas/dashboard
cp -a /config/itme_energikompas_upgrade_backup/dashboard \
      /config/itme_energikompas/dashboard

ha core check
```

Restart only if the configuration check succeeds:

``` bash
ha core restart
```

Then verify that:

``` text
sensor.itme_energikompas_version
```

shows the previous release and repeat a reduced functional validation.

### 11.3 Full Home Assistant restore

Use the full Home Assistant backup if restoring the previous ITME EnergiKompas
package does not recover the installation, particularly when broader
Home Assistant state, registries, configuration, or statistics have been
affected.

Rollback escalation:

``` text
Level 1 - Failure before restart
          Restore previous files

Level 2 - Failure after restart
          Restore previous ITME EnergiKompas package/dashboard

Level 3 - Package rollback insufficient
          Restore full Home Assistant backup
```

### Post-rollback checklist

``` text
[ ] Previous ITME EnergiKompas version is active
[ ] Original entity IDs are present
[ ] MQTT receives data
[ ] Energy calculations work
[ ] Historical/statistical data is intact
[ ] Utility meters are intact
[ ] Helper values are correct
[ ] Dashboard works
```

------------------------------------------------------------------------

## 12. Release-maintainer checklist

Before publishing a new ITME EnergiKompas release:

``` text
[ ] sensor.itme_energikompas_version updated
[ ] Existing unique_id values unchanged unless explicitly migrated
[ ] Existing default_entity_id values unchanged unless explicitly migrated
[ ] Helper keys unchanged unless explicitly migrated
[ ] Utility-meter keys/source/cycles unchanged unless explicitly migrated
[ ] Script keys unchanged unless explicitly migrated
[ ] Automation IDs unchanged unless explicitly migrated
[ ] Energy units/device_class/state_class unchanged unless explicitly migrated
[ ] No duplicate unique_id values
[ ] No installation-specific IP addresses, device IDs, phone names, or notify services
[ ] Persistent user helpers are not reset by inappropriate initial: values
[ ] ha core check succeeds
[ ] Upgrade tested from previous supported release
[ ] Post-upgrade validation passes
[ ] Rollback path tested for migration-sensitive releases
[ ] Release notes document new dependencies/helpers/configuration
[ ] Breaking or migration-sensitive changes are explicitly identified
```

------------------------------------------------------------------------

## References

-   Home Assistant Packages:
    https://www.home-assistant.io/docs/configuration/packages/
-   Home Assistant Utility Meter:
    https://www.home-assistant.io/integrations/utility_meter/
-   Home Assistant Integral:
    https://www.home-assistant.io/integrations/integration/
-   Home Assistant Input Number:
    https://www.home-assistant.io/integrations/input_number/
-   Home Assistant Sensor entity/state classes:
    https://developers.home-assistant.io/docs/core/entity/sensor/

------------------------------------------------------------------------

**ITME EnergiKompas Upgrade Contract**

> A normal ITME EnergiKompas upgrade preserves existing entity identities, user
> configuration, and historical/statistical continuity. Any release that
> cannot preserve these properties must provide an explicit migration
> and rollback procedure.
