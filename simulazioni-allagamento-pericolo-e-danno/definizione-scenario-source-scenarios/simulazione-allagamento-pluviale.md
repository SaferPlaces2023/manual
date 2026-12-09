# 🌧️ Simulazione Allagamento Pluviale

#### Procedura per la Simulazione di Allagamenti Pluviali

Questa sezione descrive il processo per eseguire una simulazione di allagamento pluviale, causato da eventi meteorici di pioggia intensa e di breve durata. Tali eventi generano criticità nella gestione del deflusso delle acque superficiali, causando allagamenti particolarmente intensi in aree urbane depresse, come sottopassi.

## RAINFALL - SIMULAZIONE ALLAGAMENTO PLUVIALE

Per avviare la procedura si apre la scheda **Source Scenarios** (Scenari sorgente) della barra laterale sinistra e si clicca sulla voce **RAINFALL** (Pioggia), che precede le voci **RIVER** (Fiume) e **COASTAL** (Costa).

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FASicjk6iKueV8KYnEOwA%2F01_pannello_source_scenarios_rainfall.jpg?alt=media&#x26;token=d7782e6b-48fa-424a-b645-d08ce8b011c4" alt=""><figcaption><p><em>Scheda Source Scenarios con le voci RAINFALL, RIVER e COASTAL.</em></p></figcaption></figure>

Il Wizard (procedura guidata) "Pluvial scenario" (Scenario pluviale) accompagna l'utente nella definizione dei dati e dei parametri di input attraverso sei passi: **1-RAIN** (Pioggia), **2-INFILTRATION** (Infiltrazione), **3-MODIFICATIONS** (Modifiche del terreno), **4-STORAGE** (Vasche di accumulo), **5-MODEL** (Modello) e **6-NOTE** (Note). I passi 3, 4, 5 e 6 sono facoltativi (Optional).

<details>

<summary>Nome Simulazione</summary>

In alto nel Wizard, accanto all'indicazione "Pluvial scenario" (Scenario pluviale), il campo **job name** (nome del lavoro) riporta il nome assegnato automaticamente alla simulazione (ad esempio RAIN155615). L'utente può modificarlo: si consiglia di utilizzare caratteri standard e numeri senza spazi o simboli.

</details>

<details>

<summary>Definizione e caratterizzazione dell'Evento Pluviale - “<em>Pluvial scenario</em>” (1-RAIN)</summary>

Il primo passo, **1-RAIN**, richiede la definizione e la caratterizzazione dell'evento di pioggia da simulare in termini di intensità e durata. Alla voce "Select the type of rainfall event" (Selezionare il tipo di evento di pioggia) sono disponibili due modalità:

1.  **UNIFORM RAINFALL** (Pioggia uniforme): intensità costante su tutta l'area del dominio attivato. Si definiscono due valori:

    * **Rainfall precipitation (distributed uniformly)** (Precipitazione distribuita in modo uniforme): intensità di pioggia in mm/h, con valore iniziale di 100 mm/h;
    * **Total duration of the rainfall event** (Durata totale dell'evento di pioggia): durata in ore (h), con valore iniziale di 1 h.

    La piattaforma calcola e mostra la quantità complessiva di pioggia alla voce **Total rain amount** (Quantità totale di pioggia), ad esempio 100.00 mm per 100 mm/h in 1 h. L'avanzamento al passo successivo è consentito solo con un valore di precipitazione maggiore di zero.
2. **NON-UNIFORM (draw)** (Non uniforme, da disegno): intensità variabile associata a uno o più poligoni disegnati dall'utente. Il riquadro mostra l'elenco degli eventi di pioggia disponibili e la quantità di pioggia degli eventi selezionati (**Rain from selected events** - Pioggia degli eventi selezionati). Se non è stato ancora disegnato alcun evento compare il messaggio "No rainfall events found" (Nessun evento di pioggia trovato). Per crearne uno si clicca sul pulsante **NEW** (Nuovo), che consente di disegnare l'area di pioggia con lo strumento "_Rain_" (Pioggia) presente anche nella [barra-superiore.md](../../saferplaces-interfaccia-gui-web/barra-superiore.md "mention").

{% hint style="warning" %}
La pioggia non uniforme è disponibile solo con il modello SaferRain, come indicato dall'avviso "Non-uniform rain is available only for the SaferRain model" (La pioggia non uniforme è disponibile solo per il modello SaferRain).
{% endhint %}

{% hint style="info" %}
**Modificare un evento di pioggia disegnato.** Oltre al menu del tasto destro, con le diverse voci di modifica, intorno al poligono selezionato (evidenziato in arancione) compaiono dei comandi: **Move** (Sposta, icona a croce in alto a sinistra), **Rotate** (Ruota, freccia circolare in alto), **Delete** (Elimina, cestino rosso in alto a destra, con richiesta di conferma), **Resize** (Ridimensiona, icona in basso a destra) e un cursore con cui si regolano i millimetri di pioggia. Con la combinazione di tasti **CTRL+Z** si annulla l'ultima modifica, anche l'eliminazione di un poligono (Undo, Annulla), mentre con **CTRL+Y** si ripristina ciò che era stato annullato (Redo, Ripristina).
{% endhint %}

<figure><img src="../../.gitbook/assets/05_Pioggia_comandi_intorno_alla_figura.png" alt=""><figcaption><p><em>poligono di pioggia selezionato con i comandi Move, Rotate, Delete, Resize e il cursore dei millimetri.</em></p></figcaption></figure>

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FkewDhBCDvNo0BHsmqX0r%2F03_rain_uniform_rainfall.jpg?alt=media&#x26;token=69c46cb2-3f7c-4289-be91-dc371ccae850" alt=""><figcaption><p>1-RAIN: pioggia uniforme (UNIFORM RAINFALL)</p></figcaption></figure>

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FETWHjEsep0Yv5QgJZX2P%2F04_rain_non_uniform_draw.jpg?alt=media&#x26;token=7cf1b49a-1e28-486b-9377-098a64c2b6a9" alt=""><figcaption><p><em>1-RAIN: pioggia non uniforme da disegno (NON-UNIFORM).</em></p></figcaption></figure>

</details>

<details>

<summary>Modello Infiltrazione del terreno (2-INFILTRATION)</summary>

Nel secondo passo si può attivare il modulo di infiltrazione nel terreno durante l'esecuzione della simulazione, tramite l'interruttore **Enable GreenAmpt Infiltration Model** (Attiva il modello di infiltrazione Green-Ampt), inizialmente disattivato.

Il Modulo di Infiltrazione si basa sul Modello Green-Ampt e utilizza dati di input dai layer definiti nello [step-3-tasso-di-infiltrazione-raster-geotiff.md](../../gemello-digitale-e-attivazione-nuovo-servizio/creazione-digital-twin-e-attivazione-del-servizio-nellarea-di-interesse/step-3-tasso-di-infiltrazione-raster-geotiff.md "mention") e [step-4-litologia-raster-geotiff.md](../../gemello-digitale-e-attivazione-nuovo-servizio/creazione-digital-twin-e-attivazione-del-servizio-nellarea-di-interesse/step-4-litologia-raster-geotiff.md "mention")

Quando il modello è attivo compare il riquadro **Select Infiltration Rate Layer** (Seleziona il layer del tasso di infiltrazione), con un menu a tendina per scegliere il layer da utilizzare (ad esempio inf\_rate, presente nel gruppo Digital Twin del pannello dei layer).

{% hint style="warning" %}
La piattaforma segnala che la disattivazione di GreenAmpt comporta l'ignoranza dell'informazione sulla durata della pioggia ("Disabling GreenAmpt will cause the rainfall duration information to be ignored").
{% endhint %}

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2F9oJue39E9fNIBLURgvPB%2F05_infiltration_greenampt_disattivato.jpg?alt=media&#x26;token=1fb4b9c5-1e9d-4c2e-9972-8bd87cadc5d5" alt=""><figcaption><p>2-INFILTRATION: modello GreenAmpt disattivato</p></figcaption></figure>

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FPQpZ3jdgjcfIGZHlUTfn%2F06_infiltration_greenampt_attivo.jpg?alt=media&#x26;token=c6124561-e301-4b5c-a4c5-8feeba3b6126" alt=""><figcaption><p><em>2-INFILTRATION: modello GreenAmpt attivo con la scelta del layer del tasso di infiltrazione.</em></p></figcaption></figure>

</details>

<details>

<summary>Modifiche del terreno (3-MODIFICATIONS)</summary>

Il terzo passo, facoltativo, permette di scegliere le modifiche del terreno (Ground Modification) da includere nella simulazione. Alla voce "Select ground modifications to simulate with" (Selezionare le modifiche del terreno con cui simulare) compare una scheda per ciascun elemento già disegnato nel progetto: i muri (**Wall**) con la rispettiva altezza (ad esempio "wall-1, 7,5 m") e le buche (**Holes**) con il rispettivo volume (ad esempio "hole-3, \~ 650'925 m³").

Sotto l'elenco sono disponibili tre pulsanti:

* **NEW WALL** (Nuovo muro): per disegnare un nuovo muro;
* **NEW HOLE** (Nuova buca): per disegnare una nuova buca;
* **DESELECT ALL** (Deseleziona tutto): per deselezionare tutti gli elementi.

Le modalità di disegno e i parametri di muri e buche sono descritti nella pagina [modifica-del-terreno-ground-modification.md](../modifica-del-terreno-ground-modification.md "mention").

{% hint style="warning" %}
Se la simulazione viene eseguita con muri e/o buche selezionati, nella cartella con il nome della simulazione, insieme ai risultati, viene posizionato anche il nuovo DTM modificato con le modifiche indicate (layer LIDAR\_RER\_ seguito dal nome della simulazione e dal suffisso .edited). Insieme al DTM modificato vengono creati anche i layer streams, watersheds.labels e bluespots.labels, calcolati sul nuovo DTM. Senza modifiche selezionate questi layer non vengono creati.
{% endhint %}

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FGwwP5403uWua20ryqeA9%2F07_modifications_ground_modifications.jpg?alt=media&#x26;token=9de0318f-d5fb-46c5-b333-b909fb282597" alt=""><figcaption><p><em>3-MODIFICATIONS: selezione dei muri e delle buche da simulare.</em></p></figcaption></figure>

</details>

<details>

<summary>Vasche di Accumulo (4-STORAGE)</summary>

Nella piattaforma SaferPlaces, come misura per mitigare il rischio, è possibile inserire Vasche di Accumulo (Storage Tanks) nel dominio di calcolo. Queste vasche aiutano a ridurre il volume d'acqua che inonda una specifica area o sotto-bacino durante la simulazione.

Gli Storage Tanks si possono posizionare come elementi puntiformi usando lo strumento "_Draw storage tank_" (Disegna vasca di accumulo), disponibile sia nel Wizard che nel pannello.

Per generare una Storage Tank si clicca su **NEW** (Nuovo). Questo permette di posizionare le vasche e assegnare a ognuna la capacità volumetrica in m³.

Nel riquadro "Select Storage Tanks to simulate with" (Selezionare le vasche di accumulo con cui simulare) compare una scheda per ciascuna vasca presente nel progetto, con il nome e la capacità (ad esempio "storagetank-1, 516.000 m³"). L'utente può selezionare o deselezionare le singole vasche; con **DESELECT ALL** (Deseleziona tutto) si deselezionano tutte le vasche selezionate.

{% hint style="info" %}
Con la combinazione di tasti **CTRL+Z** si annulla l'ultima modifica effettuata sulle vasche (Undo, Annulla), mentre con **CTRL+Y** si ripristina ciò che era stato annullato (Redo, Ripristina). Selezionando una vasca compare un cursore con cui si modifica la capacità volumetrica; la vasca si sposta trascinandola e si elimina dal menu del tasto destro (voce **Delete**, Elimina).
{% endhint %}

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FuDU5RC1oYpGoiZfmgHDe%2F08_storage_storage_tanks.jpg?alt=media&#x26;token=81d368eb-e5f0-4672-84ec-50ab3ca4584a" alt=""><figcaption><p>4-STORAGE: selezione delle vasche di accumulo</p></figcaption></figure>

</details>

<details>

<summary>Modello di calcolo (5-MODEL)</summary>

In questa sezione del Wizard l'utente ha la possibilità di:

1. Selezionare il modello idraulico di Allagamento (Hazard), alla voce "Select the hydraulic model" (Selezionare il modello idraulico);
2. Attivare il calcolo del Danno Economico (Damage), tramite l'interruttore **Apply damage** (Applica danno).

I modelli di allagamento Pluviale disponibili sono:

[safer\_rain.md](../modelli-di-allagamento-hazard-saferplaces/safer_rain.md "mention") - Modello semplificato di tipo raster-based filling and spilling, che riempie le depressioni descrivendo l'allagamento in condizioni di regime stazionario

[untrim.md](../modelli-di-allagamento-hazard-saferplaces/untrim.md "mention") - Modello Idrodinamico 2D più dettagliato, che considera la dinamica di propagazione dell'allagamento nel tempo

[swclone.md](../modelli-di-allagamento-hazard-saferplaces/swclone.md "mention") - Modello idrodinamico sperimentale (badge NEW), più veloce e performante, che lavora su una griglia fine e permette simulazioni ad alta risoluzione, considerando la dinamica di propagazione dell'allagamento nel tempo

Il modello SaferRain non prevede la definizione di ulteriori parametri.

Nel caso si selezioni il modello [untrim.md](../modelli-di-allagamento-hazard-saferplaces/untrim.md "mention") o [swclone.md](../modelli-di-allagamento-hazard-saferplaces/swclone.md "mention") compare il riquadro **Settings** (Impostazioni), in cui definire i parametri descritti nella sezione dedicata, più avanti in questa pagina.

L'attivazione del modello di calcolo del Danno Economico procede attivando l'interruttore "Apply damage" (Applica danno), che stima il danno economico a edifici e beni a partire dalla profondità dell'acqua simulata.

<figure><img src="../../.gitbook/assets/07_Pluviale_5-MODEL_SWClone_selezione.png" alt=""><figcaption><p>5-MODEL: scelta del modello idraulico (SaferRain, UnTrim, SWClone) e del modello di danno</p></figcaption></figure>

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FlKq5LvA7TeTPyI0p6Oeg%2F10_model_untrim_impostazioni.jpg?alt=media&#x26;token=929b5b6f-96e2-441b-939e-c46b08645b14" alt=""><figcaption><p>5-MODEL: impostazioni del modello UnTrim</p></figcaption></figure>

</details>

<details>

<summary>Note (6-NOTE)</summary>

In questa sezione del Wizard, alla voce "Add a note to describe this simulation" (Aggiungere una nota per descrivere la simulazione), la piattaforma mostra la **Simulation Note** (Nota della simulazione) generata automaticamente a partire dalle impostazioni scelte. La nota riassume:

* il tipo di simulazione (ad esempio "Rain flooding", allagamento pluviale) e l'utente che la esegue;
* il terreno (**Terrain**): il DEM utilizzato e l'elenco delle modifiche del terreno (muri e buche) con altezza o volume;
* l'acqua (**Water**): pioggia, durata, eventuale infiltrazione Green-Ampt con il layer utilizzato e vasche di accumulo con la rispettiva capacità;
* il modello (**Model**) con cui viene eseguito il calcolo.

L'utente, tramite il pulsante **EDIT NOTE** (Modifica nota), può aggiungere o togliere dettagli descrittivi alla nota, entro il limite di 1024 caratteri.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2Fqjex9PiIDIgRZGYKNzx9%2F13_note_run.jpg?alt=media&#x26;token=d05715d7-5fc5-4111-a7ae-1be474d76bd9" alt=""><figcaption><p>6-NOTE: nota automatica della simulazione e pulsante RUN</p></figcaption></figure>

</details>

<details>

<summary>Definizione dei parametri del modello di calcolo, da definirsi in: Modello di calcolo (5-MODEL)</summary>

**Modello SaferRain:** per il modello di calcolo SaferRain non è necessaria la definizione di ulteriori parametri: selezionandolo non compare alcun riquadro di impostazioni. Nelle simulazioni pluviali si attiva automaticamente il codice [safer\_rain.md](../modelli-di-allagamento-hazard-saferplaces/safer_rain.md "mention"), in cui non ci sono impostazioni da scegliere.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FIAOCbQ3U1Kxy4KCymBTj%2F12_model_saferrain_senza_impostazioni.jpg?alt=media&#x26;token=73d4a4d3-a6ee-444f-bad3-4f8c0fd09b0b" alt=""><figcaption><p><em>Selezione del modello SaferRain: nessuna impostazione richiesta.</em></p></figcaption></figure>

**Modello UnTrim:** se si sceglie il modello idrodinamico UnTrim, nel riquadro **Settings** (Impostazioni) è possibile scegliere un preset (Preset for Untrim simulation parameters, cioè parametri predefiniti di simulazione): **SLOW** (Lento), **MEDIUM** (Medio), **FAST** (Veloce) oppure **CUSTOM** (Personalizzato). Con CUSTOM i parametri si definiscono tramite gli slider seguenti:

* **tmax - Max time of simulation** (Durata massima della simulazione, in ore, da 1 h a 48 h; valore iniziale 2 h): selezionare una durata pari o superiore all'evento di pioggia; ad esempio, se la pioggia dura 2 ore, la simulazione deve essere di almeno 2 ore.
* **Manning Coefficient** (Coefficiente di Manning, adimensionale; valore iniziale 0.06): coefficiente di attrito uniforme ipotizzato nel dominio di calcolo. Il valore è indicato con la dicitura "smaller is faster" (un valore più piccolo rende il calcolo più veloce) e accompagnato dalla descrizione del tipo di superficie corrispondente (ad esempio "Rocky, mountain streams", torrenti rocciosi di montagna, intervallo 0.03-0.06). L'interruttore **Set Manning Coefficient** (Imposta il coefficiente di Manning) consente di definire il valore.
* **nl - The number of pixel for each element side** (Numero di pixel per ogni lato dell'elemento, da 5 a 100; valore iniziale 50): la cella di calcolo è formata da nl x nl pixel. Per esempio, scegliendo 50 con una risoluzione Lidar di 2 m si ottiene una cella di 100 m; la piattaforma riporta il numero totale di celle e la loro dimensione (ad esempio "Total of 806 grid cells of size 100m x 100m", cioè 806 celle di 100 m x 100 m). Per Lidar a risoluzione 1-2 m, si consigliano valori tra 20 e 50. La dimensione della cella influisce sul numero totale di celle, che a sua volta incide sul tempo di calcolo. Si consiglia di mantenere le celle sotto le 20.000 per tempi di calcolo gestibili (3 minuti per ogni ora di simulazione).
* **Delta T - Time simulation step** (Passo di integrazione numerico, da 6 secondi a 15 minuti; valore iniziale 30 secondi): un passo più piccolo rende la simulazione più precisa ma più lenta.
* **Ti - Time shoot interval** (Intervallo di tempo per gli output, da 1 minuto a 3 ore; valore iniziale 3600 secondi): definisce l'intervallo con cui vengono prodotti gli output. La piattaforma indica il numero di risultati ottenuti (ad esempio "A shoot of simulation is made every 3600s for a total of 2 shoots", cioè un salvataggio ogni 3600 secondi per un totale di 2 salvataggi).
* **Interpolation (IDW)** (Interpolazione IDW, ovvero Inverse Distance Weighting, pesatura inversa della distanza): l'interruttore **Apply interpolation** (Applica interpolazione) permette di interpolare i risultati della simulazione con questo metodo.

In fondo al riquadro un **Summary** (Riepilogo) riassume i parametri scelti (Tmax, Manning, nl, Delta T, Ti, Interpolation IDW e Damage model) e indica il **tempo previsto per la simulazione** ("Expected time for simulation", ad esempio 2 minuti). Il valore di Tmax può essere modificato anche direttamente dal riepilogo con i pulsanti + e -.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FlWWTHewQvbV43cDrnNpj%2F11_model_untrim_idw_riepilogo.jpg?alt=media&#x26;token=60b58acf-17e3-4f7a-8ca4-085c569db2c5" alt=""><figcaption><p><em>Impostazioni del modello UnTrim: interpolazione IDW e riepilogo dei parametri.</em></p></figcaption></figure>

**Modello SWClone:** il modello SWClone, un modello idrodinamico più veloce e performante che permette simulazioni ad alta risoluzione, propone gli stessi preset **SLOW** (Lento), **MEDIUM** (Medio), **FAST** (Veloce) e **CUSTOM** (Personalizzato). Il riquadro **Summary** (Riepilogo) riporta i parametri Tmax, Manning, nl, Delta T, Ti e Damage model; con il preset MEDIUM i valori sono Tmax 2 h, Manning 0.06, nl 5 pixel, Delta T 6 s e Ti 300 s (24 salvataggi). La descrizione completa del modello è nella pagina [swclone.md](../modelli-di-allagamento-hazard-saferplaces/swclone.md "mention").

<figure><img src="../../.gitbook/assets/08_Pluviale_5-MODEL_SWClone_impostazioni.png" alt=""><figcaption><p><em>impostazioni del modello SWClone e riepilogo dei parametri.</em></p></figcaption></figure>

</details>

<details>

<summary>Attivazione Calcolo del danno economico - DAMAGE</summary>

Nel passo "5-MODEL" della procedura guidata è possibile attivare il calcolo del danno economico per ogni edificio inserito, tramite l'interruttore **Apply damage** (Applica danno).

Il calcolo del danno economico viene eseguito inizialmente con le seguenti ipotesi:

1. Tutti gli edifici sono considerati residenziali, utilizzando una curva di vulnerabilità residenziale.
2. Valore dell'edificio fissato a 1000 euro/mq.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FHqz5Ws46AdkCwGPMalBE%2Fdamage.png?alt=media&#x26;token=6834ce0a-0e49-4207-a312-e5e931445960" alt=""><figcaption><p>scelta del calcolo del danno</p></figcaption></figure>

</details>

<details>

<summary>RUN SIMULAZIONE</summary>

Cliccando sul pulsante **RUN** (Esegui) dell'ultimo passo, 6-NOTE, l'utente attiva l'esecuzione della simulazione creata. Con il pulsante **BACK** (Indietro) si torna al passo precedente e con **CANCEL** (Annulla) si chiude il Wizard senza avviare la simulazione.\
Dopo il lancio, il Pannello di Controllo visualizzerà l'esecuzione del processo con lo stato di avanzamento.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FYKkDRZittbpv1xBWAaz4%2FRUN.png?alt=media&#x26;token=980f8786-f45f-4ebc-aa25-0b286df38c35" alt=""><figcaption><p>Run Simulazione</p></figcaption></figure>

</details>

##
