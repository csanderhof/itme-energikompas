# Kapitel 7.16 – Daglig energioversigt

> **Historical document**
> This document was created while ITME EnergiKompas was developed under the former project name **SaveEye**. Historical project names, version numbers and `saveeye_*` entity IDs are preserved for accuracy.


**Implementation version:** 1.21.0
**Status:** Ready for validation
**Date:** 2026-08-03

## Purpose

Send one combined energy summary at a user-selected time.

## Content

- 7.16.1 Today's consumption
- 7.16.2 Current electricity price
- 7.16.3 Cheapest continuous 3-hour period
- 7.16.4 Cheapest continuous 5-hour period
- 7.16.5 Most expensive continuous 3-hour period
- 7.16.6 Context-aware EV section and push notification

## EV section

The EV section is always present.

It reports one of these states:

- charging now
- planned charging session
- no vehicle at home
- completed plan
- vehicle at home without an active plan

When no active plan exists, the reason is shown.

## Price model

The same consumer-price model as Charging Planner is used, including supplier
surcharge, grid tariff, Energinet tariff, electricity tax and VAT.

## Energy-source detection

The script first uses `input_text.saveeye_daily_energy_source`.

If empty, it tries common normalized entity IDs automatically. If no usable
entity exists, the notification reports that today's consumption is not
available rather than failing.

## Delivery

The summary is sent through `script.saveeye_send_notification`, so the existing
global notification switch, selected delivery method and notify service remain
authoritative.
