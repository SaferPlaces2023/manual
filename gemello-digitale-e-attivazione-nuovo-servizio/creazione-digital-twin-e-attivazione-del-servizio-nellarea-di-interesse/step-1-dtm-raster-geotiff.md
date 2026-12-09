# STEP 1 DTM - Raster GeoTiff

Per configurare l'area di studio, si inserisce la località desiderata nella finestra di ricerca "area" (Area).

Dopo aver selezionato la località o città, la mappa mostra l'area e propone un rettangolo blu come area di attivazione.

Usando il tasto destro del mouse è possibile ridimensionare o espandere il rettangolo.

Una volta definita l'area, si seleziona nel menu a tendina "DATASET" (Insieme di dati) il DTM da utilizzare per avviare il progetto Digital Twin e SaferPlaces.

I layer sono ordinati in base alla risoluzione spaziale, dalla più alta (LIDAR) alla più bassa. Infine, si sceglie il sistema di proiezione EPSG da utilizzare nel progetto.

{% hint style="danger" %}
La piattaforma Saferplaces ha un limite di pixel determinato dalla risoluzione spaziale del DTM selezionato e dalla dimensione dell'area attivata. Se questo limite viene superato, apparirà un messaggio di errore specifico.
{% endhint %}

{% embed url="https://drive.google.com/open?id=1Dnu0KEDRb_yGvBRcywYGD9BP8Wgn3RIr&usp=drive_fs" %}

Per caricare un layer DTM proprietario, l'utente può utilizzare la funzione UPLOAD (Carica) per inserire un file raster in formato GeoTIFF.
