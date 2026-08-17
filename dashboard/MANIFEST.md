# ITME EnergiKompas Dashboard Release Manifest

## Release information

- ITME EnergiKompas version: 1.0.0
- Dashboard version: 1.1.0
- Dashboard YAML files: 73
- Dashboard entry point: `dashboard.yaml`
- Views: 6
- Distribution path: `/config/itme_energikompas/dashboard/`

## Dashboard views

1. `views/01_system_status.yaml`
2. `views/02_diagnostics.yaml`
3. `views/03_health.yaml`
4. `views/04_energy.yaml`
5. `views/05_ev.yaml`
6. `views/06_settings.yaml`

## Release requirements

The dashboard directory must be distributed as one complete unit.

The directory structure and relative `!include` paths must be preserved.

The dashboard must not contain installation-specific references such as:

- Local IP addresses
- Saveeye device serial numbers
- Personal names
- `notify.mobile_app_*`
- Hardcoded Nord Pool DK1/DK2 entities
- Vehicle-specific integration entities

## Validation status

The release has been validated for:

- Home Assistant configuration
- All six dashboard views
- Dashboard runtime operation
- ITME EnergiKompas entity dependencies
- Relative `!include` targets
- Installation-specific references
- Hardcoded Nord Pool entities
- Temporary and backup files

## Validation commands

### Count YAML files

```bash
find /config/itme_energikompas/dashboard \
  -type f \
  -name '*.yaml' \
  | wc -l