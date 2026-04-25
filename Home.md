# VS Code Project Launcher (Windows)

Una "plancia di comando" leggera e veloce per gestire più workspace di Visual Studio Code, separando chiaramente gli ambienti di **Sviluppo** e **Produzione**.

## Cos' è e cosa fa
Questo strumento nasce dall' esigenza di gestire numerosi progetti (3+3 o più) senza dover navigare tra le cartelle o cercare manualmente i file `.code-workspace`.

Lo script genera un' interfaccia grafica (GUI) tramite una Web View HTML integrata in PowerShell, mostrando pulsanti colorati:

* **Verde (SVILUPPO)**
* **Rosso (PRODUZIONE)**

Una volta cliccato un pulsante, lo script lancia VS Code in modalità invisibile e la plancia si chiude automaticamente per non occupare memoria in background.

## Struttura del progetto
Il progetto si compone di tre file che devono risiedere nella stessa cartella:

1. `lanciaVSC.ps1`: Lo script PowerShell principale che genera l' interfaccia e la logica.
2. `progetti.json`: Il database di configurazione dei tuoi progetti.
3. `altri-progetti.bat`: Il file batch da cliccare per avviare il Gestore progetti senza menù contestuale e UAC.

## Configurazione del file `progetti.json`
Il file JSON deve essere formattato come un array di oggetti. Ogni oggetto rappresenta un progetto:

```json
[
	{
		"Nome": "Nome del Progetto 🚀",
		"Sviluppo": "C:\\PercorsoFile-Sviluppo.code-workspace",
		"Produzione": "C:\\PercorsoFile-Produzione.code-workspace"
	}
]
```

**Note importanti sulla configurazione:**

* **Percorsi:** Usa il doppio slash `\\` nei percorsi delle cartelle su Windows.
* **Campi vuoti:** Se un workspace non esiste ancora, lascia le virgolette vuote `""`. Lo script mostrerà un avviso invece di tentare di aprire un percorso inesistente.

## Requisiti e Installazione
1. Scarica i tre file nella stessa cartella (funziona anche su cloud come Google Drive).
2. Modifica `progetti.json` inserendo i percorsi corretti dei tuoi workspace. Assicurati di salvarlo con codifica **UTF-8**.
3. **Sblocco iniziale (se serve):** Se i file risiedono su un drive di rete e Windows mostra avvisi di sicurezza, fai click destro su `altri-progetti.bat`, scegli **Proprietà** e spunta la casella **Annulla blocco**.
4. Crea un collegamento di `altri-progetti.bat` sul tuo desktop per lanciare la plancia con un doppio click. Magari cambia l' icona del collegamento.

## Nota sui Workspace
È possibile personalizzare i file code-workspace salvati da VSC, così se devi aprire più progetti contemporaneamente puoi riconoscerli facilmente.

Sorprendentemente, VSC supporta molte emoji. Così puoi associare un emoji per indicare Sviluppo o Produzione e una seconda emoji per indicare il progetto.

```json
"settings":
{
	"window.title": "😌🧱 Sviluppo: Nome del progetto | ${activeEditorShort}"
}
```

Devi modificare il campo *settings*. Ci sono molti parametri che puoi inserire.

## Perchè questa estensione
Il Project Manager non funziona: non mostra i progetti allo stesso modo e, soprattutto, non mostra tutti i progetti salvati.

## Licenza
Questo progetto è distribuito "così com'è", creato per semplificare il flusso di lavoro degli sviluppatori ed evitare di confondere gli ambienti di sviluppo con quelli di produzione.

I contributi sono graditi.