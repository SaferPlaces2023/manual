# 🧱 Modifica del Terreno - Ground Modification

Gli strumenti di **Ground Modification** (Modifica del terreno) consentono di modificare la quota del DTM (Digital Terrain Model, Modello Digitale del Terreno) all'interno del progetto, per verificare l'effetto di interventi sul territorio prima di eseguire una simulazione. Sono disponibili due strumenti:

* **Wall** (Muro): elemento lineare con altezza assegnata, che simula barriere fisiche come muri, argini e dune;
* **Holes** (Buche): elemento poligonale con profondità assegnata, che simula depressioni e scavi in cui l'acqua può accumularsi.

Entrambi gli strumenti si trovano nel menu **dtm editings tools** (strumenti di modifica del DTM) della [barra-superiore.md](../saferplaces-interfaccia-gui-web/barra-superiore.md "mention"). Gli elementi disegnati vengono salvati nel gruppo **ground-modifications** (modifiche del terreno), contenuto nel gruppo **Mitigations** (Misure di mitigazione) del pannello dei layer (Livelli), rispettivamente nei layer **wall** e **hole**.

{% hint style="info" %}
Gli elementi vengono salvati automaticamente nel progetto al termine del disegno e a ogni modifica dei parametri: la piattaforma conferma l'operazione con il messaggio "Features saved successfully" (Elementi salvati con successo). Non è quindi necessario un salvataggio manuale.
{% endhint %}

Per una descrizione generale delle misure di mitigazione e dei loro effetti si rimanda alla pagina [misure-di-mitigazione-del-rischio-di-alluvione.md](../misure-di-mitigazione/misure-di-mitigazione-del-rischio-di-alluvione.md "mention").

## Disegnare un muro (Wall)

**Passo 1 - Selezionare lo strumento.** Aprire il progetto, cliccare sul pulsante **dtm editings tools** (strumenti di modifica del DTM) della Barra superiore e scegliere la voce **Wall** (Muro) dal menu che si apre.

<figure><img src="../.gitbook/assets/01_menu_dtm_editings_tools.png" alt=""><figcaption><p> <em>Menu dtm editings tools con le voci Wall (Muro) e Holes (Buche).</em></p></figcaption></figure>

**Passo 2 - Leggere il suggerimento.** Dopo la selezione dello strumento, spostando il puntatore sulla mappa compare il suggerimento "Right-click → New to draw a feature" (Clic destro → Nuovo per disegnare un elemento), che indica come iniziare il disegno.

<figure><img src="../.gitbook/assets/02_suggerimento_right_click_new.jpg" alt=""><figcaption><p><em>Suggerimento mostrato sulla mappa dopo la selezione dello strumento Wall (Muro).</em></p></figcaption></figure>

**Passo 3 - Avviare un nuovo elemento.** Cliccare con il tasto destro sulla mappa, nel punto in cui si vuole iniziare il muro. Si apre un menu contestuale con le voci **New** (Nuovo), **Edit** (Modifica), **Delete** (Elimina) e **Clear** (Pulisci), seguite dai parametri dell'elemento. Per disegnare un nuovo muro si sceglie **New** (Nuovo).

<figure><img src="../.gitbook/assets/03_menu_contestuale_wall_new.jpg" alt=""><figcaption><p><em>Menu contestuale dello strumento Wall (Muro) con la voce New (Nuovo).</em></p></figcaption></figure>

**Passo 4 - Disegnare la linea.** In basso a sinistra la piattaforma mostra le istruzioni "Click to add vertices | Double-click to finish | Esc to cancel" (Clic per aggiungere vertici | Doppio clic per terminare | Esc per annullare). Si cliccano quindi sulla mappa i punti (vertici) che compongono il muro, seguendo il tracciato desiderato. Durante il disegno la linea tratteggiata mostra l'altezza corrente, inizialmente 0 m.

<figure><img src="../.gitbook/assets/04_wall_disegno_vertici.jpg" alt=""><figcaption><p><em>Muro in fase di disegno: vertici inseriti con il clic sulla mappa.</em></p></figcaption></figure>

**Passo 5 - Terminare il disegno.** Con un doppio clic sull'ultimo punto il muro viene completato. L'elemento riceve un nome progressivo (ad esempio wall-2), viene evidenziato in arancione come elemento selezionato e viene salvato automaticamente.

<figure><img src="../.gitbook/assets/05_wall_completato_salvato.jpg" alt=""><figcaption><p><em>Muro completato e salvato (messaggio "Features saved successfully").</em></p></figcaption></figure>

**Passo 6 - Aprire i parametri del muro.** Con il tasto destro sul muro appena disegnato si apre il menu con il nome dell'elemento (ad esempio wall-2) e i suoi parametri:

| Parametro                  | Descrizione                                                                                    | Valore predefinito |
| -------------------------- | ---------------------------------------------------------------------------------------------- | ------------------ |
| **Mode** (Modalità)        | Modalità di modifica del DTM: **add** (aggiungi) oppure **level** (livella)                    | add                |
| **Height \[m]** (Altezza)  | Altezza del muro in metri, impostabile con il cursore o digitando il valore nel campo numerico | 0                  |
| **Slope** (Pendenza)       | Inclinazione dei fianchi del muro: 30°, 45°, 60° oppure 90°                                    | 90°                |
| **Width \[m]** (Larghezza) | Larghezza del muro in metri                                                                    | 1                  |

<figure><img src="../.gitbook/assets/06_wall_menu_parametri.png" alt=""><figcaption><p><em>Parametri del muro: Mode (Modalità), Height (Altezza), Slope (Pendenza) e Width (Larghezza).</em></p></figcaption></figure>

**Passo 7 - Impostare l'altezza.** Si seleziona il campo numerico di Height \[m] (Altezza), si digita il valore desiderato, ad esempio 3, e si preme Invio. Il valore viene salvato in automatico e compare nell'etichetta del muro sulla mappa (ad esempio "wall-2 3m").

<figure><img src="../.gitbook/assets/07_wall_altezza_3m.jpg" alt=""><figcaption><p><em>Altezza del muro impostata a 3 m.</em></p></figcaption></figure>

**Passo 8 - Scegliere la modalità.** Nel campo Mode (Modalità) si può scegliere tra **add** (aggiungi), impostata per impostazione predefinita, e **level** (livella). La scelta viene salvata insieme agli altri parametri.

<figure><img src="../.gitbook/assets/08_wall_modalita_level.png" alt=""><figcaption><p><em>Selezione della modalità level (livella) per il muro</em></p></figcaption></figure>

**Passo 9 - Verificare il risultato.** Chiuso il menu, il muro appare sulla mappa come linea gialla con l'etichetta del nome e dell'altezza.

<figure><img src="../.gitbook/assets/09_wall_risultato_dettaglio.png" alt=""><figcaption><p><em>Muro wall-2 con altezza 3 m sulla mappa.</em></p></figcaption></figure>



{% hint style="info" %}
Per modificare o eliminare un muro già disegnato si seleziona l'elemento e si utilizzano dal menu contestuale le voci **Edit** (Modifica) e **Delete** (Elimina). I parametri possono essere cambiati in qualsiasi momento riaprendo il menu dell'elemento.
{% endhint %}

## Disegnare una buca (Holes)

**Passo 1 - Selezionare lo strumento.** Dal menu **dtm editings tools** (strumenti di modifica del DTM) della Barra superiore si sceglie la voce **Holes** (Buche), come mostrato nella Figura seguente.

<figure><img src="../.gitbook/assets/01_menu_dtm_editings_tools (1).png" alt=""><figcaption><p> <em>Menu dtm editings tools con le voci Wall (Muro) e Holes (Buche).</em></p></figcaption></figure>

**Passo 2 - Avviare un nuovo elemento.** Cliccare con il tasto destro sulla mappa, nel punto in cui si vuole iniziare la buca. Il menu contestuale contiene le voci **New** (Nuovo), **Edit** (Modifica), **Delete** (Elimina) e **Clear** (Pulisci), seguite dal parametro **Depth \[m]** (Profondità). Si sceglie **New** (Nuovo). Il suggerimento "Right-click → New to draw a feature" (Clic destro → Nuovo per disegnare un elemento) resta visibile sulla mappa.

<figure><img src="../.gitbook/assets/10_menu_contestuale_holes_new.jpg" alt=""><figcaption><p><em>Figura 10 - Menu contestuale dello strumento Holes (Buche) con la voce New (Nuovo) e il parametro Depth (Profondità).</em></p></figcaption></figure>

**Passo 3 - Disegnare il poligono.** Come per il muro, la piattaforma mostra le istruzioni "Click to add vertices | Double-click to finish | Esc to cancel" (Clic per aggiungere vertici | Doppio clic per terminare | Esc per annullare). Per una buca di forma quadrangolare bastano quattro vertici: si cliccano sulla mappa i primi tre punti del contorno. Durante il disegno l'area prende forma e l'etichetta mostra "???" e un volume di circa 0 m³, perché la profondità non è ancora stata assegnata.

<figure><img src="../.gitbook/assets/11_hole_disegno_3_vertici.jpg" alt=""><figcaption><p> <em>Buca in fase di disegno: primi tre vertici del poligono inseriti sulla mappa.</em></p></figcaption></figure>

**Passo 4 - Terminare il disegno.** Con un doppio clic si inserisce il quarto e ultimo vertice e il poligono viene chiuso. L'elemento riceve un nome progressivo (ad esempio hole-3), viene evidenziato in arancione e salvato automaticamente. Intorno all'elemento selezionato compaiono i comandi per ruotarlo, spostarlo e ridimensionarlo.

<figure><img src="../.gitbook/assets/12_hole_completata_4_vertici_salvata.jpg" alt=""><figcaption><p><em>Buca a quattro vertici completata e salvata, con i comandi di rotazione, spostamento e ridimensionamento.</em></p></figcaption></figure>

**Passo 5 - Impostare i parametri.** Con il tasto destro sulla buca si apre il menu con il nome dell'elemento (ad esempio hole-3) e i parametri:

| Parametro                   | Descrizione                                                                                         | Valore predefinito |
| --------------------------- | --------------------------------------------------------------------------------------------------- | ------------------ |
| **Depth \[m]** (Profondità) | Profondità della buca in metri, impostabile con il cursore o digitando il valore nel campo numerico | 0                  |
| **Slope** (Pendenza)        | Inclinazione dei fianchi della buca: 30°, 45°, 60° oppure 90°                                       | 90°                |

Per impostare la profondità si seleziona il campo numerico di Depth \[m] (Profondità), si digita il valore, ad esempio 2, e si preme Invio.

<figure><img src="../.gitbook/assets/13_hole_menu_profondita.png" alt=""><figcaption><p><em>Parametro Depth (Profondità) impostato a 2 m.</em></p></figcaption></figure>

**Passo 6 - Verificare il risultato.** Chiuso il menu, la buca appare sulla mappa come poligono scuro. L'etichetta riporta il nome dell'elemento e il volume complessivo della buca, calcolato in base all'area disegnata e alla profondità impostata (ad esempio "hole-3 ≈ 650'925 m³").

<figure><img src="../.gitbook/assets/14_hole_risultato_dettaglio.png" alt=""><figcaption><p><em>Buca hole-3 con il volume calcolato nell'etichetta.</em></p></figcaption></figure>

<figure><img src="../.gitbook/assets/15_mappa_finale_wall_e_hole.jpg" alt=""><figcaption><p><em>Mappa del progetto con il muro (wall-2) e la buca (hole-3) disegnati nel gruppo ground-modifications.</em></p></figcaption></figure>



{% hint style="warning" %}
Gli elementi di Ground Modification (Modifica del terreno) modificano la quota del DTM del progetto. Dopo averli disegnati si consiglia di controllarne posizione e parametri prima di avviare una simulazione, perché l'effetto sui risultati dipende direttamente da altezza, profondità e forma degli elementi inseriti. Per la definizione degli scenari si rimanda alla pagina [definizione-scenario-source-scenarios](definizione-scenario-source-scenarios/ "mention").
{% endhint %}
