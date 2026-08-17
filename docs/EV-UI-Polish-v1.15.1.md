# SaveEye EV UI Polish

> **Historical document**
> This document describes the project before the migration to **ITME EnergiKompas**. Legacy `SaveEye` branding and `saveeye_*` entity IDs are intentionally preserved as historical references.


**Version:** 1.15.1
**Release:** SaveEye Release 1.2.1
**Status:** Ready for validation
**Last Updated:** 2026-08-03

## Scope

Version 1.15.1 contains presentation changes only. Charging, planning,
lifecycle and notification logic are unchanged from version 1.15.0.

## Changes

- Replaced raw lifecycle labels with user-readable Danish status text.
- Removed long internal plan IDs from the normal lifecycle card.
- Displayed only state-relevant active or completed plan information.
- Changed Planner Diagnostics to explain `ACTIVE` and `COMPLETED` states.
- Preserved the active or completed plan price in diagnostics.
- Renamed Notification Status to `Seneste notifikationshændelse`.
- Clarified delivery status, pending delivery and event code labels.
- Kept displayed timestamps in local time.
