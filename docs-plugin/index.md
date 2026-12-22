# TBk-Plugin — Technische Dokumentation

Willkommen bei der **technischen Dokumentation** des TBk-Plugins (QGIS) — Installation, Anwendung, Tools, Workflows und die verwendeten Datensätze.

!!! info "Prototyp"
    Dies ist der Prototyp der technischen Dokumentation, getrennt von der [inhaltlichen Dokumentation](https://HAFL-WWI.github.io/TBk-Docs/tbk/) (Bestandeskarten-Inhalte, Legenden, Interpretation). Beide Dokumentationen werden unabhängig voneinander als eigene Seiten/PDFs gebaut.

    Die Inhalte hier beziehen sich auf **Version 0.5.0** des Plugins ([Release ↗](https://github.com/HAFL-WWI/TBk/releases/tag/v0.5.0), Branch `main` im [TBk-Plugin-Repository](https://github.com/HAFL-WWI/TBk)).

## Neu in Version 0.5.0

- **Ein Hauptworkflow**: *Generate BK* ersetzt auch *Generate BK Regionwise*. Regionen sind neu eine Option, siehe [Regionsweise Verarbeitung](workflows.md#regionsweise-verarbeitung).
- **Parallele Verarbeitung** mehrerer Regionen und **Fortsetzen** abgebrochener Läufe, siehe [Anwendung](anwendung.md#abgebrochene-laufe-fortsetzen).
- **Lokale Dichten** werden standardmässig mitgerechnet.
- **Mischungsgrad optional**: *Generate BK* läuft auch ohne MG-Raster durch, siehe [Workflows](workflows.md#ohne-mischungsgrad-mg).
- **Eingebettete Stile**: Die Bestandeskarte erscheint auch ohne das QGIS-Projekt direkt in der TBk-Darstellung.
- **Neue Werkzeuge**: Dauerwaldphase und hdom für bestehende Bestände, siehe [Tools](tools.md#e-postprocessing-attributes).
- **TBk-Version** in der Werkzeugkiste, im Log und in den Metadaten der Bestandeskarte.

!!! warning "Beim Umstieg von einer früheren Version beachten"
    - Eigene Skripte und Modelle mit `TBk:Generate BK Regionwise` auf `TBk:Generate BK` umstellen (Regionsfeld: Parameter `fieldname_region`).
    - Das Attribut mit dem Regionsnamen heisst neu `div_id` (bisher `ID_meta`).
    - Wer keine lokalen Dichten braucht, muss das Häkchen **„Calculate local densities“** neu selbst entfernen.

## Entwicklungsstand nach 0.5.0

Bereits im Branch `dev/main`, aber **noch nicht im Release 0.5.0** enthalten:

- **Preprocessing** (*TBk prepare VHM (and MG)*): `.vrt` als Eingabe, schnelleres Zuschneiden grosser VHM, Ersetzen von NoData, Unterordner für die Ausgabe, Prüfung des Koordinatensystems. Siehe [Workflows](workflows.md#neu-nach-version-050).

## Struktur dieser Dokumentation

- **[Installation](installation.md)** — Voraussetzungen, Plugin-Installation in QGIS
- **[Anwendung](anwendung.md)** — Grundlegende Bedienung des Plugins
- **[Workflows](workflows.md)** — Typische Arbeitsabläufe Schritt für Schritt
- **[Tools](tools.md)** — Übersicht der einzelnen Werkzeuge/Algorithmen
- **[Datensätze](datensaetze.md)** — Benötigte/unterstützte Eingabedaten

## Siehe auch

- [Inhaltliche Dokumentation ↗](https://HAFL-WWI.github.io/TBk-Docs/tbk/) — was die TBk-Karten inhaltlich zeigen
- [TBk-Plugin-Repository ↗](https://github.com/HAFL-WWI/TBk)
