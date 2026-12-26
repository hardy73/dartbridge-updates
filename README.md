# DartBridge – Update-Kanäle

Die Weboberfläche von DartBridge (Stick, Dial, PC) sieht hier nach neuen Versionen und bietet unter *System → Update* „Herunterladen und einspielen“ an. Den Kanal wählt man dort aus.

| Kanal | Version | Ordner |
|---|---|---|
| **Stable** – freigegeben (Standard) | **0.57.3** (26.12.2026) | Hauptordner, [Änderungen](CHANGELOG.md) |
| **Beta** – zum Testen | **0.57.3** (26.12.2026) | `beta/`, [Änderungen](beta/CHANGELOG.md) |

Dateien je Kanal: `stick/` (Waveshare ESP32-S3-LCD-1.47), `dial/` (OpenNextion ONX2424G013), `pc/` (PC: Linux, Windows, Raspberry Pi).

**Installieren:** [dartbridge-install](https://github.com/hardy73/dartbridge-install)

## Lizenz / License

© Dirk Hartmann. Kostenlos nutzbar, auch in Vereinen, Kneipen und Firmen; Weitergabe und Änderung sind nicht erlaubt: [LICENSE.txt](LICENSE.txt). Fremde Bestandteile: [licenses.txt](licenses.txt).

Die Firmware enthält Bibliotheken unter der LGPL. In `lgpl/` (Beta: `beta/lgpl/`) liegen ihre Quelltexte und die Objektdateien, mit denen man die Firmware mit geänderten Bibliotheken neu bauen kann.

*Free to use, also for clubs, pubs and companies; no redistribution or modification. The firmware contains LGPL libraries: sources and object files for relinking are in `lgpl/` (beta: `beta/lgpl/`).*
