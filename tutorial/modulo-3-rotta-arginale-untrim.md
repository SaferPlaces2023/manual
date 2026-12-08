---
description: >-
  Stimare il volume uscente da una breccia, inserire il punto di rilascio e
  simulare la propagazione con il modello 2D UNTRIM.
---

# Modulo 3 – Simulare una rotta arginale con UNTRIM

**Obiettivo:** simulare la rotta in destra idraulica del Crostolo (ottobre 2024) e ottenere le mappe di profondità dell'acqua nel tempo.

**Durata:** circa 40 minuti · **Video:** [2 – Stima del volume di rotta](https://drive.google.com/file/d/1o0F_3gMwxRF__mZVWnwMAtSZlpvrUjDO/view) · [3 – Run con parametri di base](https://drive.google.com/file/d/1o3TJVinp5Tj0uXEohzsnX4XhUMnCnHMa/view)

**Ti serve:** il progetto creato nel [Modulo 2](modulo-2-area-di-studio-e-digital-twin.md) e il foglio `rotturaargini.xlsx`.

## 3.1 Stima il volume uscente dalla breccia

Usiamo la formula empirica semplificata della _Direttiva sulle verifiche idrauliche del Piano Stralcio per il Rischio Idrogeologico_ dell'ex Autorità dei Bacini Regionali Romagnoli, ora Autorità di bacino distrettuale del fiume Po (eq. 1.1, testo coordinato 2017).

La portata specifica massima per metro di larghezza di breccia è:

```
q_max = 0,15 · (Q_max / L_b)^0,5 · P^1,25        [m³/s per m]
```

Da questa si ricavano la portata uscente e il volume:

```
Q_out = q_max · L_b                               [m³/s]
V     = Q_out · durata del rilascio               [m³]
```

<figure><img src="../.gitbook/assets/infografica-02-formula-breccia.png" alt="I parametri della formula e il calcolo sui due casi di studio"><figcaption><p>I parametri della formula e il calcolo sui due casi di studio</p></figcaption></figure>

I tre parametri di ingresso:

| Simbolo                 | Significato              | Come ricavarlo                                                                                 |
| ----------------------- | ------------------------ | ---------------------------------------------------------------------------------------------- |
| **P**                   | Profondità della breccia | Altezza dell'argine sul piano campagna, misurabile con lo strumento **Section** di SaferPlaces |
| **L**<sub>**b**</sub>   | Larghezza della breccia  | Convenzionalmente 2/3 della larghezza d'alveo tra i cigli interni degli argini                 |
| **Q**<sub>**max**</sub> | Portata massima in alveo | Portata di riferimento del PAI/PGRA, per esempio Q30 o Q200                                    |

**Calcolo per il Crostolo** (lo stesso che trovi nel foglio `rotturaargini.xlsx`):

| P   | L<sub>b</sub> | Q<sub>max</sub> | q<sub>max</sub> | Q<sub>out</sub> | Durata | Volume V     |
| --- | ------------- | --------------- | --------------- | --------------- | ------ | ------------ |
| 9 m | 30 m          | 270 m³/s        | 7,0 m³/s/m      | 210 m³/s        | 4 h    | 3.030.396 m³ |

<figure><img src="../.gitbook/assets/crostolo-05-foglio-volume-breccia.png" alt="Il calcolo per il Crostolo nel foglio rotturaargini.xlsx"><figcaption><p>Il calcolo per il Crostolo nel foglio rotturaargini.xlsx</p></figcaption></figure>

Nella simulazione useremo il valore arrotondato di **3.000.000 m³**.

{% hint style="info" %}
La durata di **4 ore** è una convenzione per tenere brevi i tempi del corso. Negli eventi reali il rilascio dura molto di più, finché la breccia non si chiude o il colmo non passa, e il volume cresce di conseguenza. La portata uscente è assunta costante.
{% endhint %}

## 3.2 Posiziona il punto di breccia

1. Apri il progetto. Nella barra laterale sinistra apri **Source Scenarios** e scegli **RIVER**. Si apre il wizard **Fluvial scenario**.
2. Nello step **RIVER EVENTS** clicca su **NEW**. Si attiva lo strumento River sulla mappa.
3. Attiva il layer degli argini (**EMBANKMENTS\_RER**) per vedere dove corre il rilevato.
4. Clicca sulla mappa per posizionare il punto di rilascio **sul lato campagna** (per il Crostolo, in destra idraulica) e **a una certa distanza dal corpo arginale**.
5. Nel pannello del river event imposta la **durata del rilascio** (4 h) e il **volume** (3.000.000 m³), poi salva.
6. Controlla che la scheda del punto (per esempio `riverevent-1`) sia selezionata e che **Total volume selected** riporti 3.000.000 m³.

{% hint style="warning" %}
**L'errore più comune:** cliccare troppo vicino all'argine. Con celle grandi il punto può cadere in una cella a cavallo dei due lati del rilevato, e il volume viene rilasciato sul lato opposto a quello voluto. Allontanati di qualche cella dall'argine.

Evita anche di mettere il punto dentro il sotto-bacino del corso d'acqua: per verificarlo, attiva il layer **watershed.labels** nel gruppo **Bluespots** della barra laterale destra.
{% endhint %}

<figure><img src="../.gitbook/assets/crostolo-06-punto-di-breccia.jpg" alt="Source Scenarios › RIVER: il punto di rilascio (riverevent) sul lato campagna"><figcaption><p>Source Scenarios › RIVER: il punto di rilascio (riverevent) sul lato campagna</p></figcaption></figure>

## 3.3 Imposta il modello UNTRIM

Salta gli step facoltativi **GROUND MODIFICATIONS** e **STORAGE** con **NEXT**. Nello step **MODEL**:

1. In **Select the hydraulic model** scegli **UNTRIM**.
2. Lascia **Apply damage** spento per ora: lo useremo nel Modulo 5.
3. In **Settings** scegli il preset **CUSTOM** e imposta i valori seguenti.

| Parametro nel wizard                | Valore per il Crostolo | Perché                                                                                                                                                         |
| ----------------------------------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Tmax** (durata della simulazione) | 8 h                    | Circa 2 volte la durata del rilascio, per seguire tutta la propagazione dell'onda                                                                              |
| **Manning Coefficient**             | 0,06                   | Valore convenzionale per superfici rurali e pianeggianti                                                                                                       |
| **nl** (pixel per lato di cella)    | 25                     | Con DTM a 2 m dà celle da 50 m, circa 4.400 celle: è il valore usato nei video. Con nl = 20 (40 m, circa 6.900 celle) il run è un po' più lento ma più preciso |
| **Delta T** (passo di integrazione) | 60 s                   | Abbastanza rapido per il corso; 6 s è più accurato ma molto più lento                                                                                          |
| **Ti** (intervallo di output)       | 1800 s                 | Una mappa ogni 30 minuti                                                                                                                                       |
| **Apply interpolation**             | spento                 | —                                                                                                                                                              |

<figure><img src="../.gitbook/assets/crostolo-07-impostazioni-untrim.png" alt="Impostazioni CUSTOM: nl 25, Delta T 60 s, Ti 1800 s (16 salvataggi in 8 ore)"><figcaption><p>Impostazioni CUSTOM: nl 25, Delta T 60 s, Ti 1800 s (16 salvataggi in 8 ore)</p></figcaption></figure>

4. Controlla il riquadro **Summary**: riepiloga i parametri e mostra l'**Expected time for simulation**.
5. Nello step **NOTE** puoi lasciare la nota automatica oppure modificarla con **EDIT NOTE**, per esempio con il riferimento all'evento.

{% hint style="info" %}
Sono valori pensati per un test rapido. Per un'analisi di dettaglio riduci **Delta T** e **nl**, accettando tempi di calcolo maggiori. Vedi il paragrafo 3.6.
{% endhint %}

## 3.4 Avvia la simulazione

Clicca su **RUN**. Il **Pannello di Controllo** mostra l'avanzamento in tempo reale: prima il pre-processing, poi il job del river event. Il nome del job (per esempio `RIVER…`) è quello indicato in alto nel wizard: puoi cambiarlo prima del RUN, senza spazi né simboli.

## 3.5 Primo sguardo ai risultati

Al termine trovi i risultati nella barra laterale destra:

* **una mappa di profondità per ogni intervallo di output** (ogni 30 minuti);
* l'**inviluppo dei massimi** (depth max), come raster e come poligono: è l'output principale per l'analisi del rischio.

<figure><img src="../.gitbook/assets/crostolo-08-pannello-di-controllo-risultati.jpg" alt="Pannello di Controllo con il job completato e, a destra, le mappe WD_50m_1&#x27;_30min ogni 1800 s e la mappa .max"><figcaption><p>Pannello di Controllo con il job completato e, a destra, le mappe WD_50m_1'_30min ogni 1800 s e la mappa .max</p></figcaption></figure>

L'analisi dettagliata (animazione, sezioni, interrogazione, export) è nel [Modulo 5](modulo-5-risultati-ed-esercizio-traversara.md).

{% hint style="warning" %}
**Nell'immediato intorno del punto di rilascio** i risultati non sono affidabili, perché tutta la portata entra concentrata in una cella. Non leggere i tiranti in quella zona.
{% endhint %}

## 3.6 Nota sulla risoluzione della griglia: celle grandi scavalcano gli argini

<figure><img src="../.gitbook/assets/infografica-04-celle-e-argini.png" alt="Con celle da 50 m una cella può contenere entrambi i lati dell&#x27;argine"><figcaption><p>Con celle da 50 m una cella può contenere entrambi i lati dell'argine</p></figcaption></figure>

Guardando le mappe noterai **allagamento anche in sinistra idraulica**, benché il punto sia in destra. Non è realistico: è l'effetto della griglia semplificata scelta per far girare il corso in pochi minuti.

Con celle da 40–50 m una cella può contenere entrambi i lati del rilevato. L'argine perde così la funzione di barriera e parte del deflusso passa dove, in una rappresentazione più accurata, non arriverebbe. Nel caso del Crostolo la sinistra è marginale per questa simulazione.

Confronto letto con **Identify** nello stesso punto:

| Cella idraulica | nl (DTM 2 m) | Tirante massimo |
| --------------- | ------------ | --------------- |
| 50 m            | 25           | 0,62 m          |
| 20 m            | 10           | 0,74 m          |

<figure><img src="../.gitbook/assets/crostolo-09-confronto-celle-50-20m.jpg" alt="Identify nello stesso punto: 0,62 m con celle da 50 m, 0,74 m con celle da 20 m"><figcaption><p>Identify nello stesso punto: 0,62 m con celle da 50 m, 0,74 m con celle da 20 m</p></figcaption></figure>

La griglia più fine trattiene il volume sul lato corretto e restituisce tiranti leggermente maggiori. Però porta il dominio **oltre le 20.000 celle**: se vuoi lavorare con celle da 20 m, **crea un nuovo progetto su un dominio più piccolo** invece di insistere sul dominio attuale. In alternativa puoi usare il modello **swclone**, che rappresenta gli argini come breakline: vedi il [Modulo 6](modulo-6-untrim-e-swclone.md).

## Controlla il risultato

* [ ] Il job compare nel Pannello di Controllo come completato.
* [ ] Nella barra laterale destra ci sono le mappe temporali (una ogni 30 minuti per 8 ore) e la mappa dei massimi.
* [ ] L'allagamento si sviluppa verso valle, prevalentemente in destra idraulica.

**Prossimo passo:** [Modulo 4 – Simulazioni rapide con SaferRain](modulo-4-saferrain-fill-and-spill.md)
