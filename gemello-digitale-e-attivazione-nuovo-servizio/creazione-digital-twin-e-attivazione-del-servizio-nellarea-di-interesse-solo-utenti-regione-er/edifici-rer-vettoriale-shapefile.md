# Edifici RER - Vettoriale ShapeFile

Il layer relativo alla sagoma degli edifici, denominato **OVERTURE\_BUILDINGS**, è ottenuto da dati forniti da Overture Maps Foundation, assicurando l'accuratezza e l'aggiornamento costante delle informazioni geografiche. Il layer è contenuto nel gruppo "Digital Twin" del pannello Layers (Layer) e la sua legenda distingue gli edifici per classe d'uso: agriculture (agricolo), commercial (commerciale), industrial (industriale), infrastructure-roads (infrastrutture e strade), residential (residenziale), transport (trasporti) e other (altro).

<figure><img src="../../.gitbook/assets/STEP2_BUILDING.png" alt=""><figcaption><p>Layer OVERTURE_BUILDINGS (edifici)</p></figcaption></figure>

Cliccando con il tasto destro sul layer in oggetto, si apre un menù che permette di:

* modificare il nome del layer (icona matita)
* zoomare sul layer, con Zoom To Layer (Zoom sul layer)
* modificare la trasparenza, con Opacity (Opacità)
* modificare la posizione del layer nella lista tramite le voci Up (Su) e Down (Giù)
* esportare il file, con Export (Esporta)
* esportarne la visualizzazione in pdf, con Export PDF (Esporta PDF)
* leggere le proprietà del file (origine, simbologia e label), con Properties (Proprietà)

<figure><img src="../../.gitbook/assets/10_step2_menu-layer.png" alt=""><figcaption><p>Menù del layer (Modifiche ai layer)</p></figcaption></figure>

La finestra Properties (Proprietà) contiene tre schede:

* **Source (Origine)**: riporta percorso del file, tipo (vector), geometria (Polygon), semantica (buildings), sistema di riferimento (EPSG:7791) e fonte del dato (Overture Maps Foundation, overturemaps.org).
* **Symbology (Simbologia)**: la simbologia è di tipo Categorized (Categorizzata), con classi associate ai valori del campo di classificazione. Le classi si gestiscono con ADD CLASS (Aggiungi classe), REMOVE CLASS (Rimuovi classe), DELETE ALL (Elimina tutto) e CLASSIFY (Classifica); per ogni classe la tabella riporta Symbol (Simbolo), Value (Valore), Label (Etichetta) e Actions (Azioni).
* **Labels (Etichette)**: permette di attivare l'etichetta del layer con Enable Single Label (Abilita etichetta singola).

<div><figure><img src="../../.gitbook/assets/11_step2_properties-source.png" alt=""><figcaption><p>Proprietà Layer - Source (Origine)</p></figcaption></figure> <figure><img src="../../.gitbook/assets/12_step2_properties-symbology.png" alt=""><figcaption><p>Proprietà Layer - Symbology (Simbologia)</p></figcaption></figure> <figure><img src="../../.gitbook/assets/13_step2_properties-labels.png" alt=""><figcaption><p>Proprietà Layer - Labels (Etichette)</p></figcaption></figure></div>
