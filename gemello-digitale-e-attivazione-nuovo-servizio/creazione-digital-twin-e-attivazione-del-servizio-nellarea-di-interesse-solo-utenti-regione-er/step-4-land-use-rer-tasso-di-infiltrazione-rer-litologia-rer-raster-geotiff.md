# STEP 4 Land Use RER, Tasso di infiltrazione RER, Litologia RER - Raster GeoTiff

### Land Use e Tasso di infiltrazione:

Il tasso di infiltrazione è determinato dall'uso del suolo secondo il CORINE Land Cover della Regione Emilia-Romagna.

Nel progetto creato, i layer relativi a questo passaggio si trovano nel gruppo "Lithology and Landuse (Litologia e uso del suolo)" del pannello Layers (Layer), insieme ai layer della litologia (STEP 4):

* **LANDUSE**: raster dell'uso del suolo, con legenda a classi CORINE Land Cover (ad esempio 1.1.1 - Continuous urban fabric, tessuto urbano continuo; 1.1.2 - Discontinuous urban fabric, tessuto urbano discontinuo). La legenda si apre cliccando sul nome del layer in basso a sinistra sulla mappa, oppure sulla freccia accanto al layer nel pannello Layers.
* **inf\_rate**: layer vettoriale poligonale del tasso di infiltrazione (semantica infiltration\_rate).

<figure><img src="../../.gitbook/assets/landuse.png" alt=""><figcaption><p>Layer LANDUSE con legenda</p></figcaption></figure>

Cliccando con il tasto destro sul layer in oggetto, si apre un menu che permette di:

* modificare il nome del layer (icona matita)
* zoomare sul layer, con Zoom (Zoom sul layer)
* modificare la trasparenza, con Opacity (Opacità)
* modificare la posizione del layer nella lista tramite le voci Up (Su) e Down (Giù)
* rimuovere il layer dal progetto, con Remove layer (Rimuovi layer)
* esportare il file, con Export (Esporta)
* esportarne la visualizzazione in pdf, con Export PDF (Esporta PDF)
* leggere le proprietà del file (origine, simbologia e label), con Properties (Proprietà)

<figure><img src="../../.gitbook/assets/INFILTRAZIONE.png" alt=""><figcaption><p>Menu del layer (Modifiche ai layer)</p></figcaption></figure>

Le schede della finestra Properties (Proprietà) sono:

* **Source (Origine)**: per LANDUSE riporta percorso del file, tipo (raster), semantica (landuse), dimensione del pixel (2 m) e fonte del dato (Regione Emilia-Romagna); per inf\_rate riporta tipo (vector), geometria (poligono) e semantica (infiltration\_rate).
* **Symbology (Simbologia)**: per LANDUSE si imposta la rampa di colori (Color ramp, viridis) con i valori minimo e massimo; per inf\_rate il tipo di rappresentazione è Graduated (Graduata).
* **Labels (Etichette)**: disponibile per i layer vettoriali, permette di gestire le etichette.

<div><figure><img src="../../.gitbook/assets/INF_source.png" alt=""><figcaption><p>Proprietà Layer - Source (Origine)</p></figcaption></figure> <figure><img src="../../.gitbook/assets/INF_Symbology.png" alt=""><figcaption><p>Proprietà Layer - Symbology (Simbologia)</p></figcaption></figure> <figure><img src="../../.gitbook/assets/INF_label.png" alt=""><figcaption><p>Proprietà Layer - Labels (Etichette)</p></figcaption></figure></div>

### Classi Tessiturali dei Suoli:

Le classi tessiturali dei suoli regionali per lo strato superficiale da 0 a 30 cm sono cruciali per comprendere le caratteristiche fisiche del suolo. Queste informazioni sono derivate dalle [Carte delle proprietà chimico-fisiche ](https://datacatalog.regione.emilia-romagna.it/catalogCTA/dataset/r_emiro_2023-08-02t140310)e forniscono una base per analizzare la composizione granulometrica, che include la percentuale di sabbia, limo e argilla.

Per ulteriori dettagli sulle modalità di raccolta e analisi dei dati, si rimanda alla sezione metodologica del documento.

Nel progetto creato, i layer della litologia sono **CLAY\_RER** (argilla) e **SAND\_RER** (sabbia), contenuti nel gruppo "Lithology and Landuse (Litologia e uso del suolo)" del pannello Layers (Layer). Sono layer raster espressi in percentuale (%), con una risoluzione di 100 m; la legenda, visibile cliccando sul nome del layer in basso a sinistra sulla mappa, riporta la scala da 0 a 100%.

<div><figure><img src="../../.gitbook/assets/clay.png" alt=""><figcaption><p>Clay (Argilla)</p></figcaption></figure> <figure><img src="../../.gitbook/assets/sand.png" alt=""><figcaption><p>Sand (Sabbia)</p></figcaption></figure></div>

Cliccando con il tasto destro sui layer in oggetto, si apre un menu che permette di:

* modificare il nome del layer (icona matita)
* zoomare sul layer, con Zoom (Zoom sul layer)
* modificare la trasparenza, con Opacity (Opacità)
* modificare la posizione del layer nella lista tramite le voci Up (Su) e Down (Giù)
* rimuovere il layer dal progetto, con Remove layer (Rimuovi layer)
* esportare il file come geo.tiff, con Export (Esporta)
* esportarne la visualizzazione in pdf, con Export PDF (Esporta PDF)
* leggere le proprietà del file (origine e simbologia), con Properties (Proprietà)

Nella scheda Source (Origine) sono riportati percorso del file, tipo (raster), semantica (clay o sand), unità di misura (%) e fonte del dato (Regione Emilia-Romagna); nella scheda Symbology (Simbologia) si imposta la rampa di colori (Color ramp) con i valori minimo (0) e massimo (100).
