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

# 📔 Misure di mitigazione del rischio di alluvione

Saferplaces può essere utilizzato per testare l'efficacia di progetti e misure di mitigazione del rischio di allagamento sia in termini di riduzione dell'Hazard (Pericolosità) come estensione e magnitudo (profondità dell'acqua) sia in termini di protezioni passive e riduzione della vulnerabilità degli asset esposti.

<figure><img src="../.gitbook/assets/climate-resilience-models-cities.svg" alt=""><figcaption></figcaption></figure>

Le misure di mitigazione che si possono simulare sono:

* [#barriere-fisiche](misure-di-mitigazione-del-rischio-di-alluvione.md#barriere-fisiche "mention"), come dune, argini o muri che possono contenere e limitare la portata delle inondazioni, in particolare quelle di origine fluviale e costiera, e [#buche](misure-di-mitigazione-del-rischio-di-alluvione.md#buche "mention") ovvero depressioni del terreno in grado di raccogliere l'acqua.
* [#vasche-di-accumulo](misure-di-mitigazione-del-rischio-di-alluvione.md#vasche-di-accumulo "mention") ovvero vasche di stoccaggio dell'acqua in grado di ridurre il volume di acqua che allaga un sotto bacino.
* [#sistemi-di-drenaggio-urbano-sostenibile-suds](misure-di-mitigazione-del-rischio-di-alluvione.md#sistemi-di-drenaggio-urbano-sostenibile-suds "mention"), come aree verdi, bacini di infiltrazione, uso del suolo permeabile, tetti verdi, zone umide urbane.

Gli elementi disegnati vengono raccolti nel gruppo Mitigations (Misure di mitigazione) del pannello dei layer (Livelli): le vasche di accumulo sono inserite nel layer storagetank, mentre i muri e le buche sono inseriti nel gruppo ground-modifications (modifiche del terreno), rispettivamente nei layer wall e hole.

<details>

<summary>Barriere fisiche</summary>

Barriere fisiche come dune, argini o muri che possono contenere e limitare l'estensione spaziale e ridurre i battenti acqua associate agli scenari di allagamento.

Le barriere fisiche possono essere aggiunte al dominio di calcolo con la voce **Wall** (**Muro**) del menu **"**_**dtm editings tools**_**"** (strumenti di modifica del DTM) della [barra-superiore.md](../saferplaces-interfaccia-gui-web/barra-superiore.md "mention"), che permette di disegnare elementi lineari (polilinea) e di definire un'altezza in m. L'altezza assegnata è riportata nell'etichetta dell'elemento (ad esempio "wall-1 7.5m").



Le barriere fisiche editate sono simulate modificando la quota del DTM e quindi determinano un effetto di contenimento dei fenomeni di allagamento.

L'effetto è particolarmente evidente nella simulazione delle inondazioni costiere, dove barriere continue come le dune artificiali, se applicate lungo la linea di costa, possono proteggere una porzione significativa dell'entroterra.

<img src="../.gitbook/assets/barriere.jpg.webp" alt="" data-size="original">

</details>

<details>

<summary>Buche</summary>

Le buche sono depressioni del terreno in cui l'acqua può accumularsi, sottraendo volume al deflusso superficiale e riducendo l'estensione delle aree allagate a valle.

Le buche possono essere aggiunte al dominio di calcolo con la voce **Holes** (**Buche**) del menu **"**_**dtm editings tools**_**"** (strumenti di modifica del DTM) della [barra-superiore.md](../saferplaces-interfaccia-gui-web/barra-superiore.md "mention"), che permette di disegnare elementi poligonali nell'area di interesse.

Analogamente ai muri, anche le buche sono simulate modificando la quota del DTM. Gli elementi disegnati sono salvati nel layer hole del gruppo ground-modifications (modifiche del terreno).

</details>

<details>

<summary>Vasche di accumulo</summary>

Le vasche di accumulo sono una efficace misura di mitigazione per gli scenari di allagamento pluviale e fluviale.

Si tratta di inserire nel dominio di calcolo delle vasche di stoccaggio di tipo puntiforme con assegnata capacità volumetrica di contenere acqua nel proprio sotto-bacino di appartenenza.

L'effetto che si ottiene è quello di ridurre la quantità di acqua che si accumula nelle depressioni e quindi ridurre gli effetti degli allagamenti.

È possibile disegnare e localizzare le vasche di accumulo all'interno del dominio, rappresentate da elementi puntiformi, utilizzando lo strumento **"**_**Draw storage tank**_**"** (Disegna vasca di accumulo) della [barra-superiore.md](../saferplaces-interfaccia-gui-web/barra-superiore.md "mention"). A ciascuna vasca è associata una capacità volumetrica in m³, riportata nell'etichetta dell'elemento sulla mappa, e le vasche sono salvate nel layer storagetank del gruppo Mitigations (Misure di mitigazione).

Misure come le vasche di accumulo "Storage Tank" (Vasca di accumulo) possono essere simulate riducendo il volume d'acqua che scorre lungo la superficie e sono particolarmente rilevanti per le simulazioni di inondazioni pluviali.

<img src="../.gitbook/assets/underground_tank.jpg" alt="" data-size="original">

</details>

<details>

<summary>Sistemi di drenaggio urbano sostenibile (SUDS)</summary>

Una ulteriore misura efficace di riduzione delle aree allagate è rappresentata dalla possibilità di modificare sia il ruscellamento superficiale delle acque sia la capacità del terreno di infiltrare ed immagazzinare acqua nel sottosuolo.

Si tratta di piccole misure diffuse come tetti verdi, la progettazione di superfici permeabili e sistemi di infiltrazione.

Queste misure trovano applicazione in ambito urbano con la principale finalità di ridurre il rischio da allagamenti pluviali intensi e di breve durata.

La piattaforma Saferplaces consente di simulare queste misure mediante la modifica del tasso di infiltrazione (Infiltration rate) del terreno, che si attiva con lo strumento **"**_**Infiltration Rate**_**"** (Tasso di infiltrazione) della [barra-superiore.md](../saferplaces-interfaccia-gui-web/barra-superiore.md "mention")

</details>
