# 💻 Pagina di Progetto/Servizio

{% hint style="info" %}
Dopo aver creato un nuovo progetto, il progetto viene aggiunto alla dashboard personale, nella sezione “_My Projects_” (I miei progetti).

Qui è possibile visualizzare l'elenco completo di tutti i progetti dell'utente insieme a quelli preesistenti di SaferPlaces.

Questi includono vari progetti attivati su specifiche aree o città, e consentono quindi di avere una panoramica dettagliata e organizzata di tutti i progetti su cui si sta lavorando o che sono di interesse.

Grazie a questa funzionalità è possibile gestire e monitorare facilmente le iniziative attive, facilitando l'accesso e l'interazione con ciascun progetto direttamente dalla pagina utente.
{% endhint %}

<figure><img src="../.gitbook/assets/Screenshot 2024-10-09 at 22.55.19.png" alt=""><figcaption><p>Pagina Personale con i progetti attivati</p></figcaption></figure>

Cliccando sull'icona del progetto appena creato, l'utente accede all'ambiente di lavoro specifico per quel progetto. Così facendo, avrà accesso a tutte le funzionalità e gli strumenti necessari per iniziare. La figura seguente mostra l'interfaccia principale della piattaforma dopo l'accesso al progetto.

<figure><img src="../.gitbook/assets/image (21).png" alt=""><figcaption><p>Interfaccia grafica per lavorare in un progetto creato</p></figcaption></figure>

{% hint style="info" %}
L'applicazione web è composta da:

* un'area di mappatura al centro dello schermo,
* una barra laterale a destra con tutti i layers spaziali di sfondo (“_layers_”) generati al momento della creazione del progetto ( [barra-laterale-destra.md](barra-laterale-destra.md "mention"))
* una barra superiore con strumenti di base e strumenti specifici per le simulazioni ( [barra-superiore.md](barra-superiore.md "mention"))
* una barra laterale a sinistra ( [barra-laterale-sinistra.md](barra-laterale-sinistra.md "mention"))
{% endhint %}

## Impostazioni del progetto - Settings

Dal menu utente (le 3 linee in alto a destra), all'interno di un progetto, la voce **Settings** (Impostazioni) apre la finestra "Settings", che raccoglie quattro schede, elencate a sinistra. Le modifiche si confermano con il pulsante APPLY (Applica); con CANCEL (Annulla) la finestra si chiude senza salvarle.

* **PROJECT SETTINGS** (Impostazioni del progetto):
  * **Confirm before deleting features** (Conferma prima di eliminare gli elementi): se attivo, chiede conferma prima di eliminare un elemento disegnato (buca, muro, edificio, ...), anche con il tasto Canc. Disattivandolo, l'eliminazione avviene senza richiesta; la stessa scelta si ottiene spuntando "Don't ask me again before deleting features" nella richiesta di conferma;
  * **Coastal project** (Progetto costiero): abilita lo scenario costiero per il progetto. Va attivato solo quando l'area del progetto raggiunge il mare; in caso contrario il pulsante Coastal del menu degli scenari resta disattivato;
  * **Currency** (Valuta): simbolo della valuta utilizzato per mostrare le stime del danno del progetto (ad esempio €).

<figure><img src="../.gitbook/assets/Screenshot 2026-12-09 153008 (1).png" alt=""><figcaption><p><strong>PROJECT SETTINGS</strong> (Impostazioni del progetto)</p></figcaption></figure>

*   **NOTIFICATIONS** (Notifiche): un unico interruttore che attiva o disattiva i messaggi a comparsa (pop-up) relativi a:

    * **Simulations** (Simulazioni): avvio, completamento o errore di una simulazione;
    * **Project** (Progetto): salvataggio del progetto, aggiunta di un layer, creazione di un gemello digitale, modifica di un parametro dello scenario (volume del fiume, pioggia, infiltrazione);
    * **Features** (Elementi): salvataggio o eliminazione di un elemento (buca, muro, edificio, ...).

    Disattivando le notifiche si lavora senza questi messaggi, compresi errori e avvisi; la tabella dei lavori (Jobs) continua a mostrare lo stato di ogni lavoro. Le notifiche si possono disattivare anche dal link "Disable" (Disattiva) presente in ogni pop-up.

<figure><img src="../.gitbook/assets/Screenshot 2026-12-09 153017.png" alt=""><figcaption><p><strong>NOTIFICATIONS</strong> (Notifiche): un unico interruttore che attiva o disattiva i messaggi a comparsa (pop-up) </p></figcaption></figure>

* **MAP** (Mappa):
  * **Legends on map** (Legende sulla mappa): mostra la legenda dei layer visibili sulla mappa;
  * **EPSG control** (Controllo EPSG): mostra il controllo con il sistema di riferimento delle coordinate (EPSG) della mappa;
  * **DEM hillshade style** (Stile con ombreggiatura del DEM): disegna i layer DEM con il rilievo ombreggiato sopra la rampa di colori; disattivandolo si vede solo la rampa di colori. Non dipende dalle curve di livello;
  * **DEM contour lines** (Curve di livello del DEM): mostra le curve di livello su tutti i layer DEM del progetto; la modifica sovrascrive la scelta fatta sul singolo layer, che può comunque essere cambiata dal suo menu. Non dipende dall'ombreggiatura;
  * **Damage building highlight** (Evidenziazione degli edifici danneggiati): evidenzia gli edifici del layer del danno con un indicatore animato e mostra il cursore della soglia di danno; disattivandolo si vede solo il layer colorato del danno.

<figure><img src="../.gitbook/assets/Screenshot 2026-12-09 153025.png" alt=""><figcaption><p><strong>MAP</strong> (Mappa)</p></figcaption></figure>

* **SHARING** (Condivisione): scheda relativa alla condivisione del progetto.

<figure><img src="../.gitbook/assets/Screenshot 2026-12-09 153035.png" alt=""><figcaption><p><strong>SHARING</strong> (Condivisione)</p></figcaption></figure>
