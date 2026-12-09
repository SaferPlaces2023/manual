# 💦 Simulazione Allagamento Fluviale

_Dal menu "Source Scenarios" (Scenari sorgente), selezionando la voce "RIVER" (Fluviale)_, è possibile definire e generare uno scenario di allagamento fluviale. Questo può derivare da un rilascio volumetrico, una rottura arginale o sormonto (overtopping), con la fuoriuscita di un flusso o volume d'acqua entro un intervallo di tempo specifico.

I rilasci sono identificati come Sorgenti Puntiformi e possono essere definiti posizionandoli lungo gli argini del tratto fluviale oggetto della simulazione.

{% hint style="danger" %}
Durante la localizzazione delle sorgenti di rilascio volumetrico, **è fondamentale evitare di posizionare il punto sorgente all'interno del sotto-bacino del corso d'acqua**.

Così facendo, il rilascio volumetrico influenzerà solo il corso del fiume, senza provocare allagamenti a valle.

Per individuare con precisione il punto di rilascio, è possibile attivare il layer watersheds.labels, contenuto nel sottogruppo "Preprocessing" (Pre-elaborazione) del gruppo "Digital Twin" presente nella [barra-laterale-destra.md](../../../saferplaces-interfaccia-gui-web/barra-laterale-destra.md "mention").

Questo layer suddivide il dominio di calcolo in sotto-bacini idrologici e aiuta a determinare in quale bacino il rilascio volumetrico causerà inondazioni.

Per facilitare la localizzazione del punto di rilascio è possibile attivare il layer degli argini ( [step-3-argini-embankments\_rer.md](../../../gemello-digitale-e-attivazione-nuovo-servizio/creazione-digital-twin-e-attivazione-del-servizio-nellarea-di-interesse-solo-utenti-regione-er/step-3-argini-embankments_rer.md "mention"))
{% endhint %}

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2F08s3G5rq1L8C1rAmwlEQ%2Fwatershed.png?alt=media&#x26;token=fbcae475-e448-4b93-96cd-364394f22315" alt=""><figcaption><p>Visualizzazione del layer watersheds.labels</p></figcaption></figure>

## RIVER: - SIMULAZIONE ALLAGAMENTO FLUVIALE

La procedura guidata - Wizard si articola in cinque step: RIVER EVENTS (Eventi fluviali), GROUND MODIFICATIONS (Modifiche del terreno, facoltativo), STORAGE (Vasche di accumulo, facoltativo), MODEL (Modello) e NOTE (Note). Lo step in corso è evidenziato nella barra di avanzamento in alto, e con i pulsanti BACK (Indietro) e NEXT (Avanti) è possibile spostarsi tra uno step e l'altro.

<details>

<summary>Nome Simulazione</summary>

Nella parte alta del Wizard, accanto alla dicitura "Fluvial scenario" (Scenario fluviale), si trova il campo "job name" (nome del lavoro), compilato automaticamente con un nome composto dalla sigla RIVER seguita da un numero. Il nome assegnato automaticamente alla simulazione può essere modificato. Si consiglia di utilizzare caratteri standard e numeri senza spazi o simboli.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FlRSBkjJxWofScuQp8fqy%2Fjob_name.png?alt=media&#x26;token=074a987d-2c66-42c0-8a63-e248549fcae1" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>Definizione e caratterizzazione dell'evento Fluviale - "RIVER EVENTS" (Eventi fluviali) - Step 1</summary>

Il primo step riguarda l'identificazione e la caratterizzazione della localizzazione, dell'intensità e della durata dell'evento di rilascio fluviale da simulare.

Nel riquadro "Select River Points to simulate" (Seleziona i punti fluviali da simulare) sono elencati gli eventi di rilascio fluviale già definiti nel progetto. Ogni evento è rappresentato da una scheda che riporta il nome (ad esempio riverevent-1), il volume d'acqua rilasciato in m³ e una miniatura dell'idrogramma di rilascio, cioè dell'andamento del volume nel tempo. Se il volume del punto non è ancora stato definito, al posto del volume la scheda riporta la dicitura "Volume required" (Volume richiesto). Le schede selezionate sono evidenziate e la dicitura "Total volume selected" (Volume totale selezionato) riporta la somma dei volumi degli eventi selezionati. Con il pulsante "DESELECT ALL" (Deseleziona tutto) si deselezionano tutti gli eventi; quando nessuna scheda è selezionata, lo stesso pulsante diventa "USE ALL" (Usa tutti) e permette di selezionarle tutte.

È possibile generare e localizzare molteplici eventi di rilascio fluviale, determinati da Rottura Arginale o Sormonto Arginale, utilizzando il pulsante "NEW" (Nuovo), che attiva lo strumento River sulla mappa.

L'uso dello strumento è descritto nel paragrafo "**Strumento River - Definizione dei punti di rilascio fluviale**", più avanti in questa pagina.

{% hint style="info" %}
Con la combinazione di tasti **CTRL+Z** si annulla l'ultima modifica effettuata sui punti di rilascio (Undo, Annulla), anche l'eliminazione di un punto, mentre con **CTRL+Y** si ripristina ciò che era stato annullato (Redo, Ripristina). Selezionando un punto di rilascio compare un cursore con cui si modifica il volume; il punto si sposta trascinandolo e si elimina dal menu del tasto destro, come descritto in [definizione-dei-punti-di-rilascio-fluviale.md](definizione-dei-punti-di-rilascio-fluviale.md "mention").
{% endhint %}

<figure><img src="../../../.gitbook/assets/09_Fluviale_punto_di_rilascio_selezionato.png" alt=""><figcaption><p><em>punto di rilascio fluviale selezionato, con il cursore del volume.</em></p></figcaption></figure>

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FBOBWQhRUMR33roVjIr3A%2F01_Wizard_step1_River_events.jpg?alt=media&#x26;token=ff0f506d-2e31-4fe1-83ab-fb9a79ee6d45" alt=""><figcaption><p>Step 1 - RIVER EVENTS (Eventi fluviali)</p></figcaption></figure>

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

{% hint style="warning" %}
Se la simulazione viene eseguita con muri e/o buche selezionati, nella cartella con il nome della simulazione, insieme ai risultati, viene posizionato anche il nuovo DTM modificato con le modifiche indicate (layer LIDAR\_RER\_ seguito dal nome della simulazione e dal suffisso .edited). Insieme al DTM modificato vengono creati anche i layer streams, watersheds.labels e bluespots.labels, calcolati sul nuovo DTM. Senza modifiche selezionate questi layer non vengono creati.
{% endhint %}

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FfV0kWgXgFF0w7JDzXGiO%2F02_Wizard_step2_Ground_modifications.jpg?alt=media&#x26;token=bf7fee11-cc67-4993-a820-a0fda5931153" alt=""><figcaption><p>Step 2 - "GROUND MODIFICATIONS" (Modifiche del terreno)</p></figcaption></figure>

Per approfondimenti si rimanda alla pagina [modifica-del-terreno-ground-modification.md](../../modifica-del-terreno-ground-modification.md "mention").

</details>

<details>

<summary>Vasche di Accumulo - "STORAGE" (Vasche di accumulo) - Step 3 (facoltativo)</summary>

Nella piattaforma SaferPlaces, come misura per mitigare il rischio, è possibile inserire Vasche di Accumulo (Storage Tanks) nel dominio di calcolo. Queste vasche aiutano a ridurre il volume d'acqua che inonda una specifica area o sotto-bacino durante la simulazione.

Il terzo step è facoltativo (Optional).

Gli Storage Tanks si possono posizionare come elementi puntiformi usando lo strumento "_Draw storage tank_" (Disegna vasca di accumulo), disponibile sia nel Wizard che nel pannello.

Per generare una Storage Tank, cliccare su "NEW" (Nuovo). Questo permette di posizionare le vasche e assegnare a ognuna la capacità volumetrica in m³.

Nel riquadro "Select Storage Tanks to simulate with" (Seleziona le vasche di accumulo da utilizzare nella simulazione), le Vasche di Accumulo presenti sono rappresentate da schede che riportano il nome (ad esempio storagetank-1) e la capacità in m³, e possono essere selezionate o deselezionate. Con "DESELECT ALL" (Deseleziona tutto) si deselezionano tutte le vasche selezionate.

{% hint style="info" %}
Con la combinazione di tasti **CTRL+Z** si annulla l'ultima modifica effettuata sulle vasche (Undo, Annulla), mentre con **CTRL+Y** si ripristina ciò che era stato annullato (Redo, Ripristina).

Selezionando una vasca compare un cursore con cui si modifica la capacità volumetrica; la vasca si sposta trascinandola e si elimina dal menu del tasto destro.
{% endhint %}

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FGuNQfDpbKTYI102nqYJV%2F03_Wizard_step3_Storage.jpg?alt=media&#x26;token=c134c78e-3088-4594-b889-90ccda728b22" alt=""><figcaption><p>Step 3 - "STORAGE" (Vasche di accumulo)</p></figcaption></figure>

</details>

<details>

<summary>Modello di Calcolo - "MODEL" (Modello) - Step 4</summary>

In questo step del Wizard è possibile:

1. Selezionare il modello idraulico di Allagamento (Hazard) nel riquadro "Select the hydraulic model" (Seleziona il modello idraulico)
2. Attivare il calcolo del Danno Economico (Damage) nel riquadro "Select the damage model" (Seleziona il modello di danno)

I modelli di allagamento disponibili per le simulazioni fluviali sono:

[safer\_rain.md](../../modelli-di-allagamento-hazard-saferplaces/safer_rain.md "mention") (SaferRain) - Modello semplificato che riempie le depressioni del terreno, descrivendo l'allagamento a regime (filling and spilling)

[untrim.md](../../modelli-di-allagamento-hazard-saferplaces/untrim.md "mention") (UnTrim) - Modello idrodinamico più dettagliato, che considera la dinamica di propagazione dell'allagamento nel tempo

[swclone.md](../../modelli-di-allagamento-hazard-saferplaces/swclone.md "mention") (SWClone) - Modello idrodinamico sperimentale (badge NEW), più veloce e performante, che lavora su una griglia fine e permette simulazioni ad alta risoluzione, considerando la dinamica di propagazione dell'allagamento nel tempo

Nel caso si selezioni il modello [untrim.md](../../modelli-di-allagamento-hazard-saferplaces/untrim.md "mention") o [swclone.md](../../modelli-di-allagamento-hazard-saferplaces/swclone.md "mention") compare la sezione "Settings" (Impostazioni), nella quale occorre definire i parametri della simulazione. È possibile scegliere uno dei preset "SLOW" (Lento), "MEDIUM" (Medio) o "FAST" (Veloce), che impostano automaticamente i parametri, oppure "CUSTOM" (Personalizzato) per impostarli manualmente tramite i seguenti slider:

* Slider - Durata della Simulazione in ore (h) - Tmax - Max time of simulation (Tempo massimo di simulazione)
* Slider - Coefficiente di scabrezza Manning - Manning Coefficient (Coefficiente di Manning)
* Slider - Cella di calcolo in numero di pixel - nl - The number of pixel for each element side (Numero di pixel per ciascun lato dell'elemento)
* Slider - Tempo di integrazione numerico - Delta T - Time simulation step (Passo di simulazione)
* Slider - Frequenza di stampa degli output - Ti - Time shoot interval (Intervallo di salvataggio dei risultati)

In fondo alla sezione, il riquadro "Summary" (Riepilogo) mostra i valori impostati e il "Expected time for simulation" (Tempo di simulazione previsto).

<figure><img src="../../../.gitbook/assets/10_Fluviale_4-MODEL_SWClone_selezione.png" alt=""><figcaption><p>Step 4 - MODEL (Modello) - Saferplaces, Untrim , SWClone</p></figcaption></figure>

L'attivazione del modello di calcolo del Danno Economico avviene portando su "on" l'interruttore "Apply damage" (Applica danno)

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FkBeqbhToFdNDjzrzT4oU%2Frain_fluvial.png?alt=media&#x26;token=ea3d5818-ef41-4cc4-b951-710129dedbc3" alt=""><figcaption><p>Apply damage</p></figcaption></figure>

</details>

<details>

<summary>Definizione dei parametri del modello di calcolo</summary>

**Modello SaferRain:**

Selezionando il modello SaferRain non sono necessari ulteriori parametri: non compare la sezione "Settings" (Impostazioni) e resta disponibile soltanto l'interruttore "Apply damage" (Applica danno).

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FCHzbslL4rVzKnG37nRwE%2F07_Wizard_step4_SaferRain.jpg?alt=media&#x26;token=15bb24a3-c59a-4bec-844d-0352369facca" alt=""><figcaption><p>seleziona modello - SaferRain</p></figcaption></figure>

**Modello UNTRIM:** Se si sceglie il modello idrodinamico UnTrim, nel riquadro "Settings" (Impostazioni) è possibile scegliere un preset ("Preset for Untrim simulation parameters", cioè parametri predefiniti di simulazione): **SLOW** (Lento), **MEDIUM** (Medio), **FAST** (Veloce) oppure **CUSTOM** (Personalizzato).

Scegliendo SLOW, MEDIUM o FAST i parametri vengono impostati automaticamente e riportati nel riquadro "Summary" (Riepilogo).

All'apertura del Wizard è selezionato CUSTOM, con i valori iniziali indicati di seguito, che possono essere modificati tramite gli slider:

* **Tmax - Durata della Simulazione (ore):** Slider da 1 h a 48 h, con valore iniziale di 2 h; il valore può essere modificato anche con i pulsanti − e + presenti nel riquadro "Summary" (Riepilogo). Selezionare una durata pari o superiore alla durata dell'evento fluviale, cioè del rilascio più lungo; ad esempio, se il rilascio più lungo dura 2 ore, la simulazione deve essere di almeno 2 ore.
* **Manning Coefficient - Coefficiente di Manning (adimensionale):** Un coefficiente di attrito uniforme ipotizzato nel dominio di calcolo. Il valore iniziale è 0.06 ("smaller is faster": un valore più piccolo rende il calcolo più veloce). Attivando l'interruttore "Set Manning Coefficient" (Imposta il coefficiente di Manning) è possibile modificare il valore; sotto lo slider compare la descrizione del tipo di superficie corrispondente (ad esempio "Rocky, mountain streams", torrenti rocciosi di montagna, con valori tra 0.03 e 0.06).
* **nl - Numero di pixel per ciascun lato dell'elemento (pixel):** Slider da 5 a 100, con valore iniziale di 50. Per esempio, scegliendo 50 con una risoluzione Lidar di 2 m si ottiene una cella di 100 m. Per Lidar a risoluzione 1-2 m, si consigliano valori tra 20 e 50. La dimensione della cella influisce sul numero totale di celle, indicato sotto lo slider, che a sua volta incide sul tempo di calcolo. Si consiglia di mantenere le celle sotto le 20.000 per tempi di calcolo gestibili (3 minuti per ogni ora di simulazione).
* **Delta T - Passo di Integrazione Numerico (sec):** Slider da 6 secondi a 15 minuti, con valore iniziale di 30 secondi. Un passo più piccolo rende la simulazione più precisa ma più lenta.
* **Ti - Intervallo di Tempo per gli Output (sec):** Slider da 1 minuto a 3 ore, con valore iniziale di 3600 secondi. Definisce l'intervallo per la produzione degli output; sotto lo slider è indicato il numero totale di risultati prodotti.
* **Apply interpolation (Applica interpolazione):** Interruttore, inizialmente disattivato, che consente di interpolare i risultati della simulazione con il metodo IDW (Inverse Distance Weighting, interpolazione a distanza inversa pesata).

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FYYqWCa50fAmR17zI8gsV%2F05_Wizard_step4_UnTrim_Settings.jpg?alt=media&#x26;token=b7c983c2-e3df-4f95-8266-c2251ba57249" alt=""><figcaption><p>Settings" (Impostazioni) - modello UNTRIM</p></figcaption></figure>

**Modello SWClone:** il modello SWClone, un modello idrodinamico più veloce e performante che permette simulazioni ad alta risoluzione, propone gli stessi preset **SLOW** (Lento), **MEDIUM** (Medio), **FAST** (Veloce) e **CUSTOM** (Personalizzato). Il riquadro "Summary" (Riepilogo) riporta i parametri Tmax, Manning, nl, Delta T, Ti e Damage model; con il preset MEDIUM i valori sono Tmax 2 h, Manning 0.06, nl 5 pixel, Delta T 6 s e Ti 300 s (24 salvataggi). La descrizione completa del modello è nella pagina [swclone.md](../../modelli-di-allagamento-hazard-saferplaces/swclone.md "mention").

<figure><img src="../../../.gitbook/assets/11_Fluviale_4-MODEL_SWClone_impostazioni.png" alt=""><figcaption><p><em>impostazioni del modello SWClone e riepilogo dei parametri.</em></p></figcaption></figure>

</details>

<details>

<summary>Attivazione Calcolo del Danno Economico - DAMAGE</summary>

Il calcolo del danno economico viene eseguito inizialmente con le seguenti ipotesi:

* Tutti gli edifici sono considerati residenziali, utilizzando una curva di vulnerabilità residenziale.
* Valore dell'edificio fissato a 1000 euro/mq.

Nello step "MODEL" (Modello) del Wizard, portando su "on" l'interruttore "Apply damage" (Applica danno), è possibile attivare il calcolo del danno economico per ogni edificio inserito: il danno viene stimato a partire dalla profondità dell'allagamento simulata.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FOBK0wOxHNyYxMD7S4IAq%2Frain_fluvial.png?alt=media&#x26;token=fa508952-5325-46e1-944b-2d92f9aa850b" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>Inserimento metadati e descrizione della simulazione generata - "NOTE" (Note) - Step 5</summary>

Nell'ultimo step, "Add a note to describe this simulation" (Aggiungi una nota per descrivere questa simulazione), viene mostrata una nota riassuntiva generata automaticamente a partire dalle impostazioni della simulazione. La nota riporta il tipo di evento, l'utente, il terreno (modello digitale del terreno utilizzato, argini e modifiche del terreno), l'acqua (volume rilasciato, punti di rilascio e vasche di accumulo), il modello utilizzato e i parametri della simulazione.

Cliccando sul pulsante "EDIT NOTE" (Modifica nota) è possibile modificare il testo della nota e inserire metadati e dettagli descrittivi della simulazione appena creata (massimo 1024 caratteri).

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2Fm6cYDa2kn0fMtgXr9Rzw%2F08_Wizard_step5_Note.jpg?alt=media&#x26;token=90c5fc91-a1c6-418a-a46c-35790be46367" alt=""><figcaption></figcaption></figure>

</details>

<details>

<summary>RUN SIMULAZIONE</summary>

Cliccando sul pulsante "RUN" (Esegui), posizionato in basso a destra nell'ultimo step, si attiva l'esecuzione della simulazione creata.\
Dopo il lancio, il Pannello di Controllo visualizzerà l'esecuzione del processo con lo stato di avanzamento.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FEYmIslvL5VV3O6rb9LEf%2Ffluviale_run.png?alt=media&#x26;token=9f3cb2da-8dfd-4a01-9b95-4073c546c55d" alt=""><figcaption><p>Run Simulazione fluviale</p></figcaption></figure>

</details>

##
