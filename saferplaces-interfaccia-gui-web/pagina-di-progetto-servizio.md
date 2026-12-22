# 💻 Pagina di Progetto/Servizio

{% hint style="info" %}
Dopo aver creato un nuovo progetto, il progetto viene aggiunto alla dashboard personale, nella sezione “_I miei progetti_” (My Projects).

Qui è possibile visualizzare l'elenco completo di tutti i progetti dell'utente insieme a quelli preesistenti di SaferPlaces.

Questi includono vari progetti attivati su specifiche aree o città, e consentono quindi di avere una panoramica dettagliata e organizzata di tutti i progetti su cui si sta lavorando o che sono di interesse.

Grazie a questa funzionalità è possibile gestire e monitorare facilmente le iniziative attive, facilitando l'accesso e l'interazione con ciascun progetto direttamente dalla pagina utente.
{% endhint %}

<figure><img src="../.gitbook/assets/01 I miei progetti.jpg" alt=""><figcaption><p>Pagina Personale con i progetti attivati</p></figcaption></figure>

Cliccando sull'icona del progetto appena creato, l'utente accede all'ambiente di lavoro specifico per quel progetto. Così facendo, avrà accesso a tutte le funzionalità e gli strumenti necessari per iniziare. La figura seguente mostra l'interfaccia principale della piattaforma dopo l'accesso al progetto.

<figure><img src="../.gitbook/assets/02 Interfaccia progetto.jpg" alt=""><figcaption><p>Interfaccia grafica per lavorare in un progetto creato</p></figcaption></figure>

{% hint style="info" %}
L'applicazione web è composta da:

* un'area di mappatura al centro dello schermo,
* una barra laterale a destra con tutti i layers spaziali di sfondo (“_layers_”) generati al momento della creazione del progetto ( [barra-laterale-destra.md](barra-laterale-destra.md "mention"))
* una barra superiore con strumenti di base e strumenti specifici per le simulazioni ( [barra-superiore.md](barra-superiore.md "mention"))
* una barra laterale a sinistra ( [barra-laterale-sinistra.md](barra-laterale-sinistra.md "mention"))
{% endhint %}

## Impostazioni (Settings)

Dal menu utente (le 3 linee in alto a destra), all'interno di un progetto, la voce **Impostazioni** (Settings) apre la finestra "Impostazioni", che raccoglie quattro schede, elencate a sinistra. Le modifiche si confermano con il pulsante **APPLICA** (Apply); con **ANNULLA** (Cancel) la finestra si chiude senza salvarle.

### Impostazioni utente (User settings)

* **Lingua** (Language): consente di scegliere la lingua dell'interfaccia. Le opzioni disponibili sono **Automatica** (Automatic), che segue la lingua del browser, **English** (Inglese) e **Italiano** (Italian);
* **Valuta** (Currency): simbolo della valuta utilizzato per mostrare le stime dei danni del progetto (ad esempio €);
* **Notifiche** (Notifications): un unico interruttore che attiva o disattiva i messaggi, gli errori e gli avvisi mostrati in finestre a comparsa (pop-up), relativi a:
  * **Simulazioni** (Simulations): avvio, completamento o errore di una simulazione;
  * **Progetto** (Project): salvataggio del progetto, aggiunta di un layer, creazione di un gemello digitale, modifica di un parametro dello scenario (volume del fiume, pioggia, infiltrazione);
  * **Elementi** (Features): salvataggio o eliminazione di un elemento (buco, muro, edificio, ...).

Disattivando le notifiche si lavora senza questi messaggi, compresi errori e avvisi; la tabella dei lavori (Jobs) continua a mostrare lo stato di ogni lavoro. Le notifiche si possono disattivare anche dal link "Disattiva" (Disable) presente in ogni pop-up.

<figure><img src="../.gitbook/assets/03 Impostazioni utente.png" alt=""><figcaption><p><strong>Impostazioni utente</strong> (User settings)</p></figcaption></figure>

### Impostazioni progetto (Project settings)

* **Notifiche** (Notifications): lo stesso tipo di interruttore descritto nelle impostazioni utente;
* **Conferma prima di eliminare gli elementi** (Confirm before deleting features): se attivo, chiede conferma prima di eliminare un elemento disegnato (buco, muro, edificio, ...), anche con il tasto Canc. Disattivandolo, l'eliminazione avviene senza richiesta; la stessa scelta si ottiene spuntando "Non chiedermelo più prima di eliminare elementi" (Don't ask me again before deleting features) nella richiesta di conferma;
* **Progetto costiero** (Coastal project): abilita lo scenario **Costiero** (Coastal) per il progetto. Va attivato solo quando l'area del progetto raggiunge il mare; in caso contrario il pulsante **Costiero** del menu degli scenari resta disattivato;
* **Valuta** (Currency): simbolo della valuta utilizzato per mostrare le stime dei danni del progetto (ad esempio €).

<div><figure><img src="../.gitbook/assets/04 Impostazioni progetto.png" alt=""><figcaption><p><strong>Impostazioni progetto</strong> (Project settings)</p></figcaption></figure> <figure><img src="../.gitbook/assets/04b Impostazioni progetto in basso.png" alt=""><figcaption></figcaption></figure></div>

### Impostazioni mappa (Map settings)

* **Legende sulla mappa** (Legends on map): mostra sulla mappa la legenda dei layer visibili;
* **Controllo EPSG** (EPSG control): mostra il controllo con il sistema di riferimento delle coordinate (EPSG) della mappa;
* **Stile ombreggiatura DEM** (DEM hillshade style): disegna i layer DEM con il rilievo ombreggiato sopra la scala di colori; disattivandolo si vede solo la scala di colori. Non dipende dalle curve di livello;
* **Curve di livello DEM** (DEM contour lines): mostra le curve di livello su tutti i layer DEM del progetto; la modifica sovrascrive la scelta fatta sul singolo layer, che può comunque essere cambiata dal suo menu. Non dipende dall'ombreggiatura;
* **Evidenzia gli edifici danneggiati** (Damage building highlight): evidenzia gli edifici del layer dei danni con un marcatore animato e mostra il cursore della soglia di danno; disattivandolo si vede solo il layer colorato dei danni.

<div><figure><img src="../.gitbook/assets/05 Impostazioni mappa.png" alt=""><figcaption><p><strong>Impostazioni mappa</strong> (Map settings)</p></figcaption></figure> <figure><img src="../.gitbook/assets/05b Impostazioni mappa in basso.png" alt=""><figcaption></figcaption></figure></div>

### Condivisione (Sharing)

Scheda relativa alla condivisione del progetto. Se il progetto non è condiviso, compare il messaggio "Questo progetto non è condiviso con nessuno" (This project is not shared with anyone).

<figure><img src="../.gitbook/assets/06 Condivisione.png" alt=""><figcaption><p><strong>Condivisione</strong> (Sharing)</p></figcaption></figure>
