# Dashboard UX v2.0

> **Historical document**
> This document was created while ITME EnergiKompas was developed under the former project name **SaveEye**. Historical project names, version numbers and `saveeye_*` entity IDs are preserved for accuracy.


**Document:** SaveEye Dashboard UX
**Version:** 2.0.0
**Release:** SaveEye 1.16.0
**Status:** Locked
**Last Updated:** 2026-08-03

---

# Purpose

Dashboard UX v2.0 defines the common information hierarchy for all SaveEye
dashboard views.

The design is locked and shall be applied consistently to dashboards 01–06.

---

# Five-Second Principle

A user should understand the primary state of a dashboard within five seconds.

The first visible section shall answer:

1. Is the subsystem operating normally?
2. Is an action required?
3. What is happening now?

Technical explanations belong in Diagnostics.

---

# Standard Information Hierarchy

Every operational dashboard follows this order:

```text
Title
Status
Primary information
Supporting status
Actions
```

Optional detail and historical information follow below the operational
overview.

---

# Dashboard Responsibilities

| Dashboard | Primary question |
|---|---|
| 01 System Status | Is SaveEye operating normally? |
| 02 Diagnostics | Why is something happening? |
| 03 Health | How healthy and reliable is the system? |
| 04 Energy | What energy is currently being used? |
| 05 EV | What is the current charging situation? |
| 06 Settings | How should SaveEye behave? |

Dashboards complement each other and must not duplicate diagnostic detail
without an operational reason.

---

# Status Language

| Level | Meaning |
|---|---|
| Green | Normal operation |
| Yellow | Waiting or observation |
| Orange | User attention recommended |
| Red | Fault or unavailable service |
| Blue | Neutral information |

The meaning of a color must remain identical across all dashboards.

---

# Presentation Rules

- Use normalized SaveEye entities.
- Keep business logic outside Lovelace YAML.
- Use separate card files.
- Prefer official Home Assistant cards.
- Hide raw entity IDs and internal plan identifiers from normal views.
- Show local time.
- Avoid empty space and isolated controls.
- Keep technical radio, MQTT and source details in Diagnostics.

---

# Responsive Behaviour

Desktop is the reference layout.

Tablet and mobile may stack sections vertically, but the information hierarchy
must remain unchanged.

No essential action may depend on desktop-only placement.

---

# Locked Rollout Order

- [x] Dashboard UX v2.0 principles
- [ ] 01 System Status
- [ ] 02 Diagnostics
- [ ] 03 Health
- [ ] 04 Energy
- [ ] 05 EV
- [ ] 06 Settings
