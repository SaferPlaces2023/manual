# 💦 Simulazione Allagamento Fluviale

_Dal menu "Source Scenarios" (Scenari sorgente), selezionando la voce "RIVER" (Fluviale)_, è possibile definire e generare uno scenario di allagamento fluviale. Questo può derivare da un rilascio volumetrico, una rottura arginale o sormonto (overtopping), con la fuoriuscita di un flusso o volume d'acqua entro un intervallo di tempo specifico.

I rilasci sono identificati come Sorgenti Puntiformi e possono essere definiti posizionandoli lungo gli argini del tratto fluviale oggetto della simulazione.

{% hint style="danger" %}
Durante la localizzazione delle sorgenti di rilascio volumetrico, **è fondamentale evitare di posizionare il punto sorgente all'interno del sotto-bacino del corso d'acqua**.

Così facendo, il rilascio volumetrico influenzerà solo il corso del fiume, senza provocare allagamenti a valle.

Per individuare con precisione il punto di rilascio, è possibile attivare il layer watershed.labels nel gruppo "Bluespots" presente nella [barra-laterale-destra.md](../../saferplaces-interfaccia-gui-web/barra-laterale-destra.md "mention").

Questo layer suddivide il dominio di calcolo in sotto-bacini idrologici e aiuta a determinare in quale bacino il rilascio volumetrico causerà inondazioni.
{% endhint %}

<figure><img src="../../.gitbook/assets/watershed.png" alt=""><figcaption><p>Visualizzazione del layer watershed.labels</p></figcaption></figure>

## RIVER: - SIMULAZIONE ALLAGAMENTO FLUVIALE

La procedura guidata - Wizard si articola in cinque step: RIVER EVENTS (Eventi fluviali), GROUND MODIFICATIONS (Modifiche del terreno, facoltativo), STORAGE (Vasche di accumulo, facoltativo), MODEL (Modello) e NOTE (Note). Lo step in corso è evidenziato nella barra di avanzamento in alto, e con i pulsanti BACK (Indietro) e NEXT (Avanti) è possibile spostarsi tra uno step e l'altro.

<details>

<summary>Nome Simulazione</summary>

Nella parte alta del Wizard, accanto alla dicitura "Fluvial scenario" (Scenario fluviale), si trova il campo "job name" (nome del lavoro), compilato automaticamente con un nome composto dalla sigla RIVER seguita da un numero. Il nome assegnato automaticamente alla simulazione può essere modificato. Si consiglia di utilizzare caratteri standard e numeri senza spazi o simboli.

<figure><img src="../../.gitbook/assets/job_name.png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>Definizione e caratterizzazione dell'evento Fluviale - "RIVER EVENTS" (Eventi fluviali) - Step 1</summary>

Il primo step riguarda l'identificazione e la caratterizzazione della localizzazione, dell'intensità e della durata dell'evento di rilascio fluviale da simulare.

Nel riquadro "Select River Points to simulate" (Seleziona i punti fluviali da simulare) sono elencati gli eventi di rilascio fluviale già definiti nel progetto. Ogni evento è rappresentato da una scheda che riporta il nome (ad esempio riverevent-1), il volume d'acqua rilasciato in m³ e una miniatura dell'idrogramma di rilascio, cioè dell'andamento del volume nel tempo. Se il volume del punto non è ancora stato definito, al posto del volume la scheda riporta la dicitura "Volume required" (Volume richiesto). Le schede selezionate sono evidenziate e la dicitura "Total volume selected" (Volume totale selezionato) riporta la somma dei volumi degli eventi selezionati. Con il pulsante "DESELECT ALL" (Deseleziona tutto) si deselezionano tutti gli eventi; quando nessuna scheda è selezionata, lo stesso pulsante diventa "USE ALL" (Usa tutti) e permette di selezionarle tutte.

È possibile generare e localizzare molteplici eventi di rilascio fluviale, determinati da Rottura Arginale o Sormonto Arginale, utilizzando il pulsante "NEW" (Nuovo), che attiva lo strumento River sulla mappa.

L'uso dello strumento è descritto nel paragrafo "**Strumento River - Definizione dei punti di rilascio fluviale**", più avanti in questa pagina.

<figure><img src="../../.gitbook/assets/01_Wizard_step1_River_events.jpg" alt=""><figcaption><p>Step 1 - RIVER EVENTS (Eventi fluviali)</p></figcaption></figure>

Ogni punto di rilascio ha un proprio volume e una propria durata: non è necessario che tutti i punti abbiano la stessa durata. Per ciascun punto, la durata in ore (h) e la distribuzione oraria del volume si definiscono con la funzione di rilascio personalizzata, descritta nel paragrafo dedicato.

</details>

<details>

<summary>Modifiche del Terreno - "GROUND MODIFICATIONS" (Modifiche del terreno) - Step 2 (facoltativo)</summary>

Il secondo step è facoltativo (Optional) e consente di includere nella simulazione le modifiche del terreno definite nel progetto, ad esempio muri o scavi che modificano il percorso dell'acqua.

Nel riquadro "Select ground modifications to simulate with" (Seleziona le modifiche del terreno da utilizzare nella simulazione) sono elencate le modifiche presenti, ciascuna con il proprio nome e la propria misura: per un muro l'altezza in metri (ad esempio wall-1, 7,5 m), per una buca il volume in m³ (ad esempio hole-3). Le modifiche selezionate sono evidenziate.

I pulsanti disponibili sono:

* **NEW WALL** (Nuovo muro): consente di inserire un nuovo muro.
* **NEW HOLE** (Nuova buca): consente di inserire una nuova buca.
* **DESELECT ALL** (Deseleziona tutto): deseleziona tutte le modifiche del terreno.

<figure><img src="../../.gitbook/assets/02_Wizard_step2_Ground_modifications.jpg" alt=""><figcaption><p>Step 2 - "GROUND MODIFICATIONS" (Modifiche del terreno)</p></figcaption></figure>

Per approfondimenti si rimanda alla pagina [modifica-del-terreno-ground-modification.md](../modifica-del-terreno-ground-modification.md "mention").

</details>

<details>

<summary>Vasche di Accumulo - "STORAGE" (Vasche di accumulo) - Step 3 (facoltativo)</summary>

Nella piattaforma SaferPlaces, come misura per mitigare il rischio, è possibile inserire Vasche di Accumulo (Storage Tanks) nel dominio di calcolo. Queste vasche aiutano a ridurre il volume d'acqua che inonda una specifica area o sotto-bacino durante la simulazione.

Il terzo step è facoltativo (Optional).

Gli Storage Tanks si possono posizionare come elementi puntiformi usando lo strumento "_Draw storage tank_" (Disegna vasca di accumulo), disponibile sia nel Wizard che nel pannello.

Per generare una Storage Tank, cliccare su "NEW" (Nuovo). Questo permette di posizionare le vasche e assegnare a ognuna la capacità volumetrica in m³.

Nel riquadro "Select Storage Tanks to simulate with" (Seleziona le vasche di accumulo da utilizzare nella simulazione), le Vasche di Accumulo presenti sono rappresentate da schede che riportano il nome (ad esempio storagetank-1) e la capacità in m³, e possono essere selezionate o deselezionate. Con "DESELECT ALL" (Deseleziona tutto) si deselezionano tutte le vasche selezionate.

<figure><img src="../../.gitbook/assets/03_Wizard_step3_Storage.jpg" alt=""><figcaption><p>Step 3 - "STORAGE" (Vasche di accumulo)</p></figcaption></figure>

</details>

<details>

<summary>Modello di Calcolo - "MODEL" (Modello) - Step 4</summary>

In questo step del Wizard è possibile:

1. Selezionare il modello idraulico di Allagamento (Hazard) nel riquadro "Select the hydraulic model" (Seleziona il modello idraulico)
2. Attivare il calcolo del Danno Economico (Damage) nel riquadro "Select the damage model" (Seleziona il modello di danno)

I modelli di allagamento disponibili per le simulazioni fluviali sono:

[safer\_rain.md](../modelli-di-allagamento-hazard-saferplaces/safer_rain.md "mention") (SaferRain) - Modello semplificato che riempie le depressioni del terreno, descrivendo l'allagamento a regime (filling and spilling)

[untrim.md](../modelli-di-allagamento-hazard-saferplaces/untrim.md "mention") (UnTrim) - Modello idrodinamico più dettagliato, che considera la dinamica di propagazione dell'allagamento nel tempo

Nel caso si selezioni il modello [untrim.md](../modelli-di-allagamento-hazard-saferplaces/untrim.md "mention") compare la sezione "Settings" (Impostazioni), nella quale occorre definire i parametri della simulazione. È possibile scegliere uno dei preset "SLOW" (Lento), "MEDIUM" (Medio) o "FAST" (Veloce), che impostano automaticamente i parametri, oppure "CUSTOM" (Personalizzato) per impostarli manualmente tramite i seguenti slider:

* Slider - Durata della Simulazione in ore (h) - Tmax - Max time of simulation (Tempo massimo di simulazione)
* Slider - Coefficiente di scabrezza Manning - Manning Coefficient (Coefficiente di Manning)
* Slider - Cella di calcolo in numero di pixel - nl - The number of pixel for each element side (Numero di pixel per ciascun lato dell'elemento)
* Slider - Tempo di integrazione numerico - Delta T - Time simulation step (Passo di simulazione)
* Slider - Frequenza di stampa degli output - Ti - Time shoot interval (Intervallo di salvataggio dei risultati)

In fondo alla sezione, il riquadro "Summary" (Riepilogo) mostra i valori impostati e il "Expected time for simulation" (Tempo di simulazione previsto).

<figure><img src="../../.gitbook/assets/07_Wizard_step4_SaferRain.jpg" alt=""><figcaption><p>Step 4 - MODEL (Modello) - Saferplaces</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/04_Wizard_step4_Model_UnTrim.jpg" alt=""><figcaption><p>Step 4 - MODEL (Modello) - UNTRIM</p></figcaption></figure>

L'attivazione del modello di calcolo del Danno Economico avviene portando su "on" l'interruttore "Apply damage" (Applica danno)

<figure><img src="../../.gitbook/assets/rain_fluvial.png" alt=""><figcaption><p>Aplly damage</p></figcaption></figure>

</details>

<details>

<summary>Definizione dei parametri del modello di calcolo</summary>

**Modello SaferRain:**

Selezionando il modello SaferRain non sono necessari ulteriori parametri: non compare la sezione "Settings" (Impostazioni) e resta disponibile soltanto l'interruttore "Apply damage" (Applica danno).

<figure><img src="../../.gitbook/assets/07_Wizard_step4_SaferRain (1).jpg" alt=""><figcaption><p>seleziona modello - SaferRain</p></figcaption></figure>

**Modello UNTRIM:** Se si sceglie il modello idrodinamico UnTrim, nel riquadro "Settings" (Impostazioni) è possibile scegliere un preset ("Preset for Untrim simulation parameters", cioè parametri predefiniti di simulazione): **SLOW** (Lento), **MEDIUM** (Medio), **FAST** (Veloce) oppure **CUSTOM** (Personalizzato).

Scegliendo SLOW, MEDIUM o FAST i parametri vengono impostati automaticamente e riportati nel riquadro "Summary" (Riepilogo).

All'apertura del Wizard è selezionato CUSTOM, con i valori iniziali indicati di seguito, che possono essere modificati tramite gli slider:

* **Tmax - Durata della Simulazione (ore):** Slider da 1 h a 48 h, con valore iniziale di 2 h; il valore può essere modificato anche con i pulsanti − e + presenti nel riquadro "Summary" (Riepilogo). Selezionare una durata pari o superiore alla durata dell'evento fluviale, cioè del rilascio più lungo; ad esempio, se il rilascio più lungo dura 2 ore, la simulazione deve essere di almeno 2 ore.
* **Manning Coefficient - Coefficiente di Manning (adimensionale):** Un coefficiente di attrito uniforme ipotizzato nel dominio di calcolo. Il valore iniziale è 0.06 ("smaller is faster": un valore più piccolo rende il calcolo più veloce). Attivando l'interruttore "Set Manning Coefficient" (Imposta il coefficiente di Manning) è possibile modificare il valore; sotto lo slider compare la descrizione del tipo di superficie corrispondente (ad esempio "Rocky, mountain streams", torrenti rocciosi di montagna, con valori tra 0.03 e 0.06).
* **nl - Numero di pixel per ciascun lato dell'elemento (pixel):** Slider da 5 a 100, con valore iniziale di 50. Per esempio, scegliendo 50 con una risoluzione Lidar di 2 m si ottiene una cella di 100 m. Per Lidar a risoluzione 1-2 m, si consigliano valori tra 20 e 50. La dimensione della cella influisce sul numero totale di celle, indicato sotto lo slider, che a sua volta incide sul tempo di calcolo. Si consiglia di mantenere le celle sotto le 20.000 per tempi di calcolo gestibili (3 minuti per ogni ora di simulazione).
* **Delta T - Passo di Integrazione Numerico (sec):** Slider da 6 secondi a 15 minuti, con valore iniziale di 30 secondi. Un passo più piccolo rende la simulazione più precisa ma più lenta.
* **Ti - Intervallo di Tempo per gli Output (sec):** Slider da 1 minuto a 3 ore, con valore iniziale di 3600 secondi. Definisce l'intervallo per la produzione degli output; sotto lo slider è indicato il numero totale di risultati prodotti.
* **Apply interpolation (Applica interpolazione):** Interruttore, inizialmente disattivato, che consente di interpolare i risultati della simulazione con il metodo IDW (Inverse Distance Weighting, interpolazione a distanza inversa pesata).

<figure><img src="../../.gitbook/assets/05_Wizard_step4_UnTrim_Settings.jpg" alt=""><figcaption><p>Settings" (Impostazioni) - modello UNTRIM</p></figcaption></figure>

</details>

<details>

<summary>Attivazione Calcolo del Danno Economico - DAMAGE</summary>

Il calcolo del danno economico viene eseguito inizialmente con le seguenti ipotesi:

* Tutti gli edifici sono considerati residenziali, utilizzando una curva di vulnerabilità residenziale.
* Valore dell'edificio fissato a 1000 euro/mq.

Nello step "MODEL" (Modello) del Wizard, portando su "on" l'interruttore "Apply damage" (Applica danno), è possibile attivare il calcolo del danno economico per ogni edificio inserito: il danno viene stimato a partire dalla profondità dell'allagamento simulata.

<figure><img src="../../.gitbook/assets/rain_fluvial (1).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>Inserimento metadati e descrizione della simulazione generata - "NOTE" (Note) - Step 5</summary>

Nell'ultimo step, "Add a note to describe this simulation" (Aggiungi una nota per descrivere questa simulazione), viene mostrata una nota riassuntiva generata automaticamente a partire dalle impostazioni della simulazione. La nota riporta il tipo di evento, l'utente, il terreno (modello digitale del terreno utilizzato, argini e modifiche del terreno), l'acqua (volume rilasciato, punti di rilascio e vasche di accumulo), il modello utilizzato e i parametri della simulazione.

Cliccando sul pulsante "EDIT NOTE" (Modifica nota) è possibile modificare il testo della nota e inserire metadati e dettagli descrittivi della simulazione appena creata (massimo 1024 caratteri).

<figure><img src="../../.gitbook/assets/08_Wizard_step5_Note.jpg" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>RUN SIMULAZIONE</summary>

Cliccando sul pulsante "RUN" (Esegui), posizionato in basso a destra nell'ultimo step, si attiva l'esecuzione della simulazione creata.\
Dopo il lancio, il Pannello di Controllo visualizzerà l'esecuzione del processo con lo stato di avanzamento.

<figure><img src="../../.gitbook/assets/fluviale_run.png" alt=""><figcaption><p>Run Simulazione fluviale</p></figcaption></figure>

</details>

### Strumento River - Definizione dei punti di rilascio fluviale

Lo strumento River consente di posizionare sulla mappa i punti di rilascio fluviale, che rappresentano le brecce o i sormonti arginali, e di definirne volume e durata. Si attiva dallo step 1 del Wizard, cliccando sul pulsante "NEW" (Nuovo).

#### Attivazione e posizionamento dei punti

Se nel progetto non sono ancora presenti punti di rilascio, lo step 1 del Wizard riporta la dicitura "No river point found" (Nessun punto fluviale trovato) e il solo pulsante "NEW" (Nuovo).

<figure><img src="../../.gitbook/assets/01_Wizard_step1_nessun_punto (1).jpg" alt=""><figcaption><p><em>Step 1 - RIVER EVENTS (Eventi fluviali) senza punti di rilascio: "No river point found" (Nessun punto fluviale trovato)</em></p></figcaption></figure>

Dopo avere cliccato su "NEW" (Nuovo), il Wizard si chiude temporaneamente e lo strumento River risulta attivo sulla mappa. Accanto al cursore compare un punto con tre punti interrogativi ("???") e l'indicazione "0m³": rappresenta il nuovo punto di rilascio, non ancora posizionato. In basso a sinistra compare il suggerimento "Click to place | Esc to exit" (Cliccare per posizionare | Esc per uscire), mentre nel pannello "Source Scenarios" (Scenari sorgente) compare il pulsante "BACK TO WIZARD" (Torna al Wizard), ripetuto anche da un banner in basso a sinistra.

<figure><img src="../../.gitbook/assets/02_Dopo_NEW_punto_interrogativo (1).jpg" alt=""><figcaption><p><em>Strumento River attivo - il punto con i tre punti interrogativi ("???") indica che il punto di rilascio non è ancora stato posizionato</em></p></figcaption></figure>

Cliccando sulla mappa si posiziona il punto di rilascio. Il punto è salvato automaticamente, come conferma il messaggio "Features saved successfully" (Elementi salvati correttamente), e riceve un nome progressivo (riverevent-1, riverevent-2, ...) e un volume iniziale di 0 m³. Sulla mappa è rappresentato da un cerchio con l'indicazione del volume. Subito dopo l'inserimento il punto è selezionato e appare evidenziato in arancione.

<figure><img src="../../.gitbook/assets/03_Punto_posizionato_arancione_0m3 (1).jpg" alt=""><figcaption><p><em>Punto di rilascio appena posizionato - il colore arancione indica che il punto è selezionato; il volume iniziale è di 0 m³</em></p></figcaption></figure>

Il volume del punto si imposta dal menu delle opzioni, descritto nel paragrafo successivo. Finché il volume non è stato definito, nello step 1 del Wizard la scheda del punto riporta la dicitura "Volume required" (Volume richiesto).

Quando il punto non è più selezionato, ad esempio dopo avere chiuso il menu delle opzioni, il colore diventa azzurro e la scritta riporta il volume impostato (ad esempio 16.000m³). In sintesi:

* **arancione**: punto selezionato;
* **azzurro**: punto non selezionato.

<figure><img src="../../.gitbook/assets/06_Punto_azzurro_16000m3_deselezionato (1).jpg" alt=""><figcaption><p><em>Punto di rilascio non selezionato - il colore azzurro e la scritta riportano il volume impostato (16.000 m³)</em></p></figcaption></figure>

Per gestire i punti già inseriti sono disponibili i seguenti comandi, riportati anche nei suggerimenti in basso a sinistra e accanto al cursore:

* **Drag** (Trascinamento): trascinando un punto si sposta sulla mappa ("Drag to move", Trascinare per spostare).
* **Right-click** (Clic destro): cliccando con il tasto destro su un punto si apre il menu delle opzioni, descritto di seguito ("Right-click for options", Clic destro per le opzioni).
* **Click** (Clic): cliccando su un punto lo si seleziona ("Click to select", Cliccare per selezionare).
* **Shift**: tenendo premuto il tasto Shift si selezionano più punti; con Shift + trascinamento (Shift + Drag) si seleziona un'area.

Per aggiungere altri punti si utilizza la voce "New" (Nuovo) del menu delle opzioni e si clicca poi sulla mappa nella posizione desiderata.

{% hint style="warning" %}
Quando lo strumento è in modalità di posizionamento ("Click to place"), un clic sulla mappa inserisce sempre un nuovo punto, anche se eseguito con il tasto destro. Per aprire il menu di un punto già presente senza inserirne altri, si consiglia di premere prima il tasto Esc.
{% endhint %}

#### Menu delle opzioni del punto

Cliccando con il tasto destro su un punto si apre il menu delle opzioni, che riporta:

* il nome del punto (ad esempio riverevent-1), accanto al quale è presente l'icona a matita (Edit, Modifica), che permette di rinominare il punto: cliccando sulla matita il nome diventa modificabile e, dopo avere digitato il nuovo nome, lo si conferma cliccando sul segno di spunta;
* l'anteprima dell'idrogramma di rilascio: un grafico a barre con le ore sull'asse orizzontale e il volume rilasciato in ciascuna ora sull'asse verticale; finché il volume è pari a 0 m³ l'anteprima è vuota;
* **New** (Nuovo): aggiunge un nuovo punto di rilascio, da posizionare cliccando sulla mappa;
* **Delete** (Elimina): elimina soltanto il punto selezionato, dopo la richiesta di conferma "Are you sure to delete the selected feature?" (Eliminare l'elemento selezionato?) con i pulsanti CANCEL (Annulla) e OK; l'eliminazione è confermata dal messaggio "Features deleted successfully" (Elementi eliminati correttamente);
* **Clear** (Cancella tutto): elimina tutti i punti di rilascio presenti; se ne è presente uno solo, elimina quello;
* il volume del rilascio in m³, definibile tramite la casella di testo con i pulsanti − e +, oppure tramite lo slider "The river overflow volume in m³" (Volume di esondazione del fiume in m³);
* il comando **Custom release function** (Funzione di rilascio personalizzata), che apre la finestra "Release Hydrograph" (Idrogramma di rilascio) descritta di seguito.

<figure><img src="../../.gitbook/assets/04_Menu_clic_destro_volume_0 (1).jpg" alt=""><figcaption><p> <em>Menu delle opzioni di un punto appena inserito - volume pari a 0 m³ e anteprima dell'idrogramma vuota</em></p></figcaption></figure>

Digitando un volume nella casella (ad esempio 16000), l'anteprima mostra una barra unica, relativa a 1 ora, con l'indicazione del volume ("16k m³"), e lo slider si sposta di conseguenza. Il volume è salvato automaticamente ("Features saved successfully").

<figure><img src="../../.gitbook/assets/05_Menu_volume_16000_anteprima (1).jpg" alt=""><figcaption><p><em>Menu delle opzioni - volume di 16.000 m³ e anteprima dell'idrogramma con una barra relativa a 1 ora</em></p></figcaption></figure>

Se il clic destro è eseguito in un punto della mappa in cui non è presente alcun punto, il menu si apre con i comandi "Delete" (Elimina), il volume e "Custom release function" (Funzione di rilascio personalizzata) disattivati (in grigio); restano utilizzabili "New" (Nuovo) e "Clear" (Cancella tutto).

<figure><img src="../../.gitbook/assets/11_Menu_senza_punto_selezionato.jpg" alt=""><figcaption><p><em>Menu delle opzioni aperto fuori da un punto - i comandi che richiedono un punto selezionato sono disattivati</em></p></figcaption></figure>

<figure><img src="../../.gitbook/assets/12_Conferma_eliminazione_punto.jpg" alt=""><figcaption><p><em>Delete (Elimina) - richiesta di conferma dell'eliminazione del punto</em></p></figcaption></figure>

#### Funzione di rilascio personalizzata - Release Hydrograph (Idrogramma di rilascio)

La finestra "Release Hydrograph" permette di definire come il volume si distribuisce nel tempo, ora per ora, e quindi la durata del rilascio del singolo punto. In alto sono selezionabili due modalità, "Uniform Release Volume" (Volume di rilascio uniforme) e "Breach Formula" (Formula di rottura). Con i pulsanti "APPLY" (Applica) e "CANCEL" (Annulla), in basso a destra, si confermano o si annullano le modifiche.

**Uniform Release Volume (Volume di rilascio uniforme):** il volume totale viene assegnato direttamente. Sono presenti:

* **Total Volume (m³)** (Volume totale): volume complessivo del rilascio;
* **Hours Entered** (Ore inserite): durata del rilascio in ore, inizialmente pari a 1. Modificando il valore, il volume totale viene distribuito in parti uguali sulle ore indicate (ad esempio 5000 m³ su 3 ore: 1667, 1667 e 1666 m³);
* **+ Hours** (+ Ore): aggiunge un'ora all'idrogramma, inizialmente con volume pari a 0;
* tre pulsanti per generare l'andamento del rilascio: **Generate uniform release** (Genera rilascio uniforme), che distribuisce il volume in parti uguali sulle ore; **Generate decreasing release** (Genera rilascio decrescente), che distribuisce il volume con valori che diminuiscono ora dopo ora (ad esempio 6000 m³ su 6 ore: 1715, 1429, 1143, 857, 571 e 285 m³); **Generate typical breach release** (Genera rilascio tipico di rottura), che genera un andamento tipico di una rottura arginale;
* il grafico a barre dell'idrogramma, in cui è possibile trascinare la sommità di una barra per modificare il volume rilasciato in quell'ora ("Drag the top of a bar to modify the hourly release");
* la tabella **Hourly Volume Recap** (Riepilogo dei volumi orari), con il volume di ciascuna ora, modificabile direttamente, e il **Total Volume** (Volume totale).

Aprendo la finestra per un punto con volume già impostato (ad esempio 16.000 m³), il volume è assegnato interamente alla prima ora.

<figure><img src="../../.gitbook/assets/07_Release_Hydrograph_16000_1h.jpg" alt=""><figcaption><p>apertura iniziale</p></figcaption></figure>

Suddividendo il rilascio in più ore è possibile scegliere  le tre opzioni

* **Generate uniform release** (Genera rilascio uniforme),&#x20;
* &#x20;**Generate decreasing release** (Genera rilascio decrescente),&#x20;
* &#x20;**Generate typical breach release** (Genera rilascio tipico di rottura)

<figure><img src="../../.gitbook/assets/13_Release_Hydrograph_uniforme_3h.jpg" alt=""><figcaption><p><strong>Generate uniform release</strong> (Genera rilascio uniforme)</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/14_Release_Hydrograph_decrescente_6h.jpg" alt=""><figcaption><p><strong>Generate decreasing release</strong> (Genera rilascio decrescente)</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/unif_breach.png" alt=""><figcaption><p><strong>Generate typical breach release</strong> (Genera rilascio tipico di rottura)</p></figcaption></figure>

Con il pulsante "APPLY" (Applica) la finestra si chiude e l'anteprima nel menu delle opzioni del punto si aggiorna, mostrando una barra per ciascuna ora con la relativa altezza.

**Breach Formula (Formula di rottura):** il volume viene calcolato a partire dalle caratteristiche della breccia. I campi sono:

* **Breach Depth (m)** (Profondità della breccia): altezza dell'acqua sul fondo della breccia; una profondità maggiore aumenta la portata specifica;
* **Peak Discharge (m³/s)** (Portata di picco): portata massima del fiume a monte della breccia;
* **Channel Width (m)** (Larghezza dell'alveo): larghezza dell'alveo nel punto della breccia;
* **Breach Width (m)** (Larghezza della breccia): campo non modificabile, calcolato come 2/3 della larghezza dell'alveo;
* **Calculated Volume (m³)** (Volume calcolato): volume totale rilasciato attraverso la breccia, calcolato in base alla portata in uscita e alla durata del rilascio;
* **Release Duration (h)** (Durata del rilascio): numero di ore in cui la breccia scarica; determina il numero di righe della tabella oraria.

Con i valori iniziali (profondità 8 m, portata di picco 500 m³/s, larghezza dell'alveo 60 m) e una durata di 3 ore, il volume calcolato è di 3 082 425 m³, pari a 1 027 475 m³ per ogni ora. In questa modalità i campi "Total Volume" e "Hours Entered" non sono modificabili; il grafico e la tabella oraria mostrano la distribuzione del volume calcolato.

<figure><img src="../../.gitbook/assets/15_Release_Hydrograph_Breach_Formula.jpg" alt=""><figcaption><p><strong>Breach Formula (Formula di rottura)</strong></p></figcaption></figure>

#### Volume e durata dei singoli punti

{% hint style="info" %}
Ogni punto di rilascio ha un proprio volume e una propria durata. Non è quindi necessario che tutti i punti abbiano la stessa durata, e anche la distribuzione oraria del volume può essere diversa da punto a punto.
{% endhint %}

Ad esempio, definendo tre punti di rilascio, riverevent-1 (16.000 m³ in 1 ora), riverevent-2 (5.000 m³ in 3 ore, con distribuzione uniforme) e riverevent-3 (6.000 m³ in 6 ore, con distribuzione decrescente), lo step 1 del Wizard mostra tre schede, ciascuna con la propria miniatura dell'idrogramma, e un volume totale selezionato ("Total volume selected") di 27.000 m³.

<figure><img src="../../.gitbook/assets/10_Wizard_step1_tre_punti_durate_diverse.jpg" alt=""><figcaption><p>Volume e durata dei singoli punti di rilascio</p></figcaption></figure>

In caso di punti con durate diverse, per il modello UnTrim la durata della simulazione (Tmax) deve essere pari o superiore alla durata del rilascio più lungo.

#### Ritorno al Wizard

Dopo aver definito tutti i punti di rilascio, cliccando su "BACK TO WIZARD" (Torna al Wizard) si ritorna allo step 1 del Wizard. Le schede degli eventi riportano nome, volume e miniatura dell'idrogramma, e la dicitura "Total volume selected" (Volume totale selezionato) riporta il volume complessivo rilasciato sull'area del dominio.

Le schede selezionate sono evidenziate e concorrono al volume totale. Il pulsante accanto a "NEW" è "DESELECT ALL" (Deseleziona tutto) quando almeno una scheda è selezionata, e diventa "USE ALL" (Usa tutti) quando nessuna scheda è selezionata.

<figure><img src="../../.gitbook/assets/wizard.png" alt=""><figcaption><p>Back to wizard</p></figcaption></figure>

## Video Inserimento Punti di Rilascio Fluviale

{% embed url="https://drive.google.com/open?id=1CtoQ4jf5pVlqQs2OGr8szKcrP8OiFoW7&usp=drive_fs" %}

## Video Inserimento Vasche di Accumulo

{% embed url="https://drive.google.com/open?id=1D1yTJBQSyFFOLu5rRNwJqdP1WkoBijs4&usp=drive_fs" %}

## Esempio di simulazione fluviale con modello SAFER

{% embed url="https://drive.google.com/open?id=1hrN12ZxJQDU6iAFJX1JDyu_v7EjxM-yG&usp=drive_fs" %}

## Esempio di simulazione fluviale con modello UNTRIM

@inserire video
