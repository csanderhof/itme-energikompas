# ADR-003 – Central Notification Engine

> **Historical document**
> This document describes the project before the migration to **ITME EnergiKompas**. Legacy `SaveEye` branding and `saveeye_*` entity IDs are intentionally preserved as historical references.


**Status:** Accepteret

**Dato:** 2026-07-30

**Beslutningstype:** Arkitektur

---

# Kontekst

SaveEye skal kunne sende notifikationer fra flere forskellige funktioner og automations.

Eksempler:

- Måleren er offline
- Måleren er online igen
- Højt strømforbrug
- Billigste ladetid
- Daglig rapport
- Prisadvarsler
- Fremtidige anbefalinger

Hvis hver automation selv håndterer notifikationer, vil den samme logik blive gentaget mange steder.

Det kan blandt andet medføre:

- Duplikeret YAML-kode
- Forskellig opførsel mellem automations
- Flere steder, der skal ændres ved ny notify-tjeneste
- Vanskeligere fejlfinding
- Vanskeligere test
- Større risiko for konfigurationsfejl

SaveEye har derfor brug for ét fælles indgangspunkt til alle notifikationer.

---

# Beslutning

SaveEye skal anvende en central Notification Engine.

Den centrale Notification Engine implementeres som scriptet:

```text
script.saveeye_send_notification

Alle SaveEye-automations, der skal sende en notifikation, skal som udgangspunkt kalde dette script.

En automation skal kun levere:

Titel
Besked

Eksempel:

- action: script.saveeye_send_notification
  data:
    title: "SaveEye – Måleren er offline"
    message: "SaveEye har ikke leveret nye målinger i mindst 10 minutter."

Automations må ikke normalt kalde en bestemt notify-tjeneste direkte, for eksempel:

- action: notify.mobile_app_example_device

Den konkrete leveringsmetode håndteres af Notification Engine.

Ansvarsfordeling
Den kaldende automation har ansvaret for
At opdage hændelsen
At afgøre, hvornår en notifikation er nødvendig
At kontrollere funktionsspecifikke indstillinger
At opbygge en relevant titel
At opbygge en relevant besked
At kalde script.saveeye_send_notification

Eksempel på en funktionsspecifik indstilling:

input_boolean.saveeye_notification_meter_offline

Denne kontakt kontrolleres af den automation, der overvåger måleren.

Notification Engine har ansvaret for
At kontrollere den globale hovedkontakt
At læse den valgte notifikationstype
At læse den konfigurerede notify-tjeneste
At validere notify-tjenestens format
At sende notifikationen
At håndtere ugyldig konfiguration
At anvende en sikker fallback

Den globale hovedkontakt er:

input_boolean.saveeye_notification_enable

Arkitektur
Hændelse i Home Assistant
          │
          ▼
SaveEye-automation
          │
          ├── Kontrollerer funktionsspecifik indstilling
          ├── Opretter titel
          └── Opretter besked
          │
          ▼
script.saveeye_send_notification
          │
          ├── Kontrollerer global hovedkontakt
          ├── Validerer konfiguration
          ├── Vælger notifikationstype
          └── Sender notifikationen

Denne opdeling sikrer, at automations og leveringsmetoder ikke bliver tæt koblet sammen.

Scriptets offentlige interface

Notification Engine skal have et enkelt og stabilt interface.

Felt: title
title:
  name: Titel
  description: Notifikationens overskrift.
  required: true
Felt: message
message:
  name: Besked
  description: Notifikationens indhold.
  required: true

Kaldende automations må kunne forvente, at disse to felter fortsat understøttes i fremtidige versioner.

Nye valg og providere må så vidt muligt implementeres internt i Notification Engine uden at ændre dette interface.

Global hovedkontakt

Alle notifikationer skal kunne deaktiveres centralt via:

input_boolean.saveeye_notification_enable

Når hovedkontakten er slået fra, skal Notification Engine stoppe uden at sende notifikationen.

Denne funktion gør det muligt at slå alle SaveEye-notifikationer fra ét sted uden at deaktivere de enkelte automations.

De enkelte automations kan fortsat registrere hændelser og opdatere interne statusser, selvom notifikationer er deaktiveret.

Konfiguration

Notification Engine anvender følgende helpers:

input_boolean.saveeye_notification_enable
input_select.saveeye_notification_method
input_text.saveeye_notification_service
Hovedkontakt
input_boolean.saveeye_notification_enable

Bestemmer, om SaveEye må sende notifikationer.

Notifikationstype
input_select.saveeye_notification_method

Bestemmer hvilken leveringsmetode Notification Engine skal anvende.

Notify-tjeneste
input_text.saveeye_notification_service

Indeholder navnet på den Home Assistant notify-tjeneste, der skal anvendes.

Eksempel:

notify.mobile_app_example_device
Validering og fejlhåndtering

Notification Engine skal kontrollere, at en konfigureret notify-tjeneste som minimum:

Ikke er tom
Begynder med notify.
Indeholder et tjenestenavn efter punktummet
Ikke indeholder mellemrum

Hvis konfigurationen er ugyldig, må scriptet ikke forsøge at kalde den ugyldige tjeneste.

I stedet skal der oprettes en persistent notifikation i Home Assistant med en tydelig fejlbeskrivelse.

Fejlmeddelelsen skal blandt andet vise:

At SaveEye ikke kunne sende notifikationen
Den ugyldige værdi
Hvilken helper brugeren skal rette
Et eksempel på en gyldig værdi

Et korrekt formateret tjenestenavn er ikke nødvendigvis ensbetydende med, at tjenesten findes. En ikke-eksisterende, men korrekt formateret tjeneste kan derfor stadig fejle ved selve kaldet.

Scriptstruktur

Notification Engine skal ligge i sin egen fil:

/config/scripts/saveeye_send_notification.yaml

Filen skal indeholde:

saveeye_send_notification:

Home Assistant indlæser scripts fra:

script: !include_dir_merge_named scripts

Filnavn og script-id skal følge SaveEyes Coding & Structure Standard.

Eksempel:

Fil:
saveeye_send_notification.yaml

Script:
script.saveeye_send_notification
Designprincipper
Ét fælles indgangspunkt

Alle SaveEye-notifikationer går gennem det samme script.

Løs kobling

Automations kender ikke den konkrete mobil-, persistent- eller fremtidige leveringsmetode.

Genbrug

Global kontrol, validering og fejlhåndtering implementeres kun ét sted.

Stabilt interface

Automations leverer titel og besked gennem et enkelt, dokumenteret interface.

Funktionsspecifik styring

Den enkelte automation styrer fortsat sin egen notifikationstype gennem en specifik helper.

Eksempler:

input_boolean.saveeye_notification_daily
input_boolean.saveeye_notification_high_usage
input_boolean.saveeye_notification_cheapest_charge
input_boolean.saveeye_notification_meter_offline
Standard Home Assistant

Løsningen skal følge ADR-001 og kun bruge officielle Home Assistant-funktioner.

Konsekvenser
Fordele
Mindre duplikeret YAML
Ensartet notifikationsadfærd
Central konfiguration
Central validering
Central fejlhåndtering
Lettere vedligeholdelse
Lettere test
Lettere dokumentation
Eksisterende automations kan genbruges ved skift af leveringsmetode
Ulemper
Notification Engine bliver en central afhængighed
En fejl i scriptet kan påvirke alle SaveEye-notifikationer
Scriptet bliver mere komplekst, når flere leveringsmetoder tilføjes
Fejlfinding kan kræve kontrol af både automationen og Notification Engine

Fordelene vurderes at være væsentligt større end ulemperne.

Alternativer, der blev overvejet
Direkte notify-kald i hver automation

Eksempel:

- action: notify.mobile_app_example_device

Denne løsning blev fravalgt, fordi den kobler automationen direkte til én bestemt tjeneste og skaber gentaget konfiguration.

Ét script pr. hændelse og leveringsmetode

Eksempel:

script.saveeye_send_meter_offline_mobile
script.saveeye_send_meter_offline_persistent

Denne løsning blev fravalgt, fordi antallet af scripts hurtigt ville vokse, og meget kode ville blive gentaget.

Notification Engine som custom integration

Denne løsning blev fravalgt i den nuværende version, fordi standard Home Assistant-scripts er tilstrækkelige og følger ADR-001.

Implementeringsstatus

Følgende funktioner er implementeret og testet:

Centralt script
Felterne title og message
Global hovedkontakt
Dynamisk notify-tjeneste
Valg mellem Notify Service og Persistent Notification
Validering af notify-tjenestens format
Persistent fejlmeddelelse ved ugyldig konfiguration
Fallback ved ukendt notifikationstype
Genbrug fra SaveEye-automations
Fremtidige udvidelser

Mulige fremtidige forbedringer:

Både Notify Service og Persistent Notification samtidig
Prioritetsniveau
Kategori eller hændelsestype
Kritiske mobilnotifikationer
Handlingsknapper
Links til relevante dashboards
Billeder eller kamera-snapshots
Gentagelsesbegrænsning
Tidsbegrænsninger
Notifikationshistorik
Separate provider-scripts

Understøttelse af flere providers og kombinerede leveringsprofiler beskrives nærmere i:
ADR-004 – Notification Provider Architecture

Relaterede ADR'er
ADR-001 – Kun officielle Home Assistant-komponenter
ADR-002 – Adskillelse af SaveEye og SaveCharge
ADR-004 – Notification Provider Architecture