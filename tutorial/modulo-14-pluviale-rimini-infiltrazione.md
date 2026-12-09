---
description: >-
  Simulare con UNTRIM una pioggia intensa su Rimini con l'infiltrazione
  GreenAmpt, rendere più permeabile un'area su una copia del layer di
  infiltrazione e misurare la differenza con il Volume Chart.
---

# Modulo 14 – Infiltrazione a Rimini: modificare il layer e valutarne l'effetto

**Obiettivo:** simulare una pioggia intensa su Rimini tenendo conto dell'infiltrazione nel suolo, creare una copia del layer di infiltrazione, aumentare la permeabilità di un'area urbana e confrontare i due risultati con il **Volume Chart**.

**Durata:** circa 45 minuti (ogni simulazione gira in circa un minuto e mezzo).

**Caso di studio:** la stessa pioggia del [Modulo 13](modulo-13-pluviale-rimini-vasca.md), questa volta con il modello di infiltrazione GreenAmpt e senza vasche. Si confrontano due simulazioni identiche che differiscono solo per il layer di infiltrazione.

|                  | Valore                                                                                                               |
| ---------------- | -------------------------------------------------------------------------------------------------------------------- |
| Progetto         | `Rimini-2` (DTM `LIDAR_RER`), Digital Twin già pronto                                                                |
| Evento           | pioggia uniforme di 40 mm/h per 2 ore, 80 mm in totale                                                               |
| Infiltrazione    | GreenAmpt: layer `inf_rate` (originale) e `inf_rate_copy` (42 celle portate a 0,8)                                   |
| Modello          | UNTRIM, preset CUSTOM: Tmax 2 h, Manning 0,06, nl 50 (celle da 100 m), Δt 30 s, Ti 3600 s, interpolazione IDW attiva |
| Vasche           | nessuna                                                                                                              |
| Job              | `RAIN_40mmh_2h_infiltr_orig` e `RAIN_40mmh_2h_infiltr_mod`                                                           |
| Tempo di calcolo | circa 1 minuto e mezzo per simulazione                                                                               |

Il modulo riparte da un progetto già creato e con il Digital Twin pronto. Se vuoi ripassare i passi del wizard, trovi i dettagli in [Simulazione Allagamento Pluviale](../simulazioni-allagamento-pericolo-e-danno/definizione-scenario-source-scenarios/simulazione-allagamento-pluviale.md) e nel [Modulo 13](modulo-13-pluviale-rimini-vasca.md).

## 14.1 Prima simulazione: infiltrazione con il layer originale

Apri **Source Scenarios › RAINFALL**.

**Passo 1 – RAIN.** Pioggia uniforme, 40 mm/h per 2 ore (totale 80 mm). Dai un nome breve e riconoscibile, al massimo 32 caratteri: qui `RAIN_40mmh_2h_infiltr_orig`.

<figure><img src="../.gitbook/assets/rimini-inf-i01-rain-orig.jpg" alt="Pioggia di 40 mm/h per 2 ore e nome della simulazione"><figcaption><p>Pioggia di 40 mm/h per 2 ore e nome della simulazione</p></figcaption></figure>

**Passo 2 – INFILTRATION.** Attiva **Enable GreenAmpt Infiltration Model**. Compare il menu **Select Infiltration Rate Layer**: lascia il layer predefinito, `inf_rate`.

<figure><img src="../.gitbook/assets/rimini-inf-i02-greenampt-inf-rate.jpg" alt="Il modello GreenAmpt usa il layer inf_rate"><figcaption><p>Il modello GreenAmpt usa il layer inf_rate</p></figcaption></figure>

{% hint style="info" %}
Se disattivi GreenAmpt, la piattaforma avvisa che l'informazione sulla durata della pioggia viene ignorata. Con l'infiltrazione attiva la durata conta.
{% endhint %}

**Passi 3 e 4 – MODIFICATIONS e STORAGE.** Sono facoltativi: vai avanti con **NEXT** senza aggiungere nulla. Se nel passo STORAGE compare una vasca già selezionata (per esempio quella del Modulo 13), deselezionala: vedi il paragrafo 14.5.

**Passo 5 – MODEL.** Seleziona **UnTrim**, preset **CUSTOM**, e imposta gli stessi valori del Modulo 13:

| Parametro           | Valore                    |
| ------------------- | ------------------------- |
| Tmax                | 2 h                       |
| Manning             | 0,06                      |
| nl                  | 50 pixel (celle da 100 m) |
| Delta T             | 30 s                      |
| Ti                  | 3600 s                    |
| Apply interpolation | **ON**                    |

<figure><img src="../.gitbook/assets/rimini-inf-i03-modello-untrim.jpg" alt="Modello UnTrim, preset CUSTOM"><figcaption><p>Modello UnTrim, preset CUSTOM</p></figcaption></figure>

{% hint style="warning" %}
L'interruttore **Apply interpolation** torna su OFF ogni volta che riapri il wizard. Controllalo sempre prima di lanciare.
{% endhint %}

**Passo 6 – NOTE.** La nota viene generata in automatico e riassume lo scenario: controlla che citi l'infiltrazione con `inf_rate.geojson` e l'interpolazione IDW, poi fai clic su **RUN**.

<figure><img src="../.gitbook/assets/rimini-inf-i04-nota-sim-orig.jpg" alt="La nota riassume pioggia, infiltrazione, modello e parametri"><figcaption><p>La nota riassume pioggia, infiltrazione, modello e parametri</p></figcaption></figure>

Quando il job finisce (circa 1 minuto e mezzo) compare il messaggio di completamento.

<figure><img src="../.gitbook/assets/rimini-inf-i05-sim-orig-completata.jpg" alt="Simulazione RAIN_40mmh_2h_infiltr_orig completata"><figcaption><p>Simulazione RAIN_40mmh_2h_infiltr_orig completata</p></figcaption></figure>

## 14.2 Guarda il layer di infiltrazione

Il layer `inf_rate` si trova in **Digital Twin › Lithology and Landuse**. È un vettoriale a poligoni: una griglia di celle di circa 50 m, ognuna con un valore di permeabilità (campo `PERM`) tra 0 e 1. Le celle urbane impermeabili sono a 0, quelle di parchi e aree verdi hanno valori più alti.

Fai clic destro sul layer per aprire il menu, poi **Properties** per vedere sorgente, tipo ed estensione.

<figure><img src="../.gitbook/assets/rimini-inf-i06-menu-layer-inf-rate.jpg" alt="Menu contestuale del layer inf_rate"><figcaption><p>Menu contestuale del layer inf_rate</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-inf-i07-proprieta-layer.jpg" alt="Proprietà: file data/inf_rate.geojson, geometria Polygon, sistema EPSG:7791"><figcaption><p>Proprietà: file data/inf_rate.geojson, geometria Polygon, sistema EPSG:7791</p></figcaption></figure>

Per vederlo sulla mappa seleziona lo strumento **Infiltration Rate** nella barra degli strumenti. Si apre la finestra **Infiltration Layers**, con l'elenco dei layer disponibili e le icone per duplicare o eliminare ciascuno.

<figure><img src="../.gitbook/assets/rimini-inf-i08-inf-rate-su-mappa.jpg" alt="La finestra Infiltration Layers e il layer inf_rate sulla mappa: più il verde è scuro, più il suolo è permeabile"><figcaption><p>La finestra Infiltration Layers e il layer inf_rate sulla mappa: più il verde è scuro, più il suolo è permeabile</p></figcaption></figure>

## 14.3 Crea una copia del layer

Non modificare il layer originale: lavora su una copia. Nella finestra **Infiltration Layers** fai clic sull'icona **Duplicate layer** accanto a `inf_rate`.

<figure><img src="../.gitbook/assets/rimini-inf-i09-duplicate-layer.jpg" alt="Il pulsante Duplicate layer"><figcaption><p>Il pulsante Duplicate layer</p></figcaption></figure>

Dopo qualche secondo compare il messaggio di conferma e il nuovo layer `inf_rate_copy` entra nell'elenco.

<figure><img src="../.gitbook/assets/rimini-inf-i10-layer-duplicato.jpg" alt="inf_rate_copy creato"><figcaption><p>inf_rate_copy creato</p></figcaption></figure>

Chiudi la finestra, spegni `inf_rate` e lascia acceso solo `inf_rate_copy`, così sai su quale layer stai lavorando.

<figure><img src="../.gitbook/assets/rimini-inf-i11-copia-visibile.jpg" alt="Sulla mappa è visibile solo la copia"><figcaption><p>Sulla mappa è visibile solo la copia</p></figcaption></figure>

## 14.4 Rendi più permeabile un'area

Con lo strumento **Infiltration Rate** ancora attivo, fai clic su una cella: diventa arancione, cioè selezionata. Per selezionarne altre tieni premuto **Shift** e fai clic. Il suggerimento in basso indica anche **Shift + trascinamento** per selezionare un'area, ma nei nostri test è stato più affidabile selezionare le celle una a una.

<figure><img src="../.gitbook/assets/rimini-inf-i12-cella-selezionata.jpg" alt="Una cella selezionata"><figcaption><p>Una cella selezionata</p></figcaption></figure>

Qui abbiamo scelto un blocco di celle in un quartiere urbano della zona nord-ovest, oggi quasi del tutto impermeabile.

<figure><img src="../.gitbook/assets/rimini-inf-i13-selezione-multipla.jpg" alt="Aggiungere celle con Shift + clic"><figcaption><p>Aggiungere celle con Shift + clic</p></figcaption></figure>

Con le celle selezionate fai clic destro **su una cella già selezionata**: il menu mostra quante celle hai selezionato (qui 42) e il campo **The infiltration rate \[0-1]**. Scrivi il nuovo valore, per esempio `0.8`, e conferma con Invio. Il menu offre anche **Refine** per suddividere le celle.

<figure><img src="../.gitbook/assets/rimini-inf-i14-menu-42-celle.jpg" alt="Il menu con 42 celle selezionate: infiltrazione da 0 a 0,8"><figcaption><p>Il menu con 42 celle selezionate: infiltrazione da 0 a 0,8</p></figcaption></figure>

{% hint style="warning" %}
Se fai clic destro su una cella che non fa parte della selezione, il menu si apre solo per quella cella e il valore non viene applicato alle altre.
{% endhint %}

Le celle cambiano aspetto: quelle selezionate hanno ora il nuovo valore, tutte le altre restano come nell'originale.

<figure><img src="../.gitbook/assets/rimini-inf-i15-celle-modificate.jpg" alt="Il blocco di celle modificato"><figcaption><p>Il blocco di celle modificato</p></figcaption></figure>

## 14.5 Seconda simulazione con il layer modificato

Riapri **Source Scenarios › RAINFALL** e ripeti gli stessi passi, con un nome nuovo: `RAIN_40mmh_2h_infiltr_mod`.

<figure><img src="../.gitbook/assets/rimini-inf-i16-rain-mod.jpg" alt="Stessa pioggia, nuovo nome"><figcaption><p>Stessa pioggia, nuovo nome</p></figcaption></figure>

Nel passo **INFILTRATION** attiva GreenAmpt e apri il menu **Select Infiltration Rate Layer**: ora c'è anche `inf_rate_copy`. Selezionalo.

<figure><img src="../.gitbook/assets/rimini-inf-i17-greenampt-on.jpg" alt="GreenAmpt attivo, con il layer predefinito"><figcaption><p>GreenAmpt attivo, con il layer predefinito</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-inf-i18-scelta-layer-copy.jpg" alt="Il menu elenca inf_rate e inf_rate_copy"><figcaption><p>Il menu elenca inf_rate e inf_rate_copy</p></figcaption></figure>

Nel passo **STORAGE** non vogliamo vasche, per confrontare solo l'effetto dell'infiltrazione. Se vedi _No tank found_ va bene. Se invece la vasca creata nel Modulo 13 compare già selezionata (a volte l'elenco si carica con qualche secondo di ritardo), fai clic su **DESELECT ALL**.

<figure><img src="../.gitbook/assets/rimini-inf-i19-storage-no-tank.jpg" alt="Il passo STORAGE mentre l&#x27;elenco si carica: No tank found"><figcaption><p>Il passo STORAGE mentre l'elenco si carica: No tank found</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-inf-i20-tank-preselezionato.jpg" alt="Attenzione: se la vasca è selezionata, la simulazione la include"><figcaption><p>Attenzione: se la vasca è selezionata, la simulazione la include</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-inf-i21-tank-deselezionato.jpg" alt="Dopo DESELECT ALL la vasca non è più attiva"><figcaption><p>Dopo DESELECT ALL la vasca non è più attiva</p></figcaption></figure>

Nel passo **MODEL** ricontrolla i parametri e riattiva l'interpolazione.

<figure><img src="../.gitbook/assets/rimini-inf-i22-riepilogo-modello.jpg" alt="Tmax 2 h, Manning 0,06, nl 50, Δt 30 s, Ti 3600 s, interpolazione IDW attiva"><figcaption><p>Tmax 2 h, Manning 0,06, nl 50, Δt 30 s, Ti 3600 s, interpolazione IDW attiva</p></figcaption></figure>

Nel passo **NOTE** verifica che la nota indichi `inf_rate_copy.geojson` come layer di infiltrazione e non citi nessuna vasca. Poi fai clic su **RUN**.

<figure><img src="../.gitbook/assets/rimini-inf-i23-nota-sim-mod.jpg" alt="La nota cita inf_rate_copy.geojson"><figcaption><p>La nota cita inf_rate_copy.geojson</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-inf-i24-sim-mod-avviata.jpg" alt="Il messaggio di avvio della simulazione"><figcaption><p>Il messaggio di avvio della simulazione</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-inf-i25-sim-mod-completata.jpg" alt="Anche questa simulazione gira in circa 1 minuto e mezzo"><figcaption><p>Anche questa simulazione gira in circa 1 minuto e mezzo</p></figcaption></figure>

## 14.6 Confronta i risultati con il Volume Chart

Nel pannello **Layers**, sotto **Rainfall**, trovi i gruppi delle due simulazioni. Fai clic destro sul layer `WD_…` di ognuna e scegli **Show max**.

<figure><img src="../.gitbook/assets/rimini-inf-i26-max-mod.jpg" alt="I massimi della simulazione con il layer modificato"><figcaption><p>I massimi della simulazione con il layer modificato</p></figcaption></figure>

<figure><img src="../.gitbook/assets/rimini-inf-i27-max-orig-e-mod.jpg" alt="Con entrambi i massimi attivi, il Volume Chart li confronta"><figcaption><p>Con entrambi i massimi attivi, il Volume Chart li confronta</p></figcaption></figure>

Per ritrovare l'area modificata riaccendi per un momento `inf_rate_copy`: le celle a 0,8 si distinguono bene.

<figure><img src="../.gitbook/assets/rimini-inf-i28-area-modificata.jpg" alt="Le celle modificate sono il blocco verde in alto a sinistra"><figcaption><p>Le celle modificate sono il blocco verde in alto a sinistra</p></figcaption></figure>

Seleziona lo strumento **Volume** (barra degli strumenti, gruppo Volume/Damage) e disegna un poligono attorno al blocco: un clic per ogni vertice, doppio clic sull'ultimo. Il poligono qui misura circa 0,1 km².

<figure><img src="../.gitbook/assets/rimini-inf-i29-poligono-volume.jpg" alt="Poligono di circa 0,1 km² intorno alle celle modificate"><figcaption><p>Poligono di circa 0,1 km² intorno alle celle modificate</p></figcaption></figure>

Apri il pannello **Volume Chart** nella barra di sinistra. Il grafico si aggiorna lentamente, una barra alla volta: aspetta qualche decina di secondi prima di leggere i valori.

<figure><img src="../.gitbook/assets/rimini-inf-i30-volume-chart.jpg" alt="Volume e altezza massimi nel poligono, per le due simulazioni"><figcaption><p>Volume e altezza massimi nel poligono, per le due simulazioni</p></figcaption></figure>

|                             | Layer originale | Layer modificato |
| --------------------------- | --------------- | ---------------- |
| Volume massimo nel poligono | 12.070 m³       | 11.240 m³        |
| Altezza massima             | 2,48 m          | 2,46 m           |

Rendere più permeabile il blocco riduce il volume d'acqua di circa **830 m³**, cioè il **6,9%**. L'altezza massima cambia pochissimo: è il valore di un singolo punto (una depressione), mentre il volume descrive l'intera area ed è l'indicatore più utile per questo confronto.

{% hint style="info" %}
Il risultato dipende da quanto è estesa l'area modificata e dal valore scelto. Prova con altre aree e altri valori (per esempio 0,3 e 0,8) per vedere come cambia l'effetto. I volumi di questo modulo non sono confrontabili con quelli del Modulo 13, che ha l'infiltrazione spenta e una vasca.
{% endhint %}

## 14.7 Cosa abbiamo imparato

* Il modello **GreenAmpt** si attiva nel passo INFILTRATION, dove si sceglie anche il layer di infiltrazione.
* Lo strumento **Infiltration Rate** permette di duplicare un layer e modificarne le celle senza toccare l'originale.
* Due simulazioni identiche che cambiano solo il layer di infiltrazione isolano l'effetto della permeabilità.
* Nel **Volume Chart** il volume è l'indicatore più utile: qui 42 celle portate a 0,8 riducono il volume di circa il 7% nell'area intorno.

{% hint style="info" %}
**Per approfondire:**

* combina l'area più permeabile con una vasca come nel [Modulo 13](modulo-13-pluviale-rimini-vasca.md) e confronta i tre scenari;
* modifica un'area più grande, per esempio un intero quartiere, e verifica se l'effetto cresce in proporzione;
* usa **Refine** per suddividere le celle e modificare solo parcheggi o piazze.
{% endhint %}

## Controlla il risultato

* [ ] La prima simulazione usa GreenAmpt con `inf_rate` e la nota lo riporta.
* [ ] Il layer `inf_rate_copy` esiste e ha un blocco di celle portate a 0,8; l'originale non è cambiato.
* [ ] La seconda simulazione usa `inf_rate_copy`, senza vasche e con l'interpolazione attiva.
* [ ] Hai letto nel Volume Chart volume e altezza massima dei due `.max` nello stesso poligono.
* [ ] Sai spiegare perché il volume è un indicatore più utile dell'altezza massima in questo confronto.

**Torna al:** [Percorso del tutorial](percorso-del-tutorial.md)
