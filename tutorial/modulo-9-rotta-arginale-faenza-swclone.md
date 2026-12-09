---
description: >-
  Simulare con SWClone una rotta dell'argine sinistro del Lamone alla confluenza
  con il Marzeno, a Faenza: 3 milioni di m³ rilasciati in 4 ore e seguiti per 7
  ore.
---

# Modulo 9 – Rotta arginale a Faenza con SWClone

**Obiettivo:** costruire da zero uno scenario di rotta fluviale in ambiente urbano, simularlo con il modello idrodinamico **SWClone** e seguire nel tempo l'allagamento di un quartiere.

**Durata:** circa 30 minuti, di cui circa 3 per creare il Digital Twin e 8 per la simulazione.

**Caso di studio:** la confluenza tra il **fiume Lamone** e il **torrente Marzeno**, a sud del centro di Faenza. L'acqua esce dall'argine sinistro del Lamone poco a valle della confluenza e allaga il quartiere di via Renaccio, oltre viale Ascoli.

|                | Valore                                                                              |
| -------------- | ----------------------------------------------------------------------------------- |
| Area di studio | Faenza, confluenza Lamone–Marzeno e centro urbano (circa 6,8 × 5,6 km)              |
| Evento         | rilascio di **3.000.000 m³** in **4 ore** (750.000 m³/h, rilascio uniforme)         |
| Punto di rotta | sul piano campagna, **fuori dall'alveo**, subito oltre l'argine sinistro del Lamone |
| Modello        | SWClone, preset MEDIUM (Tmax **7 h**, nl 5 px, Δt 6 s, output ogni 600 s)           |

{% hint style="info" %}
Questo modulo riprende la rotta arginale dei moduli 2–5 e la porta in città con **SWClone**, il modello già usato per la costa nel [Modulo 8](modulo-8-mareggiata-rimini-swclone.md). Per la stima del volume di breccia e le regole sul punto di rilascio rimandiamo al [Modulo 3](modulo-3-rotta-arginale-untrim.md); qui ci concentriamo su quello che cambia: l'idrogramma di rilascio, il modello e la lettura dei risultati in area urbana. I tempi di calcolo sono quelli misurati nell'ambiente di test (v0.2.371) e possono variare con il carico della piattaforma.
{% endhint %}

## 9.1 Crea il progetto su Faenza

La procedura è quella del [Modulo 2](modulo-2-area-di-studio-e-digital-twin.md); qui riportiamo solo le scelte specifiche di questo caso.

### Posizionati sulla confluenza

Da **My Projects** clicca su **Create a project**. Nella pagina _Create the Digital Twin_ avvicinati a Faenza con la rotellina del mouse: la confluenza tra Lamone e Marzeno si trova a sud del centro storico, all'altezza di viale Ascoli.

<figure><img src="../.gitbook/assets/faenza-f01-zoom-faenza.jpg" alt="Faenza e la confluenza Lamone-Marzeno"><figcaption><p>Faenza: il Lamone attraversa la città, il Marzeno vi confluisce da sud-ovest</p></figcaption></figure>

### Seleziona l'area di studio

Con **Select by area** attivo, tieni premuto **Shift** e trascina un rettangolo che comprenda la **confluenza**, il **centro di Faenza** e un tratto del Lamone a valle. Qui l'area misura 6,8 × 5,6 km.

<figure><img src="../.gitbook/assets/faenza-f02-selezione-area.jpg" alt="Selezione dell&#x27;area"><figcaption><p>L'area include la confluenza, la città e il Lamone a valle</p></figcaption></figure>

### Crea il Digital Twin e salva

Nel campo **Project name** scrivi `Faenza_rotta_Lamone_Marzeno` e clicca su **Create Digital Twin**. Nel nostro caso la creazione ha richiesto circa 3 minuti.

<figure><img src="../.gitbook/assets/faenza-f03-nome-progetto.jpg" alt="Nome del progetto"><figcaption><p>Il nome del progetto</p></figcaption></figure>

<figure><img src="../.gitbook/assets/faenza-f04-creazione-dt.jpg" alt="Creazione del Digital Twin"><figcaption><p>Creazione del Digital Twin in corso</p></figcaption></figure>

Al termine il gruppo **Digital Twin** contiene il DTM `LIDAR_RER` (quote da circa 19 a 130 m), gli argini (`embankments`), gli edifici e la litologia. Clicca su **Save Faenza\_rotta\_Lamone\_Marzeno**.

<figure><img src="../.gitbook/assets/faenza-f05-digital-twin.jpg" alt="Digital Twin pronto"><figcaption><p>Il Digital Twin pronto: DTM e reticolo idrografico</p></figcaption></figure>

### Apri il progetto

Il progetto compare in **My Projects**: clicca sulla sua scheda per aprirlo.

<figure><img src="../.gitbook/assets/faenza-f06-my-projects.jpg" alt="My Projects"><figcaption><p>Il nuovo progetto in My Projects</p></figcaption></figure>

Nel pannello **Layers** accendi `embankments` per vedere gli argini (linee rosse) e avvicinati alla confluenza.

<figure><img src="../.gitbook/assets/faenza-f07-confluenza.jpg" alt="Confluenza con argini"><figcaption><p>La confluenza Lamone–Marzeno sul DTM, con gli argini</p></figcaption></figure>

## 9.2 Definisci la rotta

### Apri lo scenario fluviale

Apri **Source Scenarios › RIVER**. Nel campo **job name** scrivi un nome, per esempio `ROTTA_Faenza_fuori_alveo`.

### Posiziona il punto di rotta fuori dall'alveo

Allo step **RIVER EVENTS** clicca su **NEW**: la mappa passa in modalità _Drawing river event_. Spegni `LIDAR_RER` per vedere la mappa di base e gli argini, poi clicca **sul lato campagna dell'argine sinistro** del Lamone, poco a valle della confluenza, di fronte a via Renaccio. Il punto compare con un volume predefinito di 100.000 m³.

<figure><img src="../.gitbook/assets/faenza-f08-punto-fuori-alveo.jpg" alt="Punto di rotta fuori dall&#x27;alveo"><figcaption><p>Il punto di rotta oltre l'argine sinistro, sul lato città</p></figcaption></figure>

{% hint style="warning" %}
Il punto va messo **oltre l'argine**, non sulla linea blu del fiume: è la stessa regola del lato campagna vista nel paragrafo 3.2 del [Modulo 3](modulo-3-rotta-arginale-untrim.md). Se lo metti nell'alveo, gli argini contengono i 3 milioni di m³ e il Lamone li porta a valle senza allagare la città.
{% endhint %}

<figure><img src="../.gitbook/assets/faenza-f12-senza-breccia.jpg" alt="Rilascio in alveo"><figcaption><p>Per confronto: con il punto nell'alveo l'acqua resta tutta tra gli argini</p></figcaption></figure>

### Imposta il volume: 3 milioni di m³

Il volume è dello stesso ordine di quello calcolato per il Crostolo con la formula della Direttiva (paragrafo 3.1 del [Modulo 3](modulo-3-rotta-arginale-untrim.md)). Clicca con il **tasto destro** sul punto e scrivi `3000000` nel campo del volume (m³).

<figure><img src="../.gitbook/assets/faenza-f09-volume-3mln.jpg" alt="Volume di 3 milioni di m3"><figcaption><p>Volume di rilascio: 3.000.000 m³</p></figcaption></figure>

### Distribuisci il rilascio su 4 ore

Nello stesso menu clicca su **Custom release function**. Nella finestra **Release Hydrograph**:

1. lascia selezionato **Uniform Release Volume**;
2. scrivi `4` in **Hours Entered**;
3. clicca sull'icona del **rilascio uniforme** (la prima delle tre icone a barre).

Il grafico mostra quattro barre da 750.000 m³ (0–1 h, 1–2 h, 2–3 h, 3–4 h). Clicca su **APPLY**.

<figure><img src="../.gitbook/assets/faenza-f10-idrogramma-4h.jpg" alt="Idrogramma di rilascio"><figcaption><p>Rilascio uniforme: 750.000 m³/h per 4 ore</p></figcaption></figure>

{% hint style="warning" %}
Non usare **+ Hours** dopo aver scritto le ore: aggiunge un'ora vuota in coda all'idrogramma.
{% endhint %}

{% hint style="info" %}
L'opzione **Breach Formula** della stessa finestra calcola il volume dai parametri della breccia, come il foglio `rotturaargini.xlsx` del [Modulo 3](modulo-3-rotta-arginale-untrim.md). In questo modulo usiamo il volume già arrotondato.
{% endhint %}

### Seleziona l'evento

Torna al wizard con **BACK TO WIZARD**. Se nel progetto ci sono altri punti, lascia selezionato **solo** quello appena creato (qui `riverevent-2`, 3.000.000 m³) e clicca su **NEXT**.

<figure><img src="../.gitbook/assets/faenza-f11-river-events.jpg" alt="Evento selezionato"><figcaption><p>Solo il punto fuori dall'alveo è selezionato</p></figcaption></figure>

## 9.3 Modifiche al terreno e accumuli

Il punto è già oltre l'argine, quindi non serve aprire una breccia nel DTM. Allo step **GROUND MODIFICATIONS** controlla che non sia selezionata nessuna modifica (se serve, usa **DESELECT ALL**) e clicca su **NEXT**. Anche allo step **STORAGE** clicca su **NEXT**.

<figure><img src="../.gitbook/assets/faenza-f13-nessuna-modifica.jpg" alt="Nessuna modifica selezionata"><figcaption><p>Nessuna modifica del terreno nella simulazione</p></figcaption></figure>

## 9.4 Scegli il modello e avvia

### Scegli SWClone e imposta 7 ore

Allo step **MODEL** seleziona **SWClone** e lascia disattivato **Apply damage**. Con il preset **MEDIUM** il Tmax predefinito è 4 h: portalo a **7 h** con il pulsante **+**, così la simulazione segue anche la propagazione dopo la fine del rilascio. L'output viene salvato ogni 600 s (42 istanti).

<figure><img src="../.gitbook/assets/faenza-f14-modello-swclone.jpg" alt="Selezione di SWClone"><figcaption><p>Selezione del modello SWClone</p></figcaption></figure>

<figure><img src="../.gitbook/assets/faenza-f15-parametri-7h.jpg" alt="Parametri con Tmax 7 h"><figcaption><p>Parametri: Tmax 7 h, Manning 0,06, nl 5 px, Δt 6 s, output ogni 600 s</p></figcaption></figure>

{% hint style="info" %}
Con il DTM a 2 m, **nl = 5** pixel corrisponde a celle di **10 m**: abbastanza fini da rappresentare argini e rilevati stradali, che in questo caso decidono dove si ferma l'acqua. Il limite delle 20.000 celle dei moduli 2 e 3 vale per UNTRIM, non per SWClone.
{% endhint %}

### Controlla la nota e avvia

Lo step **NOTE** riassume lo scenario: DTM `LIDAR_RER` con argini, **3.000.000 m³** in ingresso da 1 punto (`riverevent-2`), nessuna modifica del terreno, SWClone MEDIUM con tempo massimo di 7 h. Clicca su **RUN**.

<figure><img src="../.gitbook/assets/faenza-f16-nota.jpg" alt="Nota della simulazione"><figcaption><p>La nota riepilogativa</p></figcaption></figure>

{% hint style="info" %}
La nota indica il rilascio come _3.000.000 m³ in 3 h_: conta gli intervalli dall'inizio dell'ultima barra. L'idrogramma impostato resta quello delle quattro barre orarie (0–4 h).
{% endhint %}

### Segui il calcolo

In **Control Panel**, gruppo **river**, il job mostra l'avanzamento. Nel nostro caso la simulazione è terminata in **7′40″**.

<figure><img src="../.gitbook/assets/faenza-f17-control-panel.jpg" alt="Control Panel"><figcaption><p>Il job ROTTA_Faenza_fuori_alveo completato nel Control Panel</p></figcaption></figure>

## 9.5 Leggi i risultati

Clicca sull'icona **show** (occhio) del job. Nel pannello **Layers**, gruppo **River**, apri `ROTTA_Faenza_fuori_alveo` e clicca sull'icona ▶ accanto al layer `WD_…` per collegarlo alla timeline. Sposta il cursore della timeline per seguire l'evoluzione. Gli strumenti di lettura sono descritti nel [Modulo 5](modulo-5-risultati-ed-esercizio-traversara.md).

### Evoluzione dell'allagamento

<figure><img src="../.gitbook/assets/faenza-f18-risultato-1h10.jpg" alt="Allagamento dopo 1 ora"><figcaption><p>Dopo 1 h 10′: l'acqua riempie l'area tra l'argine e viale Ascoli e supera il rilevato verso nord</p></figcaption></figure>

<figure><img src="../.gitbook/assets/faenza-f19-risultato-2h10.jpg" alt="Allagamento dopo 2 ore"><figcaption><p>Dopo 2 h 10′: allagato il quartiere a nord di viale Ascoli, verso via Angelo Lapi</p></figcaption></figure>

<figure><img src="../.gitbook/assets/faenza-f20-risultato-4h.jpg" alt="Allagamento dopo 4 ore"><figcaption><p>A 4 h, fine del rilascio: l'allagamento si estende anche verso ovest, lungo viale Ascoli</p></figcaption></figure>

<figure><img src="../.gitbook/assets/faenza-f21-risultato-7h.jpg" alt="Allagamento dopo 7 ore"><figcaption><p>A 7 h: l'acqua resta ferma nel quartiere, chiuso tra l'argine del Lamone e i rilevati stradali</p></figcaption></figure>

### Verifica puntuale con Identify

Attiva lo strumento **Identify** e clicca nell'area allagata. A 4 h (`WD_…@14400`):

| Punto                                       | Tirante    |
| ------------------------------------------- | ---------- |
| Quartiere a nord di viale Ascoli            | **2,73 m** |
| Vicino al Lamone, a nord di viale Ascoli    | **3,24 m** |
| Area di via Renaccio, a sud di viale Ascoli | **3,74 m** |
| A ovest, appena fuori dall'area allagata    | **0,00 m** |

<figure><img src="../.gitbook/assets/faenza-f22-identify-1.jpg" alt="Identify 2,73 m"><figcaption><p>Identify: 2,73 m d'acqua nel quartiere a nord di viale Ascoli</p></figcaption></figure>

<figure><img src="../.gitbook/assets/faenza-f23-identify-2.jpg" alt="Identify 3,74 m"><figcaption><p>Identify: 3,74 m nell'area di via Renaccio</p></figcaption></figure>

Ricordati di salvare il progetto con l'icona del disco nella barra superiore.

## 9.6 Cosa abbiamo imparato

* Se il rilascio avviene **nell'alveo**, il Lamone contiene i 3 milioni di m³ tra gli argini.
* Con la **rotta fuori dall'alveo**, sull'argine sinistro alla confluenza, l'acqua invade il quartiere di **via Renaccio**, supera **viale Ascoli** e si spinge verso il centro, fino all'area di via Lapi.
* L'area allagata è chiusa tra l'argine del Lamone e i rilevati stradali: l'acqua ristagna con tiranti di **3–4 m** nelle zone più basse e alla fine delle 7 ore non si è ancora ritirata.

{% hint style="info" %}
**Per approfondire:**

* attiva **Apply damage** per stimare i danni a edifici e beni;
* usa lo strumento **Volume** per verificare quanta parte dei 3 milioni di m³ resta nel quartiere;
* sposta il punto di rotta lungo l'argine e confronta le aree allagate;
* rilancia lo stesso evento con **UNTRIM** o **SaferRain** (moduli [3](modulo-3-rotta-arginale-untrim.md) e [4](modulo-4-saferrain-fill-and-spill.md)) e confronta i risultati.
{% endhint %}

## Controlla il risultato

* [ ] Il dominio include la confluenza, il quartiere a rischio e un tratto del Lamone a valle.
* [ ] Il punto di rotta è sul lato campagna dell'argine sinistro, non nell'alveo.
* [ ] L'idrogramma di rilascio ha quattro barre da 750.000 m³ (0–4 h).
* [ ] Hai lanciato SWClone con Tmax 7 h e un solo evento selezionato.
* [ ] Sai seguire l'allagamento sulla timeline e leggere il tirante con Identify.
* [ ] Sai spiegare perché l'acqua ristagna nel quartiere anche dopo la fine del rilascio.

**Torna al:** [Percorso del tutorial](percorso-del-tutorial.md)
