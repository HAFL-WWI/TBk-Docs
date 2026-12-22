# Installation

## Voraussetzungen

- **QGIS ≥ 3.16**, empfohlen: aktuelle LTR-Version, mindestens **3.44.15** (mit älteren 3.44-Versionen sind unter Windows bei der regionsweisen Verarbeitung Abstürze aufgetreten)
- **GRASS** und der **GRASS-Provider** müssen in QGIS installiert und aktiviert sein (Erweiterungen → Erweiterungen verwalten und installieren…). Unter **macOS** kann GRASS in der QGIS-Installation fehlen und muss dann separat installiert werden. Fehlt GRASS, bricht *Generate BK* gleich zu Beginn mit einer Meldung ab.

!!! warning "Lokal statt Netzlaufwerk/Cloud arbeiten"
    Ein- und Ausgabedaten sollten **lokal** liegen, nicht auf einem Netzlaufwerk oder Cloud-Speicher (OneDrive, etc.). Bei synchronisierten Ordnern kann es vorkommen, dass (temporäre) Ausgabedateien nicht geschrieben oder gelesen werden können, was zu schwer nachvollziehbaren Fehlern führt.

## Zwei Versionen

| Version | Beschreibung |
| --- | --- |
| **TBk Plugin** (aktuell) | Neueste Version (0.5.0), wird laufend aktualisiert. Enthält alle Funktionen inkl. der regionsweisen Berechnung. [Download GitHub ↗](https://github.com/HAFL-WWI/TBk/releases/latest) (`tbk_qgis_v….zip` unter «Assets») oder [Download Nextcloud ↗](https://nextcloud.bfh.science/index.php/s/Fmmr55zssrLAnfH) |
| **TBk Core** (stabil) | Bewährte Version mit allen Funktionen bis Oktober 2025, getestet mit QGIS 3.16–3.44. Wird **nicht mehr weiterentwickelt** und enthält **keine** regionsweise Berechnung. Kann **parallel** zur aktuellen Version installiert werden. [Download ↗](https://nextcloud.bfh.science/index.php/s/RfsR8DRjsnCt2iC) |

## Installation als ZIP-Datei

Das Plugin wird als ZIP-Datei installiert:

1. In QGIS: **Erweiterungen → Erweiterungen verwalten und installieren…**
2. Reiter **Aus ZIP-Datei installieren**
3. Heruntergeladene `.zip`-Datei auswählen und installieren

Nach der Installation erscheinen die TBk-Werkzeuge in der **Verarbeitungswerkzeugkiste** (Processing Toolbox) unter dem Provider **TBk** (mit Versionsangabe, z.B. `TBk [v0.5.0]`), gegliedert in die Gruppen a–f (siehe [Tools](tools.md)).

Da TBk Plugin und TBk Core parallel installiert werden können, tauchen ggf. beide Provider gleichzeitig in der Toolbox auf — am Namen der Gruppe/des Providers unterscheidbar.
