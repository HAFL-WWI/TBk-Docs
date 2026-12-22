# Installazione

## Requisiti

- **QGIS ≥ 3.16**, raccomandata: la versione LTR attuale, almeno **3.44.15** (con versioni 3.44 precedenti si sono verificati arresti anomali in Windows durante l'elaborazione per regioni)
- **GRASS** e il **provider GRASS** devono essere installati e attivati in QGIS (Estensioni → Gestisci e installa estensioni…). In **macOS** GRASS può mancare nell'installazione di QGIS e va allora installato separatamente. Se GRASS manca, *Generate BK* si interrompe subito all'inizio con un messaggio.

!!! warning "Lavorare in locale invece che su un'unità di rete/cloud"
    I dati di input e output dovrebbero trovarsi **in locale**, non su un'unità di rete o uno spazio cloud (OneDrive, ecc.). Con cartelle sincronizzate può succedere che i file di output (temporanei) non possano essere scritti o letti, causando errori difficili da interpretare.

## Due versioni

| Versione | Descrizione |
| --- | --- |
| **TBk Plugin** (attuale) | Versione più recente (0.5.0), aggiornata continuamente. Contiene tutte le funzionalità, incluso il calcolo per regioni. [Download GitHub ↗](https://github.com/HAFL-WWI/TBk/releases/latest) (`tbk_qgis_v….zip` sotto "Assets") oppure [Download Nextcloud ↗](https://nextcloud.bfh.science/index.php/s/Fmmr55zssrLAnfH) |
| **TBk Core** (stabile) | Versione consolidata con tutte le funzionalità fino a ottobre 2025, testata con QGIS 3.16–3.44. **Non più sviluppata** e **priva** del calcolo per regioni. Può essere installata **in parallelo** alla versione attuale. [Download ↗](https://nextcloud.bfh.science/index.php/s/RfsR8DRjsnCt2iC) |

## Installazione come file ZIP

Il plugin si installa come file ZIP:

1. In QGIS: **Estensioni → Gestisci e installa estensioni…**
2. Scheda **Installa da ZIP**
3. Selezionare il file `.zip` scaricato e installarlo

Dopo l'installazione, gli strumenti TBk compaiono nella **cassetta degli strumenti di elaborazione** (Processing Toolbox) sotto il provider **TBk** (con indicazione della versione, ad es. `TBk [v0.5.0]`), organizzati nei gruppi a–f (vedi [Strumenti](tools.md)).

Poiché TBk Plugin e TBk Core possono essere installati in parallelo, entrambi i provider possono comparire contemporaneamente nella cassetta degli strumenti — distinguibili dal nome del gruppo/provider.
