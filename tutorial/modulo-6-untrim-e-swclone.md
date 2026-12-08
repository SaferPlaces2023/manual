---
description: >-
  Usare swclone, il solutore 2D con subgrid compatibile con UNTRIM, per simulare
  la rotta della Traversara con celle da 10 m, dalla riga di comando,
  dall'interfaccia locale o dall'API.
---

# Modulo 6 – Simulazioni avanzate: UNTRIM e swclone

**Obiettivo:** capire cos'è swclone e quando usarlo al posto di UNTRIM, poi rifare la rotta della Traversara (Modulo 5) con celle da 10 m, cioè con molte più celle di quante ne permetta il wizard.

**Durata:** circa 60 minuti · **Per chi:** utenti che hanno completato i Moduli 2–5. Per la sezione 6.6 servono le credenziali dell'API (utente e token).

## 6.1 Cos'è swclone

**swclone** è un solutore 2D per acque basse, semi-implicito, con **subgrid** e **clonazione della griglia** secondo Casulli (2019). È la stessa famiglia di metodi di UNTRIM, il modello che il wizard usa nel Modulo 3.

Tre idee bastano per usarlo:

* **Celle e pixel.** Il calcolo avviene su celle di `nl × nl` pixel del DTM, ma ogni cella conosce la forma del terreno al suo interno. Per questo i risultati tornano alla risoluzione del DTM, anche con celle grandi.
* **Stessi risultati di UNTRIM.** Sugli stessi ingressi (pioggia su Ravenna, pioggia e mareggiata su Lido Adriano, rotta della Traversara) il tirante massimo differisce in media di circa **2 mm** e le aree allagate oltre 10 cm coincidono al **97–99 %**.
* **Più veloce sulle griglie grandi.** Il core compilato usa tutti i core della macchina: la rotta della Traversara con celle da 10 m si calcola in meno di 5 minuti su 4 core.

<figure><img src="../.gitbook/assets/infografica-06-untrim-vs-swclone.png" alt="Confronto tra UNTRIM e swclone"><figcaption><p>UNTRIM nel wizard e swclone a confronto</p></figcaption></figure>

|           | UNTRIM nel wizard                                      | swclone                                                                              |
| --------- | ------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| Celle     | Meno di 20.000, quindi 40–50 m su domini di qualche km | Centinaia di migliaia: celle da 10 m sullo stesso dominio                            |
| Argini    | Solo quelli che la griglia "vede" nel DTM              | Come breakline: dividono le celle che attraversano                                   |
| Rotta     | Volume e durata in un punto                            | Volume in un punto, portata lungo una linea, oppure breccia con il livello del fiume |
| Uscite    | Mappe a intervalli e mappa dei massimi                 | Le stesse, più un riepilogo con il bilancio di volume                                |
| Dove gira | Piattaforma SaferPlaces                                | Riga di comando, interfaccia locale, API della piattaforma                           |

## 6.2 Quattro modi di usarlo

| Modo                                   | Per chi                                           | Comando                                                                      |
| -------------------------------------- | ------------------------------------------------- | ---------------------------------------------------------------------------- |
| Riga di comando compatibile con UNTRIM | Chi conosce già i parametri di UNTRIM             | `swclone untrim`                                                             |
| Interfaccia locale nel browser         | Chi preferisce un modulo e una mappa              | `swclone gui`, oppure l'applicazione installabile per Linux, Windows e macOS |
| Riga di comando completa               | Corse con tutte le opzioni, script, molti scenari | `swclone run`                                                                |
| API della piattaforma                  | Corse su server, integrazione in altri servizi    | processo `swclone-process` su api.saferplaces.co                             |

Le quattro vie fanno la stessa corsa. In questo modulo usiamo `swclone untrim`, perché ha **gli stessi nomi di parametri** del wizard e del processo UNTRIM, e poi mostriamo l'interfaccia e l'API.

<figure><img src="../.gitbook/assets/swclone-interfaccia-locale.png" alt="L&#x27;interfaccia locale di swclone"><figcaption><p>L'interfaccia locale (swclone gui): a sinistra le corse e il riepilogo (acqua entrata, uscita dai bordi, errore di massa), al centro la mappa sul DTM ombreggiato, sotto i grafici dei volumi</p></figcaption></figure>

### Dal wizard ai parametri di swclone

| Wizard (Modulo 3)          | swclone e API | Unità                           |
| -------------------------- | ------------- | ------------------------------- |
| Tmax                       | `tmax`        | secondi (8 h = 28800)           |
| Durata del rilascio        | `d`           | secondi (6 h = 21600)           |
| Delta T                    | `delt`        | secondi                         |
| Ti                         | `ti`          | secondi                         |
| nl                         | `nl`          | pixel del DTM per lato di cella |
| Manning Coefficient        | `man`         | —                               |
| Punto di rilascio e volume | `river_event` | punto con il campo `v` in m³    |

## 6.3 Scegliere cella e passo

| Scelta | Come sceglierla                                                                                                                                                                                          |
| ------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `nl`   | Con un DTM a 2 m, `nl` = 5 dà celle da 10 m: è il valore di riferimento per swclone. Celle più piccole costano di più e tengono meglio le piccole depressioni                                            |
| `delt` | Su terreno piatto 10 s vanno bene con celle da 10 m. Dove l'acqua arriva di colpo, come vicino a una rotta, tieni il passo tra 0,3 e 0,5 volte il lato della cella in metri: **3–5 s** per celle da 10 m |
| Bordi  | Con `swclone untrim` i bordi del DTM sono aperti a sbocco libero                                                                                                                                         |
| `man`  | Un valore per tutto il dominio, oppure un raster di uso del suolo con `--landuse`                                                                                                                        |

{% hint style="warning" %}
**Scenari da confrontare vanno calcolati con lo stesso `delt` e lo stesso `nl`:** i tiranti dipendono un poco da entrambi. E non affidarti ai default della riga di comando di pyuntrim (`--delt 600`, `--nl 100`): per swclone sono troppo larghi, quindi dai sempre `--delt` e `--nl`.
{% endhint %}

## 6.4 Esercizio guidato: la Traversara con celle da 10 m

Rifacciamo la rotta della Traversara del Modulo 5 con **4.000.000 m³ rilasciati in 6 ore** e 8 ore simulate.

**Gli ingressi:**

* il DTM a 2 m della zona (2198 × 2727 pixel, 2229 ettari), esportato dal progetto del Modulo 5 con tasto destro sul layer del DTM › Export;
* il punto di rotta, un GeoJSON con un punto e il campo `v`:

```json
{
  "type": "FeatureCollection",
  "features": [{
    "type": "Feature",
    "geometry": {"type": "Point", "coordinates": [12.02724165, 44.41196459]},
    "properties": {"name": "rotta", "v": 4000000}
  }]
}
```

Le coordinate del punto possono essere in longitudine e latitudine: swclone le riporta nel sistema del DTM. Il volume `v` entra a **portata costante** per `d` secondi, qui 185 m³/s per 6 ore.

**Il comando:**

```bash
swclone untrim \
  --dem LIDAR_RER.tif \
  --river-event rotta.geojson \
  --d 21600 --tmax 28800 --ti 1800 \
  --delt 10 --nl 5 --man 0.03 --i none \
  --out risultati/traversara.tif --max risultati/traversara.max.tif
```

**Cosa produce:** `traversara.tif` (tirante finale), `traversara.max.tif` (tirante massimo), una mappa ogni 30 minuti e `traversara_summary.json` con il bilancio di volume.

**Cosa aspettarsi.** Questi sono i numeri della corsa di riferimento con gli stessi parametri:

| Voce                     | Valore                |
| ------------------------ | --------------------- |
| Volume entrato           | 4,00 milioni di m³    |
| Uscito dai bordi del DTM | 2,40 milioni di m³    |
| Rimasto a fine corsa     | 1,60 milioni di m³    |
| Area con più di 10 cm    | 674 ha                |
| Area con più di 50 cm    | 225 ha                |
| Tempo di calcolo         | circa 280 s su 4 core |

Più della metà dell'acqua esce dai bordi del DTM. Il risultato dipende quindi anche da dove finisce l'area di studio: è la stessa raccomandazione del Modulo 2, ma con un dominio più grande.

<figure><img src="../.gitbook/assets/swclone-traversara-confronto-pyuntrim.png" alt="Traversara: tirante massimo con pyuntrim e con swclone"><figcaption><p>Traversara, rotta da 4 milioni di m³ in 6 ore: tirante massimo con UNTRIM (pyuntrim) e con swclone, e la loro differenza. Celle da 10 m, passo 10 s, Manning 0,03</p></figcaption></figure>

{% hint style="warning" %}
Come nel Modulo 3, **non leggere il tirante massimo vicino al punto di rotta**. Al primo passo tutta la portata entra in una cella da 10 × 10 m, e lì il massimo arriva a valori non fisici, circa 19 m. Volume e propagazione non ne risentono. Escludi un intorno di un centinaio di metri, oppure guarda il tirante finale e le istantanee.
{% endhint %}

## 6.5 Gli argini come breakline

Nel Modulo 3 abbiamo visto che una cella ha un solo livello: un argine più stretto della cella non ferma l'acqua. Con celle da 10 m il problema si riduce, ma per gli argini stretti non sparisce. La soluzione è la **breakline**, una linea che divide le celle che attraversa e fissa la quota della cresta oltre la quale l'acqua passa.

Con `swclone untrim` gli argini si danno con `--argina`, per esempio il layer **EMBANKMENTS\_RER** del Digital Twin:

```bash
swclone untrim --dem LIDAR_RER.tif --river-event rotta.geojson \
  --argina EMBANKMENTS_RER.shp \
  --d 21600 --tmax 28800 --ti 1800 --delt 10 --nl 5 --man 0.03 --i none \
  --out risultati/traversara_argini.tif --max risultati/traversara_argini.max.tif
```

**Come viene letta la cresta.** Una linea **senza** il campo `height` divide soltanto le celle, con la cresta al terreno del DTM lungo la linea. Va bene quando la linea corre sulla cresta che il DTM a 2 m già contiene, come per gli argini rilevati dal LiDAR. Se conosci la quota di sommità, scrivila nel campo `height`.

{% hint style="warning" %}
Con `swclone run` e l'interfaccia, che usano `--breaklines`, l'errore più frequente è questo: **una linea con `height` = 3 e senza campo `mode` è letta come quota 3 m**, non come muro alto 3 m. Per un'altezza sopra il terreno serve `mode` = `add`. Le linee vanno sempre date nel sistema di coordinate del DTM.
{% endhint %}

Senza un vettore degli argini, `swclone run` e l'interfaccia possono trovare da soli le creste del DTM (`--auto-breaklines`).

## 6.6 La stessa corsa dall'API della piattaforma

Sull'API SaferPlaces il processo si chiama `swclone-process` e accetta **gli stessi nomi di ingressi del processo UNTRIM**. I file vanno caricati su S3.

```
POST https://api.saferplaces.co/processes/swclone-process/execution
Content-Type: application/json
Prefer: respond-async
```

```json
{
  "inputs": {
    "dem":         "s3://<bucket>/traversara/LIDAR_RER.tif",
    "river_event": "s3://<bucket>/traversara/rotta.geojson",
    "argina":      "s3://<bucket>/traversara/EMBANKMENTS_RER.shp",
    "water":       "s3://<bucket>/traversara/out/traversara.tif",
    "d": 21600, "tmax": 28800, "ti": 1800,
    "delt": 10, "nl": 5, "man": 0.03,
    "user": "<utente>", "token": "<token>"
  }
}
```

* Con `Prefer: respond-async` ricevi subito l'id del job. Ne segui lo stato con `GET /jobs/<id>` e, a calcolo finito, leggi i risultati con `GET /jobs/<id>/results`.
* `water_depth_files` elenca le mappe prodotte. `summary` riporta bilancio di volume, errore di massa e tempo di calcolo: controlla che il volume entrato sia 4.000.000 m³.
* Altri ingressi utili sono `building` (edifici tolti dal dominio), `landuse` (Manning dall'uso del suolo), `interp` (`none`, `idw`, `delaunay`) e `timeout` (di default 4 ore).

{% hint style="info" %}
I default dell'API sono diversi da quelli del wizard: Manning **0,02**, `delt` **3 s**, `nl` **5**, `tmax` **3600 s**. Specifica sempre i valori che vuoi.
{% endhint %}

## 6.7 Per andare oltre: la breccia con il livello del fiume

Finora la rotta è stata un **volume** immesso in un punto. Se invece si conosce il **livello del fiume**, swclone può aprire la breccia nel DTM lungo una linea, con larghezza e quota della soglia, e tenere il fiume al livello dato. La portata la calcola il modello. Nell'interfaccia è la sezione "Breccia in un argine".

<figure><img src="../.gitbook/assets/swclone-breccia-istantanee.png" alt="Breccia con il livello del fiume a Traversara: allagamento a istanti successivi"><figcaption><p>Esempio dal manuale di swclone sul DTM di Traversara: breccia di 30 m con la soglia a 10,5 m e fiume a 13 m. Livello, larghezza e soglia sono scelti per l'esempio, non sono dati dell'evento</p></figcaption></figure>

In questo esempio escono circa 263 m³/s. Quale via usare:

| Cosa si conosce                                     | Cosa usare                                                   |
| --------------------------------------------------- | ------------------------------------------------------------ |
| Il volume uscito dalla breccia, come nei Moduli 3–5 | Punto con volume (`river_event`)                             |
| La portata che esce dalla breccia                   | Portata lungo una linea (`--source-line` di `swclone run`)   |
| Il livello del fiume                                | Breccia con il livello imposto (`--breach` di `swclone run`) |

Il dettaglio è nel manuale di swclone, sezioni 4.4 e 4.18.

## 6.8 Esercizio

1. Lancia la corsa della sezione 6.4 con `--nl 25` (celle da 50 m, come nel Modulo 5) e poi con `--nl 5`. Confronta le aree allagate e i tempi di calcolo.
2. Rilancia con `--nl 5` e `--argina`. L'allagamento oltre l'argine, visto nel Modulo 3 con celle grandi, sparisce?
3. Confronta il volume uscito dai bordi nei riepiloghi delle corse: quanto pesa l'estensione del DTM sul risultato?

**Torna all'indice:** [Percorso del tutorial](percorso-del-tutorial.md)
