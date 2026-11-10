# Descrizione passo dopo passo del funzionamento di TBk a grandi linee

### Situazione iniziale

| La formazione dei popolamenti avviene attraverso l’interconnessione di alberi dominanti con altezze più o meno simili. <br>In TBk gli alberi dominanti sono rappresentati da celle raster (pixel) di 1 ara (10×10 m) ricavate da un modello di altezza della vegetazione. Il valore di queste celle corrisponde al valore massimo di altezza presente sulla loro superficie; in parole povere, all’altezza dell’albero più alto presente in quell’area. | ![](../assets/img/abgrenzung-funktionsweise/img-1.png) 1 pixel = 1 ara (10×10 m), rappresentato dall’altezza massima degli alberi (vedi freccia blu). |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |

### Punto di cristallizzazione e inizio della formazione di un popolamento.

| TBk cerca innanzitutto il pixel con l’altezza massima degli alberi (valore massimo) in un determinato perimetro.<br>Successivamente, il programma verifica nell’area circostante a tale pixel se vi siano un numero sufficiente di pixel con valori simili o compresi in un determinato intervallo di tolleranza predefinito. <br>Se questa condizione è soddisfatta, tale pixel viene considerato come punto di cristallizzazione per la formazione di un nuovo popolamento. Esso è rappresentato nella figura a destra con il simbolo "+". | ![](../assets/img/abgrenzung-funktionsweise/img-2.png) |
| -------------------------------------------------------------------------------- | ------------------------------------------------------ |

### Formazione e delimitazione di un popolamento

| Successivamente, TBk verifica per tutti i pixel con valori simili se essi stessi possano fungere da punti di continuazione per lo stesso popolamento, ovvero se nelle loro vicinanze vi siano sufficienti pixel con valori simili.<br>Il processo viene ripetuto finché non ci sono più punti di continuazione. A questo punto la formazione del popolamento è completata e il limite dei popolamenti è definito, a condizione che la superficie sia maggiore della superficie minima definita, che normalmente è pari a 0,1 ha. | ![](../assets/img/abgrenzung-funktionsweise/img-3.png) |
| -------------------------------------------------------------------------------- | ------------------------------------------------------ |

Questa procedura è simile alla delimitazione manuale sul campo (vedi sezione «Delimitazione dei popolamenti nel bosco»), in modo che la carta dei popolamenti così generata possa essere interpretata con relativa facilità nel bosco.

![Abbildung](../assets/img/abgrenzung-funktionsweise/img-4.png)

### Creazione progressiva di popolamenti in un determinato comparto forestale

| Dopo che un popolamento è stato creato e delimitato, TBk cerca il pixel con il valore più alto all’interno del comparto forestale che non appartenga già a un popolamento creato, e così via... | ![](../assets/img/abgrenzung-funktionsweise/img-5.png) |
| -------------------------------------------------------------------------------- | ------------------------------------------------------ |

### Aree residue (cfr. cap. 3.1)

Al termine del processo, è possibile che vi siano aree dalle quali non è stato possibile costituire un popolamento. Ciò si verifica, ad esempio, in alcune aree colpite dalla tempesta Lothar, costituite da alcuni faggi di dimensioni diverse che in passato erano sotto la copertura delle chiome e sulle quali si è instaurata una rinnovazione parziale. In questo caso non vi sono alberi dominanti in numero sufficiente e di dimensioni più o meno simili per poter costituire un popolamento. Queste aree sono contrassegnate con un asterisco "*" nella descrizione di base della carta dei popolamenti TBk.

### Descrizione dei popolamenti

L’altezza dominante (hdom) è determinata calcolando la media delle celle della griglia 10×10 m caratterizzate dai valori di altezza massimi e corrispondenti a punti di cristallizzazione, punti di continuazione e celle della griglia con valori più o meno simili. Nelle aree rimanenti, l’altezza che supera l’80% delle altre altezze (80° percentile) viene utilizzata come stima dell’altezza dominante.

Il grado di copertura è calcolato sulla base delle celle della griglia del modello di altezza della vegetazione con una risoluzione di 1,5 × 1,5 m. L’altezza massima per cella viene utilizzata per determinarne l’appartenenza allo strato superiore, se la sua altezza è superiore a 2/3 dell’altezza dominante, allo strato intermedio, se la sua altezza è compresa tra 1/3 e 2/3 di hdom, e allo strato inferiore, se la sua altezza è inferiore a 1/3 di hdom. La somma delle aree delle celle per ogni strato, divisa per l’area del popolamento, fornisce il grado di copertura di ciascuno strato. Il grado di copertura dello strato superiore viene determinato a partire da 1/3 di hdom per i popolamenti più giovani con un’altezza dominante inferiore a 14 m.

Le fasi preparatorie per il passaggio a fustaie irregolari vengono determinate secondo la seguente tabella:

| Piano altitudinale                                       | Conifere e hdom max per fase | Conifere e hdom max per fase | Conifere e hdom max per fase | Latifoglie e hdom max per fase | Latifoglie e hdom max per fase | Latifoglie e hdom max per fase |
| -------------------------------------------------------- | ---------------------------- | ---------------------------- | ---------------------------- | ------------------------------ | ------------------------------ | ------------------------------ |
|                                                          | Fase -3                      | Fase -2                      | Fase -1                      | Fase -3                        | Fase -2                        | Fase -1                        |
| Collinare (KL), submontano (SM) e montano inferiore (UM) | 10                           | 18                           | 26                           | 9                              | 16                             | 23                             |
| Montano superiore (OM)                                   | 9                            | 16                           | 23                           | 7                              | 13                             | 19                             |
| Altimontano (HM)                                         | 7                            | 13                           | 19                           | 6                              | 11                             | 16                             |
| Subalpino (SA)                                           | 6                            | 11                           | 16                           | 5                              | 9                              | 13                             |

Le fasi di conversione nelle fustaie irregolari vengono determinate secondo lo schema seguente per i popolamenti la cui altezza dominante è superiore all’altezza dominante massima della fase corrispondente -1.

![Abbildung](../assets/img/abgrenzung-funktionsweise/img-6.png)

I limiti inferiori e superiori del grado di copertura degli strati intermedio e inferiore tengono conto del fatto che gli alberi e la rinnovazione che in questi strati si trovano al di sotto della copertura delle chiome non vengono considerati nel calcolo del grado di copertura.
