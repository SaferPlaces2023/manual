---
description: >-
  Simulare con SWClone una rotta arginale a nord di Conselice (4 milioni di m³
  in 4 ore) dopo aver scavato nel DTM una vasca di laminazione da circa 2
  milioni di m³.
---

# Modulo 11 – Rotta arginale con vasca di laminazione nel DTM

**Obiettivo:** modificare il DTM scavando una **vasca di laminazione** con lo strumento **Holes**, simulare con **SWClone** una rotta arginale a monte della vasca e leggere quanta acqua la vasca trattiene.

**Durata:** circa 30 minuti, di cui circa 7 per il calcolo.

**Caso di studio:** torniamo sul progetto `Conselice` del [Modulo 10](modulo-10-safersat-conselice.md). A nord dell'abitato un canale arginato attraversa i campi in diagonale. Simuliamo una rotta dell'argine destro con un rilascio di **4 milioni di m³ in 4 ore** da un punto **fuori dall'alveo**. Prima della simulazione scaviamo nei campi a valle una **vasca da circa 2 milioni di m³**, per vedere quanta acqua trattiene e come cambia l'allagamento. La simulazione dura **6 ore**.

|                          | Valore                                                                                      |
| ------------------------ | ------------------------------------------------------------------------------------------- |
| Progetto                 | `Conselice` (DTM `LIDAR_RER`)                                                               |
| Volume rilasciato        | 4.000.000 m³                                                                                |
| Durata del rilascio      | 4 ore, uniforme (1.000.000 m³/h, circa 278 m³/s)                                            |
| Modifica del DTM         | vasca `hole-1`: circa 720 × 720 m, profondità 3,9 m, capacità indicata \~2,02 milioni di m³ |
| Modello                  | SWClone, preset MEDIUM                                                                      |
| Durata della simulazione | 6 ore (Tmax 6 h, un fotogramma ogni 10 minuti)                                              |
| Job                      | `ROTTA_Conselice_vasca_2`                                                                   |
| Tempo di calcolo         | circa 6 minuti e mezzo                                                                      |

{% hint style="info" %}
Il punto di rotta, il volume e l'idrogramma si impostano come nel [Modulo 9](modulo-9-rotta-arginale-faenza-swclone.md). La novità di questo modulo è la **modifica del DTM** prima della simulazione. I tempi di calcolo sono quelli misurati nell'ambiente di test e possono variare con il carico della piattaforma.
{% endhint %}

## 11.1 Individua l'area

Apri il progetto **Conselice** e accendi il DTM `LIDAR_RER`. Spostati a nord dell'abitato, dove il canale arginato attraversa i campi in diagonale: nel DTM si riconosce come una fascia chiara (argini più alti) con il fondo blu al centro. I campi a sud del canale sono a circa **4 m s.l.m.** (valore letto con **Identify**).

<figure><img src="../.gitbook/assets/conselice-vasca-v01-area-dtm.jpg" alt="Il canale arginato e i campi a sud, visti sul DTM LIDAR_RER"><figcaption><p>Il canale arginato e i campi a sud, visti sul DTM LIDAR_RER</p></figcaption></figure>

Per dimensionare la vasca serve la scala della mappa. Usa il **Ruler** (icona del righello nella barra superiore): fai clic su un punto, poi doppio clic su un secondo punto. Nel nostro caso un tratto di circa 600 pixel sullo schermo corrisponde a **2.331 m**.

<figure><img src="../.gitbook/assets/conselice-vasca-v03-righello.jpg" alt="Misura con il Ruler per stimare la scala della mappa"><figcaption><p>Misura con il Ruler per stimare la scala della mappa</p></figcaption></figure>

## 11.2 Scava la vasca nel DTM

### Apri lo strumento Holes

Fai clic su **DTM editing tools** (icona della matita nella barra superiore). Il menu offre due strumenti:

* **Wall**: alza il DTM lungo una linea (muri, argini), come le barriere del [Modulo 8](modulo-8-mareggiata-rimini-swclone.md).
* **Holes**: abbassa il DTM dentro un poligono (scavi, vasche).

<figure><img src="../.gitbook/assets/conselice-vasca-v02-menu-dtm-editing.jpg" alt="Il menu DTM editing tools: Wall e Holes"><figcaption><p>Il menu DTM editing tools: Wall e Holes</p></figcaption></figure>

Scegli **Holes**. In basso compare la guida _Editing hole_; premi **Esc** per passare in modalità disegno (_Drawing hole_).

### Disegna il poligono

Fai clic sui vertici del poligono e fai doppio clic sull'ultimo per chiuderlo. Noi abbiamo disegnato un quadrato di circa **720 × 720 m**, ruotato come la maglia dei campi, a circa 350 m a sud del canale.

Appena chiuso, il poligono si chiama `hole-1` e mostra il volume stimato con la profondità predefinita di **10 m**: circa **5,19 milioni di m³**. L'area è quindi di circa 0,52 km².

<figure><img src="../.gitbook/assets/conselice-vasca-v04-hole-10m.jpg" alt="La vasca appena disegnata, con la profondità predefinita di 10 m"><figcaption><p>La vasca appena disegnata, con la profondità predefinita di 10 m</p></figcaption></figure>

### Imposta la profondità

Fai clic destro sulla vasca per aprire le opzioni. Nel campo **Depth \[m]** scrivi `3.9` e premi **Tab**. Lascia **Slope** a **90°** (pareti verticali), così il volume è semplicemente area × profondità.

<figure><img src="../.gitbook/assets/conselice-vasca-v05-opzioni-hole.jpg" alt="Le opzioni della vasca: profondità e pendenza delle pareti"><figcaption><p>Le opzioni della vasca: profondità e pendenza delle pareti</p></figcaption></figure>

L'etichetta diventa **hole-1 \~ 2,02 mln m³**: è la vasca da 2 milioni di m³ che cercavamo. Il messaggio _Features saved successfully_ conferma che la modifica è salvata nel layer **Mitigations → ground-modifications**.

<figure><img src="../.gitbook/assets/conselice-vasca-v06-vasca-2M.jpg" alt="La vasca con profondità 3,9 m: circa 2,02 milioni di m³"><figcaption><p>La vasca con profondità 3,9 m: circa 2,02 milioni di m³</p></figcaption></figure>

{% hint style="info" %}
Per ottenere un volume diverso, dividi il volume voluto per l'area. Qui: 2.000.000 m³ / 519.000 m² ≈ 3,9 m. Vedi però la nota sul volume effettivo nel paragrafo 11.6.
{% endhint %}

## 11.3 Posiziona il punto di rotta fuori dall'alveo

### Posiziona il punto

Fai clic su **Draw river event** (icona con le onde). Si accende il layer **Preprocessing** con il reticolo idrografico: il canale è la linea blu. Premi **Esc** per passare in modalità disegno (_Drawing river event_) e fai clic **a sud dell'argine destro**, nel campo appena fuori dalla fascia arginale.

<figure><img src="../.gitbook/assets/conselice-vasca-v07-punto-rotta.jpg" alt="Il punto di rotta appena fuori dall&#x27;argine, con il volume predefinito di 100.000 m³"><figcaption><p>Il punto di rotta appena fuori dall'argine, con il volume predefinito di 100.000 m³</p></figcaption></figure>

{% hint style="warning" %}
Il punto deve essere **fuori dall'alveo**. Se cade nel canale, tra i due argini, l'acqua resta contenuta e non allaga i campi. Ingrandisci la mappa prima di fare clic e controlla che il punto sia oltre il piede dell'argine.
{% endhint %}

### Imposta volume e idrogramma

Fai clic destro sul punto. Nel campo del volume scrivi `4000000` e premi **Tab**: l'etichetta diventa **4 mln m³**.

<figure><img src="../.gitbook/assets/conselice-vasca-v08-volume-4M.jpg" alt="Il volume del rilascio impostato a 4.000.000 m³"><figcaption><p>Il volume del rilascio impostato a 4.000.000 m³</p></figcaption></figure>

Fai clic su **Custom release function**. Nella finestra **Release Hydrograph**, con **Uniform Release Volume** selezionato:

1. scrivi `4` in **Hours Entered**;
2. fai clic sull'icona della distribuzione uniforme (la prima delle tre a destra di **+ Hours**).

L'idrogramma mostra quattro barre da **1.000.000 m³** (0–1 h, 1–2 h, 2–3 h, 3–4 h). Fai clic su **APPLY**.

<figure><img src="../.gitbook/assets/conselice-vasca-v09-idrogramma-4h.jpg" alt="Idrogramma uniforme: 1 milione di m³ all&#x27;ora per 4 ore"><figcaption><p>Idrogramma uniforme: 1 milione di m³ all'ora per 4 ore</p></figcaption></figure>

Con i layer **Events** e **Mitigations** accesi vedi lo scenario completo: il punto da 4 milioni di m³ e, a valle, la vasca da 2 milioni di m³.

<figure><img src="../.gitbook/assets/conselice-vasca-v10-scenario-completo.jpg" alt="Punto di rotta (4 mln m³) e vasca (2,02 mln m³)"><figcaption><p>Punto di rotta (4 mln m³) e vasca (2,02 mln m³)</p></figcaption></figure>

## 11.4 Imposta e lancia la simulazione

Apri **Source Scenarios → RIVER**. Nel campo _job name_ scrivi `ROTTA_Conselice_vasca`.

1. **RIVER EVENTS**: `riverevent-1` (4.000.000 m³) è già selezionato. Fai clic su **NEXT**.
2.  **GROUND MODIFICATIONS**: seleziona `hole-1` (\~2.022.806 m³). Senza questo passaggio la vasca non entra nella simulazione.

    <figure><img src="../.gitbook/assets/conselice-vasca-v11-wizard-ground-modifications.jpg" alt="La vasca hole-1 selezionata tra le modifiche del terreno"><figcaption><p>La vasca hole-1 selezionata tra le modifiche del terreno</p></figcaption></figure>
3. **STORAGE**: non serve nessuna vasca di accumulo (_storage tank_), perché la vasca è già scavata nel DTM. Fai clic su **NEXT**.
4.  **MODEL**: scegli **SWClone**, preset **MEDIUM**, e con il pulsante **+** porta **Tmax** a **6 h**. Il riepilogo indica 36 fotogrammi, uno ogni 600 s.

    <figure><img src="../.gitbook/assets/conselice-vasca-v12-modello-swclone-6h.jpg" alt="Modello SWClone, preset MEDIUM, Tmax 6 h"><figcaption><p>Modello SWClone, preset MEDIUM, Tmax 6 h</p></figcaption></figure>
5.  **NOTE**: controlla il riepilogo (DEM, modifica del terreno, volume, modello, parametri) e fai clic su **RUN**.

    <figure><img src="../.gitbook/assets/conselice-vasca-v13-nota-riepilogo.jpg" alt="Il riepilogo prima del lancio"><figcaption><p>Il riepilogo prima del lancio</p></figcaption></figure>

{% hint style="info" %}
Nel riepilogo il rilascio compare come _4.000.000 m³ in 3 h_, ma l'idrogramma impostato ha quattro barre orarie (0–4 h). Il riepilogo sembra contare gli intervalli in modo diverso: fa fede l'idrogramma.
{% endhint %}

Compare il messaggio _Simulation started for scenario: …_. Il job prima costruisce il DTM modificato con la vasca (passo `extrude_dem`), poi esegue SWClone sul DTM modificato.

<figure><img src="../.gitbook/assets/conselice-vasca-v14-simulazione-avviata.jpg" alt="Simulazione avviata"><figcaption><p>Simulazione avviata</p></figcaption></figure>

{% hint style="warning" %}
Nel nostro test il primo lancio è fallito con l'errore _step 'swclone-step' failed: pod deleted_. È un problema dell'infrastruttura di calcolo, non dei dati: abbiamo rilanciato lo stesso scenario come `ROTTA_Conselice_vasca_2` e il job è terminato correttamente in circa 6 minuti e mezzo. Se lo stato nel **Control Panel** non si aggiorna, torna a **My Projects** e riapri il progetto.
{% endhint %}

## 11.5 Segui l'evoluzione dell'allagamento

Nel **Control Panel → river** fai clic sull'icona dell'occhio del job completato. In basso compare la **timeline** con i fotogrammi da 10 minuti a 6 ore: metti in pausa e fai clic sulla barra per scegliere l'istante. Gli strumenti di lettura sono descritti nel [Modulo 5](modulo-5-risultati-ed-esercizio-traversara.md).

**Dopo 1 ora** (1 milione di m³ rilasciato) l'acqua si allarga nei campi tra il canale e la vasca ed entra nella vasca.

<figure><img src="../.gitbook/assets/conselice-vasca-v15-t-1h.jpg" alt="Dopo 1 ora: l&#x27;acqua raggiunge la vasca"><figcaption><p>Dopo 1 ora: l'acqua raggiunge la vasca</p></figcaption></figure>

**Dopo circa 2 ore** la vasca è già quasi piena (colore azzurro, tiranti più alti). L'acqua che non entra nella vasca si espande a est e a ovest.

<figure><img src="../.gitbook/assets/conselice-vasca-v16-t-1h50.jpg" alt="Dopo 1 ora e 50 minuti: vasca quasi piena"><figcaption><p>Dopo 1 ora e 50 minuti: vasca quasi piena</p></figcaption></figure>

**A 4 ore**, a fine rilascio, la vasca è piena (colore verde acqua). L'allagamento arriva a nord-est fino al rilevato stradale e ferroviario e a sud fino al canale di scolo.

<figure><img src="../.gitbook/assets/conselice-vasca-v17-t-4h.jpg" alt="A 4 ore, fine del rilascio: vasca piena, allagamento esteso"><figcaption><p>A 4 ore, fine del rilascio: vasca piena, allagamento esteso</p></figcaption></figure>

**A 6 ore** il rilascio è finito da due ore: l'acqua si ridistribuisce nei campi, con tiranti bassi e un fronte più frastagliato, mentre la vasca resta piena.

<figure><img src="../.gitbook/assets/conselice-vasca-v18-t-6h.jpg" alt="A 6 ore: la vasca resta piena, l&#x27;acqua si ridistribuisce nei campi"><figcaption><p>A 6 ore: la vasca resta piena, l'acqua si ridistribuisce nei campi</p></figcaption></figure>

## 11.6 Leggi i tiranti

Attiva **Identify** (icona _i_) e fai clic sulla mappa al fotogramma delle 6 ore. Il pannello mostra la quota del DTM originale (`LIDAR_RER`) e il tirante (`WD_ROTTA_Conselice_vasca_2@21600`).

<figure><img src="../.gitbook/assets/conselice-vasca-v19-identify-vasca.jpg" alt="Identify dentro la vasca a 6 ore: tirante 5,55 m"><figcaption><p>Identify dentro la vasca a 6 ore: tirante 5,55 m</p></figcaption></figure>

| Punto (a 6 ore)                     | Quota DTM originale | Tirante    |
| ----------------------------------- | ------------------- | ---------- |
| Dentro la vasca (centro e angoli)   | 4,57 – 5,18 m       | **5,55 m** |
| Campo a est della vasca             | 4,19 m              | 0,59 m     |
| Campi a nord-est, verso la ferrovia | 3,85 m              | 0,55 m     |
| Vicino al punto di rotta            | 4,89 m              | 0,38 m     |

{% hint style="warning" %}
**Volume effettivo della vasca.** Dentro la vasca il tirante è **lo stesso in ogni punto (5,55 m)**, anche dove la quota originale del terreno è diversa. Lo scavo ha quindi un **fondo piano**, e la profondità di 3,9 m sembra misurata da una quota di riferimento più bassa della media del terreno. A 6 ore la vasca contiene circa 0,52 km² × 5,55 m ≈ **2,9 milioni di m³**, più dei 2,02 milioni indicati dall'etichetta. Se ti serve una capacità precisa, controlla il volume sul risultato e, se occorre, riduci la profondità.
{% endhint %}

In sintesi: dei 4 milioni di m³ rilasciati, circa 2,9 milioni restano nella vasca e il resto si distribuisce nei campi circostanti con tiranti tra 0,4 e 0,6 m.

## 11.7 Salva il progetto

Fai clic sull'icona del **dischetto** accanto al nome del progetto. Compare il messaggio _Conselice project saved successfully_.

## 11.8 Cosa abbiamo imparato

* Lo strumento **Holes** abbassa il DTM dentro un poligono: la profondità si imposta con clic destro, e l'etichetta mostra il volume stimato (area × profondità con pareti a 90°).
* Una modifica del terreno entra nella simulazione **solo se la selezioni** al passo **GROUND MODIFICATIONS** dello scenario; il job costruisce prima il DTM modificato e poi lancia SWClone.
* Il punto di rotta va **fuori dall'alveo**, con volume e idrogramma impostati come nel Modulo 9.
* La vasca si riempie nelle prime 2 ore e trattiene circa 2,9 dei 4 milioni di m³ rilasciati: il volume effettivo va **verificato sul risultato**, perché può differire da quello dell'etichetta.

{% hint style="info" %}
**Per approfondire:**

* rilancia lo stesso evento **senza vasca** (deseleziona `hole-1` al passo GROUND MODIFICATIONS) e confronta l'estensione dell'allagamento;
* riduci la profondità della vasca fino a trattenere davvero 2 milioni di m³ e verifica il risultato con Identify;
* combina la vasca con un **Wall** lungo il bordo dei campi, come nel [Modulo 8](modulo-8-mareggiata-rimini-swclone.md).
{% endhint %}

## Controlla il risultato

* [ ] La vasca `hole-1` compare nel layer **Mitigations → ground-modifications** con circa 2,02 milioni di m³.
* [ ] Il punto di rotta è fuori dall'argine, con 4.000.000 m³ distribuiti su 4 ore.
* [ ] Al passo GROUND MODIFICATIONS hai selezionato `hole-1`.
* [ ] Il job `ROTTA_Conselice_vasca_2` (o il tuo) è completato e la timeline arriva a 6 ore.
* [ ] Sai leggere con Identify il tirante dentro e fuori la vasca e stimare il volume trattenuto.

**Torna al:** [Percorso del tutorial](percorso-del-tutorial.md)
