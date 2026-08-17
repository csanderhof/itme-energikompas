# SaveEye EV Notifications

> **Historical document**
> This document describes the project before the migration to **ITME EnergiKompas**. Legacy `SaveEye` branding and `saveeye_*` entity IDs are intentionally preserved as historical references.


**Document:** Implementation Guide
**Version:** 1.1.0
**SaveEye Release:** 1.2
**Status:** Under test
**Last Updated:** 2026-08-01

---

# Purpose

The EV Notification Engine converts selected SaveEye EV events into normalized
notification requests.

SaveEye Release 1.2 detects notification requests and delivers enabled events
to Home Assistant's persistent notification panel.

---

# Notification Catalogue

| Code | Event | Default |
|---|---|---:|
| N1001 | Charging plan calculated | Off |
| N1002 | Charging should start | On |
| N1003 | Charging should stop | On |
| N1004 | Deadline cannot be reached | On |
| N1005 | Tomorrow prices are missing | On |
| N1006 | Charging plan recalculated manually | Off |

---

# User Preferences

Each notification type has an independent `input_boolean` helper.

The Settings dashboard uses:

```text
dashboard/cards/settings/ev_notification_preferences.yaml
```

This allows users to enable or disable each event without changing the
Notification Engine.

---

# Event Detection

Events are generated from state transitions:

- `N1001`: planned start, planned end or estimated price changes while the plan is ready
- `N1002`: charging recommendation changes from off to on
- `N1003`: decision changes to planned charging completed
- `N1004`: decision changes to deadline impossible
- `N1005`: planning status changes to missing tomorrow prices
- `N1006`: manual recalculation button is pressed

This transition-based model prevents the same event from being regenerated
every minute.

---

# Outputs

- `sensor.saveeye_ev_last_notification`
- `sensor.saveeye_ev_notification_status`
- `sensor.saveeye_ev_notification_reason`
- `binary_sensor.saveeye_ev_notification_pending`

`notification_pending` remains active for five minutes after an enabled event.

---

# Release Boundary

## Release 1.2

- Event detection
- User preferences
- Normalized message and reason
- Diagnostics
- Home Assistant persistent notifications

## Current Delivery

Enabled events are delivered with:

```text
persistent_notification.create
```

Messages appear under the Home Assistant notification bell.

## Later Integration

A mobile-push automation may consume:

```text
binary_sensor.saveeye_ev_notification_pending
```

and the attributes from:

```text
sensor.saveeye_ev_last_notification
```

The Notification Engine remains independent of mobile-app, persistent,
email or other notification transports.

---

# Change History

| Version | Date | Description |
|---|---|---|
| 1.1.0 | 2026-08-01 | Added robust N1001 plan-change detection and persistent Home Assistant notification delivery. |
| 1.0.0 | 2026-08-01 | Initial selectable EV Notification Engine N1001-N1006. |
