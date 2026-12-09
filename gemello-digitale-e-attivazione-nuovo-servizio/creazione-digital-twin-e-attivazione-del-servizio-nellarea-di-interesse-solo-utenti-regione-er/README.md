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

Cliccando sul pulsante "_Create a project_ (Crea un progetto)" della pagina My Projects (I miei progetti), si accede alla pagina "_CREATE THE DIGITAL TWIN_ (Crea il Digital Twin)", un'interfaccia guidata (wizard) che permette di attivare il servizio e di generare il Digital Twin per l'area di interesse designata.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FUJFEStCqhEcEIYlGj9J8%2Fimage.png?alt=media&#x26;token=0f03bacf-c3b4-49b8-86e0-15d89015e9ce" alt=""><figcaption><p>Create a new project (Crea un nuovo progetto)</p></figcaption></figure>

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FRbyW3pDJj7i1yUQggToJ%2F01_er_create-project.png?alt=media&#x26;token=04952b66-f838-4356-a762-e258dc21a6e0" alt=""><figcaption><p><em>CREATE THE DIGITAL TWIN</em></p></figcaption></figure>

Per gli utenti abilitati della Protezione Civile della Regione Emilia-Romagna, la procedura di attivazione del servizio SaferPlaces segue un wizard semplificato. Questo richiede soltanto la definizione dell'area di interesse e il nome del progetto, mentre i layer necessari alla generazione del Digital Twin e all'attivazione del servizio vengono acquisiti automaticamente.

Nell'header in alto, a fianco del logo di SaferPlaces, è presente la casella di ricerca "_Search_ (Cerca)", che permette di cercare e raggiungere sulla mappa:

* località e comuni
* indirizzi - icona globo
* bacini idrografici - icona layer

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2Fb3EOj8QVdc5Kj0HPWvbQ%2F02_er_ricerca.png?alt=media&#x26;token=d16ea534-7d86-4137-9627-95a30ebeefb5" alt=""><figcaption><p>Search (Cerca): risultati per bacino idrografico e per località</p></figcaption></figure>

Sono disponibili due modalità di attivazione della piattaforma SaferPlaces per una specifica area di interesse (AOI, Area Of Interest).

La prima modalità consiste nella definizione di un rettangolo, cliccando sul pulsante **Select by area (Seleziona per area)**, attiva per impostazione predefinita. L'area si disegna sulla mappa tenendo premuto il tasto Maiusc (Shift) e trascinando il puntatore, come ricordato dal suggerimento "_Shift + Drag to select an area_ (Maiusc + trascina per selezionare un'area)" in basso a sinistra sulla mappa. Durante il disegno è indicata la dimensione dell'area selezionata (ad esempio 2.9km x 2.6km).

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FeRxz5d4JDwVZqioC7YP2%2F03_er_select-by-area.png?alt=media&#x26;token=e5b7c82e-4bce-4840-86ab-eb08dd4a832c" alt=""><figcaption><p>Select by Area (Seleziona per area)</p></figcaption></figure>

La seconda modalità consiste nella selezione di uno o più bacini idrografici, cliccando sul pulsante **Select by basin (Seleziona per bacino)**. Sulla mappa sono rappresentati i bacini (in verde) e i corsi d'acqua (in blu), con le relative etichette; il bacino sul quale si posiziona il puntatore o che viene selezionato è evidenziato. L'indicazione "_No layer selected_ (Nessun layer selezionato)" in basso a sinistra segnala che nessun bacino è stato ancora scelto.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FTwCXwOp6dfxB6wPfKMxg%2F04_er_select-by-basin.png?alt=media&#x26;token=095b2afe-1c90-4eec-94a3-13811fde503c" alt=""><figcaption><p>Select by Basin (Seleziona per bacino)</p></figcaption></figure>

È quindi necessario definire un'area di attivazione scegliendo una delle due modalità:

* selezione di un'area rettangolare - cliccando sul pulsante Select by area (Seleziona per area)
* selezione di uno o più bacini idrografici - cliccando sul pulsante Select by basin (Seleziona per bacino)

Sul pannello di destra "_LAYERS_ (Layer)" sono elencati i layer che possono essere visualizzati anche nella fase di attivazione dell'AOI: il gruppo WMS (con i servizi della Regione Emilia-Romagna) e il gruppo basemaps (mappe di base).

Alcuni layer fanno riferimento a servizi GIS WMS della Regione Emilia-Romagna.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FmKh2B292JEtezIFaTQmd%2F04_V2_wms.png?alt=media&#x26;token=ab2e4f71-d9e5-4ca1-a850-bda7f54b5ea5" alt=""><figcaption><p>Pannello Layers (Layer)</p></figcaption></figure>

Una volta definita l'area (area rettangolare o bacino idrografico), il pulsante **Create Digital Twin (Crea Digital Twin)**, inizialmente disabilitato, diventa utilizzabile. Cliccandolo si avvia il download dei layer di input necessari per attivare il nuovo progetto, con una barra di avanzamento che riporta la percentuale di completamento e una "X" per annullare l'operazione. L'operazione richiede in genere alcuni minuti (circa 2 minuti per un'area di dimensioni ridotte) e termina con il messaggio "_Digital Twin created successfully_ (Digital Twin creato con successo)".

{% hint style="info" %}
Il download non parte in automatico dopo la selezione dell'area: è necessario cliccare su Create Digital Twin (Crea Digital Twin). Al termine, si procede con l'assegnazione del nome e il salvataggio del progetto (pagina Crea e Finalizza il Progetto RER).
{% endhint %}

I layer acquisiti sono descritti nelle pagine seguenti:

[dtm-rer-raster-geotiff.md](dtm-rer-raster-geotiff.md "mention") Modello digitale del terreno

[edifici-rer-vettoriale-shapefile.md](edifici-rer-vettoriale-shapefile.md "mention")

[argini-embankments\_rer.md](argini-embankments_rer.md "mention")

[land-use-rer-tasso-di-infiltrazione-rer-litologia-rer-raster-geotiff.md](land-use-rer-tasso-di-infiltrazione-rer-litologia-rer-raster-geotiff.md "mention")

[layer-geospaziali-aggiuntivi-raster-e-vettoriali-wms-service.md](layer-geospaziali-aggiuntivi-raster-e-vettoriali-wms-service.md "mention")

[crea-e-finalizza-il-progetto-rer.md](crea-e-finalizza-il-progetto-rer.md "mention")

### Video Esempio di creazione di gemello digitale tramite "Select by area"

{% file src="../../.gitbook/assets/Video_select_by_area (2).mp4" %}

### Video Esempio di creazione di gemello digitale tramite "Select by basin"

{% file src="../../.gitbook/assets/Video_select_by_basin (2).mp4" %}
