---
description: >-
  Simulare una mareggiata sul litorale ravennate con Safer_COAST, confrontare
  gli scenari di pericolosità e valutare l'effetto di una barriera.
---

# Modulo 7 – Simulare un allagamento costiero con Safer\_COAST

**Obiettivo:** creare un progetto su un tratto di costa, simulare l'ingressione marina per diversi livelli del mare estremo, leggere le differenze tra gli scenari e valutare l'effetto di una duna invernale.

**Durata:** circa 40 minuti

**Caso di studio:** il litorale di **Lido di Savio e Lido di Classe** (Ravenna), tra le località allagate dalla mareggiata del **5-6 febbraio 2015**. In quell'evento il mareografo di Porto Corsini ha registrato un livello eccezionale di circa **1,2 m s.l.m.**, con onde superiori a 4 m alla boa di Cesenatico ([relazione di evento della Protezione Civile regionale](https://protezionecivile.regione.emilia-romagna.it/piani-sicurezza-interventi-urgenti/speciali/febbraio-2015-emergenza-neve-e-mareggiate/RELAZIONEPRELIMINAREDIEVENTOagg13_02_2015.pdf)).

## 7.1 Come ragiona Safer\_COAST

[Safer\_COAST](https://manual.saferplaces.co/simulazioni-allagamento-pericolo-e-danno/modelli-di-allagamento-hazard-saferplaces/safer_coast) è un modello **0D basato sul DTM**, parente stretto di SaferRain. Non risolve le equazioni del moto: "alza" il mare fino al livello impostato e allaga tutti i pixel che rispettano due regole.

<figure><img src="../.gitbook/assets/infografica-07-safer-coast.png" alt="Come ragiona Safer_COAST: si allagano i pixel più bassi del livello del mare estremo e collegati al mare"><figcaption><p>Come ragiona Safer_COAST: si allagano i pixel più bassi del livello del mare estremo e collegati al mare</p></figcaption></figure>

1. Il pixel è **più basso** del livello del mare estremo (ESL).
2. Il pixel è **collegato al mare**, direttamente o attraverso i pixel vicini (connettività D8, cioè anche in diagonale).

Una depressione retrodunale più bassa dell'ESL ma separata dal mare da un dosso più alto **resta asciutta**. È la differenza con il semplice "taglio" del DTM a una quota.

Le ipotesi del modello sono da tenere sempre presenti:

* **Volume d'acqua infinito:** il mare alimenta l'allagamento senza limiti.
* **Nessun tempo:** il risultato è l'**estensione massima teorica**, come se il livello durasse all'infinito. Durata dell'evento e forma dell'idrogramma vengono ignorate.
* **Nessun run-up né overtopping:** conta solo il livello statico. Le onde che scavalcano una difesa più alta dell'ESL non sono rappresentate.

{% hint style="info" %}
Per questo Safer\_COAST tende a **sovrastimare** l'estensione nelle aree basse e lontane dalla costa. Il paragrafo 7.5 mostra come attenuarla. Se ti servono tempi e dinamica dell'ingressione, usa UNTRIM o SWClone (paragrafo 7.7).
{% endhint %}

## 7.2 Crea il progetto sul litorale

1. Crea un nuovo progetto, come nel [Modulo 2](modulo-2-area-di-studio-e-digital-twin.md), e disegna un rettangolo di circa **5 × 7 km** che comprenda Lido di Classe, Lido di Savio e l'entroterra fino alla pineta e ai campi.
2. **Includi una fascia di mare** di qualche centinaio di metri. Il Digital Twin ricava dal DTM la maschera del mare (_seamask_), cioè i pixel da cui parte l'allagamento: senza mare nel dominio, Safer\_COAST non ha una sorgente.
3. Clicca su **Create Digital Twin** e attendi il caricamento di DTM ed edifici.

{% hint style="info" %}
Safer\_COAST non ha il limite delle 20.000 celle di UNTRIM: lavora alla risoluzione del DTM (2 m) e gira in pochi secondi anche su domini più grandi. Il limite torna se vuoi confrontare il risultato con un modello idrodinamico.
{% endhint %}

## 7.3 Lancia il primo scenario costiero

1. Apri **Source Scenarios › COASTAL**. Si apre il wizard **Coastal scenario**. Rinomina il **job name**, per esempio `SAVIO_ESL181`.
2. Nello step **1-ESL** imposta **Sea level = 1.81 m**. Puoi lasciare la durata e la forma (CONSTANT, STORM SURGE, TIDE) come sono: la piattaforma avvisa che _"The event duration and the sea level hydrogram are ignored by the safer-coast model"_.
3. Nello step **2-MODIFICATIONS** per ora non selezionare nulla. Torneremo qui nel paragrafo 7.6.
4. Nello step **3-MODEL** scegli **SaferCoast** e lascia disattivati **Enable Tan(α)** ed **Enable Cotg(β)**.
5. Nello step **4-NOTE** controlla la nota automatica (_Coastal flooding … Extreme sea level of 1.81 m … Computed with the 'safer\_coast' model_) e clicca su **RUN**.

Il **Control Panel** mostra l'avanzamento. Al termine, nel gruppo della simulazione compare la mappa delle profondità.

{% hint style="warning" %}
Il livello del mare va inserito **in metri sul livello medio del mare** (quota assoluta), non come altezza dell'acqua sul terreno. Un ESL di 1,81 m allaga un pixel a quota 0,5 m con circa 1,3 m d'acqua.
{% endhint %}

## 7.4 Confronta gli scenari di pericolosità

Da dove viene 1,81 m? Il Piano di Gestione del Rischio di Alluvioni (PGRA) della Regione Emilia-Romagna definisce per la costa tre livelli totali del mare (somma di acqua alta, marea astronomica e set-up da onda, senza run-up):

| Scenario PGRA       | Tempo di ritorno | Livello totale (ESL) |
| ------------------- | ---------------- | -------------------- |
| P3 – frequente      | 10 anni          | 1,49 m               |
| P2 – poco frequente | 100 anni         | 1,81 m               |
| P1 – raro           | > 100 anni       | 2,50 m               |

Fonte: [Arpae, Ecoscienza 3/2015 – Mareggiate, pericolosità in Emilia-Romagna](https://aggiornati.arpae.it/it/ecoscienza/numeri-ecoscienza/anno-2015/numero-3-anno-2015/vulnerabilita-idrogeologica/mareggiate-pericolosita-in-emilia-romagna).

1. Ripeti il paragrafo 7.3 con **Sea level = 1.49 m** (`SAVIO_ESL149`) e con **2.50 m** (`SAVIO_ESL250`).
2. Accendi e spegni i tre layer di profondità e osserva:
   * dove l'acqua resta confinata alla spiaggia e dove supera il primo cordone;
   * quali quartieri si allagano solo nello scenario raro;
   * le depressioni retrodunali che restano asciutte perché non collegate al mare.
3. Con **Identify** leggi la profondità nello stesso punto nei tre scenari. Con **Section** traccia una linea perpendicolare alla costa, dal mare all'entroterra, per vedere dove il terreno supera il livello del mare.

### Cosa aspettarsi

Abbiamo lanciato i tre scenari sullo stesso dominio (circa 5,4 × 6,8 km, DTM a 2 m con edifici) tramite le API SaferPlaces. I risultati che ottieni sulla piattaforma possono differire leggermente se il tuo dominio è diverso.

<figure><img src="../.gitbook/assets/costa-01-confronto-scenari.png" alt="Profondità dell&#x27;acqua calcolata con Safer_COAST per i tre scenari PGRA e per lo scenario raro con attenuazione Cotg(β). Il mare è a destra, Lido di Classe a nord e Lido di Savio a sud della foce del Savio"><figcaption><p>Profondità dell'acqua calcolata con Safer_COAST per i tre scenari PGRA e per lo scenario raro con attenuazione Cotg(β). Il mare è a destra, Lido di Classe a nord e Lido di Savio a sud della foce del Savio</p></figcaption></figure>

| Scenario        | ESL    | Area allagata (> 10 cm) | Area con più di 1 m d'acqua | Profondità massima |
| --------------- | ------ | ----------------------- | --------------------------- | ------------------ |
| P3 – 10 anni    | 1,49 m | ≈ 880 ha                | ≈ 550 ha                    | 3,6 m              |
| P2 – 100 anni   | 1,81 m | ≈ 1.360 ha              | ≈ 850 ha                    | 3,9 m              |
| P1 – > 100 anni | 2,50 m | ≈ 1.490 ha              | ≈ 1.320 ha                  | 4,6 m              |

Tre cose da notare:

* **L'acqua entra dalla foce del Savio**, non solo dalla spiaggia. Il fiume collega il mare alle campagne bonificate dell'entroterra, che in parte sono sotto il livello del mare: per questo già con 1,49 m si allaga una vasta area a ovest, con profondità che superano i 3 m. È l'effetto della regola di connettività con volume infinito.
* **Lido di Savio passa da asciutto ad allagato** tra lo scenario frequente e quello poco frequente: con 1,49 m l'acqua resta sulla spiaggia, con 1,81 m entra nell'abitato. È il tipo di soglia che interessa a chi pianifica.
* **Da P2 a P1 l'area cresce poco** (+10%) ma le profondità aumentano molto: le aree con più di 1 m d'acqua passano da circa 850 a 1.320 ha.

## 7.5 Attenuare l'allagamento: Cotg(β) e Tan(α)

Con volume infinito e tempo infinito il mare arriva ovunque il terreno sia più basso dell'ESL, anche a chilometri dalla costa. Nella realtà l'attrito e l'infiltrazione riducono il livello man mano che l'acqua avanza. Nello step **3-MODEL**, il riquadro **Settings** di SaferCoast offre due correttivi:

* **Enable Cotg(β)** (Metodo Perini): un fattore di attenuazione che riduce il livello dell'acqua con la distanza dalla linea di costa, come proxy di attrito e infiltrazione. Valori tipici **0,001-0,002** (valore iniziale 0,002).
* **Enable Tan(α)**: la pendenza media della spiaggia. Il modello usa un DTM virtuale pari al massimo tra il DTM reale e un piano inclinato con pendenza α che parte dalla linea di costa, così il mare avanza meno nelle zone più basse.

Rilancia lo scenario P1 (2,50 m) attivando **Enable Cotg(β)** con il valore 0,002 (`SAVIO_ESL250_COTG`) e confrontalo con quello senza attenuazione.

Sul nostro dominio l'effetto è netto: con Cotg(β) = 0,002 l'area allagata dello scenario P1 scende da circa **1.490 a 290 ha** (> 10 cm). L'acqua resta concentrata nella fascia costiera e negli abitati di Lido di Classe e Lido di Savio, mentre le campagne dell'entroterra, raggiunte solo attraverso la foce del Savio, restano asciutte (quarto riquadro della figura del paragrafo 7.4).

{% hint style="info" %}
Il metodo con attenuazione è quello usato dalla Regione per le mappe di pericolosità costiera del PGRA (Perini et al.). Per confrontare il tuo risultato con le mappe ufficiali, attiva Cotg(β). Per un'analisi cautelativa, o per verificare le aree potenzialmente raggiungibili, lascialo spento.
{% endhint %}

## 7.6 Valutare una difesa: la duna invernale

Ogni autunno lungo molte spiagge romagnole si costruiscono **dune invernali** in sabbia per proteggere stabilimenti e abitati dalle mareggiate. Proviamo a simularne una con le modifiche del terreno.

1. Dalla barra superiore apri **dtm editings tools › Wall** (in alternativa, **NEW WALL** nello step **2-MODIFICATIONS** del wizard).
2. Tasto destro sulla mappa › **New**, poi clicca i vertici di una linea lungo la spiaggia, davanti al tratto più esposto di Lido di Savio, per circa 1 km. Doppio clic per terminare.
3. Tasto destro sul muro e imposta i parametri: **Mode = add**, **Height = 1,5 m**, **Width** di qualche metro. In modalità _add_ l'altezza si somma al terreno: su una spiaggia a circa 1 m s.l.m. la sommità arriva intorno a 2,5 m, sopra l'ESL di 1,81 m. Le modalità di disegno sono descritte in [Modifica del Terreno – Ground Modification](../simulazioni-allagamento-pericolo-e-danno/modifica-del-terreno-ground-modification.md).
4. Apri il wizard **COASTAL**, imposta **Sea level = 1.81 m**, nello step **2-MODIFICATIONS** seleziona il muro nell'elenco **Select ground modifications to simulate with**, scegli **SaferCoast**, rinomina il job (`SAVIO_ESL181_DUNA`) e clicca su **RUN**.
5. Confronta il risultato con `SAVIO_ESL181`.

Cosa aspettarsi:

* Se la duna è **continua** e la sua sommità supera l'ESL, il tratto retrostante resta asciutto.
* Se l'acqua trova un **varco** (una foce, un canale, un accesso al mare più basso, la fine della duna) aggira la difesa: con volume infinito Safer\_COAST allaga comunque tutta l'area collegata più bassa dell'ESL. È proprio questo il valore dell'esercizio: individuare i varchi.

{% hint style="warning" %}
Con muri selezionati, nella cartella della simulazione compare anche il DTM modificato (layer LIDAR\_RER\_ seguito dal nome della simulazione). Ricorda che Safer\_COAST non considera overtopping né erosione: una duna di sabbia reale può essere scavalcata dalle onde o smantellata durante la mareggiata.
{% endhint %}

## 7.7 Safer\_COAST, UNTRIM o SWClone?

Nello step **3-MODEL** dello scenario costiero puoi scegliere anche i modelli idrodinamici. In quel caso **durata e idrogramma dello step 1-ESL contano**: un picco di mareggiata di poche ore allaga molto meno di un livello costante.

|                  | Safer\_COAST 0D                                                | UNTRIM / SWClone 2D                                               |
| ---------------- | -------------------------------------------------------------- | ----------------------------------------------------------------- |
| Fisica           | Livello statico + connettività                                 | Idrodinamica, nel tempo                                           |
| Input dal wizard | Solo il livello (ESL)                                          | Livello, durata e forma dell'idrogramma                           |
| Output           | Una mappa di massima estensione                                | Serie temporale e mappa dei massimi                               |
| Tempi di calcolo | Secondi                                                        | Da minuti a ore                                                   |
| Quando usarlo    | Screening, scenari PGRA, confronti rapidi tra livelli e difese | Mareggiate brevi, tempi di arrivo, aree dove il volume è limitato |

Per i parametri di UNTRIM e SWClone vedi i moduli [3](modulo-3-rotta-arginale-untrim.md) e [6](modulo-6-untrim-e-swclone.md): valgono le stesse regole su celle e passo temporale.

## 7.8 Esercizio: Cesenatico e l'innalzamento del mare

Ripeti il workflow da solo sul litorale di **Cesenatico** (porto canale e centro storico), anch'esso allagato nel 2015.

1. Crea il progetto includendo il porto canale e una fascia di mare.
2. Lancia lo scenario P2 (1,81 m).
3. Aggiungi l'innalzamento del livello medio del mare: l'IPCC (2019) stima **da 0,26 a 0,77 m al 2100** ([Arpae, Ecoscienza 6/2019](https://arpae.it/it/ecoscienza/numeri-ecoscienza/anno-2019/numero-6-2019/difesa-del-territorio/altimetria-e-pericolosita-allinondazione-marina)). Lancia lo scenario P2 al 2100 con un valore intermedio di +0,5 m, cioè **2,31 m**.
4. Attiva **Apply damage** nello step 3-MODEL per entrambi e confronta il danno stimato.
5. Rispondi: da dove entra l'acqua nel centro storico? Le aree allagate nello scenario futuro sono collegate al mare dalla spiaggia o dal porto canale?

<details>

<summary>Soluzione</summary>

**Dove entra l'acqua:** a Cesenatico la via principale di ingressione è il **porto canale**, che porta il livello del mare nel cuore dell'abitato. Safer\_COAST lo rappresenta correttamente perché il canale è collegato al mare e più basso dell'ESL: l'allagamento parte dalle banchine. Le paratoie del porto (le "porte vinciane") non sono nel DTM: per simularle chiuse disegna un **NEW WALL** attraverso il canale.

**Scenario futuro:** +0,5 m di livello amplia l'allagamento soprattutto nelle aree retrostanti già basse, perché la pianura costiera romagnola è in larga parte sotto i 2 m. Il confronto del danno mostra quanto pesi l'innalzamento del mare a parità di evento.

**Attenzione al confronto:** il danno di default (edifici residenziali a 1000 €/m²) è utile per confrontare i due scenari, non come stima assoluta. Vedi il paragrafo 5.2 del [Modulo 5](modulo-5-risultati-ed-esercizio-traversara.md).

</details>

## Controlla il risultato

* [ ] Il dominio include una fascia di mare e la simulazione SaferCoast produce una mappa di profondità.
* [ ] Sai spiegare perché una depressione più bassa dell'ESL può restare asciutta.
* [ ] Hai confrontato i tre scenari PGRA e sai dire quali zone si allagano solo nello scenario raro.
* [ ] Sai dove e perché l'attenuazione Cotg(β) riduce l'estensione.
* [ ] Hai simulato una duna e individuato i possibili varchi.

**Torna al:** [Percorso del tutorial](percorso-del-tutorial.md)
