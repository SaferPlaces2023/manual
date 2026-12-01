# STEP 4 Land Use RER, Tasso di infiltrazione RER, Litologia RER - Raster GeoTiff

Nel progetto creato, i layer di questo passaggio si trovano nel gruppo "Lithology and Landuse (Litologia e uso del suolo)" del pannello Layers (Layer) e sono quattro: **LANDUSE** (uso del suolo), **inf\_rate** (tasso di infiltrazione), **CLAY\_RER** (argilla) e **SAND\_RER** (sabbia).

{% hint style="info" %}
Uso del suolo e tasso di infiltrazione sono due layer distinti. LANDUSE è la mappa delle classi di copertura del suolo, fissate dal CORINE Land Cover; inf\_rate è la griglia dei valori del tasso di infiltrazione, compresi tra 0 e 1, che deriva dall'uso del suolo.
{% endhint %}

Per ciascun layer, la legenda si apre cliccando sulla freccia accanto al nome del layer che compare in basso a sinistra sulla mappa.

### Land Use - uso del suolo (LANDUSE)

Il layer **LANDUSE** è un raster dell'uso del suolo secondo il CORINE Land Cover della Regione Emilia-Romagna, con risoluzione di 2 m. La legenda riporta le classi CORINE, ad esempio 1.1.1 - Continuous urban fabric (tessuto urbano continuo), 1.1.2 - Discontinuous urban fabric (tessuto urbano discontinuo), 1.2.1 - Industrial or commercial units (aree industriali o commerciali) e 2.1.1 - Non-irrigated arable land (seminativi non irrigui).

<figure><img src="../../.gitbook/assets/landuse.png" alt=""><figcaption><p>Layer LANDUSE con legenda</p></figcaption></figure>

Cliccando con il tasto destro sul layer, si apre un menu che permette di:

* modificare il nome del layer (icona matita)
* zoomare sul layer, con Zoom To Layer (Zoom sul layer)
* modificare la trasparenza, con Opacity (Opacità)
* modificare la posizione del layer nella lista tramite le voci Up (Su) e Down (Giù)
* rimuovere il layer dal progetto, con Remove layer (Rimuovi layer)
* esportare il file, con Export (Esporta)
* esportarne la visualizzazione in pdf, con Export PDF (Esporta PDF)
* leggere le proprietà del file (origine e simbologia), con Properties (Proprietà)

<figure><img src="../../.gitbook/assets/01_landuse_menu-layer.png" alt=""><figcaption><p>Menu del layer LANDUSE (Modifiche ai layer)</p></figcaption></figure>

La finestra Properties (Proprietà) di LANDUSE contiene due schede:

* **Source (Origine)**: riporta percorso del file, tipo (raster), semantica (landuse), sistema di riferimento (EPSG:7791), estensione, dimensioni in pixel, dimensione del pixel (2 m) e fonte del dato (Regione Emilia-Romagna).
* **Symbology (Simbologia)**: permette di scegliere la rampa di colori (Color ramp, viridis) con l'opzione Invert color ramp (Inverti rampa), di impostare i valori minimo e massimo (Min/Max, da 0 a 100) o ricaricarli dal dato con LOAD MIN/MAX, di definire il comportamento fuori intervallo (Clamping) e di applicare stili predefiniti (Predefined Styles). Le modifiche si confermano con APPLY (Applica) e la finestra si chiude con CLOSE (Chiudi).

<div><figure><img src="../../.gitbook/assets/02_landuse_properties-source.png" alt=""><figcaption><p>Proprietà Layer LANDUSE - Source (Origine)</p></figcaption></figure> <figure><img src="../../.gitbook/assets/03_landuse_properties-symbology.png" alt=""><figcaption><p>Proprietà Layer LANDUSE - Symbology (Simbologia)</p></figcaption></figure></div>

### Tasso di infiltrazione (inf\_rate)

Il tasso di infiltrazione è determinato a partire dall'uso del suolo secondo il CORINE Land Cover della Regione Emilia-Romagna. Il layer **inf\_rate** è un layer vettoriale composto da poligoni disposti a griglia regolare: a ciascuna cella è associato un valore del tasso di infiltrazione compreso tra 0 e 1. La legenda riporta le classi di valore, da 0 - 0.1 a 0.9 - 1, rappresentate con una scala di verdi dal più chiaro (bassa infiltrazione) al più scuro (alta infiltrazione).

<figure><img src="../../.gitbook/assets/01_step4_inf_rate_vista-mappa-legenda.png" alt=""><figcaption><p>layer Infiltrazione con legenda</p></figcaption></figure>

Cliccando con il tasto destro sul layer, si apre un menu con le voci modifica del nome (icona matita), Zoom To Layer (Zoom sul layer), Opacity (Opacità), Up (Su) e Down (Giù), Remove layer (Rimuovi layer), Export (Esporta), Export PDF (Esporta PDF) e Properties (Proprietà). La finestra Properties (Proprietà) contiene tre schede:

* **Source (Origine)**: riporta percorso del file, tipo (vector), semantica (infiltration\_rate), geometria (Polygon), sistema di riferimento (EPSG:7791) ed estensione.
* **Symbology (Simbologia)**: il tipo di rappresentazione (Render type) è Graduated (Graduata), cioè a classi di valore, basata sul campo PERM. Per ogni classe la tabella riporta Symbol (Simbolo), Min, Max, Label (Etichetta) e Actions (Azioni); le classi si gestiscono con ADD CLASS (Aggiungi classe), REMOVE CLASS (Rimuovi classe), DELETE ALL (Elimina tutto) e CLASSIFY (Classifica).
* **Labels (Etichette)**: permette di attivare l'etichetta del layer con Enable Single Label (Abilita etichetta singola).
*

<div><figure><img src="../../.gitbook/assets/06_inf_rate_properties-symbology.png" alt=""><figcaption><p>Proprietà Layer inf_rate - Symbology</p></figcaption></figure> <figure><img src="../../.gitbook/assets/05_inf_rate_properties-source.png" alt=""><figcaption><p>Proprietà Layer inf_rate - Souce</p></figcaption></figure></div>

<figure><img src="../../.gitbook/assets/07_inf_rate_properties-labels.png" alt=""><figcaption><p>Proprietà Layer inf_rate - Labels (Etichette)</p></figcaption></figure>

### Classi Tessiturali dei Suoli (Litologia)

Le classi tessiturali dei suoli regionali per lo strato superficiale da 0 a 30 cm sono cruciali per comprendere le caratteristiche fisiche del suolo. Queste informazioni sono derivate dalle [Carte delle proprietà chimico-fisiche ](https://datacatalog.regione.emilia-romagna.it/catalogCTA/dataset/r_emiro_2023-08-02t140310)e forniscono una base per analizzare la composizione granulometrica, che include la percentuale di sabbia, limo e argilla.

Per ulteriori dettagli sulle modalità di raccolta e analisi dei dati, si rimanda alla sezione metodologica del documento.

I layer della litologia sono **CLAY\_RER** (argilla) e **SAND\_RER** (sabbia). Sono layer raster espressi in percentuale (%), con una risoluzione di 100 m; la legenda riporta la scala da 0 a 100%.

<div><figure><img src="../../.gitbook/assets/03_step4_clay_vista-mappa-legenda.png" alt=""><figcaption><p>Clay (Argilla)</p></figcaption></figure> <figure><img src="../../.gitbook/assets/04_step4_sand_vista-mappa-legenda.png" alt=""><figcaption><p>Sand (Sabbia)</p></figcaption></figure></div>

Cliccando con il tasto destro sui layer in oggetto, si apre un menu che permette di:

* modificare il nome del layer (icona matita)
* zoomare sul layer, con Zoom To Layer (Zoom sul layer)
* modificare la trasparenza, con Opacity (Opacità)
* modificare la posizione del layer nella lista tramite le voci Up (Su) e Down (Giù)
* rimuovere il layer dal progetto, con Remove layer (Rimuovi layer)
* esportare il file come geo.tiff, con Export (Esporta)
* esportarne la visualizzazione in pdf, con Export PDF (Esporta PDF)
* leggere le proprietà del file (origine e simbologia), con Properties (Proprietà)



<div><figure><img src="../../.gitbook/assets/08_clay_menu-layer.png" alt=""><figcaption><p>Menu del layer CLAY_RER</p></figcaption></figure> <figure><img src="../../.gitbook/assets/11_sand_menu-layer.png" alt=""><figcaption><p>Menu del layer SAND_RER</p></figcaption></figure></div>

La scheda Source (Origine) di CLAY\_RER e SAND\_RER riporta percorso del file, tipo (raster), semantica (clay o sand), unità di misura (%), sistema di riferimento (EPSG:7791), dimensioni in pixel, dimensione del pixel (100 m) e fonte del dato (Regione Emilia-Romagna).&#x20;

<div><figure><img src="../../.gitbook/assets/12_sand_properties-source.png" alt=""><figcaption><p>Source (Origine) di SAND_RER</p></figcaption></figure> <figure><img src="../../.gitbook/assets/09_clay_properties-source.png" alt=""><figcaption><p>Source (Origine) di CLAY_RER </p></figcaption></figure></div>

La scheda Symbology (Simbologia) permette di scegliere la rampa di colori (Color ramp, rispettivamente clay e sand), di impostare i valori minimo (0) e massimo (100), il comportamento fuori intervallo (Clamping) e gli stili predefiniti (Predefined Styles).

<div><figure><img src="../../.gitbook/assets/13_sand_properties-symbology.png" alt=""><figcaption><p>Symbology (Simbologia) di SAND_RER</p></figcaption></figure> <figure><img src="../../.gitbook/assets/10_clay_properties-symbology.png" alt=""><figcaption><p>Symbology (Simbologia) di CLAY_RER </p></figcaption></figure></div>
