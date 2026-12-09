---
description: >-
  Il percorso pratico per imparare a simulare un allagamento con SaferPlaces,
  passo per passo.
---

# Percorso del tutorial: simulare un allagamento

Dopo l'introduzione e il Modulo 1 (account, interfaccia, primo progetto), questi moduli ti accompagnano in un esercizio completo: dalla creazione dell'area di studio fino alla lettura dei risultati di una simulazione di allagamento.

Usiamo due eventi reali del 2024 in Emilia-Romagna: la rotta del **Crostolo** (ottobre 2024) come esempio guidato e la rotta della **Traversara** sul Lamone (settembre 2024) come esercizio da svolgere da soli.

<figure><img src="../.gitbook/assets/infografica-01-percorso.png" alt="Il percorso del tutorial in 4 passi"><figcaption><p>Il percorso del tutorial in 4 passi</p></figcaption></figure>

| Modulo                                                                                                  | Cosa impari                                                                                                                                                                          | Durata indicativa |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------- |
| [Modulo 2 – Area di studio e Digital Twin](modulo-2-area-di-studio-e-digital-twin.md)                   | Creare il progetto, scegliere un dominio adatto al 2D, verificare il numero di celle                                                                                                 | 20 min            |
| [Modulo 3 – Simulare una rotta arginale con UNTRIM](modulo-3-rotta-arginale-untrim.md)                  | Stimare il volume di breccia, posizionare il punto di rilascio, impostare e lanciare UNTRIM                                                                                          | 40 min            |
| [Modulo 4 – Simulazioni rapide con SaferRain](modulo-4-saferrain-fill-and-spill.md)                     | Usare il metodo Fill & Spill per una rotta e per una pioggia, e lo strumento Bluespots                                                                                               | 30 min            |
| [Modulo 5 – Leggere i risultati ed esercizio Traversara](modulo-5-risultati-ed-esercizio-traversara.md) | Animazione, mappe dei massimi, Section, Identify, export e stima del danno; esercizio finale e soluzione dei problemi                                                                | 45 min            |
| [Modulo 6 – Simulazioni avanzate: UNTRIM e swclone](modulo-6-untrim-e-swclone.md)                       | Rifare la rotta della Traversara con swclone a celle da 10 m, da riga di comando, app locale o API                                                                                   | 60 min            |
| [Modulo 7 – Allagamento costiero con Safer\_COAST](modulo-7-allagamento-costiero-safer-coast.md)        | Simulare una mareggiata sul litorale ravennate, confrontare gli scenari PGRA, attenuare l'ingressione e valutare una duna                                                            | 40 min            |
| [Modulo 8 – Mareggiata a Rimini con SWClone](modulo-8-mareggiata-rimini-swclone.md)                     | Simulare con SWClone un mare che sale fino a 2 m in 6 ore sul lungomare di Rimini e valutare barriere da 3 m su lungomare e porto canale                                             | 40 min            |
| [Modulo 9 – Rotta arginale a Faenza con SWClone](modulo-9-rotta-arginale-faenza-swclone.md)             | Simulare con SWClone una rotta del Lamone alla confluenza con il Marzeno: idrogramma di rilascio su 4 ore, punto fuori dall'alveo, allagamento del quartiere di via Renaccio         | 30 min            |
| [Modulo 10 – Mappare un'alluvione dal satellite con SaferSat](modulo-10-safersat-conselice.md)          | Ricavare da Sentinel-1 le aree allagate e il tirante stimato a Conselice (maggio 2023) e confrontare le acquisizioni del 22 e 23 maggio                                              | 20 min            |
| [Modulo 11 – Rotta arginale con vasca di laminazione nel DTM](modulo-11-rotta-vasca-conselice.md)       | Scavare nel DTM una vasca da 2 milioni di m³ con lo strumento Holes, simulare con SWClone una rotta di 4 milioni di m³ a nord di Conselice e stimare quanta acqua la vasca trattiene | 30 min            |
| [Modulo 12 – Pioggia intensa a Modena con SWClone](modulo-12-pluviale-modena-swclone.md)                | Simulare con SWClone un temporale di 40 mm/h per 2 ore su Modena con l'infiltrazione GreenAmpt e leggere il tirante nel tempo, la mappa dei massimi e il valore in un punto          | 40 min            |
| [Modulo 13 – Pioggia intensa a Rimini e vasca di accumulo](modulo-13-pluviale-rimini-vasca.md)          | Simulare con UNTRIM 80 mm di pioggia su Rimini, aggiungere una vasca di accumulo nel quartiere più allagato e misurarne l'effetto con il Volume Chart                                | 40 min            |
| [Modulo 14 – Infiltrazione a Rimini](modulo-14-pluviale-rimini-infiltrazione.md)                        | Duplicare e modificare il layer di infiltrazione per rendere più permeabile un quartiere e confrontare i volumi d'acqua con il Volume Chart                                          | 45 min            |

## Prima di iniziare

* Un account SaferPlaces attivo (vedi [Registrazione e Attivazione Utente](https://manual.saferplaces.co/creazione-utente-e-login/registrazione-e-attivazione-utente)).
* Per gli esempi di questo tutorial: accesso all'istanza regionale [saferplaces.regione-emilia.romagna.it](https://saferplaces.regione-emilia.romagna.it/), che scarica in automatico DTM, edifici e argini della Regione. Con l'istanza generale la procedura è la stessa, ma i layer del Digital Twin vanno caricati come descritto in [Creazione Digital Twin](https://manual.saferplaces.co/gemello-digitale-e-attivazione-nuovo-servizio/creazione-digital-twin-e-attivazione-del-servizio-nellarea-di-interesse).
* Il foglio di calcolo `rotturaargini.xlsx` (stima del volume di breccia) e i video di ciascun passo, disponibili nella cartella dei materiali del tutorial.

{% hint style="info" %}
I valori numerici usati negli esempi (dimensione delle celle, passo temporale, durata del rilascio) sono scelti per far girare le simulazioni in pochi minuti durante un corso. Non sono i valori da usare per uno studio idraulico di dettaglio: in ogni modulo trovi indicato come cambiarli.
{% endhint %}

## Le cinque regole da ricordare

1. Dominio piccolo e a valle del punto di rilascio, sotto le **20.000 celle**.
2. Volume di breccia dalla Direttiva: `q_max` da P, L<sub>b</sub> e Q<sub>max</sub>, poi moltiplicato per la durata del rilascio.
3. Punto di breccia **sul lato campagna**, lontano dal corpo arginale.
4. Celle grandi solo per test rapidi: gli argini richiedono griglie fini su domini piccoli.
5. **SaferRain** per lo screening, **UNTRIM** per la dinamica dell'allagamento.
