# ITME EnergiKompas Intelligent EV Notification – Phase 1 v1.22.0

## 1. Template

Append the contents of:

```text
template/APPEND_TO_template.yaml
```

to the existing ITME EnergiKompas template include.

## 2. Helper

Merge:

```text
helpers/input_text_intelligent_ev_notification.yaml
```

into the existing `input_text` helper configuration.

This creates:

```text
input_text.itme_energikompas_ev_intelligent_notification_last_id
```

## 3. Automation

In `/config/packages/itme_energikompas/automations.yaml`, remove the complete existing automation
with ID:

```text
itme_energikompas_notify_ev_charging_now
```

Replace it with the contents of:

```text
automations/REPLACE_itme_energikompas_notify_ev_charging_now.yaml
```

Do not keep both automations.

## 4. Restart

Restart Home Assistant because a template sensor and helper were added.

## 5. Initial validation

Confirm these entities exist:

```text
sensor.itme_energikompas_ev_intelligent_recommendation
input_text.itme_energikompas_ev_intelligent_notification_last_id
```

Expected recommendation states:

```text
CHARGE_NOW
WAIT
NO_PLAN
NO_PRICE_DATA
```
