---
icon: magnifying-glass
---

# Barra Laterale destra

A destra della schermata principale è presente il pannello "_LAYERS_ (Layer)", che elenca tutti i layer geospaziali ("layers") utilizzati per l'attivazione del [gemello-digitale-digital-twin.md](../gemello-digitale-e-attivazione-nuovo-servizio/gemello-digitale-digital-twin.md "mention") e i layer relativi ai risultati delle [Simulazioni Allagamento - Pericolo e Danno](https://app.gitbook.com/s/6c2VPF8JkgWbiOXryLoV/simulazioni-allagamento-pericolo-e-danno "mention").

I layer sono organizzati in gruppi, che si espandono e si comprimono con la freccia posta a sinistra del nome. La casella di spunta accanto a ciascun gruppo o layer attiva o disattiva la visualizzazione sulla mappa. I gruppi del progetto sono i seguenti:

* **WMS** - gruppo dei servizi WMS (Web Map Service) di sfondo, organizzato in sottogruppi (ad esempio Quadri\_Unione\_LIDAR\_RER4, Inquadramento\_del\_Territorio, Sistema\_di\_Allertamento, Quadri\_conoscitivi, Pericolosità, Modello\_di\_Intervento)
* **Events** (Eventi) - gruppo dei punti di rilascio fluviali (river point) definiti per le simulazioni fluviali ( _riverevent_)
* **Rainfall** (Pioggia), **River** (Fiume) e **Coastal** (Costa) - gruppi dei risultati delle simulazioni di [simulazione-allagamento-pluviale.md](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-pluviale.md "mention"), [simulazione-allagamento-fluviale](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-fluviale/ "mention") e [simulazione-allagamento-costiero.md](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-costiero.md "mention"). Ogni simulazione eseguita genera un sottogruppo con il nome del lavoro (ad esempio RAIN140209) che contiene:
  * **DMG\_** (ad esempio DMG\_RAIN140209) - layer vettoriale dei risultati del [modello-di-danno-economico-safer\_damage.md](../simulazioni-allagamento-pericolo-e-danno/modello-di-danno-economico-safer_damage.md "mention"), con legenda a classi di danno in euro (da 0.0€ - 1.0€ fino a 500.0 k€ - 2.5 M€)
  * **WD\_** (ad esempio WD\_RAIN140209) - layer raster della profondità dell'acqua (Water Depth), con legenda in metri
  * **LIDAR\_RER\_** seguito dal nome della simulazione e dal suffisso .edited (ad esempio LIDAR\_RER\_RAIN161147.edited) - layer raster del DTM modificato, presente solo quando la simulazione è stata eseguita considerando le modifiche del terreno (muri e buche), come descritto più sotto
  * **streams**, **watersheds.labels** e **bluespots.labels** - layer vettoriali delle linee di flusso, dei sotto-bacini idrologici e delle depressioni, presenti solo quando la simulazione è stata eseguita considerando le modifiche del terreno: vengono creati insieme al DTM modificato e sono calcolati su di esso, a differenza dei layer omonimi del sottogruppo Preprocessing del gruppo Digital Twin, che si riferiscono al DTM originale
* **Mitigations** (Misure di mitigazione) - gruppo che contiene i layer vettoriali delle misure di mitigazione:
  * **storagetank** - serbatoi
  * **ground-modifications** (modifiche del terreno) - sottogruppo che contiene **wall** (muri e barriere) e **hole** (buche)
* **Digital Twin** - gruppo dei layer utilizzati e/o caricati nella fase di [creazione-digital-twin-e-attivazione-del-servizio-nellarea-di-interesse](../gemello-digitale-e-attivazione-nuovo-servizio/creazione-digital-twin-e-attivazione-del-servizio-nellarea-di-interesse/ "mention"):
  * **Preprocessing** (Pre-elaborazione) - sottogruppo dei layer generati dall'elaborazione preliminare del terreno:
    * streams - vettoriale degli "streams", ovvero le linee di flusso che idrologicamente connettono i diversi "Bluespots"
    * watersheds.labels - vettoriale dei sotto-bacini idrologici
    * bluespots.labels - vettoriale delle depressioni dei sotto-bacini (watersheds.labels)
    * LIDAR\_RER.bld - raster delle quote del terreno comprensivo degli edifici (DTM con edifici)
  * LIDAR\_RER - layer relativo al Modello Digitale del Terreno (DTM)
  * EMBANKMENTS\_RER - layer degli argini
  * OVERTURE\_BUILDINGS - layer della sagoma (footprint) degli edifici, con legenda per classe d'uso
  * **Lithology and Landuse** (Litologia e uso del suolo) - sottogruppo che contiene CLAY\_RER e SAND\_RER (classi tessiturali litologiche, argilla e sabbia), LANDUSE (uso del suolo) e inf\_rate (tasso di infiltrazione)
* **basemaps** (Mappe di sfondo) - mappe di background: Stamen Toner Lite, Google Hybrid, Google Road, Google Satellite e OSM Standard (OpenStreetMap)

<div><figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2F3CLnqvVgenc7z7ppcbFc%2F01_barra-destra_pannello-layer-parte-alta.png?alt=media&#x26;token=6ebcefb0-02cd-4fd1-ae8a-ee96c431b117" alt=""><figcaption><p>Pannello Layers (Layer)</p></figcaption></figure> <figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FncxdqeO4GM2ICx5g7DJp%2F02_barra-destra_pannello-layer-parte-centrale.png?alt=media&#x26;token=407f6426-865a-4640-a6a1-c288190965d4" alt=""><figcaption><p>Pannello Layers (Layer)</p></figcaption></figure> <figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2F5ZXuyas3jRVrEux8hJsI%2F03_barra-destra_pannello-layer-parte-bassa.png?alt=media&#x26;token=cbaa0e4a-2bdd-473d-8696-05f4c2bb0afa" alt=""><figcaption><p>Pannello Layers (Layer)</p></figcaption></figure></div>

{% hint style="info" %}
I risultati del danno economico sono contenuti nel gruppo di ciascuna simulazione, nel layer DMG\_.

Il badge (indicatore) **NEW** (Nuovo) segnala che una simulazione è stata eseguita e che i relativi risultati non sono ancora stati visualizzati.
{% endhint %}

{% hint style="info" %}
**Note riassuntive della simulazione.** Cliccando sulla legenda di un raster dei risultati di una simulazione (ad esempio WD\_) compare l'elenco delle note riassuntive della simulazione stessa. Le note riportano il tipo di simulazione (ad esempio "Rain flooding", allagamento pluviale), l'utente che l'ha eseguita, il terreno (**Terrain**), l'acqua (**Water**), il modello utilizzato (**Model**) e i parametri della simulazione (**Simulation parameters**: preset, durata massima, coefficiente di Manning, dimensione della cella, passo temporale e intervallo degli output). Si tratta delle stesse informazioni generate automaticamente nell'ultimo passo del Wizard (NOTE, Note).
{% endhint %}

<figure><img src="../.gitbook/assets/01b_Legenda_raster_note_simulazione.png" alt=""><figcaption><p><em>Note riassuntive della simulazione mostrate cliccando sulla legenda del raster WD_</em></p></figcaption></figure>

{% hint style="warning" %}
**DTM modificato nella cartella della simulazione.** Quando si esegue una simulazione considerando le modifiche del terreno (muri e/o buche selezionati nel Wizard), all'interno del gruppo con il nome della simulazione viene posizionato, insieme ai risultati, anche il nuovo DTM modificato con le modifiche indicate (layer LIDAR\_RER\_ seguito dal nome della simulazione e dal suffisso .edited, ad esempio LIDAR\_RER\_RAIN161147.edited). Insieme al DTM modificato vengono creati, nello stesso gruppo, anche i layer streams, watersheds.labels e bluespots.labels, calcolati sul nuovo DTM. Nelle simulazioni eseguite senza modifiche del terreno, ad esempio RAIN140209, questi layer non sono presenti e si utilizzano quelli del sottogruppo Preprocessing del gruppo Digital Twin. Per i muri e le buche si veda [modifica-del-terreno-ground-modification.md](../simulazioni-allagamento-pericolo-e-danno/modifica-del-terreno-ground-modification.md "mention").
{% endhint %}

<figure><img src="../.gitbook/assets/01_Layers_DTM_modificato_nella_cartella_simulazione.png" alt=""><figcaption><p><em>pannello Layers con il layer LIDAR_RER_ del DTM modificato all'interno del gruppo della simulazione</em></p></figcaption></figure>

### Menu del gruppo

Facendo clic con il pulsante destro del mouse su un gruppo, si apre un menu che permette di:

* modificare il nome del gruppo (icona matita)
* Expand all (Espandi tutto) e Collapse all (Comprimi tutto) - espandere o comprimere tutti gli elementi contenuti nel gruppo
* Up (Su) e Down (Giù) - modificare la posizione del gruppo nella lista
* Remove group (Rimuovi gruppo) - rimuovere il gruppo dal progetto

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FWxWFhD2GA3PNIqx827Pk%2F04_barra-destra_menu-gruppo.png?alt=media&#x26;token=821eb8cb-31f6-496c-9353-9dffbb83316f" alt=""><figcaption><p>Menù del gruppo</p></figcaption></figure>

### Menu del layer

Facendo clic con il pulsante destro del mouse su un layer, si apre un menu che permette di attivare alcune funzioni utili, elencate nella figura.

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FVU2FsUruGBqYBTBladTb%2F05_barra-destra_menu-layer.png?alt=media&#x26;token=4944fb9b-64c4-4925-b594-3bfad1afd5b6" alt=""><figcaption><p>Menù del layer</p></figcaption></figure>

In particolare è possibile:

* modificare il nome del layer (icona matita)
* Zoom To Layer (Zoom sul layer) - zoomare sul layer selezionato
* Show contour (Mostra contorno) - voce presente per alcuni layer raster, ad esempio LIDAR\_RER
* Opacity (Opacità) - aumentare o diminuire l'opacità del layer
* Up (Su) e Down (Giù) - modificare la posizione del layer nella lista
* Remove layer (Rimuovi layer) - rimuovere il layer dal progetto
* Export (Esporta) - salvare su file il layer (ad esempio GeoTiff o Shapefile)
* Export PDF (Esporta PDF) - salvare su file PDF la visualizzazione del layer
* Properties (Proprietà) - ispezionare e modificare le proprietà del layer

Le voci disponibili possono variare in base al tipo di layer.

Attivando Properties (Proprietà) sul layer di interesse, la finestra "Layer Properties" (Proprietà del layer) riporta le seguenti schede:

* **SOURCE** (Origine) - visualizzare i metadati del layer, tra cui percorso del file, tipo (raster o vector), semantica, sistema di riferimento, estensione e fonte del dato

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FDCClzhcGstdpTrc2viZK%2F06_barra-destra_properties-source.png?alt=media&#x26;token=9f0a190a-d530-4eb6-8200-0291c50cd09a" alt=""><figcaption><p>Proprietà del layer - Source (Origine)</p></figcaption></figure>

* **SYMBOLOGY** (Simbologia) - modificare la scala di colori del layer raster (Color ramp, valori minimo e massimo, Clamping, stili predefiniti) o la simbologia a classi del layer vettoriale (tipo di rappresentazione Categorized, Categorizzata, oppure Graduated, Graduata)

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FbUtXpw0TnS1oe3QU0dkY%2F07_barra-destra_properties-symbology-raster.png?alt=media&#x26;token=aa4de738-977d-45f3-9514-41dfc247d052" alt=""><figcaption><p>Proprietà del layer raster - Symbology (Simbologia)</p></figcaption></figure>

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FgjwKVJ8OLB3Qb4u8lhi4%2F08_barra-destra_properties-symbology-vettoriale.png?alt=media&#x26;token=df1467cc-1236-4277-9518-94ae9bd05c97" alt=""><figcaption><p>Proprietà del layer vettoriale - Symbology (Simbologia)</p></figcaption></figure>

* **LABELS** (Etichette), solo per i layer vettoriali - permette la visualizzazione sulla mappa di un'etichetta descrittiva di un attributo, tramite l'opzione Enable Single Label (Abilita etichetta singola)

<figure><img src="https://1562464089-files.gitbook.io/~/files/v0/b/gitbook-x-prod.appspot.com/o/spaces%2F6c2VPF8JkgWbiOXryLoV%2Fuploads%2FFdgYU34BN5pLM1i29yQM%2F09_barra-destra_properties-labels.png?alt=media&#x26;token=b125f42c-2796-40d2-a86a-337b056ce4c9" alt=""><figcaption><p>Proprietà del layer vettoriale - Labels (Etichette)</p></figcaption></figure>

Le modifiche alla simbologia si confermano con APPLY (Applica) e la finestra si chiude con CLOSE (Chiudi).
