---
description: >-
  Analizzare i risultati di una simulazione, stimare il danno agli edifici e
  ripetere da soli l'intero workflow sulla rotta della Traversara.
---

# Modulo 5 – Leggere i risultati ed esercizio Traversara

**Obiettivo:** imparare a interrogare ed esportare i risultati della simulazione UNTRIM del Crostolo, ottenere una prima stima del danno, poi svolgere da soli l'esercizio sulla Traversara.

**Durata:** circa 45 minuti

## 5.1 Gli strumenti di analisi

Riprendi la simulazione UNTRIM del [Modulo 3](modulo-3-rotta-arginale-untrim.md). Gli strumenti sono descritti nel dettaglio in [Visualizzazione dei risultati](https://manual.saferplaces.co/risultati/visualizzazione-dei-risultati).

| Strumento             | Cosa fa                                                                            | Cosa guardare nel caso Crostolo                                                                                                   |
| --------------------- | ---------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Animation**         | Sui risultati UNTRIM, l'icona play genera la sequenza dinamica dell'allagamento    | Come avanza il fronte verso valle in destra idraulica                                                                             |
| **Mappa dei massimi** | Raster e poligono dell'inviluppo massimo (depth max)                               | L'estensione complessiva e le zone con tiranti maggiori                                                                           |
| **Section**           | Disegna una linea su un layer di profondità e apre il profilo in basso             | Traccia una sezione perpendicolare al flusso: vedi la quota della superficie liquida nel tempo e dove arriva la mappa dei massimi |
| **Identify**          | Restituisce la profondità in un punto per il layer attivo                          | Confronta il tirante in uno stesso punto tra due simulazioni (come nel paragrafo 3.6)                                             |
| **Volume Chart**      | Istogramma delle profondità dentro un poligono disegnato (tasto destro e trascina) | La distribuzione dei tiranti in un quartiere o in un'area agricola                                                                |
| **Export**            | Tasto destro sul layer › Export, in GeoTIFF o shapefile                            | Esporta la mappa dei massimi e gli step che ti servono per lavorarli in un GIS                                                    |

<figure><img src="../.gitbook/assets/crostolo-10-sezione.jpg" alt="Section: profilo lungo la linea verde con DTM, tirante a fine simulazione e mappa dei massimi"><figcaption><p>Section: profilo lungo la linea verde con DTM, tirante a fine simulazione e mappa dei massimi</p></figcaption></figure>

<figure><img src="../.gitbook/assets/crostolo-11-export.jpg" alt="Export: tasto destro sul layer della mappa dei massimi"><figcaption><p>Export: tasto destro sul layer della mappa dei massimi</p></figcaption></figure>

{% hint style="info" %}
Per Volume Chart e Damage Chart il layer di riferimento deve essere attivo, altrimenti l'istogramma non compare.
{% endhint %}

## 5.2 Una prima stima del danno

1. Rilancia lo scenario fluviale del Crostolo con le stesse impostazioni UNTRIM, attivando questa volta **Apply damage** nello step **MODEL**.
2. Al termine compare il layer del danno sugli edifici. Con **Identify** su un edificio leggi il danno stimato; con **Damage Chart** ottieni l'istogramma dei danni in un'area.

Le ipotesi iniziali sono semplici: **tutti gli edifici sono residenziali, con valore di 1000 €/m²**. Il modello [Safer\_DAMAGE](https://manual.saferplaces.co/simulazioni-allagamento-pericolo-e-danno/modello-di-danno-economico-safer_damage) usa per ogni edificio la superficie in pianta, il valore al m², la profondità media dell'acqua in un buffer di 2 m e una curva di danno. Valore e curve (per esempio le curve JRC) si modificano con lo strumento delle curve di danno nella barra superiore.

{% hint style="warning" %}
Con valori e curve di default il danno è un ordine di grandezza, utile per confrontare scenari. Non è una stima da riportare senza aver adattato valori e curve al patrimonio edilizio reale.
{% endhint %}

## 5.3 Esercizio: la rotta della Traversara (settembre 2024)

Ora ripeti da solo l'intero workflow sulla rotta in **sinistra idraulica** del Lamone a Traversara. Usa i dati seguenti.

| Passo               | Dato                                                                                |
| ------------------- | ----------------------------------------------------------------------------------- |
| Area di studio      | ≈ 4 × 9 km, prevalentemente a valle della breccia                                   |
| Breccia             | P = 8 m · L<sub>b</sub> = 40 m · Q<sub>max</sub> = 500 m³/s                         |
| Durata del rilascio | 4 h                                                                                 |
| UNTRIM              | Tmax = 12 h · Manning 0,06 · nl = 25 (celle da 50 m) · Delta T = 60 s · Ti = 1800 s |

Ti chiediamo di:

1. Creare il progetto e verificare che il numero di celle resti sotto 20.000.
2. Calcolare q<sub>max</sub>, Q<sub>out</sub> e il volume V.
3. Posizionare il punto di breccia e lanciare la simulazione UNTRIM.
4. Rilanciare lo stesso scenario con SaferRain, usando lo strumento **Bluespots** per scegliere il punto di rilascio.
5. Confrontare le due mappe e rispondere: dove differiscono, e perché?

**Video di supporto:** [1 – Attivazione](https://drive.google.com/file/d/1ohBwk9FpI83sjw5OwOMjto6CCC-xFIMZ/view) · [2 – Stima del volume](https://drive.google.com/file/d/1ohMZ4pffDgUcPQaSPJ_UJejyMDsw7K9R/view) · [3 – Run UNTRIM](https://drive.google.com/file/d/1olMGzB6cPsWnmIfSIFXEndWKqJNK6TUL/view) · [4 – SaferRain](https://drive.google.com/file/d/1omsQq_ogzC9xBswjyEx0fudbY89Zk-6N/view)

<details>

<summary>Soluzione</summary>

**Celle:** con nl = 25 su un DTM a 2 m le celle sono da 50 m, per circa **16.860 celle**: sotto la soglia.

**Volume:**

<figure><img src="../.gitbook/assets/traversara-foglio-volume-breccia.png" alt="Il calcolo per la Traversara nel foglio rotturaargini.xlsx"><figcaption><p>Il calcolo per la Traversara nel foglio rotturaargini.xlsx</p></figcaption></figure>

* q<sub>max</sub> = 0,15 · (500 / 40)<sup>0,5</sup> · 8<sup>1,25</sup> ≈ **7,1 m³/s/m**
* Q<sub>out</sub> = 7,1 · 40 ≈ **285 m³/s**
* V = 285 m³/s · 14.400 s ≈ **4.109.900 m³**, da inserire arrotondato a **4.000.000 m³**

**Tmax:** 12 h, circa tre volte il rilascio, perché il dominio è più esteso e l'onda impiega più tempo a propagarsi.

**Cosa aspettarsi:** con celle da 50 m parte del volume compare anche in destra idraulica. È lo stesso limite visto sul Crostolo: le celle grandi scavalcano l'argine. Qui l'effetto è marginale, perché il dominio in destra è secondario e la perdita di volume trascurabile. Per eliminarlo servirebbero celle da 20 m (nl = 10), che però porterebbero ben oltre 20.000 celle: andrebbe rigenerato il progetto su un dominio più piccolo.

**Confronto con SaferRain:** se il primo run non mostra allagamento, il punto è in un blue spot che non drena verso valle; spostalo in un blue spot attivo. L'allagamento SaferRain segue solo la direzione principale di deflusso, mentre UNTRIM mostra anche le espansioni laterali e la dinamica nel tempo.

</details>

## 5.4 Se qualcosa non torna

| Sintomo                                                               | Causa probabile                                                                            | Cosa fare                                                                                            |
| --------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------- |
| La simulazione UNTRIM è lentissima o l'**Expected time** è molto alto | Troppe celle o Delta T troppo piccolo                                                      | Verifica di essere sotto 20.000 celle; per i test usa nl più alto e Delta T = 60 s                   |
| L'acqua compare sul lato sbagliato dell'argine                        | Punto di rilascio in una cella a cavallo dell'argine, oppure celle più larghe del rilevato | Sposta il punto più lontano dall'argine; per un'analisi accurata riduci nl su un dominio più piccolo |
| Tiranti altissimi vicino al punto di rilascio                         | Tutta la portata entra in una cella                                                        | È normale: non usare i valori nell'immediato intorno del punto                                       |
| SaferRain non mostra allagamento                                      | Punto in un blue spot non attivo o dentro il sotto-bacino del corso d'acqua                | Usa **Bluespots** e il layer **watershed.labels** per spostare il punto                              |
| L'allagamento si ferma prima di arrivare a valle                      | **Tmax** troppo breve                                                                      | Porta Tmax a 2–3 volte la durata del rilascio                                                        |
| Volume Chart o Damage Chart non mostrano nulla                        | Layer di riferimento non attivo                                                            | Attiva il layer di profondità o di danno prima di disegnare il poligono                              |

## Hai completato il tutorial

Ora sai creare un dominio adatto alla modellistica 2D, stimare il volume di una rotta arginale, simulare la propagazione con UNTRIM e con SaferRain, leggere i risultati e ottenere una prima stima del danno.

Per andare oltre i limiti del wizard: [Modulo 6 – Simulazioni avanzate: UNTRIM e swclone](modulo-6-untrim-e-swclone.md).

Per approfondire: [Simulazione Allagamento Costiero](https://manual.saferplaces.co/simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-costiero), [Misure di mitigazione](https://manual.saferplaces.co/misure-di-mitigazione/misure-di-mitigazione-del-rischio-di-alluvione), [Analisi satellitari](https://manual.saferplaces.co/analisi-satellitari/descrizione-delle-funzioni-satellitari).
