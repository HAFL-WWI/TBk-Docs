# Workflows

## Grundablauf

Ein vollständiger TBk-Durchlauf besteht aus zwei Phasen:

```mermaid
flowchart LR
    A["b Preprocessing<br/>TBk prepare VHM (and MG)"] --> B["a Main Workflows<br/>Generate BK"]
    B --> C["f Additional Modules<br/>(optional, nach Bedarf)"]
```

1. **Preprocessing** (Gruppe b) — Rohdaten (VHM, ggf. Mischungsgrad) einmalig in die von TBk benötigte Form bringen.
2. **Generate BK** (Gruppe a) — der eigentliche Hauptworkflow, erzeugt die Bestandeskarte.
3. **Additional Modules** (Gruppe f, optional) — Zusatzauswertungen auf Basis der fertigen Bestandeskarte.

## Phase 1 — Preprocessing

Werkzeug: **TBk prepare VHM (and MG)** ([Details](tools.md#b-preprocessing))

Eingabedaten (siehe auch [Datensätze](datensaetze.md)):

- Vegetationshöhenmodell (VHM), Auflösung ≤ 1.5 m
- Mischungsgrad-Raster (MG, optional): Nadelholzanteil in %
- Perimeter (Maske) zum Zuschneiden

!!! warning "Achtung: Skalierung des Mischungsgrads (MG)"
    Das Preprocessing-Werkzeug erwartet den Mischungsgrad standardmässig mit Werten **0–10'000** (Default des LFI-Mischungsgrads), wobei 10'000 einem Nadelholzanteil von 100.00 % entspricht. Das steuert der erweiterte Parameter **„Rescale Forest mixture degree values“** (Default: `100`).

    - Enthält das Eingaberaster bereits Werte **0–100**: den Faktor von `100` auf `1` setzen (keine Skalierung).
    - Zeigt das Eingaberaster stattdessen den **Laubholz**-Anteil (100 = 100 % Laubholz / 0 % Nadelholz) statt des Nadelholz-Anteils: das Raster vorher mit `100 − Rasterwert` umkehren, bevor es als Eingabe verwendet wird.

Erzeugt die vier Eingabe-Raster für den Hauptworkflow: `VHM_10m.tif`, `VHM_150cm.tif`, `MG_10m.tif`, `MG_10m_binary.tif` (die beiden MG-Dateien nur, wenn ein Mischungsgrad-Raster angegeben wurde).

Wird das Werkzeug mehrfach ausgeführt, versucht es bereits vorhandene Ausgabedateien automatisch zu löschen (Überschreiben ist nicht möglich) — das funktioniert nicht zuverlässig, wenn eine Datei noch anderswo geöffnet ist. Im Zweifel vorher manuell löschen oder einen anderen Ausgabeort/-namen wählen.

### Neu nach Version 0.5.0

!!! info "Noch nicht im Release 0.5.0"
    Die folgenden Punkte sind im Branch `dev/main` umgesetzt und kommen mit dem nächsten Release.

- **Gleiches Koordinatensystem nötig**: VHM, Mischungsgrad und Maske müssen dasselbe Koordinatensystem haben, sonst bricht das Werkzeug mit einer Meldung ab.
- **Virtuelle Raster**: VHM und Mischungsgrad können auch als `.vrt` vorliegen, z.B. für gekachelte Daten.
- **Maske**: Auch „Nur gewählte Objekte“, gefilterte und temporäre Layer funktionieren als Maske.
- **Offene Dateien**: Ist eine bestehende Ausgabedatei noch in QGIS oder einem anderen Programm geöffnet, erscheint eine klare Meldung.
- **Abbrechen** stoppt das Werkzeug nach dem laufenden Schritt. Die Dateien im Ausgabeordner sind dann unvollständig.

Neue erweiterte Parameter:

- **Clip VHM by extent of mask** (Standard: an) — schneidet das VHM zuerst auf die Ausdehnung der Maske zu. Das spart viel Zeit, wenn das VHM deutlich grösser ist als die Maske. Sind beide etwa gleich gross, kann Ausschalten schneller sein.
- **Subfolder for the outputs** (Standard: leer) — speichert die Ausgaben in einem Unterordner des Ausgabeordners, z.B. `base_data_preprocessed`.
- **Replacement of VHM NoData with 0** (Standard: aus) — ersetzt NoData im VHM durch 0, bei maskiertem VHM nur innerhalb der Maske.
- **Value for replacement of forest mixture degree NoData** (Standard: leer) — Nadelholzanteil in % (0–100), der für NoData im Mischungsgrad eingesetzt wird.

!!! warning "NoData im Mischungsgrad"
    Ohne Ersatzwert werden NoData-Pixel beim Skalieren (Faktor ungleich `1`, also auch mit dem Standardwert `100`) zu 0, d.h. zu 100 % Laubholz. Mit Faktor `1` bleiben sie NoData.

Für eigene Skripte: Der Skalierungsfaktor heisst neu `mg_rescale_factor` (in 0.5.0 irrtümlich `100`).

## Phase 2 — Generate BK

Werkzeug: **Generate BK** ([Details](tools.md#a-main-workflows)) verkettet folgende Schritte automatisch:

1. **Delineate Stand** (c) — pixelweise Klassifikation → polygonisierte, rohe Bestandesgrenzen
2. **Simplify and Clean** (c) — kleine Bestände eliminieren, Geometrie vereinfachen
3. **Clip to Perimeter and Eliminate Gaps** (d) — auf Projektperimeter zuschneiden, Lücken schliessen
4. **Merge Similar Neighbours** (d) — benachbarte Bestände mit ähnlicher Oberhöhe (hdom) zusammenführen
5. **Calculate Crown Coverage** (e) — Deckungsgrad (DG) je Bestand aus dem 150cm-VHM
6. **Add Coniferous Proportion** (e) — Nadelholzanteil (NH, %) aus dem Mischungsgrad-Raster
7. **Hdom diff** (g, intern) — Differenzraster zwischen hdom und VHM (`bk_process/diff_hdom_vhm.tif`)
8. **Append Stand Attributes** (e) — räumlicher Join: Vegetationszone, Waldstandort; danach Feld-Bereinigung → `TBk_Bestandeskarte.gpkg`
9. **Create TBk Project** (g, intern) — erzeugt `TBk_Project.qgz` zur Visualisierung
10. **Local Density** (f) — Zonen unterschiedlicher lokaler Dichte → `local_densities/`

Eingaben: die Raster aus Phase 1 (MG optional) sowie der Projektperimeter. Ausgabeordner muss angegeben werden (siehe [Anwendung](anwendung.md#speicherort-der-ausgabe)).

Wichtige Optionen im Dialog:

- **Region field in the perimeter layer** (optional) — regionsweise Verarbeitung, siehe [unten](#regionsweise-verarbeitung)
- **Calculate local densities** (Standard: an) — führt zusätzlich die lokale Dichteanalyse aus (kann je nach Perimetergrösse deutlich länger dauern, bei Bedarf deaktivieren)

Unter den erweiterten Parametern:

- **Create subfolder with timestamp** (Standard: an) — legt einen `{YYYYMMDD-HHMM}`-Unterordner an
- **Calculate hdom/VHM difference raster** (Standard: an) — Schritt 7
- **Additional smoothing of stand boundaries** (Standard: aus) — glättet die Bestandesgrenzen zusätzlich zur Vereinfachung

Abgebrochene Läufe lassen sich [fortsetzen](anwendung.md#abgebrochene-laufe-fortsetzen).

### Ohne Mischungsgrad (MG)

Die beiden MG-Raster sind optional. Ohne sie bleibt der Nadelholzanteil (NH) leer (NULL), in den Beschriftungen steht dafür `-`. Die Dauerwaldphase (`PH_STRUCTURE`) wird trotzdem berechnet, verwendet aber die Schwellenwerte für **Laubholz**. In nadelholzreichen Wäldern ist sie dann mit Vorsicht zu interpretieren. TBk gibt dazu eine Warnung im Log aus.

### Regionsweise Verarbeitung

Wird unter **Region field in the perimeter layer** ein Attributfeld des Perimeters gewählt, verarbeitet *Generate BK* jede Region (jeden eindeutigen Wert des Felds) einzeln und führt die Ergebnisse danach zu einer gesamten Bestandeskarte zusammen. Bleibt das Feld leer, wird der ganze Perimeter auf einmal verarbeitet. Bis zur Zusammenlegung war dies ein eigenes Werkzeug (*Generate BK Regionwise*).

**Anwendungsfälle**:

- **Bestandesgrenzen an Regionen ausrichten**, z.B. an Erschliessungseinheiten oder Eigentümergrenzen: Bestände werden in jeder Region unabhängig abgegrenzt, keine Bestandesgrenze verläuft über eine Regionsgrenze hinweg.
- **Grosse Gebiete**: Der Speicherbedarf ist kleiner, und Regionen lassen sich parallel rechnen.

**Voraussetzung**: Der Perimeter muss bereits in diese Regionen aufgeteilt sein, mit einem Attributfeld, das jedem Feature seine Region zuordnet. Features mit gleichem Wert werden zusammengefasst. TBk schneidet den Perimeter nicht selbst anhand von Regionsgrenzen zu.

**Im Ergebnis** beginnt die `ID` jedes Bestands mit dem Regionsnamen, dieser steht zudem im Attribut `div_id`.

Erweiterte Parameter für Regionen:

- **Number of regions processed in parallel** (Standard: 1) — rechnet mehrere Regionen gleichzeitig in Hintergrundprozessen. Schlägt eine Region fehl, laufen die anderen weiter, die fehlgeschlagenen werden am Schluss aufgelistet.
- **Treat small regions as a single stand** (Standard: aus) — Regionen unterhalb der Flächenschwelle (Standard: 1000 m²) werden ohne Bestandesabgrenzung als ein einziger Bestand übernommen. Das ist schneller, hdom ist dann geschätzt.

!!! warning "Arbeitsspeicher bei paralleler Verarbeitung"
    Jeder Prozess braucht den Arbeitsspeicher seiner Region, bei grossen Regionen mehrere GB. Mit wenigen Prozessen beginnen (z.B. 2) und die Speicherauslastung beobachten.

## Phase 3 — Additional Modules (optional)

Nach Bedarf, auf Basis der fertigen Bestandeskarte aus Phase 2:

- **Lokale Dichte** — Zonen unterschiedlicher Bestandesdichte innerhalb der Polygone abgrenzen (standardmässig bereits Teil von *Generate BK*; einzeln ausführen, um andere Schwellenwerte zu verwenden)
- **Entwicklungsstufe (ddom/SD)** und **Vorratsschätzung (V)** — abgeleitete Attribute schätzen
- **OS Change** — Veränderung zwischen zwei TBk-Kartenständen berechnen
- **WIS.2-Export/-Import** — Schnittstelle zu WIS.2 Web/Desktop

Details zu allen Werkzeugen: siehe [Tools → f Additional Modules](tools.md#f-additional-modules).
