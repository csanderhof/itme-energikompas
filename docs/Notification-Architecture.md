# ITME EnergiKompas Notification Architecture

**Version:** 1.2.0
**Release:** ITME EnergiKompas Release 1.2
**Status:** Active
**Last Updated:** 2026-08-01

---

# Purpose

This document defines the shared notification architecture and the final
Settings dashboard organization.

---

# Architecture

```text
Feature event
      |
      v
Feature-specific notification logic
      |
      v
script.itme_energikompas_send_notification
      |
      +--> Notify Service
      |
      +--> Persistent Notification
```

Feature modules determine **what** should be sent.

`script.itme_energikompas_send_notification` determines **how** the message is delivered.

---

# Shared Delivery Settings

Every ITME EnergiKompas notification uses:

- `input_boolean.itme_energikompas_notification_enable`
- `input_select.itme_energikompas_notification_method`
- `input_text.itme_energikompas_notification_service`

EV notifications do not have a separate delivery method.

---

# Settings Dashboard Structure

## Notifikationsopsætning

- Aktiver notifikationer
- Notifikationstype
- Notify-service

## ITME EnergiKompas-notifikationer

- Daglig rapport
- Højt strømforbrug
- Måler offline

## EV-notifikationer

- Billigste ladetid
- N1001 Ladeplan beregnet
- N1002 Opladning bør starte
- N1003 Opladning bør stoppe
- N1004 Deadline kan ikke nås
- N1005 Morgendagens priser mangler
- N1006 Ladeplan genberegnet

`Billigste ladetid` is retained because it reports that charging is inexpensive
at the current time. It is grouped under EV notifications because its purpose
is vehicle charging.

---

# Dashboard Files

```text
dashboard/cards/settings/
├── notifications.yaml
├── notification_delivery.yaml
├── notification_general.yaml
└── notification_ev.yaml
```

`notifications.yaml` is the container included by `06_Settings.yaml`.

---

# Delivery Criteria

A message is delivered only when:

1. The relevant feature category is enabled.
2. The global notification switch is enabled.
3. A supported notification method is selected.
4. A valid notify service is configured when `Notify Service` is selected.

---

# Change History

| Version | Date | Description |
|---|---|---|
| 1.2.0 | 2026-08-01 | Consolidated shared delivery, general categories and EV categories in a modular Settings container. |
