# Notification Engine v1.23.0 Stable

## Stable separation of responsibility

- Charging Planner calculates the plan.
- Decision Engine determines the current charging recommendation.
- N1001-N1006 record internal diagnostic events.
- Intelligent EV Notification creates user-facing messages.
- Notification Adapter selects the configured delivery channel.

## User-facing EV messages

- New future charging plan
- Materially changed charging plan
- Charge now
- Plan cancelled
- Deadline cannot be reached

## Noise control

- Same event identity is not delivered twice.
- Background recalculation does not create a new message unless the planned
  start changes by at least 15 minutes.
- A plan beginning within 15 minutes does not generate both "new plan" and
  "charge now".
- N1001-N1006 do not create parallel push notifications.
