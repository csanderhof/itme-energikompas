# ADR-001 – Kun officielle Home Assistant-komponenter

**Status:** Accepteret
**Projekt:** ITME EnergiKompas
**Beslutningsdato:** 2026-07-30
**Gælder fra:** ITME EnergiKompas v1.0

## Baggrund

ITME EnergiKompas skal kunne installeres og anvendes af andre Home Assistant-brugere uden krav om ekstra frontend-pakker eller tredjepartsintegrationer.

## Beslutning

ITME EnergiKompas Core anvender kun officielle Home Assistant-komponenter og standardkort.

HACS og custom cards må ikke være nødvendige for installation eller normal anvendelse.

## Begrundelse

- Enklere installation
- Færre eksterne afhængigheder
- Bedre stabilitet ved Home Assistant-opdateringer
- Lettere fejlsøgning
- Bedre egnet til GitHub, undervisning og blogvejledninger

## Konsekvenser

Dashboardet kan blive mindre kompakt end løsninger med custom cards.

Visuelle forbedringer må kun anvendes som valgfrie tillæg og må ikke være nødvendige for ITME EnergiKompas Core.
