## Loggin
Dalla versione 0.3.3 SARP supporta il loggin unificato.
In altre parole viene fornita allo svilupaptore un'unica interfaccia per effettuare il log sia lato client che lato server.
Tutti i log sono raccolti in un file, configurabile dal file .env, sul server e il file di log viene rotato giornalmente e compresso.

## Come aggiungere il loggin al codice di SARP
Il logger di SARP fornisce 4 livelli distinti:

1. **DEBUG**: log utilizzato solo per messaggi di debug per gli sviluppatori (disabilitato in produzione)
2. **INFO**: log utilizzato per stampare generiche informazioni relative all'esecuzione del programma (livello standard in produzione)
3. **WARN**: log utilizzato per tracciare un warning, quindi un qualcosa che deve destare attenzione ma non inficia il funzionamento di SARP
4. **ERROR**: log utilizzato per riportare una situazione di errore in SARP

### Loggin lato client

Nei file lato client, +page.svelte è possibile effettuare il lgo in questo modo:

```js
import { Logger } from '../../js/logger'; //importo la classe che fornisce il Logger

let logger = new Logger("client"); // creo un client logger

// stamo messaggi di log su 4 livelli
logger.debug("Log di livello DEBUG da codice client");
logger.info("Log di livello INFO da codice client");
logger.warn("Log di livello WARN da codice client");
logger.error("Log di livello ERROR da codice client");
```