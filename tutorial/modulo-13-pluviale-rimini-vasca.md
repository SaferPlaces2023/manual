---
description: >-
  Simulare con UNTRIM una pioggia intensa su Rimini (40 mm/h per 2 ore),
  aggiungere una vasca di accumulo nel quartiere più allagato e misurare con il
  Volume Chart quanto calano volume e profondità mass
---

# Modulo 13 – Pioggia intensa a Rimini e vasca di accumulo con UNTRIM

**Obiettivo:** simulare un evento pluviale su Rimini, ripeterlo con una **vasca di accumulo** (storage tank) nel punto dove l'acqua sale di più e confrontare le due mappe dei massimi con il **Volume Chart**.

**Durata:** circa 40 minuti (ogni simulazione gira in poco più di un minuto).

**Caso di studio:** pioggia uniforme di 40 mm/h per 2 ore (80 mm in tutto) sul dominio del progetto `Rimini-2`, senza infiltrazione, prima senza e poi con una vasca.

|                  | Valore                                                                                                               |
| ---------------- | -------------------------------------------------------------------------------------------------------------------- |
| Progetto         | `Rimini-2` (DTM `LIDAR_RER`), Digital Twin già pronto                                                                |
| Evento           | pioggia uniforme di 40 mm/h per 2 ore, 80 mm in totale                                                               |
| Infiltrazione    | spenta, per isolare l'effetto della vasca                                                                            |
| Modello          | UNTRIM, preset CUSTOM: Tmax 2 h, Manning 0,06, nl 50 (celle da 100 m), Δt 30 s, Ti 3600 s, interpolazione IDW attiva |
| Vasca            | `storagetank-1`, 100.000 m³ (valore predefinito)                                                                     |
| Job              | `RAIN_40mmh_2h_senza_tank` e `RAIN_40mmh_2h_con_tank`                                                                |
| Tempo di calcolo | circa 1 minuto e 10 secondi per simulazione                                                                          |

Il modulo riparte da un progetto già creato e con il Digital Twin pronto: per arrivarci segui il [Modulo 2](modulo-2-area-di-studio-e-digital-twin.md) o il [Modulo 8](modulo-8-mareggiata-rimini-swclone.md), che usa la stessa area. Per i dettagli sui singoli passi del wizard puoi consultare [Simulazione Allagamento Pluviale](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-pluviale.md).

## 13.1 Apri il progetto

Entra nel progetto `Rimini-2`. Nella barra laterale sinistra trovi Source Scenarios, Control Panel, Identify, Bluespot Identify e gli strumenti Volume Chart e Damage Chart.

<figure><img src="../.gitbook/assets/rimini-vasca-r00-progetto-aperto.jpg" alt="Il progetto Rimini-2 con la barra degli strumenti e il pannello di sinistra"><figcaption><p>Il progetto Rimini-2 con la barra degli strumenti e il pannello di sinistra</p></figcaption></figure>

## 13.2 Prima simulazione: pioggia senza vasche

Apri **Source Scenarios › RAINFALL**: si avvia il wizard dello scenario pluviale.

<figure><img src="../.gitbook/assets/rimini-vasca-r01-menu-source-scenarios.jpg" alt="Source Scenarios: RAINFALL, RIVER e COASTAL"><figcaption><p>Source Scenarios: RAINFALL, RIVER e COASTAL</p></figcaption></figure>

**Passo 1 – RAIN.** Scegli **UNIFORM RAINFALL**, imposta **40 mm/h** e una durata di **2 h**. Il totale mostrato deve essere 80 mm. Dai alla simulazione un nome riconoscibile: qui `RAIN_40mmh_2h_senza_tank`.

<figure><img src="../.gitbook/assets/rimini-vasca-r03-rain-40mmh-2h.jpg" alt="Intensità 40 mm/h, durata 2 ore, totale 80 mm"><figcaption><p>Intensità 40 mm/h, durata 2 ore, totale 80 mm</p></figcaption></figure>

**Passo 2 – INFILTRATION.** Lascia spento il modello di infiltrazione GreenAmpt. In questo esempio vogliamo isolare l'effetto della vasca, quindi niente perdite per infiltrazione.

<figure><img src="../.gitbook/assets/rimini-vasca-r04-infiltration.jpg" alt="Infiltrazione disattivata"><figcaption><p>Infiltrazione disattivata</p></figcaption></figure>

**Passi 3 e 4 – MODIFICATIONS e STORAGE.** Sono facoltativi: per questa prima simulazione vai avanti con **NEXT**. Nel passo STORAGE non ci sono ancora vasche.

<figure><img src="../.gitbook/assets/rimini-vasca-r05-storage-vuoto.jpg" alt="Nessuna vasca nel progetto: No tank found"><figcaption><p>Nessuna vasca nel progetto: No tank found</p></figcaption></figure>

**Passo 5 – MODEL.** Seleziona **UnTrim** e il preset **CUSTOM**. Imposta:

| Parametro           | Valore | Note                               |
| ------------------- | ------ | ---------------------------------- |
| Tmax                | 2 h    | uguale alla durata della pioggia   |
| Manning             | 0,06   | valore predefinito                 |
| nl                  | 50     | celle da 100 m, circa 2.500 celle  |
| Delta T             | 30 s   | passo di calcolo                   |
| Ti                  | 3600 s | una mappa ogni ora (@3600 e @7200) |
| Apply interpolation | **ON** | interpolazione IDW dei risultati   |

<figure><img src="../.gitbook/assets/rimini-vasca-r06-modello-untrim.jpg" alt="UnTrim selezionato, preset CUSTOM"><figcaption><p>UnTrim selezionato, preset CUSTOM</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-vasca-r08-parametri-custom.jpg" alt="Parametri CUSTOM: Tmax 2 h, Manning 0,06, nl 50"><figcaption><p>Parametri CUSTOM: Tmax 2 h, Manning 0,06, nl 50</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-vasca-r07-interpolazione-on.jpg" alt="Delta T 30 s, Ti 3600 s e Apply interpolation attivo"><figcaption><p>Delta T 30 s, Ti 3600 s e Apply interpolation attivo</p></figcaption></figure>

{% hint style="warning" %}
**Apply interpolation** torna su OFF ogni volta che riapri il wizard: riattivalo anche nella seconda simulazione, altrimenti i due risultati non sono confrontabili.
{% endhint %}

{% hint style="info" %}
Con nl 50 le celle sono da 100 m: è una risoluzione grossolana, adatta a un esercizio veloce. I valori letti in un quartiere sono quindi indicativi.
{% endhint %}

**Passo 6 – NOTE.** Controlla il riepilogo (pioggia, modello, parametri) e fai clic su **RUN**.

<figure><img src="../.gitbook/assets/rimini-vasca-r09-nota-sim1.jpg" alt="Riepilogo automatico della simulazione"><figcaption><p>Riepilogo automatico della simulazione</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-vasca-r10-run-sim1.jpg" alt="La simulazione parte e compare nel Control Panel"><figcaption><p>La simulazione parte e compare nel Control Panel</p></figcaption></figure>

La simulazione richiede circa 1 minuto e 10 secondi. Quando il job risulta completato, apri il gruppo **rain** nel Control Panel e carica il risultato.

<figure><img src="../.gitbook/assets/rimini-vasca-r11-job-sim1-completato.jpg" alt="Job completato nel Control Panel"><figcaption><p>Job completato nel Control Panel</p></figcaption></figure>

## 13.3 Leggi il risultato

Nel pannello **Layers**, nel gruppo **Rainfall**, trovi il layer `WD_RAIN_40mmh_2h_senza_tank` (WD = water depth, profondità dell'acqua). La legenda va da 0 a circa 3 m. Il layer può impiegare un minuto o due a comparire sulla mappa.

<figure><img src="../.gitbook/assets/rimini-vasca-r13-legenda-wd.jpg" alt="Il layer WD con la sua legenda"><figcaption><p>Il layer WD con la sua legenda</p></figcaption></figure>

Per vedere l'inviluppo dei massimi fai clic con il tasto destro sul layer e scegli **Show max**: si aggiunge il layer `.max`, con la profondità massima raggiunta in ogni cella durante l'evento.

<figure><img src="../.gitbook/assets/rimini-vasca-r17-menu-layer.jpg" alt="Menu del layer: Zoom To Layer, Show max, Show mask, Export"><figcaption><p>Menu del layer: Zoom To Layer, Show max, Show mask, Export</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-vasca-r18-show-max-zoom-layer.jpg" alt="La mappa dei massimi sul centro di Rimini"><figcaption><p>La mappa dei massimi sul centro di Rimini</p></figcaption></figure>

{% hint style="info" %}
Lo strumento **Identify** legge il valore al passo temporale attivo. Se il layer non risponde (_no data_), collega prima il layer alla timeline con l'icona ▶ accanto al suo nome.
{% endhint %}

### Dove l'allagamento è più profondo

Scorri la mappa dei massimi e cerca le classi più scure della legenda. In questo caso le profondità maggiori (3,5–3,75 m) si concentrano a Rimini sud, nel quartiere di Marebello e Bellariva, tra la ferrovia e il lungomare, nei pressi di via Regina Elena.

{% hint style="warning" %}
Molte macchie profonde sono canali o specchi d'acqua, non edifici o strade, quindi non vanno bene per collocare una vasca. Scegli un punto in area urbanizzata.
{% endhint %}

## 13.4 Seconda simulazione: aggiungi una vasca

Apri di nuovo **Source Scenarios › RAINFALL** e ripeti i passi 1 e 2 con gli stessi valori. Come nome usa `RAIN_40mmh_2h_con_tank`.

<figure><img src="../.gitbook/assets/rimini-vasca-r19-scenario2-rain.jpg" alt="Stessa pioggia, nome diverso"><figcaption><p>Stessa pioggia, nome diverso</p></figcaption></figure>

Al passo **STORAGE** fai clic su **NEW**: si attiva lo strumento **Draw storage tank**, che crea una vasca a ogni clic sulla mappa. Posiziona la vasca nel quartiere individuato.

<figure><img src="../.gitbook/assets/rimini-vasca-r21-modalita-disegno-tank.jpg" alt="Lo strumento Draw storage tank attivo"><figcaption><p>Lo strumento Draw storage tank attivo</p></figcaption></figure>

Una vasca è un punto con una capacità in m³ (di default 100.000 m³). La puoi spostare trascinandola e, dal menu del tasto destro, cambiarne la capacità o eliminarla.

<figure><img src="../.gitbook/assets/rimini-vasca-r23-menu-tank.jpg" alt="Menu del tasto destro sulla vasca: New, Delete, Clear e capacità in m³"><figcaption><p>Menu del tasto destro sulla vasca: New, Delete, Clear e capacità in m³</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-vasca-r24-tank-spostato.jpg" alt="La storagetank-1 nel quartiere più allagato, in modalità modifica"><figcaption><p>La storagetank-1 nel quartiere più allagato, in modalità modifica</p></figcaption></figure>

{% hint style="warning" %}
Ogni clic sulla mappa in modalità vasca crea una nuova vasca. Se ne crei una di troppo, eliminala dal menu del tasto destro (**Delete**, con conferma) oppure deselezionala nel wizard.
{% endhint %}

Torna al wizard (**Back to Wizard**). Nel passo STORAGE controlla che sia selezionata solo la vasca che ti serve: di default il wizard le seleziona tutte.

<figure><img src="../.gitbook/assets/rimini-vasca-r26-wizard-storage-1tank.jpg" alt="Il passo STORAGE con la vasca del progetto, già selezionata"><figcaption><p>Il passo STORAGE con la vasca del progetto, già selezionata</p></figcaption></figure>

Al passo **MODEL** scegli di nuovo UnTrim, CUSTOM, con gli stessi parametri, e **riattiva l'interpolazione**. Nella nota controlla che compaia la vasca.

<figure><img src="../.gitbook/assets/rimini-vasca-r27-nota-sim2.jpg" alt="Il riepilogo riporta 1 storage tank da 100.000 m³"><figcaption><p>Il riepilogo riporta 1 storage tank da 100.000 m³</p></figcaption></figure>

Fai clic su **RUN**. Anche questa simulazione richiede circa 1 minuto e 10 secondi.

<figure><img src="../.gitbook/assets/rimini-vasca-r28-run-sim2.jpg" alt="La seconda simulazione avviata"><figcaption><p>La seconda simulazione avviata</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-vasca-r29-job-sim2-completato.jpg" alt="Seconda simulazione completata"><figcaption><p>Seconda simulazione completata</p></figcaption></figure>

## 13.5 Confronta i massimi con il Volume Chart

Carica il layer WD della seconda simulazione e scegli **Show max** anche per lui. Ora in Layers sono attivi sia `senza_tank` sia `con_tank`, con i rispettivi `.max`.

<figure><img src="../.gitbook/assets/rimini-vasca-r30-layer-wd-con-tank-menu.jpg" alt="Show max anche per la simulazione con la vasca"><figcaption><p>Show max anche per la simulazione con la vasca</p></figcaption></figure>

Dalla barra superiore apri **Volume/Damage tools** e scegli **Volume**.

<figure><img src="../.gitbook/assets/rimini-vasca-r31-strumento-volume-attivo.jpg" alt="Lo strumento Volume attivo, con la mappa zoomata sulla vasca"><figcaption><p>Lo strumento Volume attivo, con la mappa zoomata sulla vasca</p></figcaption></figure>

Disegna un poligono attorno alla vasca: fai clic sui vertici e chiudi con un doppio clic sull'ultimo. Qui l'area è di circa 0,1 km². Il pannello **Volume Chart** a sinistra mostra, per ogni layer attivo, il volume d'acqua (m³) e la profondità massima (_Height_, m) dentro il poligono.

{% hint style="warning" %}
Il grafico può impiegare anche più di un minuto ad aggiornarsi dopo la chiusura del poligono, e nel frattempo può mostrare valori intermedi. Aspetta che i valori smettano di cambiare prima di leggerli.
{% endhint %}

<figure><img src="../.gitbook/assets/rimini-vasca-r32-poligono-volume-chart.jpg" alt="Poligono di circa 0,1 km² intorno alla vasca"><figcaption><p>Poligono di circa 0,1 km² intorno alla vasca</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-vasca-r34-volume-chart-zoom.png" alt="Il Volume Chart con quattro barre: i due layer @tempo e i due .max"><figcaption><p>Il Volume Chart con quattro barre: i due layer @tempo e i due .max</p></figcaption></figure>

### Risultato

| Layer                         | Volume (m³)           | Profondità massima (m) |
| ----------------------------- | --------------------- | ---------------------- |
| Senza vasca, massimi (`.max`) | 17.779                | 3,76                   |
| Con vasca, massimi (`.max`)   | 3.923                 | 3,15                   |
| **Differenza**                | **−13.856 m³ (−78%)** | **−0,61 m (−16%)**     |

Nell'area intorno alla vasca il volume d'acqua scende di quasi quattro quinti e la profondità massima passa da circa 3,8 m a 3,2 m. Il grafico mostra anche le barre dei singoli istanti (@3600, @7200), ma per confrontare gli scenari conta l'inviluppo `.max`.

La profondità massima cala molto meno del volume: nel poligono restano celle profonde che la vasca, che è un punto, raggiunge solo in parte. Per isolare l'effetto locale, riduci il poligono attorno alla vasca: con un'area di circa 0,03 km² nei nostri test la differenza di profondità massima è risultata più marcata (da 3,76 a 2,52 m).

{% hint style="info" %}
Il poligono è disegnato a mano: cambiandone forma o dimensione i valori cambiano. Il poligono vale per tutti i layer attivi, ma se rifai l'analisi su altre varianti ridisegnalo il più possibile uguale. Il Volume Chart mostra solo i layer accesi: se manca una barra, controlla che il layer corrispondente sia attivo.
{% endhint %}

La vasca predefinita ha 100.000 m³ di capacità, un valore volutamente generoso. Per un dimensionamento realistico riduci la capacità e rifai la simulazione.

## 13.6 Cosa abbiamo imparato

* Il passo **STORAGE** del wizard pluviale aggiunge vasche di accumulo puntuali, con una capacità in m³; il wizard le seleziona tutte di default.
* **Apply interpolation** va riattivato a ogni nuova simulazione per avere risultati confrontabili.
* **Show max** crea l'inviluppo dei massimi, che è il layer giusto per confrontare due scenari.
* Il **Volume Chart** misura volume e profondità massima dentro un poligono per tutti i layer attivi: qui la vasca riduce il volume di circa il 78% nell'area di 0,1 km² intorno a sé.

{% hint style="info" %}
**Per approfondire:**

* prova capacità diverse (per esempio 5.000 e 20.000 m³) e osserva da che valore l'effetto smette di crescere;
* sposta la vasca in un altro quartiere e confronta l'effetto con lo stesso poligono;
* attiva **Apply damage** al passo MODEL e usa il Damage Chart per confrontare il danno economico;
* esporta le mappe dei massimi (tasto destro sul layer › **Export**) per lavorarle in un GIS;
* nel [Modulo 14](modulo-14-pluviale-rimini-infiltrazione.md) la stessa pioggia viene usata per valutare l'effetto di un suolo più permeabile.
{% endhint %}

## Controlla il risultato

* [ ] La prima simulazione `RAIN_40mmh_2h_senza_tank` è completata, con UnTrim CUSTOM e interpolazione attiva.
* [ ] Hai individuato sulla mappa dei massimi un'area urbana molto allagata, escludendo canali e specchi d'acqua.
* [ ] Nel passo STORAGE della seconda simulazione è selezionata una sola vasca, e la nota la riporta.
* [ ] Hai acceso i due `.max` e letto nel Volume Chart volume e profondità massima nello stesso poligono.
* [ ] Sai spiegare perché il volume cala molto più della profondità massima.

**Torna al:** [Percorso del tutorial](percorso-del-tutorial.md)
