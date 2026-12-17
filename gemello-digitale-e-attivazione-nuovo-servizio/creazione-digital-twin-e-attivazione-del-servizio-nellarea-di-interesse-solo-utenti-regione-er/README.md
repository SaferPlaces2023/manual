---
cover: ../../.gitbook/assets/Asset 10.jpg
coverY: 0
layout:
  width: default
  cover:
    visible: true
    size: hero
    mask: none
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# 💻 Creazione Digital Twin e attivazione del servizio nell'area di interesse - SOLO UTENTI REGIONE ER

Cliccando sul pulsante "_Crea un progetto_ (Create a project)" della pagina I miei progetti (My Projects), si accede alla pagina "_CREA IL DIGITAL TWIN_ (Create the Digital Twin)", un'interfaccia guidata (wizard) che permette di attivare il servizio e di generare il Digital Twin per l'area di interesse designata.

<figure><img src="../../.gitbook/assets/01_er_crea-un-progetto.png" alt=""><figcaption><p>Crea un progetto (Create a project)</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/02_er_crea-il-digital-twin.png" alt=""><figcaption><p><em>CREA IL DIGITAL TWIN</em> (Create the Digital Twin)</p></figcaption></figure>

Per gli utenti abilitati della Protezione Civile della Regione Emilia-Romagna, la procedura di attivazione del servizio SaferPlaces segue un wizard (procedura guidata) semplificato. Questo richiede soltanto la definizione dell'area di interesse e il nome del progetto, mentre i layer (livelli) necessari alla generazione del Digital Twin e all'attivazione del servizio vengono acquisiti automaticamente.

Nell'header (intestazione) in alto, a fianco del logo di SaferPlaces, è presente la casella di ricerca "_Cerca_ (Search)", che permette di cercare e raggiungere sulla mappa:

* località e comuni
* indirizzi - icona globo
* bacini idrografici - icona layer (livello)

<figure><img src="../../.gitbook/assets/03_er_ricerca.png" alt=""><figcaption><p>Cerca (Search): risultati per bacino idrografico e per località</p></figcaption></figure>

Sono disponibili due modalità di attivazione della piattaforma SaferPlaces per una specifica area di interesse (AOI, Area Of Interest).

La prima modalità consiste nella definizione di un rettangolo, cliccando sul pulsante **Seleziona per area (Select by area)**, attiva per impostazione predefinita. L'area si disegna sulla mappa tenendo premuto il tasto Maiusc (Shift) e trascinando il puntatore, come ricordato dal suggerimento "_Maiusc + Trascina per selezionare un'area_ (Shift + Drag to select an area)" in basso a sinistra sulla mappa. Durante il disegno è indicata la dimensione dell'area selezionata (ad esempio 5.8km x 4.4km).

<figure><img src="../../.gitbook/assets/04_er_seleziona-per-area.png" alt=""><figcaption><p>Seleziona per area (Select by area)</p></figcaption></figure>

La seconda modalità consiste nella selezione di una o più aree predefinite, cliccando sul pulsante **Seleziona aree predefinite (Select by basins)**. Per gli utenti della Regione Emilia-Romagna le aree predefinite sono i bacini idrografici: sulla mappa sono rappresentati i bacini (in verde) e i corsi d'acqua (in blu), con le relative etichette. Cliccando su un bacino lo si seleziona e viene evidenziato. Per aggiungere altri bacini si tiene premuto il tasto Maiusc (Shift) mentre si clicca. I bacini selezionati devono essere adiacenti: cliccando su un bacino non confinante, la selezione riparte da quest'ultimo e compare il messaggio "_L'area non è adiacente alla selezione: la selezione è ripartita da essa_ (The area is not adjacent to the selection: the selection restarted from it)".

<figure><img src="../../.gitbook/assets/05_er_seleziona-aree-predefinite.png" alt=""><figcaption><p>Seleziona aree predefinite (Select by basins)</p></figcaption></figure>

{% hint style="warning" %}
Il rettangolo che racchiude la selezione non può superare i 350 km². Oltre questo limite compare un messaggio di avviso e il pulsante Crea Digital Twin (Create Digital Twin) resta disabilitato: è necessario ridurre la selezione.
{% endhint %}

È quindi necessario definire un'area di attivazione scegliendo una delle due modalità:

* selezione di un'area rettangolare - cliccando sul pulsante Seleziona per area (Select by area)
* selezione di una o più aree predefinite (bacini idrografici) - cliccando sul pulsante Seleziona aree predefinite (Select by basins)

Sul pannello di destra "_LIVELLI_ (Layers)" sono elencati i layer (livelli) che possono essere visualizzati anche nella fase di attivazione dell'AOI: il gruppo WMS (con i servizi della Regione Emilia-Romagna) e il gruppo basemaps (mappe di base).

Alcuni layer (livelli) fanno riferimento a servizi GIS WMS della Regione Emilia-Romagna.

<figure><img src="../../.gitbook/assets/06_er_livelli.png" alt=""><figcaption><p>Pannello Livelli (Layers)</p></figcaption></figure>

Una volta definita l'area (area rettangolare o aree predefinite), il pulsante **Crea Digital Twin (Create Digital Twin)**, inizialmente disabilitato, diventa utilizzabile. Cliccandolo si avvia il download (scaricamento) dei layer di input necessari per attivare il nuovo progetto, con una barra di avanzamento che riporta la percentuale di completamento e una "X" per annullare l'operazione. L'operazione richiede in genere alcuni minuti (circa 2 minuti per un'area di dimensioni ridotte) e termina con il messaggio "_Digital Twin creato_ (Digital Twin created successfully)".

{% hint style="info" %}
Il download (scaricamento) non parte in automatico dopo la selezione dell'area: è necessario cliccare su Crea Digital Twin (Create Digital Twin). Al termine, si procede con l'assegnazione del nome e il salvataggio del progetto (pagina Crea e Finalizza il Progetto RER).
{% endhint %}

I layer (livelli) acquisiti sono descritti nelle pagine seguenti:

[dtm-rer-raster-geotiff.md](dtm-rer-raster-geotiff.md "mention") Modello digitale del terreno

[edifici-rer-vettoriale-shapefile.md](edifici-rer-vettoriale-shapefile.md "mention")

[argini-embankments\_rer.md](argini-embankments_rer.md "mention")

[land-use-rer-tasso-di-infiltrazione-rer-litologia-rer-raster-geotiff.md](land-use-rer-tasso-di-infiltrazione-rer-litologia-rer-raster-geotiff.md "mention")

[layer-geospaziali-aggiuntivi-raster-e-vettoriali-wms-service.md](layer-geospaziali-aggiuntivi-raster-e-vettoriali-wms-service.md "mention")

[crea-e-finalizza-il-progetto-rer.md](crea-e-finalizza-il-progetto-rer.md "mention")

### Video Esempio di creazione di gemello digitale tramite "Seleziona per area" (Select by area)

{% embed url="https://drive.google.com/file/d/12zbwsBhh0Og03qJXEve-mnjcefsKwx5W/view?usp=drive_link" %}

### Video Esempio di creazione di gemello digitale tramite "Seleziona aree predefinite" (Select by basins)

{% embed url="https://drive.google.com/file/d/1lZHQ63cauZ0yAAQ6mrOHAFIi7a2fWpr8/view?usp=drive_link" %}
