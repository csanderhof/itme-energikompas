> **Historical document**
> This document describes the project before the migration to **ITME EnergiKompas**. Legacy `SaveEye` branding and `saveeye_*` entity IDs are intentionally preserved as historical references.


SaveEye Notification Engine v1.22.4

Changes
-------
- Eliminates duplicate notifications when a newly calculated plan starts
  immediately.
- If charging should start within 15 minutes:
    * 'Ny ladeplan beregnet' push is suppressed.
    * Only one combined '🚗 Oplad bilen nu' notification is sent.
- Diagnostics and lifecycle remain unchanged.

Expected result
---------------
Immediate plan:
    One notification.

Future plan:
    'Ny ladeplan beregnet'
    later
    '🚗 Oplad bilen nu'
