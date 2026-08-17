# SaveEye System Status v1.16.1

> **Historical document**
> This document describes the project before the migration to **ITME EnergiKompas**. Legacy `SaveEye` branding and `saveeye_*` entity IDs are intentionally preserved as historical references.


**Document:** System Status Implementation
**Version:** 1.16.1
**Dashboard:** 01 System Status
**Status:** Ready for validation
**Last Updated:** 2026-08-03

---

# Purpose

Version 1.16.1 corrects the first implementation of Dashboard UX v2.0 without
changing the locked design principles.

---

# Corrections

## Native System Overview

The original Markdown table was replaced with native Home Assistant tile and
grid cards. This avoids raw table syntax appearing in the dashboard.

## Current Energy

The card no longer references:

```text
sensor.saveeye_belastningsniveau
```

because that entity does not exist in the current SaveEye configuration.

The card now uses only:

```text
sensor.saveeye_aktuelt_effektforbrug
```

## Home Assistant 2026.5 Template Validation

The EV notification delivery trigger block now defines:

```text
sensor.saveeye_ev_notification_delivery
```

This records the latest delivery request and ensures that the trigger-based
template block contains an entity domain as required by Home Assistant 2026.5.

The existing notification delivery path remains:

```text
EV Notification Engine
→ script.saveeye_send_notification
→ selected notification method
```

---

# Installation Paths

Dashboard files:

```text
/config/saveeye/dashboard/views/01_system_status.yaml
/config/saveeye/dashboard/cards/system_status/
```

Template file:

```text
/config/saveeye/template.yaml
```

Documentation:

```text
/config/saveeye/docs/
```

The documentation files are not loaded by Home Assistant and may alternatively
be stored in the project's source repository.

---

# Validation Checklist

- [ ] No incomplete-template warning after restart.
- [ ] `sensor.saveeye_ev_notification_delivery` exists.
- [ ] No missing entity appears under Current Energy.
- [ ] System Overview displays native cards.
- [ ] EV, Nord Pool and notification quick status cards render.
- [ ] All three quick-action buttons work.
