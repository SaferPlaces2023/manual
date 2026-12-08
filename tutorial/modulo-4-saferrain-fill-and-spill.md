---
description: >-
  Usare l'algoritmo SaferRain (Fill & Spill) per valutazioni rapide di rotte
  arginali e piogge intense, e lo strumento Bluespots per scegliere il punto di
  rilascio.
---

# Modulo 4 – Simulazioni rapide con SaferRain

**Obiettivo:** ripetere la simulazione di rotta con il metodo semplificato SaferRain, capire quando conviene usarlo al posto di UNTRIM e lanciare un primo scenario di pioggia.

**Durata:** circa 30 minuti · **Video:** [4 – SaferRain Fill & Spill](https://drive.google.com/file/d/1omsQq_ogzC9xBswjyEx0fudbY89Zk-6N/view)

## 4.1 Come funziona SaferRain

[Safer\_RAIN](https://manual.saferplaces.co/simulazioni-allagamento-pericolo-e-danno/modelli-di-allagamento-hazard-saferplaces/safer_rain) è un algoritmo **0D Fill & Spill** basato sul DTM. Non risolve le equazioni idrodinamiche: riempie le depressioni del terreno una alla volta.

<figure><img src="../.gitbook/assets/infografica-05-fill-and-spill.png" alt="Il metodo Fill &#x26; Spill: le depressioni si riempiono e traboccano verso valle"><figcaption><p>Il metodo Fill &#x26; Spill: le depressioni si riempiono e traboccano verso valle</p></figcaption></figure>

* **Blue spots:** le depressioni topografiche. Il volume le riempie a partire dal punto di immissione.
* **Streams:** le connessioni lungo cui il volume trabocca (_spill_) verso la depressione successiva quando una è piena.
* **Watersheds:** i bacini che drenano in ciascun blue spot. Contano per la pioggia, non per una rotta con volume assegnato a un punto.

Il risultato è **una sola mappa finale** con lo stato di riempimento delle depressioni a fine evento, simile a una mappa di profondità. I tempi di calcolo sono molto ridotti rispetto a UNTRIM.

## 4.2 Rilancia la rotta del Crostolo con SaferRain

1. Apri **Source Scenarios › RIVER** e seleziona lo stesso river event del Modulo 3 (3.000.000 m³ in 4 h).
2. Nello step **MODEL**, in **Select the hydraulic model**, scegli **SaferRain**. Non servono altri parametri.

<figure><img src="../.gitbook/assets/traversara-01-scelta-modello-saferrain.png" alt="Step MODEL del wizard fluviale: scelta tra SaferRain (qui indicato come SaferPlaces) e UnTrim"><figcaption><p>Step MODEL del wizard fluviale: scelta tra SaferRain (qui indicato come SaferPlaces) e UnTrim</p></figcaption></figure>

3. Clicca su **RUN**.

Accanto alla mappa di profondità compaiono i layer **blue spots**, **streams** e **watersheds**.

## 4.3 L'errore tipico: il rilascio va messo in un blue spot attivo

Con SaferRain **la posizione del punto conta più che con UNTRIM**. Può capitare che il primo run non mostri alcun allagamento visibile: è il caso mostrato nel video della Traversara. Il volume era stato messo in una depressione che non scarica verso valle ma versa verso monte, vicino al bordo del dominio.

Per evitarlo, usa lo strumento **Bluespots**:

1. Attiva lo strumento e passa il mouse sulle depressioni vicine alla breccia.
2. I blue spot **in verde** sono quelli che scaricano nella depressione interrogata; quelli **in rosso** ricevono il suo volume.
3. Scegli il blue spot attivo più vicino alla breccia che drena verso valle.
4. Sposta lì il punto di rilascio e rilancia la simulazione.

<figure><img src="../.gitbook/assets/traversara-02-bluespot-non-attivo.jpg" alt="Primo tentativo sulla Traversara: il blue spot interrogato contiene solo 430 m³ e tutto il resto del volume (circa 4 milioni di m³) viene versato altrove"><figcaption><p>Primo tentativo sulla Traversara: il blue spot interrogato contiene solo 430 m³ e tutto il resto del volume (circa 4 milioni di m³) viene versato altrove</p></figcaption></figure>

<figure><img src="../.gitbook/assets/traversara-03-bluespot-attivo.jpg" alt="Dopo lo spostamento: il volume entra nel blue spot attivo (Upstream In Volume circa 4 milioni di m³) e prosegue verso valle"><figcaption><p>Dopo lo spostamento: il volume entra nel blue spot attivo (Upstream In Volume circa 4 milioni di m³) e prosegue verso valle</p></figcaption></figure>

## 4.4 SaferRain o UNTRIM?

Confronta la mappa SaferRain con quella UNTRIM. Sulla Traversara la differenza è evidente:

<figure><img src="../.gitbook/assets/traversara-04-risultato-saferrain.jpg" alt="Traversara, SaferRain: l&#x27;allagamento segue una sola linea di deflusso verso valle"><figcaption><p>Traversara, SaferRain: l'allagamento segue una sola linea di deflusso verso valle</p></figcaption></figure>

<figure><img src="../.gitbook/assets/traversara-05-risultato-untrim.jpg" alt="Traversara, UNTRIM: l&#x27;allagamento si espande anche lateralmente"><figcaption><p>Traversara, UNTRIM: l'allagamento si espande anche lateralmente</p></figcaption></figure>

L'allagamento SaferRain segue solo la direzione principale di deflusso, senza espansioni laterali, e non dà informazioni su velocità o tempi di arrivo.

|                  | UNTRIM 2D                                 | SaferRain 0D                                           |
| ---------------- | ----------------------------------------- | ------------------------------------------------------ |
| Fisica           | Idrodinamica                              | Riempimento statico delle depressioni                  |
| Output           | Serie temporale e mappa dei massimi       | Una mappa finale                                       |
| Tempi di calcolo | Da minuti a ore                           | Molto ridotti                                          |
| Limiti           | Domini piccoli (< 20.000 celle)           | Solo verso valle, nessuna velocità né tempo di arrivo  |
| Quando usarlo    | Analisi di dettaglio, dinamica del fronte | Screening, ampie aree pianeggianti, più brecce insieme |

Grazie alla sua rapidità, SaferRain è adatto a esplorare **scenari di breccia multipli**: individua con **Bluespots** le principali linee di scorrimento, posiziona più punti di rilascio e lanciali insieme. Poi approfondisci con UNTRIM solo gli scenari più critici.

## 4.5 Un primo scenario di pioggia

SaferRain è anche il modello di riferimento per gli allagamenti pluviali. Prova uno scenario semplice sullo stesso progetto:

1. Apri **Source Scenarios › RAINFALL**. Si apre il wizard **Pluvial scenario**.
2. Nello step **1-RAIN** scegli **UNIFORM RAINFALL** e imposta l'intensità in mm/h e la durata in ore, per esempio 50 mm/h per 1 h. **Total rain amount** mostra il totale (qui 50 mm).
3. Nello step **2-INFILTRATION** puoi attivare **Enable GreenAmpt Infiltration Model** e scegliere il layer del tasso di infiltrazione del Digital Twin. Per un primo test lascialo spento.
4. Salta gli step facoltativi **3-MODIFICATIONS** e **4-STORAGE**.
5. Nello step **5-MODEL** scegli **SaferRain** e clicca su **RUN**.

In questo caso i **watersheds** sono significativi: mostrano quali aree contribuiscono al riempimento di ciascun blue spot. Con lo strumento **Bluespots** puoi leggere il bilancio di massa di ogni sotto-bacino nella barra laterale destra.

{% hint style="info" %}
Lo step 1 offre anche **NON-UNIFORM (draw)**, per disegnare uno o più poligoni con intensità diverse. È disponibile solo con SaferRain. Per tutte le opzioni vedi [Simulazione Allagamento Pluviale](https://manual.saferplaces.co/simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-pluviale).
{% endhint %}

## Controlla il risultato

* [ ] La simulazione SaferRain della rotta mostra un allagamento verso valle a partire dal punto di rilascio.
* [ ] Sai spiegare perché un punto in un blue spot non attivo non produce allagamento.
* [ ] Lo scenario di pioggia mostra blue spot riempiti nelle depressioni del dominio.

**Prossimo passo:** [Modulo 5 – Leggere i risultati ed esercizio Traversara](modulo-5-risultati-ed-esercizio-traversara.md)
