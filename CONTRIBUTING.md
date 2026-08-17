# Contributing to ITME EnergiKompas

Thank you for your interest in contributing to ITME EnergiKompas.

ITME EnergiKompas is a Home Assistant project focused on energy monitoring,
electricity pricing, EV charging planning, diagnostics, and notifications.

## Before contributing

Please review:

- `README.md`
- `docs/Development-Handbook.md`
- `docs/Coding-Structure-Standard.md`
- `docs/Project-Architecture.md`

These documents describe the current project architecture, coding structure,
and development conventions.

## Contribution guidelines

When contributing to ITME EnergiKompas:

- Preserve existing Home Assistant entity IDs and `unique_id` values unless a
  migration is explicitly required.
- Avoid installation-specific entity IDs in package and dashboard code.
- Use ITME EnergiKompas source mappings and abstraction entities where available.
- Do not hard-code private IP addresses, device serial numbers, mobile
  notification targets, vehicle integrations, or Nord Pool entity IDs.
- Preserve the separation between the backend package and dashboard.
- Validate YAML and Home Assistant configuration before submitting changes.
- Update relevant documentation when functionality changes.

## Validation

Before submitting a change, run:

```bash
ha core check