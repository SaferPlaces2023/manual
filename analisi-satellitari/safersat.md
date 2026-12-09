---
description: >-
  Estrazione automatica della maschera relativa all'estensione delle aree
  allagate in condizione post-evento.
---

# 🛠️ SaferSat

Lo strumento “_SaferSat_” della [barra-superiore.md](../saferplaces-interfaccia-gui-web/barra-superiore.md "mention") consente di generare automaticamente la maschera delle aree allagate all'interno del dominio di calcolo attivato.

<figure><img src="../.gitbook/assets/02_Barra_superiore_SaferSat_1 (1).png" alt=""><figcaption><p><em>Strumento SaferSat nella barra superiore</em></p></figcaption></figure>

L'area allagata fa riferimento a uno specifico evento temporale della durata di qualche giorno e viene prodotta analizzando immagini satellitari SAR e ottiche da Copernicus Sentinel e COSMO-SkyMed.

Cliccando sul pulsante si apre la finestra "SaferSat", che richiede due parametri di input:

* **Event date** (Data dell'evento): data dell'evento di alluvione, campo obbligatorio selezionabile dal calendario. Nel calendario sono cerchiati i giorni per i quali è disponibile un'immagine Sentinel-1 dell'area;
* **Time window** (Finestra temporale): numero di giorni, a partire dalla data dell'evento, in cui il sistema verifica la disponibilità delle immagini satellitari, impostabile con un cursore da 1 a 14 giorni (valore iniziale 7 giorni). Il satellite non acquisisce immagini dell'area tutti i giorni e potrebbe quindi non avere ripreso la data dell'evento: una finestra più ampia aumenta la probabilità di trovare un'acquisizione.

L'area di interesse è il dominio di calcolo attivato, quindi non è necessario definire un'area (bbox) né un DEM. L'elaborazione si avvia con il pulsante **CONFIRM** (Conferma); con **CANCEL** (Annulla) la finestra si chiude senza avviare l'elaborazione.

<figure><img src="../.gitbook/assets/02b_Finestra_SaferSat_16-05-2023_14_giorni.png" alt=""><figcaption><p><em>Finestra SaferSat per l'estrazione automatica della maschera di acqua alluvionale</em></p></figcaption></figure>

Al termine dell'elaborazione viene creato, nel pannello Layers (Layer), il gruppo **Satellite** (Satellite), che contiene un sottogruppo con il nome del lavoro, formato dalla sigla SAT seguita da un numero (ad esempio SAT101340). Il sottogruppo contiene i seguenti layer:

* **SaferSat\_Observed\_Flood\_Extent** (Estensione osservata dell'allagamento), seguito dalla data e dall'ora dell'acquisizione satellitare (ad esempio SaferSat\_Observed\_Flood\_Extent\_2023-05-29\_051147\_sat): layer vettoriale della maschera delle aree allagate;
* **SaferSat\_Max\_Flood\_Extent\_sat** (Estensione massima dell'allagamento): layer vettoriale dell'estensione massima delle aree allagate;
* **SaferSat\_Estimated\_Flood\_Depth** (Profondità stimata dell'allagamento), seguito dalla data e dall'ora dell'acquisizione (ad esempio SaferSat\_Estimated\_Flood\_Depth\_2023-05-29\_051147\_sat): layer raster della profondità dell'acqua stimata, con legenda in metri (nell'esempio da 0 a 3 m). Ne viene creato uno per ciascuna acquisizione satellitare individuata nella finestra temporale.

<figure><img src="../.gitbook/assets/Safer.png" alt=""><figcaption><p><em>Pannello Layers (Layer) con il gruppo Satellite (Satellite) e il sottogruppo SAT101340, che contiene i layer SaferSat_Observed_Flood_Extent (Estensione osservata dell'allagamento), SaferSat_Max_Flood_Extent (Estensione massima dell'allagamento) e SaferSat_Estimated_Flood_Depth (Profondità stimata dell'allagamento), con legenda della profondità da 0 a 3 m</em></p></figcaption></figure>

