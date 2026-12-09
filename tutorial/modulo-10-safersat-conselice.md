---
description: >-
  Usare SaferSat sul progetto Conselice per mappare l'alluvione di maggio 2023
  dalle immagini radar Sentinel-1 del 22 e 23 maggio.
---

# Modulo 10 – Mappare un'alluvione dal satellite con SaferSat

**Obiettivo:** ricavare dalle immagini radar **Sentinel-1** le aree allagate osservate durante un evento reale, stimarne il tirante e confrontare due date successive.

**Durata:** circa 20 minuti, di cui circa 4 per il calcolo.

**Caso di studio:** Conselice (RA) è stato uno dei centri più colpiti dall'alluvione in Emilia-Romagna di maggio 2023: l'abitato e le campagne a nord sono rimasti sott'acqua per giorni. Usiamo **SaferSat** sul progetto `Conselice` per estrarre le aree allagate dalle due immagini acquisite il **22 e il 23 maggio 2023** e vedere come l'acqua cambia in circa 36 ore.

|                               | Valore                                                                     |
| ----------------------------- | -------------------------------------------------------------------------- |
| Progetto                      | `Conselice`                                                                |
| Data dell'evento (Event date) | 22 maggio 2023                                                             |
| Finestra di ricerca           | 1 giorno (fino al 23 maggio 2023)                                          |
| Immagini trovate              | Sentinel-1 del **22 maggio 2023** (05:19) e del **23 maggio 2023** (17:07) |
| Job                           | `SAT192428`                                                                |
| Tempo di calcolo              | circa 4 minuti (3'53")                                                     |

{% hint style="info" %}
A differenza dei moduli precedenti, qui non simuliamo un allagamento: lo **osserviamo**. SaferSat non richiede né volumi né parametri idraulici, solo una data e una finestra temporale. I tempi di calcolo sono quelli misurati nell'ambiente di test e possono variare con il carico della piattaforma.
{% endhint %}

## 10.1 Apri il progetto

Se non hai ancora un progetto su Conselice, crealo come descritto nel [Modulo 2](modulo-2-area-di-studio-e-digital-twin.md), con un'area che comprenda l'abitato e le campagne a nord fino al Reno.

Da **My Projects** apri il progetto **Conselice**. Il progetto contiene il DTM `LIDAR_RER` (gruppo **Digital Twin**) sopra la mappa OpenStreetMap.

<figure><img src="../.gitbook/assets/conselice-c01-progetto-conselice.jpg" alt="Il progetto Conselice con il DTM LIDAR_RER"><figcaption><p>Il progetto Conselice con il DTM LIDAR_RER</p></figcaption></figure>

Per leggere meglio i risultati, spegni il layer `LIDAR_RER` (togli la spunta nel pannello **Layers**). Rimane la mappa di base: l'abitato di Conselice al centro, il Santerno a est e il Reno a nord.

<figure><img src="../.gitbook/assets/conselice-c02-area-conselice.jpg" alt="L&#x27;area del progetto con il DTM spento"><figcaption><p>L'area del progetto con il DTM spento</p></figcaption></figure>

## 10.2 Imposta SaferSat

### Apri la finestra SaferSat

Fai clic sull'**icona del satellite** nella barra superiore, a sinistra del campo di ricerca. Si apre la finestra **SaferSat** con due parametri:

* **Event date**: la data da cui iniziare a cercare immagini.
* **Time window**: quanti giorni dopo la data dell'evento cercare (da 1 a 14). Il testo sopra il cursore mostra la data finale, ad esempio _(until 2023-05-23)_.

<figure><img src="../.gitbook/assets/conselice-c03-dialog-safersat.jpg" alt="La finestra SaferSat con i valori predefiniti"><figcaption><p>La finestra SaferSat con i valori predefiniti</p></figcaption></figure>

### Scegli la data dell'evento

Il modo più rapido è scrivere la data nel campo **Event date**: seleziona il testo e scrivi `2023-05-22`.

Poi apri il calendario (icona a destra del campo) per controllare le acquisizioni disponibili. **I giorni cerchiati hanno un'immagine Sentinel-1 sull'area.** A maggio 2023 su Conselice sono cerchiati il **10**, l'**11**, il **22** e il **23**. Il 22 e il 23 sono le prime acquisizioni dopo l'inizio dell'alluvione (16–17 maggio). Fai clic su **22** per chiudere il calendario.

<figure><img src="../.gitbook/assets/conselice-c04-calendario-maggio-2023.jpg" alt="Il calendario di maggio 2023"><figcaption><p>Il calendario di maggio 2023: giorni con immagine Sentinel-1 cerchiati (10, 11, 22, 23)</p></figcaption></figure>

{% hint style="success" %}
Controllare il calendario prima di lanciare il job evita ricerche a vuoto. In un altro test, con data 16 maggio e finestra di 4 giorni, SaferSat non aveva trovato immagini: la prima acquisizione disponibile era il 22.
{% endhint %}

### Imposta la finestra temporale

Le due acquisizioni sono in giorni consecutivi, quindi basta una finestra di **1 giorno**. Fai clic sulla prima tacca a sinistra del cursore **Time window**. Il testo diventa _Time window of: 1 day (until 2023-05-23)_.

<figure><img src="../.gitbook/assets/conselice-c05-finestra-1-giorno.jpg" alt="Event date 2023-05-22, finestra di 1 giorno"><figcaption><p>Event date 2023-05-22, finestra di 1 giorno fino al 23 maggio</p></figcaption></figure>

{% hint style="warning" %}
Usa un clic sul cursore per scegliere i giorni: le frecce della tastiera non sempre spostano il cursore in modo affidabile.
{% endhint %}

## 10.3 Lancia e segui il job

Fai clic su **CONFIRM**. In basso a sinistra compare il messaggio _Simulation started for scenario: SAT192428_.

<figure><img src="../.gitbook/assets/conselice-c06-job-avviato.jpg" alt="Il messaggio di avvio del job"><figcaption><p>Il messaggio di avvio del job SAT192428</p></figcaption></figure>

Apri **Control Panel** nel pannello **Tools** ed espandi il gruppo **safersat**: il job `SAT192428` è in esecuzione e la colonna **Duration** mostra il tempo trascorso.

<figure><img src="../.gitbook/assets/conselice-c07-job-in-corso.jpg" alt="Il job in esecuzione nel Control Panel"><figcaption><p>Il job SAT192428 in esecuzione nel Control Panel</p></figcaption></figure>

Dopo circa 4 minuti l'icona diventa verde e compare il messaggio _Job SAT192428 completed successfully_. Nel pannello **Layers** appare un nuovo gruppo **Satellite** con l'etichetta _NEW_.

<figure><img src="../.gitbook/assets/conselice-c08-job-completato.jpg" alt="Job completato e nuovo gruppo Satellite"><figcaption><p>Job completato (3'53") e nuovo gruppo Satellite</p></figcaption></figure>

{% hint style="info" %}
Se lo stato del job resta fermo per molto tempo, torna a **My Projects** e riapri il progetto: lo stato si aggiorna.
{% endhint %}

## 10.4 Leggi i risultati

### I layer prodotti

Espandi **Satellite → SAT192428**. SaferSat produce cinque layer, uno per tipo e per data di acquisizione (il suffisso è data e ora UTC dell'immagine):

| Layer                                                  | Contenuto                                                        |
| ------------------------------------------------------ | ---------------------------------------------------------------- |
| `SaferSat_Observed_Flood_2023-05-22_051958_sat`        | Aree allagate osservate il 22 maggio alle 05:19 (poligoni rossi) |
| `SaferSat_Observed_Flood_2023-05-23_170707_sat`        | Aree allagate osservate il 23 maggio alle 17:07 (poligoni rossi) |
| `SaferSat_Max_Flood_Extent`                            | Unione delle due date: massima estensione osservata              |
| `SaferSat_Estimated_Flood_Depth_2023-05-22_051958_sat` | Tirante stimato il 22 maggio (raster, legenda 0–3 m)             |
| `SaferSat_Estimated_Flood_Depth_2023-05-23_170707_sat` | Tirante stimato il 23 maggio (raster, legenda 0–3 m)             |

<figure><img src="../.gitbook/assets/conselice-c09-layer-output.jpg" alt="I cinque layer del job nel gruppo Satellite"><figcaption><p>I cinque layer del job SAT192428 nel gruppo Satellite</p></figcaption></figure>

### Massima estensione

Accendi `SaferSat_Max_Flood_Extent`. L'allagamento copre gran parte dell'abitato a nord del centro, la zona tra la ferrovia e la SP610 e una fascia di campi a ovest. Più a nord, oltre il canale che attraversa l'area in diagonale, si vedono aree allagate anche verso le Valli di Argenta.

<figure><img src="../.gitbook/assets/conselice-c10-max-flood-extent.jpg" alt="Massima estensione allagata osservata"><figcaption><p>Massima estensione allagata osservata (22–23 maggio)</p></figcaption></figure>

### Confronto tra 22 e 23 maggio

Spegni la massima estensione e accendi una data alla volta.

Il **22 maggio alle 05:19** l'acqua copre in modo quasi continuo la zona nord dell'abitato, a cavallo della ferrovia.

<figure><img src="../.gitbook/assets/conselice-c11-observed-22-maggio.jpg" alt="Aree allagate osservate il 22 maggio 2023"><figcaption><p>Aree allagate osservate il 22 maggio 2023 alle 05:19</p></figcaption></figure>

Il **23 maggio alle 17:07** l'estensione è simile, ma la zona a ridosso della ferrovia a nord-est si è in parte liberata: tra i poligoni compaiono spazi asciutti. Le aree agricole a ovest restano invece allagate.

<figure><img src="../.gitbook/assets/conselice-c12-observed-23-maggio.jpg" alt="Aree allagate osservate il 23 maggio 2023"><figcaption><p>Aree allagate osservate il 23 maggio 2023 alle 17:07</p></figcaption></figure>

### Tirante stimato

Accendi `SaferSat_Estimated_Flood_Depth_2023-05-22_051958_sat` ed espandi la freccia accanto al nome per vedere la legenda (0–3 m, dal blu all'azzurro). Le tonalità più chiare, quindi i tiranti più alti, sono nella parte nord dell'abitato.

<figure><img src="../.gitbook/assets/conselice-c13-depth-22-maggio.jpg" alt="Tirante stimato il 22 maggio 2023"><figcaption><p>Tirante stimato il 22 maggio 2023</p></figcaption></figure>

Attiva lo strumento **Identify** (icona _i_ nella barra superiore) e fai clic sulla mappa per leggere il valore nel pannello a sinistra:

* nella zona nord dell'abitato, dove la legenda è più chiara: **2,05 m**;
* nei campi a ovest dell'abitato: **0,10 m**.

<figure><img src="../.gitbook/assets/conselice-c14-identify-2-05m.jpg" alt="Identify sul tirante del 22 maggio: 2,05 m"><figcaption><p>Identify sul tirante del 22 maggio: 2,05 m nella zona nord dell'abitato</p></figcaption></figure>

<figure><img src="../.gitbook/assets/conselice-c15-identify-0-10m.jpg" alt="Identify sul tirante del 22 maggio: 0,10 m"><figcaption><p>Identify sul tirante del 22 maggio: 0,10 m nei campi a ovest</p></figcaption></figure>

Ora spegni il tirante del 22 e accendi quello del **23 maggio**. Con Identify, fai clic **nello stesso punto** della zona nord: il valore è **0,81 m**. In circa 36 ore il tirante stimato in quel punto è sceso di oltre un metro.

<figure><img src="../.gitbook/assets/conselice-c16-identify-23-maggio-0-81m.jpg" alt="Identify sul tirante del 23 maggio: 0,81 m"><figcaption><p>Identify sul tirante del 23 maggio: 0,81 m nello stesso punto</p></figcaption></figure>

| Punto                  | 22 maggio, 05:19 | 23 maggio, 17:07 |
| ---------------------- | ---------------- | ---------------- |
| Zona nord dell'abitato | 2,05 m           | 0,81 m           |
| Campi a ovest          | 0,10 m           | —                |

{% hint style="warning" %}
Il tirante è una **stima**: SaferSat la ricava combinando il contorno dell'area allagata vista dal radar con il DTM. Usala per capire l'ordine di grandezza e le differenze tra zone e date, non come misura puntuale. Il radar può anche non rilevare l'acqua tra edifici molto fitti.
{% endhint %}

## 10.5 Salva il progetto

Fai clic sull'icona del **dischetto** accanto al nome del progetto. Compare il messaggio _Conselice project saved successfully_. I layer SaferSat restano nel progetto e puoi riaprirli in seguito.

## 10.6 Cosa abbiamo imparato

* SaferSat cerca le acquisizioni **Sentinel-1** tra la data dell'evento e la fine della finestra temporale; il calendario mostra in anticipo i giorni disponibili.
* Per ogni acquisizione produce l'**area allagata osservata** e il **tirante stimato**, più la **massima estensione** su tutte le date.
* Confrontando due date si vede l'evoluzione dell'evento: a Conselice, tra il 22 e il 23 maggio, la zona nord dell'abitato inizia a svuotarsi mentre i campi a ovest restano allagati.

{% hint style="info" %}
**Per approfondire:**

* usa la massima estensione osservata come riferimento per **calibrare** una simulazione UNTRIM o SWClone dello stesso evento (moduli [3](modulo-3-rotta-arginale-untrim.md) e [9](modulo-9-rotta-arginale-faenza-swclone.md));
* allarga la finestra temporale per includere le acquisizioni successive e seguire il ritiro dell'acqua;
* ripeti l'analisi su un altro comune colpito a maggio 2023.
{% endhint %}

## Controlla il risultato

* [ ] Hai controllato nel calendario i giorni con un'immagine Sentinel-1 prima di lanciare il job.
* [ ] Il job SaferSat è completato e il gruppo **Satellite** contiene cinque layer.
* [ ] Sai distinguere aree osservate, massima estensione e tirante stimato.
* [ ] Sai leggere il tirante con Identify e confrontarlo tra le due date.
* [ ] Sai spiegare perché il tirante di SaferSat è una stima e non una misura.

**Torna al:** [Percorso del tutorial](percorso-del-tutorial.md)
