# Workflow

## Sequenza di base

Un'esecuzione completa di TBk è composta da due fasi:

```mermaid
flowchart LR
    A["b Preprocessing<br/>TBk prepare VHM (and MG)"] --> B["a Main Workflows<br/>Generate BK"]
    B --> C["f Additional Modules<br/>(opzionale, se necessario)"]
```

1. **Preprocessing** (gruppo b) — portare una volta i dati grezzi (VHM, eventualmente grado di mescolanza) nella forma richiesta da TBk.
2. **Generate BK** (gruppo a) — il vero e proprio workflow principale, genera la carta dei popolamenti.
3. **Additional Modules** (gruppo f, opzionale) — analisi aggiuntive sulla base della carta dei popolamenti completata.

## Fase 1 — Preprocessing

Strumento: **TBk prepare VHM (and MG)** ([dettagli](tools.md#b-preprocessing))

Dati di input (vedi anche [Dati](datensaetze.md)):

- Modello di altezza della vegetazione (VHM), risoluzione ≤ 1.5 m
- Raster del grado di mescolanza (MG, opzionale): proporzione di conifere in %
- Perimetro (maschera) per il ritaglio

!!! warning "Attenzione: scala del grado di mescolanza (MG)"
    Lo strumento di preprocessing si aspetta per default il grado di mescolanza con valori **0–10'000** (default del grado di mescolanza LFI), dove 10'000 corrisponde a una proporzione di conifere del 100.00%. Questo è controllato dal parametro avanzato **"Rescale Forest mixture degree values"** (default: `100`).

    - Se il raster di input contiene già valori **0–100**: impostare il fattore da `100` a `1` (nessuna riscalatura).
    - Se il raster di input mostra invece la proporzione di **latifoglie** (100 = 100% latifoglie / 0% conifere) anziché la proporzione di conifere: invertire prima il raster con `100 − valore del raster`, prima di usarlo come input.

Genera i quattro raster di input per il workflow principale: `VHM_10m.tif`, `VHM_150cm.tif`, `MG_10m.tif`, `MG_10m_binary.tif` (i due file MG solo se è stato indicato un raster del grado di mescolanza).

Se lo strumento viene eseguito più volte, tenta di eliminare automaticamente i file di output già esistenti (la sovrascrittura non è possibile) — questo non funziona in modo affidabile se un file è ancora aperto altrove. In caso di dubbio, eliminarlo manualmente in anticipo oppure scegliere un'altra posizione/nome di output.

### Novità dopo la versione 0.5.0

!!! info "Non ancora nella release 0.5.0"
    I punti seguenti sono realizzati nel branch `dev/main` e saranno inclusi nella prossima release.

- **Stesso sistema di coordinate necessario**: VHM, grado di mescolanza e maschera devono avere lo stesso sistema di coordinate, altrimenti lo strumento si interrompe con un messaggio.
- **Raster virtuali**: VHM e grado di mescolanza possono essere forniti anche come `.vrt`, ad es. per dati suddivisi in tasselli.
- **Maschera**: funzionano come maschera anche "Solo elementi selezionati", i layer filtrati e i layer temporanei.
- **File aperti**: se un file di output esistente è ancora aperto in QGIS o in un altro programma, compare un messaggio chiaro.
- **Annulla** ferma lo strumento dopo il passaggio in corso. I file nella cartella di output sono allora incompleti.

Nuovi parametri avanzati:

- **Clip VHM by extent of mask** (default: attivo) — ritaglia dapprima il VHM sull'estensione della maschera. Fa risparmiare molto tempo se il VHM è nettamente più esteso della maschera. Se le estensioni sono simili, disattivarlo può essere più rapido.
- **Subfolder for the outputs** (default: vuoto) — salva gli output in una sottocartella della cartella di output, ad es. `base_data_preprocessed`.
- **Replacement of VHM NoData with 0** (default: disattivo) — sostituisce i NoData del VHM con 0; se il VHM è mascherato, solo all'interno della maschera.
- **Value for replacement of forest mixture degree NoData** (default: vuoto) — proporzione di conifere in % (0–100) usata al posto dei NoData nel grado di mescolanza.

!!! warning "NoData nel grado di mescolanza"
    Senza valore sostitutivo, la riscalatura (fattore diverso da `1`, quindi anche con il default `100`) trasforma i pixel NoData in 0, cioè 100% latifoglie. Con il fattore `1` restano NoData.

Per i propri script: il fattore di scala si chiama ora `mg_rescale_factor` (nella 0.5.0, per errore, `100`).

## Fase 2 — Generate BK

Strumento: **Generate BK** ([dettagli](tools.md#a-main-workflows)) concatena automaticamente i seguenti passaggi:

1. **Delineate Stand** (c) — classificazione pixel per pixel → confini di popolamento grezzi, poligonizzati
2. **Simplify and Clean** (c) — eliminare i piccoli popolamenti, semplificare la geometria
3. **Clip to Perimeter and Eliminate Gaps** (d) — ritagliare sul perimetro del progetto, chiudere le lacune
4. **Merge Similar Neighbours** (d) — unire i popolamenti adiacenti con altezza dominante (hdom) simile
5. **Calculate Crown Coverage** (e) — grado di copertura (DG) per popolamento a partire dal VHM a 150cm
6. **Add Coniferous Proportion** (e) — proporzione di conifere (NH, %) a partire dal raster del grado di mescolanza
7. **Hdom diff** (g, interno) — raster della differenza tra hdom e VHM (`bk_process/diff_hdom_vhm.tif`)
8. **Append Stand Attributes** (e) — join spaziale: zona di vegetazione, stazione forestale; poi pulizia dei campi → `TBk_Bestandeskarte.gpkg`
9. **Create TBk Project** (g, interno) — genera `TBk_Project.qgz` per la visualizzazione
10. **Local Density** (f) — zone di diversa densità locale → `local_densities/`

Input: i raster della fase 1 (MG opzionale) più il perimetro del progetto. È necessario indicare una cartella di output (vedi [Utilizzo](anwendung.md#posizione-delloutput)).

Opzioni importanti nella finestra di dialogo:

- **Region field in the perimeter layer** (opzionale) — elaborazione per regioni, vedi [sotto](#elaborazione-per-regioni)
- **Calculate local densities** (default: attivo) — esegue in aggiunta l'analisi della densità locale (può richiedere molto più tempo a seconda delle dimensioni del perimetro, disattivare se non serve)

Tra i parametri avanzati:

- **Create subfolder with timestamp** (default: attivo) — crea una sottocartella `{YYYYMMDD-HHMM}`
- **Calculate hdom/VHM difference raster** (default: attivo) — passaggio 7
- **Additional smoothing of stand boundaries** (default: disattivo) — smussa i confini dei popolamenti in aggiunta alla semplificazione

Le esecuzioni interrotte possono essere [riprese](anwendung.md#riprendere-unesecuzione-interrotta).

### Senza grado di mescolanza (MG)

I due raster MG sono opzionali. Senza di essi la proporzione di conifere (NH) resta vuota (NULL) e nelle etichette compare `-`. La fase di conversione a bosco permanente (`PH_STRUCTURE`) viene comunque calcolata, ma con i valori soglia per le **latifoglie**. Nei boschi ricchi di conifere va quindi interpretata con cautela. In questo caso TBk scrive un avviso nel log.

### Elaborazione per regioni

Se in **Region field in the perimeter layer** si sceglie un campo attributo del perimetro, *Generate BK* elabora singolarmente ogni regione (ogni valore univoco del campo) e unisce poi i risultati in un'unica carta dei popolamenti. Se il campo resta vuoto, l'intero perimetro viene elaborato in una volta sola. In precedenza si trattava di uno strumento separato (*Generate BK Regionwise*).

**Casi d'uso**:

- **Allineare i confini dei popolamenti a regioni**, ad es. unità di accesso o confini di proprietà: i popolamenti vengono delimitati in modo indipendente in ogni regione, nessun confine di popolamento attraversa un confine di regione.
- **Aree estese**: serve meno memoria e le regioni possono essere calcolate in parallelo.

**Prerequisito**: il perimetro deve essere già suddiviso in queste regioni, con un campo attributo che assegna a ogni feature la propria regione. Le feature con lo stesso valore vengono raggruppate. TBk non suddivide da sé il perimetro secondo i confini di regione.

**Nel risultato** l'`ID` di ogni popolamento inizia con il nome della regione, che si trova anche nell'attributo `div_id`.

Parametri avanzati per le regioni:

- **Number of regions processed in parallel** (default: 1) — calcola più regioni contemporaneamente in processi in background. Se una regione fallisce, le altre proseguono; quelle fallite vengono elencate alla fine.
- **Treat small regions as a single stand** (default: disattivo) — le regioni sotto la soglia di superficie (default: 1000 m²) vengono riprese come un unico popolamento, senza delimitazione. È più rapido; hdom è allora una stima.

!!! warning "Memoria RAM con l'elaborazione parallela"
    Ogni processo ha bisogno della RAM della propria regione, diversi GB per regioni grandi. Iniziare con pochi processi (ad es. 2) e tenere d'occhio l'utilizzo della memoria.

## Fase 3 — Additional Modules (opzionale)

Se necessario, sulla base della carta dei popolamenti completata della fase 2:

- **Densità locale** — delimitare zone di diversa densità di popolamento all'interno dei poligoni (per default già parte di *Generate BK*; eseguire separatamente per usare altri valori soglia)
- **Stadio di sviluppo (ddom/SD)** e **stima del volume (V)** — stimare attributi derivati
- **OS Change** — calcolare la variazione tra due stati della carta TBk
- **Esportazione/importazione WIS.2** — interfaccia con WIS.2 Web/Desktop

Dettagli su tutti gli strumenti: vedi [Strumenti → f Additional Modules](tools.md#f-additional-modules).
