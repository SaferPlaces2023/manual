# 🏖️ Simulazione Allagamento Costiero

Nella sezione "_Coastal scenario_" (Scenario costiero) è possibile creare e definire uno scenario di allagamento costiero basato su un livello del mare estremo (Extreme Sea Level, ESL) specifico, misurato in metri rispetto al livello medio del mare, e sul suo andamento nel tempo, combinando i seguenti fattori:

* Livello di Marea (Tide)
* Livello da Storm Surge (Sovralzo meteorologico)

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FQsWfFu8p3BnxpG4ntmcZ%2FESL.png?alt=media&#x26;token=156bc9fb-01db-4023-9f0f-2b72d7d8dca5" alt=""><figcaption></figcaption></figure>

## COASTAL - SIMULAZIONE ALLAGAMENTO COSTIERO

Per avviare la procedura si apre la scheda **Source Scenarios** (Scenari sorgente) della barra laterale sinistra e si clicca sulla voce **COASTAL** (Costa), che segue le voci **RAINFALL** (Pioggia) e **RIVER** (Fiume).

Il Wizard (procedura guidata) "Coastal scenario" (Scenario costiero) accompagna l'utente nella definizione dei dati e dei parametri di input attraverso quattro passi: **1-ESL** (Livello del mare estremo), **2-MODIFICATIONS** (Modifiche del terreno), **3-MODEL** (Modello) e **4-NOTE** (Note). I passi 3 e 4 sono facoltativi (Optional).

<details>

<summary>Nome Simulazione</summary>

In alto nel Wizard, accanto all'indicazione "Coastal scenario" (Scenario costiero), il campo **job name** (nome del lavoro) riporta il nome assegnato automaticamente alla simulazione (ad esempio COAST105830). L'utente può modificarlo: si consiglia di utilizzare caratteri standard e numeri senza spazi o simboli.

</details>

<details>

<summary>Extreme Sea Level (1-ESL)</summary>

Il primo passo, **1-ESL**, richiede la definizione dell'evento di livello del mare estremo ("Set the extreme sea level event", Impostare l'evento di livello del mare estremo). Si definiscono due valori:

* **Extreme sea water level** (Livello estremo dell'acqua marina, indicato come "Sea level"): quota in metri (m) definita rispetto al livello medio del mare, con valore iniziale di 2.84 m;
* **Total duration of the event** (Durata totale dell'evento, indicata come "Duration"): durata in ore (h), con valore iniziale di 6 h.

Sotto i due valori il grafico "Sea level (m) over 6 hours" (Livello del mare in metri nell'arco delle 6 ore) mostra l'andamento del livello del mare, che si può modificare trascinando i punti ("drag the points to edit"). Le tre schede sopra il grafico permettono di scegliere la forma dell'andamento:

* **CONSTANT** (Costante): livello del mare costante per tutta la durata dell'evento;
* **STORM SURGE** (Sovralzo meteorologico): andamento a campana, con il picco a metà della durata dell'evento;
* **TIDE** (Marea): andamento di marea, a campana più arrotondata, con salita e discesa graduali e il picco a metà della durata dell'evento.

{% hint style="warning" %}
La piattaforma segnala che la durata dell'evento e l'idrogramma del livello del mare sono ignorati dal modello safer-coast ("The event duration and the sea level hydrogram are ignored by the safer-coast model"). Tali informazioni sono quindi utili con i modelli idrodinamici UnTrim e SWClone.
{% endhint %}

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FpcSe0LjMobQ9ew8796e2%2F01_Coastal_1-ESL.png?alt=media&#x26;token=dbef5ea4-0e5e-48ff-9f51-64e805239eec" alt=""><figcaption><p>1-ESL: livello del mare estremo, durata dell'evento e grafico del livello del mare.</p></figcaption></figure>

</details>

<details>

<summary>Modifiche del terreno (2-MODIFICATIONS)</summary>

Il secondo passo permette di scegliere le modifiche del terreno (Ground Modification) da includere nella simulazione, come ad esempio muri e barriere per arginare gli scenari di allagamento costiero. Alla voce "Select ground modifications to simulate with" (Selezionare le modifiche del terreno con cui simulare) compare l'elenco degli elementi già disegnati nel progetto: i muri (**Wall**) con la rispettiva altezza e le buche (**Holes**) con il rispettivo volume. Se non è stato ancora disegnato alcun elemento compare il messaggio "No ground modification found" (Nessuna modifica del terreno trovata) e si può proseguire senza modifiche.

Sotto l'elenco sono disponibili due pulsanti:

* **NEW WALL** (Nuovo muro): per disegnare un nuovo muro;
* **NEW HOLE** (Nuova buca): per disegnare una nuova buca.

Le modalità di disegno e i parametri di muri e buche sono descritti nella pagina [modifica-del-terreno-ground-modification.md](../modifica-del-terreno-ground-modification.md "mention").

{% hint style="warning" %}
Se la simulazione viene eseguita con muri e/o buche selezionati, nella cartella con il nome della simulazione, insieme ai risultati, viene posizionato anche il nuovo DTM modificato con le modifiche indicate (layer LIDAR\_RER\_ seguito dal nome della simulazione e dal suffisso .edited). Insieme al DTM modificato vengono creati anche i layer streams, watersheds.labels e bluespots.labels, calcolati sul nuovo DTM. Senza modifiche selezionate questi layer non vengono creati.
{% endhint %}

{% hint style="info" %}
Con la combinazione di tasti **CTRL+Z** si annulla l'ultima modifica effettuata sugli elementi disegnati (Undo, Annulla), mentre con **CTRL+Y** si ripristina ciò che era stato annullato (Redo, Ripristina). Muri e buche selezionati sulla mappa mostrano inoltre i comandi per spostarli, ruotarli, ridimensionarli ed eliminarli, descritti nella pagina indicata sopra.
{% endhint %}

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FHpgr2atAFCmZlFMcxW3N%2F02_Coastal_2-MODIFICATIONS.png?alt=media&#x26;token=622e3aac-d7ab-4f75-a6eb-cc437b27354d" alt=""><figcaption><p>2-MODIFICATIONS: selezione delle modifiche del terreno da simulare.</p></figcaption></figure>

</details>

<details>

<summary>Modello di Calcolo (3-MODEL)</summary>

In questa sezione del Wizard l'utente ha la possibilità di:

1. Selezionare il modello idraulico di Allagamento (Hazard), alla voce "Select the hydraulic model" (Selezionare il modello idraulico);
2. Attivare il calcolo del Danno Economico (Damage), alla voce "Select the damage model" (Selezionare il modello di danno), tramite l'interruttore **Apply damage** (Applica danno).

I modelli di allagamento Costiero disponibili sono:

[safer\_coast.md](../modelli-di-allagamento-hazard-saferplaces/safer_coast.md "mention") - Modello semplificato di allagamento costiero, che simula l'impatto del livello del mare estremo sulle aree costiere

[untrim.md](../modelli-di-allagamento-hazard-saferplaces/untrim.md "mention") - Modello Idrodinamico 2D più dettagliato, che considera la dinamica di propagazione dell'allagamento nel tempo

[swclone.md](../modelli-di-allagamento-hazard-saferplaces/swclone.md "mention") - Modello idrodinamico sperimentale (badge NEW), più veloce e performante, che lavora su una griglia fine e permette simulazioni ad alta risoluzione, considerando la dinamica di propagazione dell'allagamento nel tempo

Selezionando uno dei modelli compare il riquadro **Settings** (Impostazioni), in cui definire i parametri descritti nella sezione dedicata, più avanti in questa pagina.

L'attivazione del modello di calcolo del Danno Economico procede attivando l'interruttore "Apply damage" (Applica danno), che stima il danno economico a edifici e beni a partire dalla profondità dell'acqua simulata.

<figure><img src="../../.gitbook/assets/12_Costiero_3-MODEL_SWClone_selezione.png" alt=""><figcaption><p>3-MODEL: scelta del modello idraulico (SaferCoast, UnTrim e SWClone) e del modello di danno.</p></figcaption></figure>

</details>

<details>

<summary>Note (4-NOTE)</summary>

In questa sezione del Wizard, alla voce "Add a note to describe this simulation" (Aggiungere una nota per descrivere la simulazione), la piattaforma mostra la **Simulation Note** (Nota della simulazione) generata automaticamente a partire dalle impostazioni scelte. La nota riassume:

* il tipo di simulazione ("Coastal flooding", allagamento costiero) e l'utente che la esegue;
* il terreno (**Terrain**): il DEM utilizzato;
* il mare (**Sea**): il livello del mare estremo (ad esempio "Extreme sea level of 2.84 m");
* il modello (**Model**) con cui viene eseguito il calcolo (ad esempio "Computed with the 'safer\_coast' model").

L'utente, tramite il pulsante **EDIT NOTE** (Modifica nota), può aggiungere o togliere dettagli descrittivi alla nota, entro il limite di 1024 caratteri.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FwlwptQHPqmfwWEwuN6nB%2F04_Coastal_4-NOTE.png?alt=media&#x26;token=b10ab77b-ada1-48c7-bdf2-7ad97d9d2202" alt=""><figcaption><p>4-NOTE: nota automatica della simulazione e pulsante RUN.</p></figcaption></figure>

</details>

<details>

<summary>Definizione dei parametri del modello di calcolo, da definirsi in: Modello di calcolo (3-MODEL)</summary>

**Modello SaferCoast:** selezionando il modello SaferCoast il riquadro **Settings** (Impostazioni) propone due opzioni, inizialmente disattivate, che permettono di tenere conto della pendenza della spiaggia:

* **Enable Tan(α)** (Abilita Tan(α)): attiva la pendenza media della spiaggia, espressa come tangente dell'angolo α ("Tan(α) - mean angle of beach", valore iniziale 0.002). Se abilitata, tale pendenza sovrascrive il DEM dove il DEM è più basso. Questa opzione consente di attenuare l'avanzamento del livello del mare, ipotizzando un DTM virtuale pari al massimo tra il valore reale del DTM e il valore di un piano inclinato con pendenza α a partire dalla linea di costa (ref. [https://nhess.copernicus.org/articles/16/181/2016/](https://nhess.copernicus.org/articles/16/181/2016/));
* **Enable Cotg(β)** (Abilita Cotg(β)), alla voce **Metodo Perini**: attiva il parametro Cotg(β) (valore iniziale 0.002).

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FG2O2DHNUk4BR0IUN7Qzc%2F05_Coastal_3-MODEL_SaferCoast_impostazioni.png?alt=media&#x26;token=f6c72980-5e0c-4796-834c-d87aed041bdc" alt=""><figcaption><p><em>Impostazioni del modello SaferCoast: Tan(α) e Cotg(β).</em></p></figcaption></figure>

**Modello UnTrim:** se si sceglie il modello idrodinamico UnTrim, nel riquadro **Settings** (Impostazioni) è possibile scegliere un preset (Preset for Untrim simulation parameters, cioè parametri predefiniti di simulazione): **SLOW** (Lento), **MEDIUM** (Medio), **FAST** (Veloce) oppure **CUSTOM** (Personalizzato). Con CUSTOM i parametri si definiscono tramite gli slider seguenti:

* **tmax - Max time of simulation** (Durata massima della simulazione, in ore, da 1 h a 48 h; valore iniziale 10 h): selezionare una durata pari o superiore a quella dell'evento di livello del mare che si vuole simulare.
* **Manning Coefficient** (Coefficiente di Manning, adimensionale; valore iniziale 0.06): coefficiente di attrito uniforme ipotizzato nel dominio di calcolo. Il valore è indicato con la dicitura "smaller is faster" (un valore più piccolo rende il calcolo più veloce) e accompagnato dalla descrizione del tipo di superficie corrispondente (ad esempio "Rocky, mountain streams", torrenti rocciosi di montagna, intervallo 0.03-0.06). L'interruttore **Set Manning Coefficient** (Imposta il coefficiente di Manning) consente di definire il valore.
* **nl - The number of pixel for each element side** (Numero di pixel per ogni lato dell'elemento, da 5 a 100; valore iniziale 50): la cella di calcolo è formata da nl x nl pixel. Per esempio, scegliendo 50 con una risoluzione Lidar di 2 m si ottiene una cella di 100 m; la piattaforma riporta il numero totale di celle e la loro dimensione (ad esempio "Total of 990 grid cells of size 100m x 100m", cioè 990 celle di 100 m x 100 m). Per Lidar a risoluzione 1-2 m, si consigliano valori tra 20 e 50. La dimensione della cella influisce sul numero totale di celle, che a sua volta incide sul tempo di calcolo. Si consiglia di mantenere le celle sotto le 20.000 per tempi di calcolo gestibili (3 minuti per ogni ora di simulazione).
* **Delta T - Time simulation step** (Passo di integrazione numerico, da 6 secondi a 15 minuti; valore iniziale 30 secondi): un passo più piccolo rende la simulazione più precisa ma più lenta.
* **Ti - Time shoot interval** (Intervallo di tempo per gli output, da 1 minuto a 3 ore; valore iniziale 3600 secondi): definisce l'intervallo con cui vengono prodotti gli output. La piattaforma indica il numero di risultati ottenuti (ad esempio "A shoot of simulation is made every 3600s for a total of 10 shoots", cioè un salvataggio ogni 3600 secondi per un totale di 10 salvataggi).
* **Interpolation (IDW)** (Interpolazione IDW, ovvero Inverse Distance Weighting, pesatura inversa della distanza): l'interruttore **Apply interpolation** (Applica interpolazione), inizialmente disattivato, permette di interpolare i risultati della simulazione con questo metodo.

In fondo al riquadro un **Summary** (Riepilogo) riassume i parametri scelti (Tmax, Manning, nl, Delta T, Ti, Interpolation IDW e Damage model) e indica il **tempo previsto per la simulazione** ("Expected time for simulation", ad esempio 6 minuti). Il valore di Tmax può essere modificato anche direttamente dal riepilogo con i pulsanti + e -.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FrzJjCTQOzNVZbmahDxxV%2F06_Coastal_3-MODEL_UnTrim.png?alt=media&#x26;token=cb0647c9-694a-4578-98b6-5214e41c8fe4" alt=""><figcaption><p><em>Impostazioni del modello UnTrim: preset, parametri e riepilogo.</em></p></figcaption></figure>

**Modello SWClone:** il modello SWClone, un modello idrodinamico più veloce e performante che permette simulazioni ad alta risoluzione, propone gli stessi preset **SLOW** (Lento), **MEDIUM** (Medio), **FAST** (Veloce) e **CUSTOM** (Personalizzato). Il riquadro **Summary** (Riepilogo) riporta i parametri Tmax, Manning, nl, Delta T, Ti e Damage model; con il preset MEDIUM nello scenario costiero i valori sono Tmax 10 h, Manning 0.06, nl 5 pixel, Delta T 6 s e Ti 1500 s (24 salvataggi). La descrizione completa del modello è nella pagina [swclone.md](../modelli-di-allagamento-hazard-saferplaces/swclone.md "mention").

<figure><img src="../../.gitbook/assets/13_Costiero_3-MODEL_SWClone_impostazioni.png" alt=""><figcaption><p><em>impostazioni del modello SWClone e riepilogo dei parametri.</em></p></figcaption></figure>

</details>

<details>

<summary>Attivazione Calcolo del danno economico - DAMAGE</summary>

Nel passo "3-MODEL" della procedura guidata è possibile attivare il calcolo del danno economico per ogni edificio inserito, tramite l'interruttore **Apply damage** (Applica danno).

Il calcolo del danno economico viene eseguito inizialmente con le seguenti ipotesi:

1. Tutti gli edifici sono considerati residenziali, utilizzando una curva di vulnerabilità residenziale.
2. Valore dell'edificio fissato a 1000 euro/mq.

</details>

<details>

<summary>RUN SIMULAZIONE</summary>

Cliccando sul pulsante **RUN** (Esegui) dell'ultimo passo, 4-NOTE, l'utente attiva l'esecuzione della simulazione creata. Con il pulsante **BACK** (Indietro) si torna al passo precedente e con **CANCEL** (Annulla) si chiude il Wizard senza avviare la simulazione.\
Dopo il lancio, il Pannello di Controllo (Control Panel) visualizzerà l'esecuzione del processo con lo stato di avanzamento.

<img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FRHQ8uAFCmyiV7YV7yzir%2Fcontrol_panel.png?alt=media&#x26;token=93ca581b-471c-4ddb-b793-708c85ec6a20" alt="" data-size="original">

</details>
