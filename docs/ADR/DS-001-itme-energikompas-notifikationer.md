# DS-001 – ITME EnergiKompas Notifikationer

**Status:** Udkast
**Projekt:** ITME EnergiKompas
**Målversion:** v1.0

## Formål

Brugeren skal fra dashboardet **ITME EnergiKompas Opsætning** kunne vælge, hvilke typer notifikationer ITME EnergiKompas må sende.

## Afgrænsning

Dette dokument beskriver kun indstillingerne i opsætningsdashboardet. Selve automationerne implementeres og testes separat.

## Foreslåede indstillinger

| Funktion | Entity-ID | Visningsnavn |
|---|---|---|
| Hovedafbryder | `input_boolean.itme_energikompas_notification_enable` | Aktiver notifikationer |
| Daglig rapport | `input_boolean.itme_energikompas_notification_daily` | Daglig rapport |
| Højt strømforbrug | `input_boolean.itme_energikompas_notification_high_usage` | Højt strømforbrug |
| Billigste ladetid | `input_boolean.itme_energikompas_notification_cheapest_charge` | Billigste ladetid |
| Måler offline | `input_boolean.itme_energikompas_notification_meter_offline` | Måler offline |

## Navnestandard

Entity-ID'erne:

- starter med `itme_energikompas_`
- bruger små bogstaver
- indeholder ingen danske bogstaver
- indeholder ingen leverandørnavne
- grupperes funktionelt med `itme_energikompas_notification_`

De følger dermed **ITME EnergiKompas Coding & Structure Standard v1.1**.

## Dashboard

Der anvendes et almindeligt Home Assistant **Entiteter-kort** med titlen:

`Notifikationer`

Kortet indeholder de fem `input_boolean`-entiteter.

## Afhængigheder

Ingen HACS-komponenter eller custom cards.

## Testkriterier

- Alle fem hjælpere kan slås til og fra.
- Værdierne bevares efter genstart.
- Hovedafbryderen kan senere bruges som betingelse i alle ITME EnergiKompas-notifikationsautomationer.
- De fire underfunktioner kan aktiveres uafhængigt.
- Konfigurationen består Home Assistants konfigurationskontrol.

## Åbne beslutninger

- Valg af `notify`-tjeneste
- Tidspunkt for daglig rapport
- Grænseværdi for højt strømforbrug
- Timeout før måleren betragtes som offline
- Præcis logik for billigste ladetid
