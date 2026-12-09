# 🏚️ Modello di Danno Economico - Safer\_DAMAGE

#### Parametri di Input del Modello Safer\_DAMAGE

Il modello Safer\_DAMAGE calcola il danno economico per ciascun edificio utilizzando i seguenti parametri:

* Superficie dell'area dell'edificio (footprint) - calcolata dalla geometria dello shapefile
* Valore economico al mq in EUR/USD dell'edificio
* Valore della Water Depth (altezza d'acqua) media per i pixel non nulli all'interno di un buffer di 2 m
* Curva di Danno o Vulnerabilità (Damage Function) definita dall'utente mediante lo strumento Mitigations - Curve di Danno e Valore Edifici della [barra-superiore.md](../saferplaces-interfaccia-gui-web/barra-superiore.md "mention")

<figure><img src="../.gitbook/assets/damage_functions.png" alt=""><figcaption></figcaption></figure>

L'utente ha la possibilità di scegliere tra le curve di danno riportate nella pubblicazione Global flood depth-damage functions: Methodology and the database with guidelines - [JRC](https://publications.jrc.ec.europa.eu/repository/handle/JRC105688)

L'utente ha comunque la possibilità di caricare nuove e dedicate funzioni di danno oppure modificare quelle esistenti in funzione delle caratteristiche di vulnerabilità degli edifici.

<details>

<summary>Bibliografia modello Safer_DAMAGE</summary>

Un elenco aggiornato delle pubblicazioni relative alla validazione ed applicazione dei modelli di SaferPlaces è disponibile al seguente [link](https://saferplaces.co/scientifically-proven-hazard-and-damage-modelling/)

</details>
