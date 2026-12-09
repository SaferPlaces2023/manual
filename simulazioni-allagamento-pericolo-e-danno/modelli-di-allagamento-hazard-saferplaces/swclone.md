---
description: >-
  Modello idrodinamico 2D più veloce e performante, per simulazioni ad alta
  risoluzione
---

# 🌊 SWClone

{% hint style="info" %}
**Il modello SWClone è un modello più veloce e performante, che permette di eseguire simulazioni di allagamento ad alta risoluzione.**
{% endhint %}

Il modello SWClone è un modello più veloce e performante, che permette di eseguire simulazioni ad alta risoluzione. Si tratta di un modello idrodinamico alle acque basse (_shallow-water_) a elevate prestazioni di calcolo (_hpc_, High Performance Computing), che lavora su una griglia a maglia fine. Come il modello [untrim.md](untrim.md "mention"), considera la dinamica di propagazione dell'allagamento nel tempo.

Il modello è indicato nella piattaforma con il badge **NEW** (Nuovo) ed è descritto come modello sperimentale (_Experimental_).

SWClone è disponibile nel passo **MODEL** (Modello) del Wizard delle simulazioni pluviale, fluviale e costiera, alla voce "Select the hydraulic model" (Selezionare il modello idraulico), insieme agli altri modelli di allagamento (Hazard).

<figure><img src="../../.gitbook/assets/07_Pluviale_5-MODEL_SWClone_selezione (1).png" alt=""><figcaption><p> <em>selezione del modello SWClone nel passo MODEL (Modello) del Wizard.</em></p></figcaption></figure>

## Impostazioni del modello

Selezionando SWClone compare il riquadro **Settings** (Impostazioni), con i preset **SLOW** (Lento), **MEDIUM** (Medio), **FAST** (Veloce) e **CUSTOM** (Personalizzato). Il riquadro **Summary** (Riepilogo) riporta i parametri del preset scelto; con il preset MEDIUM, nelle simulazioni pluviale e fluviale, i valori iniziali sono i seguenti:

* **Tmax - Max time of simulation** (Durata massima della simulazione): 2 h; può essere modificata con i pulsanti − e + del riepilogo;
* **Manning - Manning coefficient** (Coefficiente di Manning, "smaller is faster": un valore più piccolo rende il calcolo più veloce): 0.06;
* **nl - Pixels for each element side** (Pixel per ogni lato dell'elemento; la cella di calcolo è formata da nl x nl pixel): 5 pixel;
* **Delta T - Time simulation step** (Passo di simulazione): 6 s;
* **Ti - Time shoot interval** (Intervallo di tempo per gli output): 300 s, pari a 24 salvataggi (_shoots_) nelle 2 ore;
* **Damage model** (Modello di danno): attivabile con l'interruttore **Apply damage** (Applica danno).

Nella simulazione costiera, con il preset MEDIUM, Tmax è pari a 10 h e Ti a 1500 s (24 salvataggi nelle 10 ore); gli altri parametri hanno gli stessi valori.

<figure><img src="../../.gitbook/assets/08_Pluviale_5-MODEL_SWClone_impostazioni (1).png" alt=""><figcaption><p><em>impostazioni del modello SWClone (preset MEDIUM) e riepilogo dei parametri.</em></p></figcaption></figure>



<details>

<summary>Riferimenti</summary>

I riferimenti bibliografici del modello SWClone saranno aggiunti non appena disponibili. Un elenco aggiornato delle pubblicazioni relative alla validazione e all'applicazione dei modelli di SaferPlaces è disponibile al seguente [link](https://saferplaces.co/scientifically-proven-hazard-and-damage-modelling/).

</details>
