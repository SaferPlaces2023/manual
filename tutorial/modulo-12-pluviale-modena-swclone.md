---
description: >-
  Simulare con SWClone un temporale di 2 ore su Modena (40 mm/h, 80 mm in
  totale) con l'infiltrazione GreenAmpt, e leggere dove e quando l'acqua si
  accumula.
---

# Modulo 12 – Pioggia intensa a Modena con SWClone

**Obiettivo:** lanciare uno scenario di pioggia intensa su un Digital Twin già pronto, calcolarlo con il modello idrodinamico **SWClone** e leggere i risultati: andamento nel tempo, mappa dei massimi e tirante in un punto.

**Durata:** circa 40 minuti, calcolo compreso (nel nostro test la simulazione è durata circa 14 minuti).

**Caso di studio:** Modena, allagamento pluviale da pioggia uniforme.

|                  | Valore                                                                    |
| ---------------- | ------------------------------------------------------------------------- |
| Progetto         | `Modena` (DTM `LIDAR_RER`), dominio rettangolare sulla città e i dintorni |
| Evento           | pioggia uniforme di 40 mm/h per 2 ore, 80 mm in totale                    |
| Infiltrazione    | modello GreenAmpt con il layer `inf_rate` del Digital Twin                |
| Modello          | SWClone, preset MEDIUM (Tmax 3 h, nl 5 px, Δt 6 s, un'uscita ogni 450 s)  |
| Job              | `Modena_Pluviale_40mm_2h`                                                 |
| Tempo di calcolo | circa 14 minuti                                                           |

Questo modulo riprende il [Modulo 4](modulo-4-saferrain-fill-and-spill.md): SaferRain restituisce una sola mappa finale, mentre SWClone segue l'evento nel tempo e mostra come l'acqua si sposta lungo strade e depressioni. Non si crea il progetto: si usa il Digital Twin di Modena già attivo (per crearne uno vedi il [Modulo 2](modulo-2-area-di-studio-e-digital-twin.md)). Per i dettagli sui singoli passi del wizard puoi consultare [Simulazione Allagamento Pluviale](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-pluviale.md).

{% hint style="info" %}
I tempi di calcolo sono quelli misurati nell'ambiente di test e possono variare con il carico della piattaforma e con l'estensione del dominio.
{% endhint %}

## 12.1 Prepara il progetto

Apri il progetto **Modena**. Per questo scenario ci interessa solo la pioggia, quindi spegni i layer fluviali, così non compaiono nelle mappe: nel pannello **Layers** togli la spunta a **riverevent** (gruppo Events) e al gruppo **River**, con il suo layer di allagamento. Spegni anche **embankments** (gli argini) e gli eventuali risultati di simulazioni precedenti, per avere una mappa pulita.

<figure><img src="../.gitbook/assets/modena-p01-layers-river-spenti.jpg" alt="Il pannello Layers con i layer fluviali e gli argini spenti"><figcaption><p>Il pannello Layers con i layer fluviali e gli argini spenti</p></figcaption></figure>

{% hint style="info" %}
Spegnere un layer lo nasconde soltanto. Il riepilogo della simulazione dirà comunque _Embankments are taken into account_: gli argini restano nel calcolo.
{% endhint %}

## 12.2 Apri il wizard della pioggia

In **Tools › Source Scenarios** fai clic su **RAINFALL**. Si apre il wizard **Pluvial scenario**, con sei passi: 1-RAIN, 2-INFILTRATION, 3-MODIFICATIONS, 4-STORAGE, 5-MODEL, 6-NOTE. I passi dal 3 al 6 sono facoltativi.

Nel campo **job name** la piattaforma propone un nome automatico (per esempio RAIN161630). Sostituiscilo con uno più chiaro, senza spazi né simboli: `Modena_Pluviale_40mm_2h`.

## 12.3 Passo 1 – RAIN: la pioggia

1. Lascia selezionato **UNIFORM RAINFALL**.
2. In _Rainfall precipitation_ scrivi **40** (mm/h).
3. In _Total duration of the rainfall event_ scrivi **2** (h).
4. Controlla che _Total rain amount_ indichi **80.00 mm**, poi fai clic su **NEXT**.

<figure><img src="../.gitbook/assets/modena-p02-wizard-1-rain.jpg" alt="Passo 1-RAIN: 40 mm/h per 2 ore, 80 mm in totale"><figcaption><p>Passo 1-RAIN: 40 mm/h per 2 ore, 80 mm in totale</p></figcaption></figure>

{% hint style="info" %}
Questi valori sono un esempio. Per uno studio reale usa i dati pluviometrici dell'area: curve di possibilità pluviometrica oppure un evento osservato.
{% endhint %}

## 12.4 Passo 2 – INFILTRATION: il suolo

Attiva **Enable GreenAmpt Infiltration Model**. Nel menu _Select Infiltration Rate Layer_ resta selezionato **inf\_rate**, il layer del tasso di infiltrazione già presente nel Digital Twin. Fai clic su **NEXT**.

<figure><img src="../.gitbook/assets/modena-p03-wizard-2-infiltration.jpg" alt="Passo 2-INFILTRATION: GreenAmpt attivo con il layer inf_rate"><figcaption><p>Passo 2-INFILTRATION: GreenAmpt attivo con il layer inf_rate</p></figcaption></figure>

{% hint style="warning" %}
Con GreenAmpt spento la piattaforma avverte che la durata della pioggia viene ignorata (_Disabling GreenAmpt will cause the rainfall duration information to be ignored_). Per un temporale di 2 ore, in cui una parte dell'acqua si infiltra, lascia il modello acceso.
{% endhint %}

## 12.5 Passi 3 e 4 – MODIFICATIONS e STORAGE

Sono facoltativi. Nel passo 3 si possono aggiungere muri e scavi nel terreno (**NEW WALL**, **NEW HOLE**), nel passo 4 le vasche di accumulo (**NEW**). Per lo stato di fatto non serve nulla: fai clic su **NEXT** due volte. Il passo 4 mostra _No tank found_.

<figure><img src="../.gitbook/assets/modena-p04-wizard-3-modifications.jpg" alt="Passo 3-MODIFICATIONS: nessuna modifica al terreno"><figcaption><p>Passo 3-MODIFICATIONS: nessuna modifica al terreno</p></figcaption></figure>

<figure><img src="../.gitbook/assets/modena-p05-wizard-4-storage.jpg" alt="Passo 4-STORAGE: nessuna vasca"><figcaption><p>Passo 4-STORAGE: nessuna vasca</p></figcaption></figure>

## 12.6 Passo 5 – MODEL: SWClone

Seleziona **SWClone** (badge NEW) e lascia spento **Apply damage**: in questo modulo guardiamo solo il pericolo.

<figure><img src="../.gitbook/assets/modena-p06-wizard-5-model-swclone.jpg" alt="Passo 5-MODEL: SWClone selezionato"><figcaption><p>Passo 5-MODEL: SWClone selezionato</p></figcaption></figure>

Scorri fino a **Settings** e tieni il preset **MEDIUM**. Il riepilogo mostra:

| Parametro | Valore  | Significato                                                                                                |
| --------- | ------- | ---------------------------------------------------------------------------------------------------------- |
| Tmax      | 3 h     | durata simulata: la piattaforma la porta da sola a 3 h, cioè 2 h di pioggia più 1 h per vedere il deflusso |
| Manning   | 0,06    | attrito uniforme sul dominio                                                                               |
| nl        | 5 pixel | lato della cella in pixel del DTM: con DTM a 2 m, celle da 10 m                                            |
| Delta T   | 6 s     | passo di calcolo                                                                                           |
| Ti        | 450 s   | intervallo tra le uscite (24 istanti)                                                                      |

<figure><img src="../.gitbook/assets/modena-p07-wizard-5-model-riepilogo.jpg" alt="Riepilogo SWClone: Tmax 3 h, Manning 0,06, nl 5 px, Δt 6 s, Ti 450 s"><figcaption><p>Riepilogo SWClone: Tmax 3 h, Manning 0,06, nl 5 px, Δt 6 s, Ti 450 s</p></figcaption></figure>

{% hint style="info" %}
Tmax deve essere pari o superiore alla durata della pioggia. Tenerlo più lungo permette di vedere come l'acqua defluisce dopo la fine dell'evento. I valori del preset seguono la durata della pioggia: con MEDIUM e una pioggia di 1 h, Tmax è di 2 h e Ti di 300 s (sempre 24 istanti).
{% endhint %}

Fai clic su **NEXT**.

## 12.7 Passo 6 – NOTE e RUN

Il passo 6-NOTE riassume in automatico le scelte: terreno (DEM `LIDAR_RER`), pioggia (40 mm/h per 2 h, 80 mm totali), infiltrazione (Green-Ampt con `inf_rate`), modello (SWClone) e parametri. Puoi modificare la nota, fino a 1024 caratteri. Fai clic su **RUN**.

<figure><img src="../.gitbook/assets/modena-p08-wizard-6-note.jpg" alt="Passo 6-NOTE: riepilogo automatico e pulsante RUN"><figcaption><p>Passo 6-NOTE: riepilogo automatico e pulsante RUN</p></figcaption></figure>

## 12.8 Segui il calcolo

Si apre il **Control Panel**: nel gruppo **rain** compare il job con l'indicatore di avanzamento. Il calcolo può durare diversi minuti e la percentuale non sempre avanza in modo regolare (può restare ferma a lungo sullo stesso valore): aspetta la spunta verde accanto al nome del job.

<figure><img src="../.gitbook/assets/modena-p09-control-panel-job-avviato.jpg" alt="Il job appena avviato nel gruppo rain del Control Panel"><figcaption><p>Il job appena avviato nel gruppo rain del Control Panel</p></figcaption></figure>

Nel nostro test la simulazione è terminata in **14 minuti e 11 secondi**.

<figure><img src="../.gitbook/assets/modena-p10-control-panel-job-completato.jpg" alt="Job completato (spunta verde)"><figcaption><p>Job completato (spunta verde)</p></figcaption></figure>

{% hint style="info" %}
Se dopo il lancio compare il layer **OVERTURE\_BUILDINGS** (edifici in nero che coprono la mappa), spegnilo dal pannello Layers.
{% endhint %}

## 12.9 Leggi il risultato

1. Nel pannello **Layers**, gruppo **Rainfall**, espandi `Modena_Pluviale_40mm_2h` e spunta il layer **WD\_Modena\_Pluviale\_40mm\_2h** (WD = water depth, tirante).
2. Fai clic sull'icona ▶ accanto al layer per collegarlo alla timeline in basso. Il caricamento dei fotogrammi richiede qualche secondo.
3. Con la timeline porta il cursore sull'istante che ti interessa.

{% hint style="warning" %}
I comandi della timeline, compreso _Show/Hide max_, agiscono sul layer collegato alla timeline (quello sottolineato in blu in Layers). Un nuovo risultato non si collega da solo: se è ancora collegato il layer di una simulazione fluviale, il pulsante può riaccendere quel layer invece del pluviale. Controlla che sia collegato il layer della pioggia.
{% endhint %}

### Dopo un'ora

Dopo 1 ora di pioggia l'acqua si raccoglie lungo i percorsi di deflusso: si vedono bande allungate, che seguono strade e avvallamenti, e numerose aree isolate.

<figure><img src="../.gitbook/assets/modena-p11-risultato-1h.jpg" alt="Tirante a 1 ora dall&#x27;inizio della pioggia"><figcaption><p>Tirante a 1 ora dall'inizio della pioggia</p></figcaption></figure>

### A fine simulazione

A 3 ore, con la pioggia terminata da un'ora, l'allagamento è esteso e diffuso: gli accumuli più ampi si trovano nella metà meridionale del dominio, con molte aree isolate più a nord.

<figure><img src="../.gitbook/assets/modena-p12-risultato-fine-evento-3h.jpg" alt="Tirante a fine simulazione (3 ore)"><figcaption><p>Tirante a fine simulazione (3 ore)</p></figcaption></figure>

### Mappa dei massimi

Fai clic su **Show/Hide max** (icona a onde, accanto ai comandi della timeline) per vedere il tirante massimo raggiunto in ogni punto durante tutto l'evento. Con il mouse puoi avvicinarti alle zone di interesse.

<figure><img src="../.gitbook/assets/modena-p13-mappa-massimi.jpg" alt="Mappa dei massimi su tutto il dominio"><figcaption><p>Mappa dei massimi su tutto il dominio</p></figcaption></figure>

<figure><img src="../.gitbook/assets/modena-p14-dettaglio-massimi.jpg" alt="Dettaglio della mappa dei massimi: aree allagate e zone asciutte"><figcaption><p>Dettaglio della mappa dei massimi: aree allagate e zone asciutte</p></figcaption></figure>

### Tirante in un punto con Identify

Attiva lo strumento **Identify** (icona _i_ nella barra superiore) e fai clic su un punto allagato. Il pannello elenca il valore dei layer nel punto: per l'istante selezionato nella timeline (qui `…@10800`, cioè 10.800 s = 3 h) e per la mappa dei massimi (`….max`). Nel punto che abbiamo scelto il tirante è di **0,21 m** a fine simulazione, e anche il massimo è 0,21 m.

<figure><img src="../.gitbook/assets/modena-p15-identify-tirante.jpg" alt="Identify: tirante a 3 ore e massimo nel punto scelto"><figcaption><p>Identify: tirante a 3 ore e massimo nel punto scelto</p></figcaption></figure>

## 12.10 Cosa abbiamo imparato

* Una pioggia uniforme di 40 mm/h per 2 ore, con infiltrazione GreenAmpt, produce un allagamento diffuso sul dominio di Modena, con accumuli più estesi nelle zone depresse e lungo i percorsi di deflusso.
* SWClone, a differenza di SaferRain, mostra l'evoluzione nel tempo: puoi confrontare l'acqua dopo 1 ora con quella a fine simulazione e leggere il massimo.
* GreenAmpt va attivato se vuoi che la durata della pioggia venga usata.
* Tmax deve coprire almeno la durata della pioggia; il preset lo allunga da solo per mostrare il deflusso.

{% hint style="info" %}
**Per approfondire:**

* rilancia lo stesso evento con **Apply damage** per stimare anche il danno economico e confrontalo con il Damage Chart;
* usa il **Volume Chart** per quantificare il volume d'acqua in un'area, come nel [Modulo 13](modulo-13-pluviale-rimini-vasca.md);
* confronta lo scenario con una pioggia più breve e intensa (per esempio 80 mm/h per 1 ora);
* aggiungi una vasca di accumulo al passo 4-STORAGE e verifica l'effetto sugli accumuli.
{% endhint %}

## Controlla il risultato

* [ ] Hai spento i layer fluviali e gli argini prima di iniziare.
* [ ] Hai impostato 40 mm/h per 2 ore e _Total rain amount_ indica 80 mm.
* [ ] Hai attivato GreenAmpt con il layer `inf_rate`.
* [ ] Hai lanciato SWClone con il preset MEDIUM e Tmax 3 h.
* [ ] Sai leggere il tirante nel tempo, la mappa dei massimi e il valore in un punto con Identify.
* [ ] Sai spiegare perché con GreenAmpt spento la durata della pioggia non viene usata.

**Torna al:** [Percorso del tutorial](percorso-del-tutorial.md)
