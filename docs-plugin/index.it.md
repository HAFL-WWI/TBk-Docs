# Plugin TBk — Documentazione tecnica

Benvenuti nella **documentazione tecnica** del plugin TBk (QGIS) — installazione, utilizzo, strumenti, workflow e i dataset utilizzati.

!!! info "Prototipo"
    Questo è il prototipo della documentazione tecnica, tenuta separata dalla [documentazione dei contenuti](https://HAFL-WWI.github.io/TBk-Docs/tbk/) (contenuti delle carte dei popolamenti, legende, interpretazione). Le due documentazioni vengono create in modo indipendente come siti/PDF separati.

    I contenuti qui riportati si riferiscono alla **versione 0.5.0** del plugin ([release ↗](https://github.com/HAFL-WWI/TBk/releases/tag/v0.5.0), branch `main` nel [repository del plugin TBk](https://github.com/HAFL-WWI/TBk)).

## Novità della versione 0.5.0

- **Un solo workflow principale**: *Generate BK* sostituisce anche *Generate BK Regionwise*. Le regioni sono ora un'opzione, vedi [Elaborazione per regioni](workflows.md#elaborazione-per-regioni).
- **Elaborazione parallela** di più regioni e **ripresa** delle esecuzioni interrotte, vedi [Utilizzo](anwendung.md#riprendere-unesecuzione-interrotta).
- Le **densità locali** vengono calcolate per default.
- **Grado di mescolanza opzionale**: *Generate BK* funziona anche senza raster MG, vedi [Workflow](workflows.md#senza-grado-di-mescolanza-mg).
- **Stili incorporati**: la carta dei popolamenti appare subito nella rappresentazione TBk, anche senza il progetto QGIS.
- **Nuovi strumenti**: fase di conversione a bosco permanente e hdom per popolamenti esistenti, vedi [Strumenti](tools.md#e-postprocessing-attributes).
- **Versione di TBk** indicata nella cassetta degli strumenti, nel log e nei metadati della carta dei popolamenti.

!!! warning "Da osservare nel passaggio da una versione precedente"
    - Nei propri script e modelli sostituire `TBk:Generate BK Regionwise` con `TBk:Generate BK` (campo della regione: parametro `fieldname_region`).
    - L'attributo con il nome della regione si chiama ora `div_id` (finora `ID_meta`).
    - Se le densità locali non servono, ora occorre disattivare **"Calculate local densities"** manualmente.

## Stato di sviluppo dopo la 0.5.0

Già nel branch `dev/main`, ma **non ancora nella release 0.5.0**:

- **Preprocessing** (*TBk prepare VHM (and MG)*): `.vrt` come input, ritaglio più rapido di VHM estesi, sostituzione dei NoData, sottocartella per l'output, controllo del sistema di coordinate. Vedi [Workflow](workflows.md#novita-dopo-la-versione-050).

## Struttura di questa documentazione

- **[Installazione](installation.md)** — requisiti, installazione del plugin in QGIS
- **[Utilizzo](anwendung.md)** — funzionamento di base del plugin
- **[Workflow](workflows.md)** — flussi di lavoro tipici, passo dopo passo
- **[Strumenti](tools.md)** — panoramica dei singoli strumenti/algoritmi
- **[Dati](datensaetze.md)** — dati di input richiesti/supportati

## Vedi anche

- [Documentazione dei contenuti ↗](https://HAFL-WWI.github.io/TBk-Docs/tbk/) — cosa mostrano le carte TBk dal punto di vista dei contenuti
- [Repository del plugin TBk ↗](https://github.com/HAFL-WWI/TBk)
