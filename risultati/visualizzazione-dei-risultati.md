---
cover: ../.gitbook/assets/Asset 10.jpg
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

# 🛠️ Visualizzazione dei risultati

Pochi minuti dopo l'esecuzione della simulazione è possibile visualizzare i risultati, che si dividono in due tipi di layer spaziali:

* un layer raster GeoTiff che rappresenta sia l'estensione che la profondità dell'acqua delle aree allagate (in blu), contraddistinto dal prefisso **WD\_** (Water Depth, Profondità dell'acqua);
* un layer vettoriale ShapeFile per il calcolo del danno economico per ciascun edificio allagato, contraddistinto dal prefisso **DMG\_** (Damage, Danno). Questo layer appare solo se si è attivato il calcolo del danno nel Wizard (procedura guidata) di simulazione.

I layer geospaziali vengono caricati automaticamente nel gruppo corrispondente alla fonte di pericolo (**Rainfall** - Pioggia, **River** - Fiume o **Coastal** - Costa) del pannello Layers (Layer), all'interno di un sottogruppo con il nome della simulazione, come descritto nella [barra-laterale-destra.md](../saferplaces-interfaccia-gui-web/barra-laterale-destra.md "mention").

Il nome del layer generato contiene il nome della simulazione definito in fase di generazione dello scenario, preceduto dai prefissi:

* WD\_ nel caso dei layer di allagamento;
* DMG\_ nel caso dei layer di danno economico.

#### Generazione di Output dai Modelli di Simulazione

Gli output sono organizzati in sottogruppi con il nome della simulazione.

I modelli SaferRain e SaferCoast producono un solo raster finale di output.

I modelli idrodinamici di simulazione producono una serie di raster di output a intervalli definiti dai parametri di simulazione. Gli output sono organizzati in sottogruppi con il nome della simulazione (ad esempio WD\_RIVER164153).

Nei gruppi dei risultati delle simulazioni eseguite con il modello [untrim.md](../simulazioni-allagamento-pericolo-e-danno/modelli-di-allagamento-hazard-saferplaces/untrim.md "mention") o con il modello [swclone.md](../simulazioni-allagamento-pericolo-e-danno/modelli-di-allagamento-hazard-saferplaces/swclone.md "mention") compare, accanto al layer WD\_, l'icona play (Riproduci): cliccandovi si genera una visualizzazione dinamica dell'evoluzione temporale dell'allagamento simulato. In basso sulla mappa compare una barra di riproduzione, con i seguenti comandi, riconoscibili dal nome che compare posizionando il cursore del mouse sul pulsante:

* **Play/Pause** (Riproduci/Pausa);
* cursore del tempo, che riporta l'istante visualizzato (ad esempio 1h);
* **timeline speed** (velocità della timeline): a ogni clic la velocità di riproduzione cambia, passando ciclicamente tra quattro valori indicati con una, due, tre o quattro frecce (>, >>, >>>, >>>>);
* **Loop** (Ripetizione): ripete la riproduzione in ciclo;
* **Show/Hide max** (Mostra/Nascondi massimo): mostra o nasconde la profondità dell'acqua (WD) massima raggiunta in tutta la simulazione;
* **Show/Hide mask** (Mostra/Nascondi maschera): se attivato, sulla mappa compare il layer dei valori massimi della simulazione (ad esempio WD\_RAIN140209.max) con la relativa legenda;
* **Close timeline** (Chiudi timeline): chiude la barra di riproduzione.

Nelle simulazioni eseguite con il modello [safer\_rain.md](../simulazioni-allagamento-pericolo-e-danno/modelli-di-allagamento-hazard-saferplaces/safer_rain.md "mention") o con il modello SaferCoast l'icona play non è presente, perché questi modelli producono un solo raster finale.

<figure><img src="../.gitbook/assets/Screenshot 2025-01-03 at 11.33.16.png" alt=""><figcaption></figcaption></figure>

{% embed url="https://drive.google.com/file/d/177rNt7j1K2sMjnBojQ5gIxDvJ0NhT8F6/view?usp=sharing" %}

{% hint style="warning" %}
È possibile scaricare gli output generati come file raster GeoTiff o shapefile vettoriali, facendo clic con il tasto destro sul layer desiderato e selezionando "_Export_" (Esporta).

È possibile scaricare gli output generati come file pdf facendo clic con il tasto destro sul layer desiderato e selezionando "_Export to pdf_" (Esporta come pdf).
{% endhint %}

Inoltre i seguenti strumenti, disponibili nella [barra-superiore.md](../saferplaces-interfaccia-gui-web/barra-superiore.md "mention"), aiutano a esaminare i risultati ottenuti:

<details>

<summary>Section - Sezione Trasversale</summary>

![](<../.gitbook/assets/image (30).png>)

Lo strumento "Section" (Sezione) consente di determinare facilmente la profondità dell'acqua per un'area specifica, tracciando una linea sull'area di interesse.

**Saranno visualizzati solo i layer accesi.**

La linea si traccia cliccando il punto iniziale sulla mappa e cliccando due volte sul punto finale. Una nuova finestra in basso sullo schermo mostra la sezione trasversale dell'area selezionata, con la distanza (Distance, in m) sull'asse orizzontale e l'altezza (Height, in m) su quello verticale; la finestra si chiude con il pulsante rosso in alto a sinistra.

![Section](../.gitbook/assets/Selection.png)

{% hint style="info" %}
È possibile accendere o spegnere un layer visualizzato cliccando sull'icona indicata nell'immagine in basso.
{% endhint %}

</details>

<details>

<summary>"<em>Identify</em>" (Identifica)</summary>

![](<../.gitbook/assets/image (34).png>)

Lo strumento "_Identify_" (Identifica) fornisce informazioni in un punto specifico per i layer geospaziali attivi.

I risultati compaiono nel pannello Identify della [barra-laterale-sinistra.md](../saferplaces-interfaccia-gui-web/barra-laterale-sinistra.md "mention"), in una tabella con le colonne **Layer** (Layer) e **Value** (Valore): una riga per ogni layer raster attivo, con il valore nel punto selezionato ("no data", nessun dato, se nel punto il layer non ha valori).

Per il layer di allagamento attivo il valore indicato è la profondità dell'acqua, espressa in metri; il nome del layer è seguito dall'istante visualizzato, in secondi (ad esempio WD\_RAIN140209@7200), mentre per il DEM viene visualizzata la quota.

Per gli edifici selezionati vengono visualizzati i danni economici, in base ai layer di danno economico attivi nella [barra-laterale-destra.md](../saferplaces-interfaccia-gui-web/barra-laterale-destra.md "mention").

<img src="../.gitbook/assets/image (33).png" alt="" data-size="original">

</details>

<details>

<summary>"<em>Bluespot Identify</em>"</summary>

![](<../.gitbook/assets/image (35).png>)

Lo strumento "_Bluespots_" della barra superiore apre il pannello "_Bluespot Identify_" della barra laterale sinistra, un tool di analisi specifica dei risultati relativi alle simulazioni di [simulazione-allagamento-pluviale.md](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-pluviale.md "mention") e di [simulazione-allagamento-fluviale](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-fluviale/ "mention"), indipendentemente dal modello utilizzato (ad esempio [safer\_rain.md](../simulazioni-allagamento-pericolo-e-danno/modelli-di-allagamento-hazard-saferplaces/safer_rain.md "mention"), [untrim.md](../simulazioni-allagamento-pericolo-e-danno/modelli-di-allagamento-hazard-saferplaces/untrim.md "mention") o [swclone.md](../simulazioni-allagamento-pericolo-e-danno/modelli-di-allagamento-hazard-saferplaces/swclone.md "mention")).

Lo strumento è presente nella [barra-superiore.md](../saferplaces-interfaccia-gui-web/barra-superiore.md "mention") e, una volta attivato, richiede di selezionare nel menu a tendina il nome della simulazione (si vedano il paragrafo "Nome Simulazione" della pagina [simulazione-allagamento-pluviale.md](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-pluviale.md "mention") e quello della pagina [simulazione-allagamento-fluviale](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-fluviale/ "mention")) per cui si vuole procedere nell'analisi.

Una volta attivato, si accendono automaticamente nella [barra-laterale-destra.md](../saferplaces-interfaccia-gui-web/barra-laterale-destra.md "mention") i layer streams, watersheds.labels e bluespots.labels della simulazione selezionata; muovendo il mouse nei diversi sotto-bacini si attiva nella [barra-laterale-sinistra.md](../saferplaces-interfaccia-gui-web/barra-laterale-sinistra.md "mention") una specifica finestra con le singole voci del bilancio di massa del sotto-bacino in esame, mentre nella mappa vengono evidenziati i seguenti sotto-bacini:

* i bacini (VERDE) che riversano volume verso il bluespot in esame (BLU);
* i bacini (ROSSO) che ricevono volume dal bacino in esame (BLU).

<img src="../.gitbook/assets/image (36).png" alt="" data-size="original">

La finestra riporta una tabella con le colonne **Attribute** (Attributo) e **Value** (Valore). Le voci presenti dipendono dal modello con cui è stata eseguita la simulazione. I valori di volume e di area sono espressi in m³ e in m²; il prefisso "k" indica le migliaia (ad esempio 21,6 k m³ corrispondono a circa 21.600 m³).

Con tutti i modelli ([safer\_rain.md](../simulazioni-allagamento-pericolo-e-danno/modelli-di-allagamento-hazard-saferplaces/safer_rain.md "mention"), [untrim.md](../simulazioni-allagamento-pericolo-e-danno/modelli-di-allagamento-hazard-saferplaces/untrim.md "mention") e [swclone.md](../simulazioni-allagamento-pericolo-e-danno/modelli-di-allagamento-hazard-saferplaces/swclone.md "mention")) compaiono le seguenti voci:

* **scenario** (Scenario) = nome della simulazione dello scenario pluviale o fluviale (con il modello UnTrim il nome è seguito dal suffisso .max, ad esempio RIVER140255.max);
* **bluespot-id** (Identificativo del bluespot) = identificativo del sotto-bacino o della depressione;
* **Bluespot Area** (Area del bluespot) = area della depressione;
* **Bluespot Volume** (Volume del bluespot) = volume della depressione vuota;
* **Upstream In Volume** (Volume in ingresso da monte) = volume di acqua che arriva dalle depressioni di monte (VERDE) che, per troppo pieno (overspill), scaricano sulla depressione in esame.

Con il modello [safer\_rain.md](../simulazioni-allagamento-pericolo-e-danno/modelli-di-allagamento-hazard-saferplaces/safer_rain.md "mention") sono disponibili anche le informazioni sui flussi e sul riempimento, con le seguenti voci aggiuntive:

* **Storage Tank Stored** (Volume immagazzinato nelle vasche di accumulo) = volume immagazzinato nelle vasche di accumulo, riportato rispetto alla capacità complessiva (ad esempio 64,8 k m³ / 516 k m³), con l'indicazione della percentuale corrispondente (13%);
* **Rain Volume** (Volume di pioggia) = volume di acqua che riempie la depressione per effetto della pioggia;
* **Water Volume** (Volume d'acqua) = volume di acqua presente nella depressione, sempre minore o uguale al Bluespot Volume, con l'indicazione della percentuale di riempimento della depressione;
* **Spill Volume** (Volume di troppo pieno) = volume di acqua che riempie i sotto-bacini di valle (ROSSO) in caso di overspill (troppo pieno).

![](../.gitbook/assets/03_Bluespot_Identify_SaferRain.png)

</details>

<details>

<summary>"<em>Volume Chart</em>" e "<em>Damage Chart</em>"</summary>

![](<../.gitbook/assets/image (39).png>)

Nella [barra-superiore.md](../saferplaces-interfaccia-gui-web/barra-superiore.md "mention") sono presenti due strumenti dedicati, denominati "_Volume Chart_" (Grafico del volume) e "_Damage Chart_" (Grafico del danno), che permettono di interrogare sia i layer di allagamento sia quelli di danno economico mediante uno strumento di selezione areale (poligono). Dal pulsante "_Volume/Damage tools_" (Strumenti Volume/Danno) si apre un menu con le due voci "_Volume_" e "_Damage_" (Danno).

Gli strumenti riportano una statistica dei valori di allagamento e di danno compresi nel poligono di selezione generato dall'utente. Il grafico "Volume" calcola, all'interno del poligono, sia la profondità dell'acqua (WD) massima, riportata come altezza (Height) in m, sia il volume d'acqua (Volume), riportato in m³, mentre il grafico "Damage" riporta il danno in euro.

Una volta attivato lo strumento, il poligono di selezione si disegna sulla mappa cliccando i vertici e chiudendolo con un doppio clic sull'ultimo vertice.

Nella [barra-laterale-sinistra.md](../saferplaces-interfaccia-gui-web/barra-laterale-sinistra.md "mention") si attiva un task di visualizzazione che riporta due o più istogrammi relativi ai layer di allagamento o di danno attivati nella [barra-laterale-destra.md](../saferplaces-interfaccia-gui-web/barra-laterale-destra.md "mention").

ATTENZIONE - È necessario attivare sempre un layer oggetto dell'analisi, altrimenti non si visualizzano istogrammi.

![](<../.gitbook/assets/image (40).png>)

![](<../.gitbook/assets/image (41).png>)

</details>

## Esempio di visualizzazione dei risultati di una simulazione

{% embed url="https://drive.google.com/open?id=1uXj654z2RTubF5aFxsaXy-TMecSlrv2r&usp=drive_fs" %}
