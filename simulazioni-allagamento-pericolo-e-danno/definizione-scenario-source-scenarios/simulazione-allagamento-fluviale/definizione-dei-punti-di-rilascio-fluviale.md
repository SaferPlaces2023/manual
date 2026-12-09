---
icon: water
---

# Definizione dei punti di rilascio fluviale

Lo strumento River consente di posizionare sulla mappa i punti di rilascio fluviale, che rappresentano le brecce o i sormonti arginali, e di definirne volume e durata. Si attiva dallo step 1 del Wizard, cliccando sul pulsante "NEW" (Nuovo).

#### Attivazione e posizionamento dei punti

Se nel progetto non sono ancora presenti punti di rilascio, lo step 1 del Wizard riporta la dicitura "No river point found" (Nessun punto fluviale trovato) e il solo pulsante "NEW" (Nuovo).

<figure><img src="../../../.gitbook/assets/01_Wizard_step1_nessun_punto (1).jpg" alt=""><figcaption><p><em>Step 1 - RIVER EVENTS (Eventi fluviali) senza punti di rilascio: "No river point found" (Nessun punto fluviale trovato)</em></p></figcaption></figure>

Dopo avere cliccato su "NEW" (Nuovo), il Wizard si chiude temporaneamente e lo strumento River risulta attivo sulla mappa. Accanto al cursore compare un punto con tre punti interrogativi ("???") e l'indicazione "0m³": rappresenta il nuovo punto di rilascio, non ancora posizionato. In basso a sinistra compare il suggerimento "Click to place | Esc to exit" (Cliccare per posizionare | Esc per uscire), mentre nel pannello "Source Scenarios" (Scenari sorgente) compare il pulsante "BACK TO WIZARD" (Torna al Wizard), ripetuto anche da un banner in basso a sinistra.

<figure><img src="../../../.gitbook/assets/02_Dopo_NEW_punto_interrogativo (1).jpg" alt=""><figcaption><p><em>Strumento River attivo - il punto con i tre punti interrogativi ("???") indica che il punto di rilascio non è ancora stato posizionato</em></p></figcaption></figure>

Cliccando sulla mappa si posiziona il punto di rilascio. Il punto è salvato automaticamente, come conferma il messaggio "Features saved successfully" (Elementi salvati correttamente), e riceve un nome progressivo (riverevent-1, riverevent-2, ...) e un volume iniziale di 0 m³. Sulla mappa è rappresentato da un cerchio con l'indicazione del volume. Subito dopo l'inserimento il punto è selezionato e appare evidenziato in arancione.

<figure><img src="../../../.gitbook/assets/03_Punto_posizionato_arancione_0m3 (1).jpg" alt=""><figcaption><p><em>Punto di rilascio appena posizionato - il colore arancione indica che il punto è selezionato; il volume iniziale è di 0 m³</em></p></figcaption></figure>

Il volume del punto si imposta dal menu delle opzioni, descritto nel paragrafo successivo. Finché il volume non è stato definito, nello step 1 del Wizard la scheda del punto riporta la dicitura "Volume required" (Volume richiesto).

Quando il punto non è più selezionato, ad esempio dopo avere chiuso il menu delle opzioni, il colore diventa azzurro e la scritta riporta il volume impostato (ad esempio 16.000m³). In sintesi:

* **arancione**: punto selezionato;
* **azzurro**: punto non selezionato.

<figure><img src="../../../.gitbook/assets/06_Punto_azzurro_16000m3_deselezionato (1).jpg" alt=""><figcaption><p><em>Punto di rilascio non selezionato - il colore azzurro e la scritta riportano il volume impostato (16.000 m³)</em></p></figcaption></figure>

Per gestire i punti già inseriti sono disponibili i seguenti comandi, riportati anche nei suggerimenti in basso a sinistra e accanto al cursore:

* **Drag** (Trascinamento): trascinando un punto si sposta sulla mappa ("Drag to move", Trascinare per spostare).
* **Right-click** (Clic destro): cliccando con il tasto destro su un punto si apre il menu delle opzioni, descritto di seguito ("Right-click for options", Clic destro per le opzioni).
* **Click** (Clic): cliccando su un punto lo si seleziona ("Click to select", Cliccare per selezionare).
* **Shift**: tenendo premuto il tasto Shift si selezionano più punti; con Shift + trascinamento (Shift + Drag) si seleziona un'area.
* **CTRL+Z** e **CTRL+Y**: con CTRL+Z si annulla l'ultima modifica effettuata sui punti (Undo, Annulla), ad esempio uno spostamento o un'eliminazione, mentre con CTRL+Y si ripristina ciò che era stato annullato (Redo, Ripristina).

Per aggiungere altri punti si utilizza la voce "New" (Nuovo) del menu delle opzioni e si clicca poi sulla mappa nella posizione desiderata.

{% hint style="warning" %}
Quando lo strumento è in modalità di posizionamento ("Click to place"), un clic sulla mappa inserisce sempre un nuovo punto, anche se eseguito con il tasto destro. Per aprire il menu di un punto già presente senza inserirne altri, si consiglia di premere prima il tasto Esc.
{% endhint %}

#### Menu delle opzioni del punto

Cliccando con il tasto destro su un punto si apre il menu delle opzioni, che riporta:

* **il nome del punto** (ad esempio riverevent-1), accanto al quale è presente l'icona a matita (Edit, Modifica), che permette di rinominare il punto: cliccando sulla matita il nome diventa modificabile e, dopo avere digitato il nuovo nome, lo si conferma cliccando sul segno di spunta;
* l'anteprima dell'idrogramma di rilascio: un grafico a barre con le ore sull'asse orizzontale e il volume rilasciato in ciascuna ora sull'asse verticale; finché il volume è pari a 0 m³ l'anteprima è vuota;
* **New** (Nuovo): aggiunge un nuovo punto di rilascio, da posizionare cliccando sulla mappa;
* **Delete** (Elimina): elimina soltanto il punto selezionato, dopo la richiesta di conferma "Are you sure to delete the selected feature?" (Eliminare l'elemento selezionato?) con i pulsanti CANCEL (Annulla) e OK; l'eliminazione è confermata dal messaggio "Features deleted successfully" (Elementi eliminati correttamente);
* **Clear** (Cancella tutto): elimina tutti i punti di rilascio presenti; se ne è presente uno solo, elimina quello;
* **il volume del rilascio in m³**, definibile tramite la casella di testo con i pulsanti − e +, oppure tramite lo slider "The river overflow volume in m³" (Volume di esondazione del fiume in m³);
* il comando **Custom release function** (Funzione di rilascio personalizzata), che apre la finestra "Release Hydrograph" (Idrogramma di rilascio) descritta di seguito.

<figure><img src="../../../.gitbook/assets/04_Menu_clic_destro_volume_0 (1).jpg" alt=""><figcaption><p><em>Menu delle opzioni di un punto appena inserito - volume pari a 0 m³ e anteprima dell'idrogramma vuota</em></p></figcaption></figure>

Digitando un volume nella casella (ad esempio 16000), l'anteprima mostra una barra unica, relativa a 1 ora, con l'indicazione del volume ("16k m³"), e lo slider si sposta di conseguenza. Il volume è salvato automaticamente ("Features saved successfully").

<figure><img src="../../../.gitbook/assets/05_Menu_volume_16000_anteprima (1).jpg" alt=""><figcaption><p><em>Menu delle opzioni - volume di 16.000 m³ e anteprima dell'idrogramma con una barra relativa a 1 ora</em></p></figcaption></figure>

Se il clic destro è eseguito in un punto della mappa in cui non è presente alcun punto, il menu si apre con i comandi "Delete" (Elimina), il volume e "Custom release function" (Funzione di rilascio personalizzata) disattivati (in grigio); restano utilizzabili "New" (Nuovo) e "Clear" (Cancella tutto).

<figure><img src="../../../.gitbook/assets/11_Menu_senza_punto_selezionato.jpg" alt=""><figcaption><p><em>Menu delle opzioni aperto fuori da un punto - i comandi che richiedono un punto selezionato sono disattivati</em></p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/12_Conferma_eliminazione_punto.jpg" alt=""><figcaption><p><em>Delete (Elimina) - richiesta di conferma dell'eliminazione del punto</em></p></figcaption></figure>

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

<figure><img src="../../../.gitbook/assets/07_Release_Hydrograph_16000_1h.jpg" alt=""><figcaption><p>apertura iniziale</p></figcaption></figure>

Suddividendo il rilascio in più ore è possibile scegliere le tre opzioni

* **Generate uniform release** (Genera rilascio uniforme),
* **Generate decreasing release** (Genera rilascio decrescente),
* **Generate typical breach release** (Genera rilascio tipico di rottura)

<figure><img src="../../../.gitbook/assets/13_Release_Hydrograph_uniforme_3h.jpg" alt=""><figcaption><p><strong>Generate uniform release</strong> (Genera rilascio uniforme)</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/14_Release_Hydrograph_decrescente_6h.jpg" alt=""><figcaption><p><strong>Generate decreasing release</strong> (Genera rilascio decrescente)</p></figcaption></figure>

<figure><img src="../../../.gitbook/assets/unif_breach.png" alt=""><figcaption><p><strong>Generate typical breach release</strong> (Genera rilascio tipico di rottura)</p></figcaption></figure>

Con il pulsante "APPLY" (Applica) la finestra si chiude e l'anteprima nel menu delle opzioni del punto si aggiorna, mostrando una barra per ciascuna ora con la relativa altezza.

**Breach Formula (Formula di rottura):** il volume viene calcolato a partire dalle caratteristiche della breccia. I campi sono:

* **Breach Depth (m)** (Profondità della breccia): altezza dell'acqua sul fondo della breccia; una profondità maggiore aumenta la portata specifica;
* **Peak Discharge (m³/s)** (Portata di picco): portata massima del fiume a monte della breccia;
* **Channel Width (m)** (Larghezza dell'alveo): larghezza dell'alveo nel punto della breccia;
* **Breach Width (m)** (Larghezza della breccia): campo non modificabile, calcolato come 2/3 della larghezza dell'alveo;
* **Calculated Volume (m³)** (Volume calcolato): volume totale rilasciato attraverso la breccia, calcolato in base alla portata in uscita e alla durata del rilascio;
* **Release Duration (h)** (Durata del rilascio): numero di ore in cui la breccia scarica; determina il numero di righe della tabella oraria.

Con i valori iniziali (profondità 8 m, portata di picco 500 m³/s, larghezza dell'alveo 60 m) e una durata di 3 ore, il volume calcolato è di 3 082 425 m³, pari a 1 027 475 m³ per ogni ora. In questa modalità i campi "Total Volume" e "Hours Entered" non sono modificabili; il grafico e la tabella oraria mostrano la distribuzione del volume calcolato.

<figure><img src="../../../.gitbook/assets/15_Release_Hydrograph_Breach_Formula.jpg" alt=""><figcaption><p><strong>Breach Formula (Formula di rottura)</strong></p></figcaption></figure>

#### Volume e durata dei singoli punti

{% hint style="info" %}
Ogni punto di rilascio ha un proprio volume e una propria durata. Non è quindi necessario che tutti i punti abbiano la stessa durata, e anche la distribuzione oraria del volume può essere diversa da punto a punto.
{% endhint %}

Ad esempio, definendo tre punti di rilascio, riverevent-1 (16.000 m³ in 1 ora), riverevent-2 (5.000 m³ in 3 ore, con distribuzione uniforme) e riverevent-3 (6.000 m³ in 6 ore, con distribuzione decrescente), lo step 1 del Wizard mostra tre schede, ciascuna con la propria miniatura dell'idrogramma, e un volume totale selezionato ("Total volume selected") di 27.000 m³.

<figure><img src="../../../.gitbook/assets/10_Wizard_step1_tre_punti_durate_diverse.jpg" alt=""><figcaption><p>Volume e durata dei singoli punti di rilascio</p></figcaption></figure>

{% hint style="warning" %}
**In caso di punti con durate diverse, per i modelli UnTrim e SWClone la durata della simulazione (Tmax) deve essere pari o superiore alla durata del rilascio più lungo.**
{% endhint %}

#### Ritorno al Wizard

Dopo aver definito tutti i punti di rilascio, cliccando su "BACK TO WIZARD" (Torna al Wizard) si ritorna allo step 1 del Wizard. Le schede degli eventi riportano nome, volume e miniatura dell'idrogramma, e la dicitura "Total volume selected" (Volume totale selezionato) riporta il volume complessivo rilasciato sull'area del dominio.

Le schede selezionate sono evidenziate e concorrono al volume totale. Il pulsante accanto a "NEW" è "DESELECT ALL" (Deseleziona tutto) quando almeno una scheda è selezionata, e diventa "USE ALL" (Usa tutti) quando nessuna scheda è selezionata.

<figure><img src="../../../.gitbook/assets/wizard.png" alt=""><figcaption><p>Back to wizard</p></figcaption></figure>
