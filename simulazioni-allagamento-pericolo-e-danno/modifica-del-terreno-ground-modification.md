# 🧱 Modifica del Terreno - Ground Modification

Gli strumenti di **Modifica del terreno** (Ground Modification) consentono di modificare la quota del DTM (Digital Terrain Model, Modello Digitale del Terreno) all'interno del progetto, per verificare l'effetto di interventi sul territorio prima di eseguire una simulazione. Sono disponibili due strumenti:

* **Muro** (Wall): elemento lineare con altezza assegnata, che simula barriere fisiche come muri, argini e dune;
* **Buchi** (Holes): elemento poligonale con profondità assegnata, che simula depressioni e scavi in cui l'acqua può accumularsi.

Entrambi gli strumenti si trovano nel menù **Strumenti di modifica del DTM** (DTM editing tools) della [barra-superiore.md](../saferplaces-interfaccia-gui-web/barra-superiore.md "mention"). Gli elementi disegnati vengono salvati nel gruppo **ground-modifications** (modifiche del terreno), contenuto nel gruppo **Mitigations** (Misure di mitigazione) del pannello **Livelli** (Layers), rispettivamente nei layer **wall** e **hole**.

{% hint style="info" %}
Gli elementi vengono salvati automaticamente nel progetto al termine del disegno e a ogni modifica dei parametri: la piattaforma conferma l'operazione con il messaggio "Elementi salvati" (Features saved), accanto al quale il link "Disattiva" (Disable) consente di disattivare le notifiche. Non è quindi necessario un salvataggio manuale degli elementi.
{% endhint %}

{% hint style="info" %}
**Annullare e ripristinare una modifica.** Con la combinazione di tasti **CTRL+Z** si annulla l'ultima modifica effettuata (Undo, Annulla), anche l'eliminazione di un elemento, mentre con **CTRL+Y** si ripristina ciò che era stato annullato (Redo, Ripristina). Durante il disegno di un nuovo elemento, CTRL+Z rimuove l'ultimo vertice inserito.
{% endhint %}

{% hint style="warning" %}
**DTM modificato.** Quando si esegue una simulazione selezionando muri e/o buchi nel passo delle modifiche del terreno del Wizard, nella cartella della simulazione, insieme ai risultati, viene inserito anche il nuovo DTM modificato (layer LIDAR\_RER\_ seguito dal nome della simulazione e dal suffisso .edited, ad esempio LIDAR\_RER\_RAIN161147.edited), che include le modifiche indicate. Insieme al DTM modificato vengono creati, nello stesso gruppo, anche i layer streams, watersheds.labels e bluespots.labels, calcolati sul nuovo DTM. Se nella simulazione non si considerano modifiche del terreno, il DTM modificato e questi layer non vengono creati.
{% endhint %}

Per una descrizione generale delle misure di mitigazione e dei loro effetti si rimanda alla pagina [misure-di-mitigazione-del-rischio-di-alluvione.md](../misure-di-mitigazione/misure-di-mitigazione-del-rischio-di-alluvione.md "mention").

## Disegnare un muro (Wall)

**Passo 1 - Selezionare lo strumento.** Dopo aver aperto il progetto, si clicca sul pulsante **Strumenti di modifica del DTM** (DTM editing tools) della Barra superiore e si sceglie la voce **Muro** (Wall) dal menù che si apre.

<figure><img src="../.gitbook/assets/01 Menu strumenti DTM.png" alt=""><figcaption><p><em>Menù Strumenti di modifica del DTM (DTM editing tools) con le voci Muro (Wall) e Buchi (Holes).</em></p></figcaption></figure>

**Passo 2 - Leggere il suggerimento.** Dopo la selezione dello strumento, spostando il puntatore sulla mappa compare il suggerimento "Doppio clic per disegnare" (Double-click to draw). In basso, una barra di aiuto riporta: "Modifica muro" (Edit wall), Clic seleziona, Shift selezione multipla, Shift+Trascina area, Clic destro opzioni, Doppio clic su spazio vuoto o Esc per disegnare.

<figure><img src="../.gitbook/assets/02 Suggerimento doppio clic.png" alt=""><figcaption><p><em>Suggerimento mostrato sulla mappa dopo la selezione dello strumento Muro (Wall).</em></p></figcaption></figure>

**Passo 3 - Avviare un nuovo elemento.** Si può fare doppio clic su un punto vuoto della mappa, oppure cliccare con il tasto destro e scegliere **Nuovo** (New). Il menù contestuale contiene le voci **Nuovo** (New), **Modifica** (Edit), **Elimina** (Delete) e **Svuota** (Clear), seguite dai parametri dell'elemento.

<figure><img src="../.gitbook/assets/03 Menu contestuale muro.png" alt=""><figcaption><p><em>Menù contestuale dello strumento Muro (Wall) con la voce Nuovo (New).</em></p></figcaption></figure>

**Passo 4 - Disegnare la linea.** Si cliccano sulla mappa i punti (vertici) che compongono il muro, seguendo il tracciato desiderato. In basso la barra di aiuto riporta: "Disegno muro" (Draw wall), Clic aggiungi un vertice, Doppio clic termina, Ctrl+Z ultimo vertice, Esc o Clic destro annulla il tracciato, Clic su un elemento per modificarlo. Durante il disegno l'etichetta mostra il nome dell'elemento e la lunghezza del tracciato (ad esempio "wall-1 0.40km").

<figure><img src="../.gitbook/assets/04_wall_disegno_vertici.jpg" alt=""><figcaption><p><em>Muro in fase di disegno: vertici inseriti con il clic sulla mappa.</em></p></figcaption></figure>

**Passo 5 - Terminare il disegno.** Con un doppio clic sull'ultimo punto il muro viene completato. L'elemento riceve un nome progressivo (ad esempio wall-1), viene evidenziato in arancione come elemento selezionato e viene salvato automaticamente.

<figure><img src="../.gitbook/assets/05_wall_completato_salvato.jpg" alt=""><figcaption><p><em>Muro completato e salvato (messaggio "Elementi salvati").</em></p></figcaption></figure>

**Passo 6 - Aprire i parametri del muro.** Con il tasto destro sul muro appena disegnato si apre il menù con il nome dell'elemento (ad esempio wall-1) e i suoi parametri:

| Parametro                  | Descrizione                                                                                    | Valore predefinito |
| -------------------------- | ---------------------------------------------------------------------------------------------- | ------------------ |
| **Modalità** (Mode)        | Modalità di modifica del DTM: **aggiungi** (add) oppure **livella** (level)                    | aggiungi           |
| **Height \[m]** (Altezza)  | Altezza del muro in metri, impostabile con il cursore o digitando il valore nel campo numerico | 10                 |
| **Pendenza** (Slope)       | Inclinazione dei fianchi del muro: 30°, 45°, 60° oppure 90°                                    | 90°                |
| **Width \[m]** (Larghezza) | Larghezza del muro in metri                                                                    | 1                  |

<figure><img src="../.gitbook/assets/06 Parametri muro.png" alt=""><figcaption><p><em>Parametri del muro: Modalità (Mode), Height (Altezza), Pendenza (Slope) e Width (Larghezza).</em></p></figcaption></figure>

**Passo 7 - Impostare l'altezza.** Si seleziona il campo numerico di Height \[m] (Altezza), si digita il valore desiderato, ad esempio 3, e si preme Invio. Il valore viene salvato in automatico.

<figure><img src="../.gitbook/assets/07_wall_altezza_3m.jpg" alt=""><figcaption><p><em>Altezza del muro impostata a 3 m.</em></p></figcaption></figure>

**Passo 8 - Scegliere la modalità.** Nel campo Modalità (Mode) si può scegliere tra **aggiungi** (add), impostata per impostazione predefinita, e **livella** (level). La scelta viene salvata insieme agli altri parametri.

<figure><img src="../.gitbook/assets/08_wall_modalita_level.png" alt=""><figcaption><p><em>Selezione della modalità livella (level) per il muro</em></p></figcaption></figure>

**Passo 9 - Verificare il risultato.** Chiuso il menù, il muro appare sulla mappa come linea gialla con la relativa etichetta.

<figure><img src="../.gitbook/assets/09_wall_risultato_dettaglio.png" alt=""><figcaption><p><em>Muro sulla mappa.</em></p></figcaption></figure>

{% hint style="info" %}
Per modificare o eliminare un muro già disegnato si seleziona l'elemento e si utilizzano dal menù contestuale le voci **Modifica** (Edit) ed **Elimina** (Delete). I parametri possono essere cambiati in qualsiasi momento riaprendo il menù dell'elemento.
{% endhint %}

### _Video esempio creazione di un muro_

{% embed url="https://drive.google.com/file/d/1PQJpmwo5g1yd5WStg1P0JJF1vwfM5LuR/view?usp=drive_link" %}

## Disegnare un buco (Holes)

**Passo 1 - Selezionare lo strumento.** Dal menù **Strumenti di modifica del DTM** (DTM editing tools) della Barra superiore si sceglie la voce **Buchi** (Holes), come mostrato nella Figura seguente.

<figure><img src="../.gitbook/assets/01 Menu strumenti DTM.png" alt=""><figcaption><p><em>Menù Strumenti di modifica del DTM (DTM editing tools) con le voci Muro (Wall) e Buchi (Holes).</em></p></figcaption></figure>

**Passo 2 - Avviare un nuovo elemento.** Si può fare doppio clic su un punto vuoto della mappa, oppure cliccare con il tasto destro e scegliere **Nuovo** (New). Il menù contestuale contiene le voci **Nuovo** (New), **Modifica** (Edit), **Elimina** (Delete) e **Svuota** (Clear), seguite dal parametro **Depth \[m]** (Profondità).

<figure><img src="../.gitbook/assets/10_menu_contestuale_holes_new.jpg" alt=""><figcaption><p><em>Menù contestuale dello strumento Buchi (Holes) con la voce Nuovo (New) e il parametro Depth (Profondità).</em></p></figcaption></figure>

**Passo 3 - Disegnare il poligono.** Per un buco di forma quadrangolare bastano quattro vertici: si cliccano sulla mappa i primi tre punti del contorno. In basso la barra di aiuto riporta "Disegno buco" (Draw hole), con gli stessi comandi descritti per il muro. Con CTRL+Z è possibile rimuovere l'ultimo vertice inserito.

<figure><img src="../.gitbook/assets/11_hole_disegno_3_vertici.jpg" alt=""><figcaption><p><em>Buco in fase di disegno: primi tre vertici del poligono inseriti sulla mappa.</em></p></figcaption></figure>

**Passo 4 - Terminare il disegno.** Con un doppio clic si inserisce il quarto e ultimo vertice e il poligono viene chiuso. L'elemento riceve un nome progressivo (ad esempio hole-2), viene evidenziato in arancione e salvato automaticamente. Intorno all'elemento selezionato compaiono i comandi per spostarlo, ruotarlo, ridimensionarlo ed eliminarlo, descritti nel paragrafo "Modificare ed eliminare un elemento disegnato".

<figure><img src="../.gitbook/assets/12_hole_completata_4_vertici_salvata.jpg" alt=""><figcaption><p><em>Buco a quattro vertici completato e salvato, con i comandi di rotazione, spostamento e ridimensionamento.</em></p></figcaption></figure>

**Passo 5 - Impostare i parametri.** Con il tasto destro sul buco si apre il menù con il nome dell'elemento (ad esempio hole-2) e i parametri:

| Parametro                   | Descrizione                                                                                       | Valore predefinito |
| --------------------------- | ------------------------------------------------------------------------------------------------- | ------------------ |
| **Depth \[m]** (Profondità) | Profondità del buco in metri, impostabile con il cursore o digitando il valore nel campo numerico | 10                 |
| **Pendenza** (Slope)        | Inclinazione dei fianchi del buco: 30°, 45°, 60° oppure 90°                                       | 90°                |

Per impostare la profondità si seleziona il campo numerico di Depth \[m] (Profondità), si digita il valore, ad esempio 2, e si preme Invio.

<figure><img src="../.gitbook/assets/13_hole_menu_profondita.png" alt=""><figcaption><p><em>Parametro Depth (Profondità) del buco.</em></p></figcaption></figure>

**Passo 6 - Verificare il risultato.** Chiuso il menù, il buco appare sulla mappa come poligono scuro. L'etichetta riporta il nome dell'elemento e il volume complessivo del buco, calcolato in base all'area disegnata e alla profondità impostata (ad esempio "hole-2 \~ 964 k m³").

<figure><img src="../.gitbook/assets/14_hole_risultato_dettaglio.png" alt=""><figcaption><p><em>Buco con il volume calcolato nell'etichetta.</em></p></figcaption></figure>

<figure><img src="../.gitbook/assets/15_mappa_finale_wall_e_hole.jpg" alt=""><figcaption><p><em>Mappa del progetto con un muro e un buco disegnati nel gruppo ground-modifications.</em></p></figcaption></figure>

## Modificare ed eliminare un elemento disegnato

Un elemento già disegnato può essere modificato in due modi: con il menù del tasto destro e con i comandi che compaiono intorno alla figura.

**Menù del tasto destro.** Con il tasto destro sull'elemento si apre il menù con le voci **Nuovo** (New), **Modifica** (Edit), **Elimina** (Delete) e **Svuota** (Clear) e con i parametri dell'elemento (altezza, profondità, pendenza e così via), modificabili in qualsiasi momento.

**Comandi intorno alla figura.** Con lo strumento Muro (Wall) o Buchi (Holes) attivo, cliccando su un elemento lo si seleziona: l'elemento diventa arancione e intorno a esso compaiono i seguenti comandi, utilizzabili direttamente sulla mappa:

* **Move** (Sposta) - icona a croce, in alto a sinistra: trascinandola si sposta l'intero elemento;
* **Rotate** (Ruota) - icona con freccia circolare, in alto: trascinandola si ruota l'elemento;
* **Delete** (Elimina) - icona rossa con cestino, in alto a destra: elimina l'elemento, previa conferma ("Vuoi davvero eliminare l'elemento selezionato?", Are you sure to delete the selected feature?), con i pulsanti **OK** e **CANCEL** (Annulla); la casella "Non chiedermelo più prima di eliminare elementi" (Don't ask me again) disattiva la richiesta di conferma, che si può riattivare nelle impostazioni del progetto;
* **Resize** (Ridimensiona) - icona in basso a destra: trascinandola si ridimensiona l'elemento;
* **cursore dell'altezza o della profondità** - sotto la figura (ad esempio "10 m"): trascinandolo si modifica il valore.

Ogni modifica viene salvata automaticamente. Con **CTRL+Z** si annulla l'ultima modifica (ad esempio uno spostamento o un'eliminazione) e con **CTRL+Y** la si ripristina.

Per selezionare più elementi si tiene premuto il tasto **Shift** durante il clic; con **Shift + trascinamento** si seleziona un'area. Il tasto **Esc** consente di passare al disegno di un nuovo elemento, così come un doppio clic su un'area vuota della mappa.

<figure><img src="../.gitbook/assets/03_Buca_comandi_intorno_alla_figura.png" alt=""><figcaption><p><em>Buco selezionato con i comandi Move, Rotate, Delete, Resize e il cursore della profondità.</em></p></figcaption></figure>

<figure><img src="../.gitbook/assets/04_Muro_comandi_intorno_alla_figura.png" alt=""><figcaption><p><em>Muro selezionato con i comandi Move, Rotate, Delete, Resize e il cursore dell'altezza.</em></p></figcaption></figure>

{% hint style="warning" %}
Gli elementi di Modifica del terreno (Ground Modification) modificano la quota del DTM del progetto. Dopo averli disegnati si consiglia di controllarne posizione e parametri prima di avviare una simulazione, perché l'effetto sui risultati dipende direttamente da altezza, profondità e forma degli elementi inseriti. Per la definizione degli scenari si rimanda alla pagina [definizione-scenario-source-scenarios](definizione-scenario-source-scenarios/ "mention").
{% endhint %}

### _Video esempio creazione di una buca_

{% embed url="https://drive.google.com/file/d/13vqS-hmqBsv00tNvaT-Je_feErvsbXas/view?usp=drive_link" %}
