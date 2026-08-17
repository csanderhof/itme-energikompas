# ADR-004 – Notification Provider Architecture

> **Historical document**
> This document describes the project before the migration to **ITME EnergiKompas**. Legacy `SaveEye` branding and `saveeye_*` entity IDs are intentionally preserved as historical references.


**Status:** Accepteret

**Dato:** 2026-07-21

**Beslutningstype:** Arkitektur

---

# Kontekst

SaveEye skal kunne sende notifikationer om forskellige hændelser, f.eks.:

- Måleren er offline
- Måleren er online igen
- Højt strømforbrug
- Billigste ladetid
- Daglig rapport
- Fremtidige anbefalinger

Alle disse funktioner skal kunne benytte den samme notifikationsmekanisme.

En løsning, hvor hver automation selv kalder en bestemt notify-tjeneste, vil medføre:

- Duplikeret kode
- Vanskelig vedligeholdelse
- Mange steder der skal ændres ved nye funktioner
- Vanskelig understøttelse af flere notifikationstyper

---

# Beslutning

Alle SaveEye-automations skal sende notifikationer gennem én fælles Notification Engine.

Automations må **ikke** kalde en notify-tjeneste direkte.

De skal altid anvende:
script.saveeye_send_notification


Notification Engine har ansvaret for:

- Om notifikationer er aktiveret
- Valg af notifikationstype
- Validering af konfiguration
- Kald af den korrekte Home Assistant-tjeneste
- Fejlhåndtering

---

# Arkitektur
Automation
│
▼
script.saveeye_send_notification
│
▼
Notification Provider
│
├── Notify Service
├── Persistent Notification
└── Fremtidige providere


Automations kender ikke den konkrete transportmekanisme.

De afleverer kun:

- Titel
- Besked

Notification Engine afgør resten.

---

# Nuværende understøttede providere

Version 1.0 understøtter:

- Notify Service
- Persistent Notification

Valget foretages via:


input_select.saveeye_notification_method


---

# Fremtidige udvidelser

Arkitekturen er bevidst designet, så nye providere kan tilføjes uden at ændre eksisterende automations.

Mulige fremtidige providere:

- Mobil + Persistent Notification
- E-mail
- Telegram
- Discord
- Microsoft Teams
- Webhook
- Signal
- Matrix
- Pushover

---

# Designprincipper

## Centralisering

Alle regler for notifikationer findes ét sted.

## Genbrug

Alle SaveEye-funktioner benytter den samme Notification Engine.

## Løs kobling

Automations er uafhængige af transportlaget.

## Udvidbarhed

Nye providere kan implementeres uden ændringer i eksisterende automations.

## Standard Home Assistant

Der anvendes kun officielle Home Assistant-funktioner.

Ingen HACS-afhængigheder.

---

# Konsekvenser

## Fordele

- Ensartet adfærd
- Nem vedligeholdelse
- Færre fejl
- Høj genbrugelighed
- Let at teste
- Klar arkitektur

## Ulemper

- Ét ekstra script-kald pr. notifikation
- Lidt større kompleksitet i Notification Engine

Disse ulemper vurderes at være små i forhold til fordelene.

---

# Version 1.0

Notification Engine understøtter:

- Global aktivering/deaktivering
- Dynamisk notify-tjeneste
- Persistent Notification
- Validering af notify-tjeneste
- Fejlhåndtering
- Fallback ved ugyldig konfiguration

---

# Mulig Version 2

I stedet for én notifikationstype kan SaveEye senere understøtte profiler.

Eksempel:

- Mobil
- Home Assistant
- Mobil + Home Assistant
- Telegram
- Discord

Dermed kan én hændelse leveres til flere destinationer samtidig uden ændringer i automations.

Dette er en planlagt udvidelse og er ikke en del af Version 1.0.

---

# Relaterede ADR'er

- ADR-001 – Kun officielle Home Assistant-komponenter
- ADR-002 – Adskillelse af SaveEye og SaveCharge
- ADR-003 – Central Notification Engine

