# ADR-002 – Adskillelse mellem SaveEye og SaveCharge

> **Historical document**
> This document describes the project before the migration to **ITME EnergiKompas**. Legacy `SaveEye` branding and `saveeye_*` entity IDs are intentionally preserved as historical references.


**Status:** Accepteret
**Projekt:** SaveEye
**Beslutningsdato:** 2026-07-30
**Gælder fra:** SaveEye v1.0

## Baggrund

SaveEye indeholder energimåling, prisberegning, tariffer og anbefalinger. Projektet har samtidig fået oplysninger om bilens batterikapacitet, ladeeffekt og tilgængelighed.

En fuld ladestyring vil kræve integrationsspecifik logik for ladere, biler, batterier og afgangstider.

## Beslutning

SaveEye skal fortsat fokusere på:

- energimåling
- elpriser
- tariffer
- beregninger
- anbefalinger
- notifikationer
- dashboards

Et selvstændigt fremtidigt projekt, foreløbigt kaldet **SaveCharge**, skal håndtere:

- ladeboksintegrationer
- konkret ladestyring
- køretøjsintegrationer
- batteristatus
- afgangsplaner
- start og stop af opladning

## Begrundelse

- Tydelig ansvarsfordeling
- Lavere kompleksitet i SaveEye
- Færre leverandørspecifikke afhængigheder
- Bedre mulighed for genbrug
- Lettere vedligeholdelse og test

## Konsekvenser

SaveEye må gerne beregne og vise anbefalede ladetidspunkter, men må ikke være afhængig af en bestemt ladeboks eller bil.

Entity-ID'er i SaveEye må ikke indeholde leverandørnavne.
