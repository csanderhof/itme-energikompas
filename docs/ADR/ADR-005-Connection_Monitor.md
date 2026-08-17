# ADR-005 – Connection Monitoring Architecture

> **Historical document**
> This document was created while ITME EnergiKompas was developed under the former project name **SaveEye**. Historical project names, version numbers and `saveeye_*` entity IDs are preserved for accuracy.

Status
Accepted
## Beslutning
SaveEye anvender MQTT-sensorens expire_after til forbindelsesovervågning.

Begrundelse
Enkel arkitektur, standardfunktionalitet, ingen ekstra tilstandsmaskine.

Konsekvenser
Falske offline-/online-notifikationer kan forekomme ved genstart eller YAML/MQTT-genindlæsning.
Udskudte forbedringer
Connection Monitor v2.0 flyttes til SaveEye v1.1.
