# Anwendung

## Wo finde ich die Werkzeuge?

Nach der Installation erscheinen alle TBk-Werkzeuge im QGIS-Fenster **Verarbeitungswerkzeugkiste** (Processing Toolbox) unter dem Provider **TBk**. Dort sind sie in sechs (plus zwei interne) Gruppen gegliedert, die auch alphabetisch sortiert sind, damit sie in typischer Bearbeitungsreihenfolge erscheinen:

- **a Main Workflows** — fertige Gesamt-Workflows
- **b Preprocessing** — Eingabedaten aufbereiten
- **c Stand Delineation (Core)** — Kern-Algorithmus zur Bestandesabgrenzung
- **d Postprocessing Geometry** — Geometrie nachbearbeiten
- **e Postprocessing Attributes** — Attribute berechnen/ergänzen
- **f Additional Modules** — optionale Zusatzmodule

Details zu den einzelnen Werkzeugen: siehe [Tools](tools.md). Typische Reihenfolge/Zusammenspiel der Werkzeuge: siehe [Workflows](workflows.md).

## Grundlegende Bedienung

Jedes TBk-Werkzeug ist ein normaler QGIS-Verarbeitungsalgorithmus:

1. Werkzeug in der Toolbox doppelklicken (öffnet den Parameter-Dialog)
2. Eingabe-Layer/Parameter setzen
3. Bei Bedarf **Erweiterte Parameter** aufklappen (meist mit sinnvollen Voreinstellungen, in der Regel nicht nötig zu ändern)
4. **Ausführen**

Da die Werkzeuge normale Processing-Algorithmen sind, lassen sie sich auch in der **QGIS-Python-Konsole** (`processing.run(...)`) oder im **Model Designer** verwenden — z.B. um eigene Varianten der Standard-Workflows zusammenzustellen.

## Speicherort der Ausgabe

Bei den meisten Werkzeugen muss ein **Ausgabeordner** angegeben werden — wird dieser nicht gesetzt, landet das Ergebnis in einem temporären Ordner und ist schwer wiederzufinden.

Der Hauptworkflow ([Generate BK](workflows.md)) legt standardmässig einen Zeitstempel-Unterordner an:

```
{Ausgabeordner}/{YYYYMMDD-HHMM}/
├── TBk_Bestandeskarte.gpkg      Ergebnis: die Bestandeskarte
├── TBk_Project.qgz              QGIS-Projekt zur Visualisierung
├── bk_process/                  Zwischenergebnisse und Log (tbk_processing.log)
├── dg_layers/                   Deckungsgrad-Rasterebenen
└── local_densities/             Zonen lokaler Dichte (falls aktiviert)
```

Das Anlegen des Zeitstempel-Unterordners lässt sich über den erweiterten Parameter **„Create subfolder with timestamp“** deaktivieren.

Bei [regionsweiser Verarbeitung](workflows.md#regionsweise-verarbeitung) enthält `bk_process/regions/` zusätzlich einen Ordner pro Region.

## Abgebrochene Läufe fortsetzen

Ein abgebrochener oder fehlgeschlagener Lauf von *Generate BK* lässt sich fortsetzen, bereits fertige Schritte werden dabei übersprungen:

1. Als Ausgabeordner den **Ergebnisordner des abgebrochenen Laufs** wählen (also den Zeitstempel-Ordner selbst)
2. **„Create subfolder with timestamp“** deaktivieren
3. Mit sonst gleichen Eingaben und Parametern erneut ausführen

## Darstellung der Ergebnisse

`TBk_Project.qgz` zeigt alle Ergebnisse fertig dargestellt. Die TBk-Stile sind zudem in den GeoPackages eingebettet: Wird `TBk_Bestandeskarte.gpkg` einzeln in QGIS geladen, erscheint sie direkt nach Oberhöhe (hdom) eingefärbt und mit TBk-Beschriftung. Weitere Stile (Nadelholzanteil, Bestandesgrenzen, Dauerwaldcode) lassen sich in den Layereigenschaften unter **Stil → Stil laden → Aus Datenbank** wählen.

## Version und Log

Jeder Lauf gibt die TBk-Version im Verarbeitungsprotokoll aus. `bk_process/tbk_processing.log` beginnt mit den Versionen (TBk, QGIS, GDAL usw.) und den verwendeten Parametern. Version und Parameter stehen auch in den Metadaten von `TBk_Bestandeskarte.gpkg`. Bei Fehlermeldungen bitte diese Log-Datei mitschicken.

## Aufräumen temporärer Daten

Die Checkbox **„Delete temporary files and fields“** ist standardmässig aktiviert und löscht Zwischenergebnisse/-felder nach erfolgreichem Lauf. Für Debugging kann es hilfreich sein, sie zu deaktivieren, um Zwischenschritte zu inspizieren.

## Konfiguration über TOML-Dateien (fortgeschritten)

Alle Parameter eines Werkzeugs lassen sich alternativ über eine **`.toml`-Konfigurationsdatei** setzen (Parameter `config_file`). Werte aus der Datei überschreiben dabei alle im Dialog gesetzten Werte. Das ist nützlich, um Läufe reproduzierbar zu machen oder Batch-Verarbeitungen ausserhalb der QGIS-Oberfläche zu steuern. Die Struktur der TOML-Datei entspricht direkt den Parameternamen der Werkzeuge — siehe [Datensätze](datensaetze.md) für die wichtigsten Schlüssel.
