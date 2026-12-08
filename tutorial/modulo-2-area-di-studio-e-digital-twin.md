---
description: >-
  Creare il progetto, disegnare un dominio adatto alla modellistica 2D e
  verificare il numero di celle prima di simulare.
---

# Modulo 2 – Area di studio e Digital Twin

**Obiettivo:** al termine di questo modulo avrai un progetto SaferPlaces sul tratto del Crostolo interessato dalla rotta di ottobre 2024, con un dominio di calcolo dimensionato correttamente per una simulazione UNTRIM.

**Durata:** circa 20 minuti · **Video:** [1 – Attivazione della piattaforma (Crostolo)](https://drive.google.com/file/d/1kL58iNjxovEgOFABysFP8bQRK-QBRRcD/view)

## 2.1 Accedi e crea un nuovo progetto

1. Apri [saferplaces.regione-emilia.romagna.it](https://saferplaces.regione-emilia.romagna.it/) ed esegui il login con le tue credenziali.
2. Nella pagina **My Projects** clicca su **Create a project**. Si apre il wizard **CREATE THE DIGITAL TWIN**.

## 2.2 Disegna l'area di studio

Il wizard offre due modalità:

* **Select by area** (predefinita): tieni premuto **Maiusc** e trascina il mouse sulla mappa per disegnare un rettangolo. Durante il disegno compare la dimensione dell'area.
* **Select by basin**: clicchi uno o più bacini idrografici. È utile per analisi a scala di bacino.

In questo tutorial usiamo **Select by area**, la scelta consigliata per simulazioni 2D di dettaglio su aree limitate. Per trovare la zona puoi usare la casella **Search** in alto.

Due regole per disegnare un buon dominio:

1. **Dimensioni gestibili.** Pochi chilometri di lato: per il Crostolo circa **3 × 4 km**. Un dominio più grande allunga i tempi di calcolo senza migliorare il risultato.
2. **A valle del punto di rilascio.** Posiziona il rettangolo prevalentemente a valle della breccia, così non sprechi celle dove l'acqua ragionevolmente non arriverà.

<figure><img src="../.gitbook/assets/crostolo-02-area-di-studio.jpg" alt="Il rettangolo sul Crostolo: durante il disegno compare la dimensione (qui 2,9 × 4,2 km)"><figcaption><p>Il rettangolo sul Crostolo: durante il disegno compare la dimensione (qui 2,9 × 4,2 km)</p></figcaption></figure>

## 2.3 Crea il Digital Twin e salva il progetto

1. Quando l'area è definita, clicca su **Create Digital Twin**. Il download dei layer parte solo dopo il clic.
2. Una barra mostra l'avanzamento (con la **X** puoi annullare). Per un'area piccola servono circa 2 minuti. Al termine compare il messaggio **Digital Twin created successfully**.
3. Nell'istanza regionale questi layer vengono acquisiti in automatico: DTM RER, Edifici RER, argini (EMBANKMENTS\_RER), uso del suolo, tasso di infiltrazione e litologia.
4. Assegna un nome al progetto (per esempio `Tutorial_Crostolo`) e salvalo. Il progetto compare ora in **My Projects**.

<figure><img src="../.gitbook/assets/crostolo-03-download-e-salvataggio.png" alt="Download dei layer completato al 100%: ora assegna il nome e salva"><figcaption><p>Download dei layer completato al 100%: ora assegna il nome e salva</p></figcaption></figure>

{% hint style="info" %}
Usi l'istanza generale di SaferPlaces anziché quella regionale? I passi sono gli stessi, ma DTM ed edifici vanno caricati nei primi due step del wizard. Vedi [Creazione Digital Twin e attivazione del servizio](https://manual.saferplaces.co/gemello-digitale-e-attivazione-nuovo-servizio/creazione-digital-twin-e-attivazione-del-servizio-nellarea-di-interesse).
{% endhint %}

## 2.4 Verifica il numero di celle

Prima di qualsiasi simulazione UNTRIM, controlla che il dominio produca **meno di 20.000 celle idrauliche**, la soglia consigliata dalla piattaforma per tempi di calcolo ragionevoli.

Nel wizard UNTRIM (Modulo 3) la dimensione della cella si imposta con il parametro **nl**: il numero di pixel del DTM per lato di cella. Con un DTM a 2 m, nl = 20 dà celle da 40 m e nl = 25 celle da 50 m.

La stima è semplice:

```
numero di celle ≈ (pixel X × pixel Y) / nl²
```

1. Nella barra laterale destra apri il menu del layer DTM (per esempio `LIDAR_RER4_…`) e scegli **Properties**.
2. Leggi **Dimensions**: per il Crostolo X = 1428 e Y = 1933 pixel, cioè 2.760.324 pixel.
3. Dividi per nl²: con nl = 20 ottieni circa **6.900 celle**, con nl = 25 circa **4.400**.

<figure><img src="../.gitbook/assets/crostolo-04-conteggio-celle.png" alt="Properties del DTM: Dimensions X 1428, Y 1933. Diviso 20 × 20 fa circa 6.900 celle"><figcaption><p>Properties del DTM: Dimensions X 1428, Y 1933. Diviso 20 × 20 fa circa 6.900 celle</p></figcaption></figure>

<figure><img src="../.gitbook/assets/infografica-03-celle-nl.png" alt="Come stimare il numero di celle a partire da nl"><figcaption><p>Come stimare il numero di celle a partire da nl</p></figcaption></figure>

| Caso       | Dominio        | Pixel DTM   | nl | Cella | Celle stimate |
| ---------- | -------------- | ----------- | -- | ----- | ------------- |
| Crostolo   | ≈ 2,9 × 4,2 km | 1428 × 1933 | 25 | 50 m  | ≈ 4.400       |
| Traversara | ≈ 4 × 9 km     | 2341 × 4501 | 25 | 50 m  | ≈ 16.860      |

{% hint style="warning" %}
Se le celle sono troppe, **non proseguire**: cancella il progetto e ridisegna un'area più piccola. Un dominio troppo esteso compromette sia i tempi sia la qualità della simulazione.
{% endhint %}

## Controlla il risultato

* [ ] Il progetto compare in **My Projects** con il nome che hai scelto.
* [ ] Aprendolo vedi DTM, edifici e argini nella barra laterale destra.
* [ ] Il numero di celle stimato con il nl che userai è sotto 20.000.

**Prossimo passo:** [Modulo 3 – Simulare una rotta arginale con UNTRIM](modulo-3-rotta-arginale-untrim.md)
