# 💦 Simulazione Allagamento Fluviale

_Dal menu "Source Scenarios" (Scenari sorgente), selezionando la voce "RIVER" (Fluviale)_, è possibile definire e generare uno scenario di allagamento fluviale. Questo può derivare da un rilascio volumetrico, una rottura arginale o sormonto (overtopping), con la fuoriuscita di un flusso o volume d'acqua entro un intervallo di tempo specifico.

I rilasci sono identificati come Sorgenti Puntiformi e possono essere definiti posizionandoli lungo gli argini del tratto fluviale oggetto della simulazione.

{% hint style="danger" %}
Durante la localizzazione delle sorgenti di rilascio volumetrico, **è fondamentale evitare di posizionare il punto sorgente all'interno del sotto-bacino del corso d'acqua**.

Così facendo, il rilascio volumetrico influenzerà solo il corso del fiume, senza provocare allagamenti a valle.

Per individuare con precisione il punto di rilascio, è possibile attivare il layer watershed.labels nel gruppo "Bluespots" presente nella [barra-laterale-destra.md](../../../saferplaces-interfaccia-gui-web/barra-laterale-destra.md "mention").

Questo layer suddivide il dominio di calcolo in sotto-bacini idrologici e aiuta a determinare in quale bacino il rilascio volumetrico causerà inondazioni.

Per facilitare la localizzazione del punto di rilascio è possibile attivare il layer degli argini ( [STEP 3 Argini - EMBANKMENTS\_RER](https://app.gitbook.com/o/QNCfa1ZMoKRTHkQfLzWF/sites/site_qQS5V/s/6c2VPF8JkgWbiOXryLoV/~/edit/~/changes/108/gemello-digitale-e-attivazione-nuovo-servizio/creazione-digital-twin-e-attivazione-del-servizio-nellarea-di-interesse-solo-utenti-regione-er/step-3-argini-embankments_rer))
{% endhint %}

<figure><img src="../../../.gitbook/assets/watershed.png" alt=""><figcaption><p>Visualizzazione del layer watershed.labels</p></figcaption></figure>

## RIVER: - SIMULAZIONE ALLAGAMENTO FLUVIALE

La procedura guidata - Wizard si articola in cinque step: RIVER EVENTS (Eventi fluviali), GROUND MODIFICATIONS (Modifiche del terreno, facoltativo), STORAGE (Vasche di accumulo, facoltativo), MODEL (Modello) e NOTE (Note). Lo step in corso è evidenziato nella barra di avanzamento in alto, e con i pulsanti BACK (Indietro) e NEXT (Avanti) è possibile spostarsi tra uno step e l'altro.

<details>

<summary>Nome Simulazione</summary>

Nella parte alta del Wizard, accanto alla dicitura "Fluvial scenario" (Scenario fluviale), si trova il campo "job name" (nome del lavoro), compilato automaticamente con un nome composto dalla sigla RIVER seguita da un numero. Il nome assegnato automaticamente alla simulazione può essere modificato. Si consiglia di utilizzare caratteri standard e numeri senza spazi o simboli.

<figure><img src="../../../.gitbook/assets/job_name.png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>Definizione e caratterizzazione dell'evento Fluviale - "RIVER EVENTS" (Eventi fluviali) - Step 1</summary>

Il primo step riguarda l'identificazione e la caratterizzazione della localizzazione, dell'intensità e della durata dell'evento di rilascio fluviale da simulare.

Nel riquadro "Select River Points to simulate" (Seleziona i punti fluviali da simulare) sono elencati gli eventi di rilascio fluviale già definiti nel progetto. Ogni evento è rappresentato da una scheda che riporta il nome (ad esempio riverevent-1), il volume d'acqua rilasciato in m³ e una miniatura dell'idrogramma di rilascio, cioè dell'andamento del volume nel tempo. Se il volume del punto non è ancora stato definito, al posto del volume la scheda riporta la dicitura "Volume required" (Volume richiesto). Le schede selezionate sono evidenziate e la dicitura "Total volume selected" (Volume totale selezionato) riporta la somma dei volumi degli eventi selezionati. Con il pulsante "DESELECT ALL" (Deseleziona tutto) si deselezionano tutti gli eventi; quando nessuna scheda è selezionata, lo stesso pulsante diventa "USE ALL" (Usa tutti) e permette di selezionarle tutte.

È possibile generare e localizzare molteplici eventi di rilascio fluviale, determinati da Rottura Arginale o Sormonto Arginale, utilizzando il pulsante "NEW" (Nuovo), che attiva lo strumento River sulla mappa.

L'uso dello strumento è descritto nel paragrafo "**Strumento River - Definizione dei punti di rilascio fluviale**", più avanti in questa pagina.

<figure><img src="../../../.gitbook/assets/01_Wizard_step1_River_events.jpg" alt=""><figcaption><p>Step 1 - RIVER EVENTS (Eventi fluviali)</p></figcaption></figure>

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

<figure><img src="../../../.gitbook/assets/02_Wizard_step2_Ground_modifications.jpg" alt=""><figcaption><p>Step 2 - "GROUND MODIFICATIONS" (Modifiche del terreno)</p></figcaption></figure>

Per approfondimenti si rimanda alla pagina [modifica-del-terreno-ground-modification.md](../../modifica-del-terreno-ground-modification.md "mention").

</details>

<details>

<summary>Vasche di Accumulo - "STORAGE" (Vasche di accumulo) - Step 3 (facoltativo)</summary>

Nella piattaforma SaferPlaces, come misura per mitigare il rischio, è possibile inserire Vasche di Accumulo (Storage Tanks) nel dominio di calcolo. Queste vasche aiutano a ridurre il volume d'acqua che inonda una specifica area o sotto-bacino durante la simulazione.

Il terzo step è facoltativo (Optional).

Gli Storage Tanks si possono posizionare come elementi puntiformi usando lo strumento "_Draw storage tank_" (Disegna vasca di accumulo), disponibile sia nel Wizard che nel pannello.

Per generare una Storage Tank, cliccare su "NEW" (Nuovo). Questo permette di posizionare le vasche e assegnare a ognuna la capacità volumetrica in m³.

Nel riquadro "Select Storage Tanks to simulate with" (Seleziona le vasche di accumulo da utilizzare nella simulazione), le Vasche di Accumulo presenti sono rappresentate da schede che riportano il nome (ad esempio storagetank-1) e la capacità in m³, e possono essere selezionate o deselezionate. Con "DESELECT ALL" (Deseleziona tutto) si deselezionano tutte le vasche selezionate.

<figure><img src="../../../.gitbook/assets/03_Wizard_step3_Storage.jpg" alt=""><figcaption><p>Step 3 - "STORAGE" (Vasche di accumulo)</p></figcaption></figure>

</details>

<details>

<summary>Modello di Calcolo - "MODEL" (Modello) - Step 4</summary>

In questo step del Wizard è possibile:

1. Selezionare il modello idraulico di Allagamento (Hazard) nel riquadro "Select the hydraulic model" (Seleziona il modello idraulico)
2. Attivare il calcolo del Danno Economico (Damage) nel riquadro "Select the damage model" (Seleziona il modello di danno)

I modelli di allagamento disponibili per le simulazioni fluviali sono:

[safer\_rain.md](../../modelli-di-allagamento-hazard-saferplaces/safer_rain.md "mention") (SaferRain) - Modello semplificato che riempie le depressioni del terreno, descrivendo l'allagamento a regime (filling and spilling)

[untrim.md](../../modelli-di-allagamento-hazard-saferplaces/untrim.md "mention") (UnTrim) - Modello idrodinamico più dettagliato, che considera la dinamica di propagazione dell'allagamento nel tempo

Nel caso si selezioni il modello [untrim.md](../../modelli-di-allagamento-hazard-saferplaces/untrim.md "mention") compare la sezione "Settings" (Impostazioni), nella quale occorre definire i parametri della simulazione. È possibile scegliere uno dei preset "SLOW" (Lento), "MEDIUM" (Medio) o "FAST" (Veloce), che impostano automaticamente i parametri, oppure "CUSTOM" (Personalizzato) per impostarli manualmente tramite i seguenti slider:

* Slider - Durata della Simulazione in ore (h) - Tmax - Max time of simulation (Tempo massimo di simulazione)
* Slider - Coefficiente di scabrezza Manning - Manning Coefficient (Coefficiente di Manning)
* Slider - Cella di calcolo in numero di pixel - nl - The number of pixel for each element side (Numero di pixel per ciascun lato dell'elemento)
* Slider - Tempo di integrazione numerico - Delta T - Time simulation step (Passo di simulazione)
* Slider - Frequenza di stampa degli output - Ti - Time shoot interval (Intervallo di salvataggio dei risultati)

In fondo alla sezione, il riquadro "Summary" (Riepilogo) mostra i valori impostati e il "Expected time for simulation" (Tempo di simulazione previsto).

<figure><img src="../../../.gitbook/assets/07_Wizard_step4_SaferRain.jpg" alt=""><figcaption><p>Step 4 - MODEL (Modello) - Saferplaces</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/04_Wizard_step4_Model_UnTrim.jpg" alt=""><figcaption><p>Step 4 - MODEL (Modello) - UNTRIM</p></figcaption></figure>

L'attivazione del modello di calcolo del Danno Economico avviene portando su "on" l'interruttore "Apply damage" (Applica danno)

<figure><img src="../../../.gitbook/assets/rain_fluvial.png" alt=""><figcaption><p>Apply damage</p></figcaption></figure>

</details>

<details>

<summary>Definizione dei parametri del modello di calcolo</summary>

**Modello SaferRain:**

Selezionando il modello SaferRain non sono necessari ulteriori parametri: non compare la sezione "Settings" (Impostazioni) e resta disponibile soltanto l'interruttore "Apply damage" (Applica danno).

<figure><img src="../../../.gitbook/assets/07_Wizard_step4_SaferRain (1).jpg" alt=""><figcaption><p>seleziona modello - SaferRain</p></figcaption></figure>

**Modello UNTRIM:** Se si sceglie il modello idrodinamico UnTrim, nel riquadro "Settings" (Impostazioni) è possibile scegliere un preset ("Preset for Untrim simulation parameters", cioè parametri predefiniti di simulazione): **SLOW** (Lento), **MEDIUM** (Medio), **FAST** (Veloce) oppure **CUSTOM** (Personalizzato).

Scegliendo SLOW, MEDIUM o FAST i parametri vengono impostati automaticamente e riportati nel riquadro "Summary" (Riepilogo).

All'apertura del Wizard è selezionato CUSTOM, con i valori iniziali indicati di seguito, che possono essere modificati tramite gli slider:

* **Tmax - Durata della Simulazione (ore):** Slider da 1 h a 48 h, con valore iniziale di 2 h; il valore può essere modificato anche con i pulsanti − e + presenti nel riquadro "Summary" (Riepilogo). Selezionare una durata pari o superiore alla durata dell'evento fluviale, cioè del rilascio più lungo; ad esempio, se il rilascio più lungo dura 2 ore, la simulazione deve essere di almeno 2 ore.
* **Manning Coefficient - Coefficiente di Manning (adimensionale):** Un coefficiente di attrito uniforme ipotizzato nel dominio di calcolo. Il valore iniziale è 0.06 ("smaller is faster": un valore più piccolo rende il calcolo più veloce). Attivando l'interruttore "Set Manning Coefficient" (Imposta il coefficiente di Manning) è possibile modificare il valore; sotto lo slider compare la descrizione del tipo di superficie corrispondente (ad esempio "Rocky, mountain streams", torrenti rocciosi di montagna, con valori tra 0.03 e 0.06).
* **nl - Numero di pixel per ciascun lato dell'elemento (pixel):** Slider da 5 a 100, con valore iniziale di 50. Per esempio, scegliendo 50 con una risoluzione Lidar di 2 m si ottiene una cella di 100 m. Per Lidar a risoluzione 1-2 m, si consigliano valori tra 20 e 50. La dimensione della cella influisce sul numero totale di celle, indicato sotto lo slider, che a sua volta incide sul tempo di calcolo. Si consiglia di mantenere le celle sotto le 20.000 per tempi di calcolo gestibili (3 minuti per ogni ora di simulazione).
* **Delta T - Passo di Integrazione Numerico (sec):** Slider da 6 secondi a 15 minuti, con valore iniziale di 30 secondi. Un passo più piccolo rende la simulazione più precisa ma più lenta.
* **Ti - Intervallo di Tempo per gli Output (sec):** Slider da 1 minuto a 3 ore, con valore iniziale di 3600 secondi. Definisce l'intervallo per la produzione degli output; sotto lo slider è indicato il numero totale di risultati prodotti.
* **Apply interpolation (Applica interpolazione):** Interruttore, inizialmente disattivato, che consente di interpolare i risultati della simulazione con il metodo IDW (Inverse Distance Weighting, interpolazione a distanza inversa pesata).

<figure><img src="../../../.gitbook/assets/05_Wizard_step4_UnTrim_Settings.jpg" alt=""><figcaption><p>Settings" (Impostazioni) - modello UNTRIM</p></figcaption></figure>

</details>

<details>

<summary>Attivazione Calcolo del Danno Economico - DAMAGE</summary>

Il calcolo del danno economico viene eseguito inizialmente con le seguenti ipotesi:

* Tutti gli edifici sono considerati residenziali, utilizzando una curva di vulnerabilità residenziale.
* Valore dell'edificio fissato a 1000 euro/mq.

Nello step "MODEL" (Modello) del Wizard, portando su "on" l'interruttore "Apply damage" (Applica danno), è possibile attivare il calcolo del danno economico per ogni edificio inserito: il danno viene stimato a partire dalla profondità dell'allagamento simulata.

<figure><img src="../../../.gitbook/assets/rain_fluvial (1).png" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>Inserimento metadati e descrizione della simulazione generata - "NOTE" (Note) - Step 5</summary>

Nell'ultimo step, "Add a note to describe this simulation" (Aggiungi una nota per descrivere questa simulazione), viene mostrata una nota riassuntiva generata automaticamente a partire dalle impostazioni della simulazione. La nota riporta il tipo di evento, l'utente, il terreno (modello digitale del terreno utilizzato, argini e modifiche del terreno), l'acqua (volume rilasciato, punti di rilascio e vasche di accumulo), il modello utilizzato e i parametri della simulazione.

Cliccando sul pulsante "EDIT NOTE" (Modifica nota) è possibile modificare il testo della nota e inserire metadati e dettagli descrittivi della simulazione appena creata (massimo 1024 caratteri).

<figure><img src="../../../.gitbook/assets/08_Wizard_step5_Note.jpg" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>RUN SIMULAZIONE</summary>

Cliccando sul pulsante "RUN" (Esegui), posizionato in basso a destra nell'ultimo step, si attiva l'esecuzione della simulazione creata.\
Dopo il lancio, il Pannello di Controllo visualizzerà l'esecuzione del processo con lo stato di avanzamento.

<figure><img src="../../../.gitbook/assets/fluviale_run.png" alt=""><figcaption><p>Run Simulazione fluviale</p></figcaption></figure>

</details>



##

