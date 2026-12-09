---
description: >-
  Simulare a Rimini una mareggiata che cresce fino a 2 m in 6 ore con SWClone e
  valutare l'effetto di una barriera di 3 m lungo il lungomare.
---

# Modulo 8 – Mareggiata a Rimini con SWClone: l'effetto di una barriera

**Obiettivo:** costruire da zero uno studio di allagamento costiero sul lungomare di Rimini, simulare con il modello idrodinamico **SWClone** un livello del mare che cresce nel tempo e confrontare lo stato di fatto con uno scenario con barriera.

**Durata:** circa 30 minuti, simulazioni comprese.

**Caso di studio:** Rimini, Marina Centro e lungomare sud. Confrontiamo due scenari:

1. **Stato di fatto:** il livello del mare cresce linearmente da 0 a **2 m in 6 ore**.
2. **Con barriera:** stesso evento, con una **barriera di 3 m** lungo il lungomare.

|                | Valore                                                                 |
| -------------- | ---------------------------------------------------------------------- |
| Area di studio | Rimini, Marina Centro – lungomare sud (circa 5,2 × 5,0 km)             |
| Evento         | livello estremo del mare 2,00 m, durata 6 h, idrogramma crescente      |
| Modello        | SWClone, preset MEDIUM (Tmax 6 h, nl 5 px, Δt 6 s, output ogni 1500 s) |
| Intervento     | barriera (_wall_) alta 3 m lungo la linea di costa                     |

{% hint style="info" %}
Questo modulo è il seguito naturale del [Modulo 7](modulo-7-allagamento-costiero-safer-coast.md): Safer\_COAST dà in pochi secondi l'estensione massima teorica con un livello del mare costante, SWClone segue invece l'evento nel tempo e tiene conto di durata e forma dell'idrogramma. I tempi di calcolo indicati sono quelli misurati nell'ambiente di test (v0.2.371) e possono variare con il carico della piattaforma e con l'estensione dell'area.
{% endhint %}

## 8.1 Crea il progetto su Rimini

### Posizionati su Rimini

Da **My Projects** clicca su **Create a project**. Si apre la pagina _Create the Digital Twin_. Sposta la mappa trascinandola e usa la rotellina del mouse per avvicinarti a Rimini, fino a inquadrare il porto e il lungomare.

<figure><img src="../.gitbook/assets/rimini-t01-zoom-rimini.jpg" alt="Mappa centrata su Rimini"><figcaption><p>La mappa inquadra il porto canale e il lungomare di Rimini</p></figcaption></figure>

### Seleziona l'area di studio

Con **Select by area** attivo, tieni premuto **Shift** e trascina per disegnare un rettangolo che comprenda la fascia urbana costiera **e un tratto di mare**. Le dimensioni dell'area compaiono al centro del rettangolo (qui 5,2 × 5,0 km).

<figure><img src="../.gitbook/assets/rimini-t02-selezione-area.jpg" alt="Selezione dell&#x27;area con Shift + trascinamento"><figcaption><p>Selezione dell'area: deve includere anche il mare</p></figcaption></figure>

{% hint style="warning" %}
Per uno scenario costiero l'area **deve toccare il mare**: è il bordo marino da cui il modello fa entrare l'acqua.
{% endhint %}

### Dai un nome e crea il Digital Twin

Nel campo **Project name** scrivi `Rimini_costa_tutorial`, poi clicca su **Create Digital Twin**. Accanto al pulsante compare la percentuale di avanzamento. Nel nostro caso la creazione ha richiesto circa 3 minuti e mezzo.

<figure><img src="../.gitbook/assets/rimini-t03-nome-progetto.jpg" alt="Nome del progetto"><figcaption><p>Il nome del progetto</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-t04-creazione-dt.jpg" alt="Creazione del Digital Twin in corso"><figcaption><p>Creazione del Digital Twin in corso</p></figcaption></figure>

Al termine il pannello **Layers** mostra il gruppo **Digital Twin**, con il DTM `LIDAR_RER`, gli argini (`embankments`), gli edifici (`OVERTURE_BUILDINGS`) e il layer litologia e uso del suolo. Clicca su **Save Rimini\_costa\_tutorial**.

<figure><img src="../.gitbook/assets/rimini-t05-digital-twin-pronto.jpg" alt="Digital Twin pronto"><figcaption><p>Digital Twin pronto: DTM, edifici e argini</p></figcaption></figure>

### Apri il progetto

Il progetto compare in **My Projects**. Aprilo e, se la mappa non è centrata, clicca con il tasto destro su `LIDAR_RER` e scegli **Zoom To Layer**.

<figure><img src="../.gitbook/assets/rimini-t06-progetto-dtm.jpg" alt="Progetto aperto con il DTM"><figcaption><p>Il DTM della fascia costiera: le quote vanno da circa −3 m a 20 m</p></figcaption></figure>

### Verifica che lo scenario costiero sia abilitato

Apri **☰ › Settings › Project settings** e controlla che **Coastal project** sia attivo. Poiché l'area raggiunge il mare, la piattaforma lo ha già attivato da sola. Chiudi con **CANCEL**.

<figure><img src="../.gitbook/assets/rimini-t07-coastal-project.jpg" alt="Opzione Coastal project attiva"><figcaption><p>L'opzione Coastal project è già attiva</p></figcaption></figure>

## 8.2 Simula lo stato di fatto

### Apri lo scenario costiero

Apri **Tools › Source Scenarios** e clicca su **COASTAL**.

<figure><img src="../.gitbook/assets/rimini-t08-source-scenarios.jpg" alt="Menu Source Scenarios"><figcaption><p>Il menu Source Scenarios</p></figcaption></figure>

### Definisci l'evento (step ESL)

1. Nel campo **job name** scrivi `COAST_2m_senza_barriera`.
2. **Extreme sea water level**: `2` m.
3. **Total duration of the event**: `6` h.
4. Per ottenere un livello **crescente**, trascina i punti del grafico in modo che salgano in modo regolare da 0 m (0 h) a 2 m (6 h). Passando il mouse su un punto ne vedi il valore, per esempio `6h: 2.00 m`.

<figure><img src="../.gitbook/assets/rimini-t09-esl-crescente.jpg" alt="Idrogramma crescente fino a 2 m"><figcaption><p>Idrogramma crescente: da 0 a 2 m in 6 ore</p></figcaption></figure>

{% hint style="info" %}
Se trascinando l'ultimo punto il livello massimo diventa 2,01 m, riscrivi `2` nel campo _Extreme sea water level_: il grafico viene riscalato senza perdere la forma. L'avviso _"The event duration and the sea level hydrogram are ignored by the safer-coast model"_ riguarda solo Safer\_COAST: con SWClone durata e idrogramma vengono usati.
{% endhint %}

Clicca su **NEXT**.

### Modifiche al terreno

Per lo stato di fatto non serve alcuna modifica: l'elenco è vuoto (_No ground modification found_). Clicca su **NEXT**.

<figure><img src="../.gitbook/assets/rimini-t10-modifiche-vuote.jpg" alt="Nessuna modifica al terreno"><figcaption><p>Stato di fatto: nessuna modifica</p></figcaption></figure>

### Scegli SWClone

Seleziona **SWClone** e lascia disattivato **Apply damage**. Nella sezione **Settings** tieni il preset **MEDIUM** e porta **Tmax** a **6 h** con il pulsante **−**, così la simulazione dura quanto l'evento.

<figure><img src="../.gitbook/assets/rimini-t11-modello-swclone.jpg" alt="Selezione di SWClone"><figcaption><p>Selezione del modello SWClone</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-t12-parametri-swclone.jpg" alt="Parametri SWClone"><figcaption><p>Parametri: Tmax 6 h, Manning 0,06, nl 5 px, Δt 6 s, un output ogni 1500 s (14 istanti)</p></figcaption></figure>

{% hint style="info" %}
Con il DTM a 2 m, **nl = 5** pixel corrisponde a celle di **10 m**, le stesse usate per la Traversara nel [Modulo 6](modulo-6-untrim-e-swclone.md). Il limite delle 20.000 celle dei moduli 2 e 3 vale per UNTRIM: SWClone è pensato per griglie più fitte e su quest'area gira comunque in pochi minuti.
{% endhint %}

### Controlla la nota e avvia

Lo step **NOTE** riassume tutte le scelte, compresa la tabella dell'idrogramma (0,00 → 0,32 → 0,67 → 1,00 → 1,32 → 1,66 → 2,00 m). Clicca su **RUN**.

<figure><img src="../.gitbook/assets/rimini-t13-nota-run.jpg" alt="Nota della simulazione"><figcaption><p>La nota riepilogativa e il pulsante RUN</p></figcaption></figure>

### Segui il calcolo

In **Tools › Control Panel**, gruppo **coastal**, il job compare con l'indicatore di avanzamento. La simulazione senza barriera è terminata in **2′37″**.

<figure><img src="../.gitbook/assets/rimini-t14-job-in-corso.jpg" alt="Job in corso nel Control Panel"><figcaption><p>Il job in esecuzione nel Control Panel</p></figcaption></figure>

### Leggi il risultato

Clicca sull'icona a occhio del job oppure attiva il layer `WD_COAST_2m_senza_barriera` nel gruppo **Coastal**. Con la timeline in basso porta il cursore alla fine dell'evento (5h50′).

<figure><img src="../.gitbook/assets/rimini-t15-risultato-senza-barriera.jpg" alt="Risultato senza barriera"><figcaption><p>Stato di fatto a fine evento: si allagano il porto canale, l'area portuale e la fascia di spiaggia e lungomare</p></figcaption></figure>

Con lo strumento **Identify** (icona _i_) puoi leggere quota e tirante in ogni punto. Nell'area retroportuale, per esempio, il terreno è a 1,36 m e il tirante è di 0,07 m.

<figure><img src="../.gitbook/assets/rimini-t16-identify-retroporto.jpg" alt="Identify nell&#x27;area retroportuale"><figcaption><p>Identify: quota del terreno e tirante d'acqua nel punto cliccato</p></figcaption></figure>

## 8.3 Simula lo scenario con barriera di 3 m

### Disegna la barriera

1. Nella barra superiore apri **DTM editing tools › Wall**.
2. Premi **Esc**, oppure fai doppio clic su un punto vuoto, per entrare in modalità disegno (_Drawing wall_).
3. Clicca lungo il lungomare, appena a terra rispetto alla spiaggia, dal porto verso sud. Chiudi la linea con un **doppio clic** sull'ultimo punto.

<figure><img src="../.gitbook/assets/rimini-t17-strumento-wall.jpg" alt="Strumento Wall attivo"><figcaption><p>Lo strumento Wall: la barra in basso riassume i comandi</p></figcaption></figure>

### Imposta l'altezza a 3 m

Il muro viene creato con un'altezza predefinita di 10 m. Clicca con il **tasto destro** sulla linea e, nel menu del muro, imposta:

* **Mode**: `add` (l'altezza si somma alla quota del terreno);
* **Height**: `3` m;
* **Slope** e **Width**: lascia i valori predefiniti (90° e 1 m).

<figure><img src="../.gitbook/assets/rimini-t18-opzioni-wall.jpg" alt="Opzioni del muro"><figcaption><p>Le opzioni del muro: modalità, altezza, pendenza e larghezza</p></figcaption></figure>

L'etichetta sulla mappa diventa **wall-1 3m** e compare il messaggio _Features saved successfully_. Le modalità di disegno sono descritte anche in [Modifica del Terreno – Ground Modification](../simulazioni-allagamento-pericolo-e-danno/modifica-del-terreno-ground-modification.md).

<figure><img src="../.gitbook/assets/rimini-t19-barriera-3m.jpg" alt="Barriera di 3 m disegnata"><figcaption><p>La barriera wall-1 da 3 m lungo il lungomare</p></figcaption></figure>

Riattiva lo strumento **Pan** per tornare alla navigazione.

### Lancia il secondo scenario

Riapri **Source Scenarios › COASTAL** e ripeti gli stessi passi del paragrafo 8.2: nome `COAST_2m_barriera_3m`, 2 m, 6 h, idrogramma crescente, SWClone MEDIUM con Tmax 6 h. L'unica differenza è nello step **MODIFICATIONS**, dove ora compare **wall-1 · 3 m**, già selezionato.

<figure><img src="../.gitbook/assets/rimini-t20-modifiche-wall.jpg" alt="Barriera selezionata tra le modifiche"><figcaption><p>La barriera viene inclusa nella simulazione</p></figcaption></figure>

La nota lo conferma (_1 ground modification – wall-1, height: 3 m_). Clicca su **RUN**.

<figure><img src="../.gitbook/assets/rimini-t21-nota-barriera.jpg" alt="Nota con la barriera"><figcaption><p>La nota del secondo scenario</p></figcaption></figure>

{% hint style="success" %}
Puoi lanciare il secondo scenario mentre il primo è ancora in calcolo: i job girano in parallelo. Quello con la barriera è terminato in **1′53″**.
{% endhint %}

## 8.4 Confronta i risultati

Nel pannello **Layers**, gruppo **Coastal**, accendi un solo risultato per volta. Clicca sull'icona ▶ accanto al layer `WD_…` per collegarlo alla timeline, poi portala alla fine dell'evento.

<figure><img src="../.gitbook/assets/rimini-t22-risultato-con-barriera.jpg" alt="Risultato con barriera"><figcaption><p>Con la barriera, a fine evento: l'acqua resta sul lato mare del muro, mentre porto canale e area portuale restano allagati</p></figcaption></figure>

### Dettaglio sul lungomare

<figure><img src="../.gitbook/assets/rimini-t23-dettaglio-senza-barriera.jpg" alt="Dettaglio senza barriera"><figcaption><p>Senza barriera: l'acqua supera la linea del lungomare ed entra nei primi isolati</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-t24-dettaglio-con-barriera.jpg" alt="Dettaglio con barriera"><figcaption><p>Con la barriera di 3 m: l'acqua resta confinata nella fascia di spiaggia, davanti al muro</p></figcaption></figure>

### Verifica puntuale con Identify

Nello stesso punto a terra, appena dietro il lungomare (quota del terreno 1,35 m), alla fine dell'evento:

| Scenario            | Tirante (`WD_…@21000`) |
| ------------------- | ---------------------- |
| Senza barriera      | **0,10 m**             |
| Con barriera di 3 m | **0,00 m**             |

<figure><img src="../.gitbook/assets/rimini-t25-identify-senza.jpg" alt="Identify senza barriera"><figcaption><p>Senza barriera: 0,10 m d'acqua dietro il lungomare</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-t26-identify-con.jpg" alt="Identify con barriera"><figcaption><p>Con barriera: nessun allagamento nello stesso punto</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-t27-control-panel.jpg" alt="Control Panel con i due job completati"><figcaption><p>I due job completati nel Control Panel</p></figcaption></figure>

## 8.5 Cosa abbiamo imparato

* Con un livello del mare che sale fino a 2 m in 6 ore, nello stato di fatto l'acqua allaga il **porto canale**, l'**area portuale** e la **fascia di spiaggia**, e in alcuni tratti supera il lungomare entrando nei primi isolati con tiranti di alcuni centimetri.
* La **barriera di 3 m** lungo il lungomare **impedisce l'ingresso dell'acqua dalla spiaggia**: dietro il muro il tirante si annulla.
* La barriera **non protegge il porto canale**, da cui l'acqua continua a entrare. Per proteggere anche quest'area servirebbe un intervento dedicato, per esempio una barriera o una paratoia all'imbocco del porto, da valutare con un terzo scenario.

{% hint style="info" %}
**Per approfondire:**

* attiva **Apply damage** per stimare anche i danni economici e confrontarli con lo strumento **Damage**;
* usa lo strumento **Volume** (_Volume/Damage tools_) per quantificare il volume d'acqua entrato nelle due configurazioni;
* prova i preset **SLOW** (più accurato) o **FAST** (più rapido) per valutare la sensibilità ai parametri numerici;
* rilancia lo stesso evento con **SaferCoast** e confronta l'estensione con quella di SWClone, come descritto nel paragrafo 7.7 del [Modulo 7](modulo-7-allagamento-costiero-safer-coast.md).
{% endhint %}

## Controlla il risultato

* [ ] Il dominio include una fascia di mare e **Coastal project** è attivo.
* [ ] Hai impostato un idrogramma crescente da 0 a 2 m in 6 ore e lanciato SWClone con Tmax 6 h.
* [ ] Hai disegnato una barriera di 3 m in modalità _add_ e l'hai inclusa nel secondo scenario.
* [ ] Sai leggere il tirante nello stesso punto nei due scenari con Identify.
* [ ] Sai spiegare perché la barriera sul lungomare non protegge il porto canale.

**Torna al:** [Percorso del tutorial](percorso-del-tutorial.md)
