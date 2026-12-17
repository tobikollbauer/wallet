# Wallet

Eine kleine Karten-Wallet als Progressive Web App (PWA) für das iPhone. Du legst eigene Karten an, hinterlegst ein Foto der Vorderseite, Textfelder und einen QR-Code und kannst alles offline nutzen.

## Funktionen

- Kartenstapel mit Foto der Kartenvorderseite (zuschneiden und zoomen)
- Detailansicht mit Inhaber, Nummer, Gültigkeit, Region/Tarif und Notiz
- Gültigkeit von/bis per Kalenderauswahl, Feld „Variante“
- QR-Code aus Text oder Link, per Kamera scannen oder aus einem Foto einlesen und automatisch neu erzeugen
- QR-Code antippen: Vollbild auf weißem Hintergrund
- Heller und dunkler Modus
- Funktioniert offline (Service Worker)

## Installation am iPhone

1. Die Seite in **Safari** öffnen.
2. **Teilen → Zum Home-Bildschirm**.
3. App vom Home-Bildschirm einmal mit Internet starten, danach geht sie auch offline.
4. Karten erst **in der installierten App** anlegen.

## Datenschutz

Alle Fotos und Daten werden nur lokal auf dem Gerät gespeichert (IndexedDB). Es werden keine Daten an einen Server gesendet. Wird die App vom Home-Bildschirm gelöscht, sind auch die Daten weg.

## Dateien

| Datei | Zweck |
|---|---|
| `index.html` | die App (HTML, CSS, JavaScript, QR-Generator) |
| `manifest.json` | App-Name und Anzeige als eigenständige App |
| `sw.js` | Service Worker für den Offline-Betrieb |
| `icon.png` | App-Icon |

## Aktualisieren

Nach Änderungen an den Dateien in `sw.js` die Zeile `const CACHE='wallet-v1'` auf `wallet-v2` (usw.) erhöhen, sonst bleibt die alte Version gespeichert.

## Hinweis

Das ist kein offizieller Fahrschein und kein Ausweis. Die Anzeige in dieser App ersetzt kein Originalticket. Der QR-Code-Generator basiert auf „QRCode for JavaScript“ von Kazuhiko Arase (MIT-Lizenz), das Einlesen auf jsQR von Cosmo Wolfe (Apache-Lizenz 2.0). Gelesen werden nur QR-Codes, keine Aztec- oder Strichcodes. „QR Code“ ist eine eingetragene Marke von DENSO WAVE.
