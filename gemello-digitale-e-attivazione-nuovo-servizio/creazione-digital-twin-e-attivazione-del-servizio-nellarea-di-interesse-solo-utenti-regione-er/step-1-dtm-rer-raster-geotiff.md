# STEP 1 DTM RER - Raster GeoTiff

Il modello digitale del terreno (DTM, Digital Terrain Model) fornito nella piattaforma SaferPlaces per gli utenti della Protezione Civile dell'Emilia-Romagna è una versione aggiornata al 2024. Questo include il mosaico LIDAR su tutto il territorio regionale.

Nel progetto creato, il DTM è il layer **LIDAR\_RER**, contenuto nel gruppo "Digital Twin" del pannello Layers (Layer); la legenda riporta la scala delle quote in metri.

<figure><img src="../../.gitbook/assets/06_step1_dtm_vista-mappa.png" alt=""><figcaption><p>Layer LIDAR_RER (DTM)</p></figcaption></figure>

Cliccando con il tasto destro sul layer in oggetto, si apre un menu che permette di:

* modificare il nome del layer (icona matita)
* zoomare sul layer, con Zoom To Layer (Zoom sul layer)
* attivare la visualizzazione dei contorni, con Show contour (Mostra contorno)
* modificare la trasparenza, con Opacity (Opacità)
* modificare la posizione del layer nella lista tramite le voci Up (Su) e Down (Giù)
* rimuovere il layer dal progetto, con Remove layer (Rimuovi layer)
* esportare il file come geo.tiff, con Export (Esporta)
* esportarne la visualizzazione in pdf, con Export PDF (Esporta PDF)
* leggere le proprietà del file (origine e simbologia), con Properties (Proprietà)

<figure><img src="../../.gitbook/assets/07_step1_menu-layer.png" alt=""><figcaption><p>Menu del layer (Modifiche ai layer)</p></figcaption></figure>

La finestra Properties (Proprietà) contiene due schede:

* **Source (Origine)**: riporta percorso del file, tipo (raster), semantica (dtm), unità di misura (m), sistema di riferimento (EPSG:7791), estensione, dimensioni in pixel, dimensione del pixel e fonte del dato (Regione Emilia-Romagna).
* **Symbology (Simbologia)**: permette di scegliere la rampa di colori (Color ramp) con l'opzione Invert color ramp (Inverti rampa), di impostare i valori minimo e massimo (Min/Max) o ricaricarli dal dato con LOAD MIN/MAX, di definire il comportamento fuori intervallo (Clamping: No clamp, Clamp to min, Clamp to max, Clamp to min-max) e di applicare stili predefiniti (Predefined Styles: DTM, SPECTRAL, CLAY, SAND, WATERDEPTH, MUD). Le modifiche si confermano con APPLY (Applica) e la finestra si chiude con CLOSE (Chiudi).

<div><figure><img src="../../.gitbook/assets/08_step1_properties-source.png" alt=""><figcaption><p>Proprietà Layer DTM - Source (Origine)</p></figcaption></figure> <figure><img src="../../.gitbook/assets/09_step1_properties-symbology.png" alt=""><figcaption><p>Proprietà Layer DTM - Symbology (Simbologia)</p></figcaption></figure></div>

