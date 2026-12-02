---
icon: pen-ruler
---

# Barra superiore

Nell'header superiore, in alto a sinistra e accanto al logo SaferPlaces, è riportato il nome del progetto. Sulla destra della barra degli strumenti è presente la casella "_Search_ (Cerca)" per la ricerca di indirizzi e località.

<figure><img src="../.gitbook/assets/02_barra-superiore_ricerca.png" alt=""><figcaption><p>Casella Search (Cerca)</p></figcaption></figure>

Nella barra superiore sono presenti molti strumenti, come mostrato nella figura sottostante e descritti nei paragrafi seguenti.

<figure><img src="../.gitbook/assets/01_barra-superiore_header-completo.png" alt=""><figcaption><p>Strumenti della barra superiore</p></figcaption></figure>

<details>

<summary>strumenti di navigazione mappa</summary>

<img src="../.gitbook/assets/image (44).png" alt="" data-size="original">

In alto a sinistra sono presenti alcuni strumenti di base che, in ordine da sinistra verso destra, sono:

* Save (Salva): salva l'avanzamento del progetto
* Home: ritorno all'ultima posizione salvata
* Zoom in (Ingrandisci)
* Zoom out (Riduci)
* Full screen mode (Schermo intero)
* Rotate counterclockwise (Rotazione antioraria)
* Reset rotation (Azzeramento delle rotazioni)
* Rotate clockwise (Rotazione oraria)
* Pan (Sposta): per spostarsi sulla mappa
* Zoom to selection (Zoom sulla selezione): per selezionare un'area su cui zoomare
* Ruler (Righello): per misurare

</details>

<details>

<summary>strumenti specifici per le simulazioni di allagamento</summary>

<img src="../.gitbook/assets/04_barra-superiore_strumenti-simulazione.png" alt="" data-size="original">

Gli strumenti specifici per le simulazioni di allagamento sono i seguenti:

* Strumento denominato “_Rain_” (Pioggia), per disegnare e localizzare un evento pluviometrico in corrispondenza di una sotto-area all'interno del dominio [#definizione-e-caratterizzazione-dellevento-pluviale-pluvial-scenario-1-rain](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-pluviale.md#definizione-e-caratterizzazione-dellevento-pluviale-pluvial-scenario-1-rain "mention") ( [simulazione-allagamento-pluviale.md](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-pluviale.md "mention"))
* Strumento denominato “_dtm editings tools_” (Strumenti di modifica del DTM), che apre un menu con le due voci **Wall** (Muro) e **Holes** (Buche), per disegnare e localizzare barriere fisiche e buche come azioni di mitigazione [#barriere-fisiche-3-barriers](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-costiero.md#barriere-fisiche-3-barriers "mention") ( [misure-di-mitigazione-del-rischio-di-alluvione.md](../misure-di-mitigazione/misure-di-mitigazione-del-rischio-di-alluvione.md "mention"))

<figure><img src="../.gitbook/assets/05_barra-superiore_menu-dtm-editings-tools.png" alt=""><figcaption></figcaption></figure>

* Strumento denominato “_Draw river event_” (Disegna evento fluviale), per disegnare e localizzare i punti di rilascio fluviali ( [simulazione-allagamento-fluviale.md](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-fluviale.md "mention"))
* Strumento denominato “_Draw storage tank_” (Disegna serbatoio), per disegnare opzioni di mitigazione come una cisterna/serbatoio d'acqua ( [misure-di-mitigazione-del-rischio-di-alluvione.md](../misure-di-mitigazione/misure-di-mitigazione-del-rischio-di-alluvione.md "mention"))
* Strumento denominato “_Infiltration Rate_” (Tasso di infiltrazione), per modificare il tasso di infiltrazione del terreno ( [misure-di-mitigazione-del-rischio-di-alluvione.md](../misure-di-mitigazione/misure-di-mitigazione-del-rischio-di-alluvione.md "mention"))

</details>

<details>

<summary>strumenti per analisi dei risultati delle simulazioni</summary>

<img src="../.gitbook/assets/06_barra-superiore_strumenti-analisi-risultati.png" alt="" data-size="original">

In questo gruppo sono presenti alcuni strumenti per l'analisi dei risultati generati dalle simulazioni di allagamento e dal calcolo del danno economico.

Una descrizione dettagliata è presente in [visualizzazione-dei-risultati.md](../risultati/visualizzazione-dei-risultati.md "mention")

* Volume/Damage tools (Strumenti Volume/Danno) [#volume-chart-e-damage-chart](../risultati/visualizzazione-dei-risultati.md#volume-chart-e-damage-chart "mention")
* Section (Sezione) [#section-sezione-trasversale](../risultati/visualizzazione-dei-risultati.md#section-sezione-trasversale "mention")
* Identify (Identificazione) [#identify](../risultati/visualizzazione-dei-risultati.md#identify "mention")
* Bluespots: analisi e bilancio idrico dei [#bluespots](../risultati/visualizzazione-dei-risultati.md#bluespots "mention")

Si veda il capitolo sui risultati ( [RISULTATI](https://app.gitbook.com/s/6c2VPF8JkgWbiOXryLoV/risultati "mention")) per maggiori approfondimenti sulla funzione dei singoli strumenti.

</details>

<details>

<summary>strumento Mitigations - Curve di Danno e Valore Edifici</summary>

<img src="../.gitbook/assets/damage (1).png" alt="" data-size="original">

Il pulsante "_Mitigations_" (Misure di mitigazione) attiva lo strumento che consente di personalizzare i dati di valore economico e vulnerabilità di ciascun edificio.

Una volta attivato lo strumento, sulla mappa viene automaticamente visualizzato il layer degli edifici presente nel Digital Twin.\
Selezionando uno o più edifici (tenendo premuto il tasto destro del mouse è possibile disegnare un poligono di selezione) e cliccando con il tasto destro del mouse, l'utente attiva una specifica finestra dove:

1. modificare il valore (euro/USD) al mq degli edifici selezionati
2. assegnare una curva di danno o vulnerabilità degli edifici. La Damage Function (funzione di danno) può essere scelta tra alcune curve disponibili oppure generata in base ai dati e alle preferenze dell'utente.

<img src="../.gitbook/assets/mitigations.png" alt="" data-size="original">

![](../.gitbook/assets/damage_functions.png) ![](../.gitbook/assets/damage.png)

</details>

<details>

<summary>strumenti di processamento dati satellitari</summary>

<img src="../.gitbook/assets/image (50).png" alt="" data-size="original">

Infine, lo strumento “_Satellite_” consente all'utente di attivare 3 funzioni satellitari:

* Safer 001
* Safer 002
* Safer 003

Si rimanda al capitolo con la descrizione degli strumenti satellitari per maggiori approfondimenti ( [Analisi satellitari](https://app.gitbook.com/s/6c2VPF8JkgWbiOXryLoV/analisi-satellitari "mention"))

</details>
