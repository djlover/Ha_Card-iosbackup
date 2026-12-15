# iOS Backup Card

Experimental v0.1.0 — graphical Lovelace card for [iOS Backup integration](https://github.com/djlover/Ha_Integration-iosbackup) v0.3.0 or newer. GPL-3.0, derived from the integration's dashboard.

## Installation / Installazione

1. Install and configure the integration first / Installa e configura prima l'integrazione.
2. HACS → Custom repositories / Repository personalizzati → add `https://github.com/djlover/Ha_Card-iosbackup`, category Dashboard.
3. Download iOS Backup Card and refresh your browser / Scarica la card e aggiorna il browser.
4. Add card / Aggiungi scheda → iOS Backup. Alternatively use manual YAML:

```yaml
type: custom:iosbackup-card
title: iOS Backup
```

If HACS does not register the resource automatically, add `/hacsfiles/Ha_Card-iosbackup/iosbackup-card.js` as a JavaScript module in Dashboard Resources. Remove any old manually installed resource to avoid duplicate definitions.

## Features / Funzioni

Automatic device discovery, battery and backup progress bars, current file transfer, USB/Wi-Fi status, backup controls and stop confirmation. Generic vector phone illustration, HA theme support and configurable title. Missing data is not estimated. The card uses HA entities and does not store server credentials.

Rilevamento automatico, batteria, avanzamento reale, trasferimento file, stato USB/Wi-Fi e comandi con conferma di arresto. Interfaccia italiana, titolo configurabile. Nessuna credenziale nella card.

## Status

Experimental: browser and live backup tests pending. Entity registry access may require administrator privileges. Backup history, storage totals and model-specific photos are not implemented. Not yet in the default HACS catalog.
