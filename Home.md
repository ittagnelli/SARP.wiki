<h1 style="text-align: center">Benvenuto nel Wiki SARP</h1>

In questa wiki puoi trovare un'introduzione generale al progetto SARP(Scuola Agnelli Resource Planning).

# Passi per iniziare a sviluppare su SARP

## 0 Rimozione vecchio nodejs
Per prima cosa è necessario rimuovere le vecchie versioni di nodejs eventualmente presenti sul proprio sistema

```bash
sudo apt purge nodejs
```

## 1 Installazione dipendenze

Per questo progetto sarà necessario aver installato git, nodejs, SQLite.

Installa i tool con i seguenti comandi:


Ubuntu:

```bash
$ sudo apt-get update
$ sudo apt-get install -y ca-certificates curl gnupg git sqlite3
$ curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
$ NODE_MAJOR=20
$echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_$NODE_MAJOR.x nodistro main" | sudo tee /etc/apt/sources.list.d/nodesource.list
$ sudo apt-get update && sudo apt-get install nodejs -y
```
 
Se tutto è andato a buon fine ora nodeJS e npm sono disponibili. Verifica le versioni con i seguenti comandi

```bash
$ node --version
v20.11.0

$ npm --version
10.2.4
```

## 2 Clone del repository SARP

Per iniziare clona il repository ed installa le dipendenze del progetto con il seguente comando:

```bash
git clone https://github.com/ittagnelli/SARP.git # Clona la repo in SARP
cd SARP
npm i # Installa le dipendenze
```

## 3 Creazione del DB

Crea il DB (solo la prima volta che fai il clone del repository), con il seguente comando

```bash
npx prisma db push
```

## 4 Creazione utenti e ruoli nel DB

E' necessario creare alcuni utenti nel DB e la tabella dei ruoli e dei tipi
Per far ciò puoi usare uno script scpecifico ed eseguire il seguente comando

```bash
npx prisma db seed
```

## 5 Aggiungi il tuo account al DB

Per poter effettuare il login con il tuo account istituzionale è necessario aggiungere il tuo utente al DB.
Se il tuo account non è gia presente nel DB, puoi crearlo eseguend il seguente comando

```bash
node utils/scripts/add_user_login <nome.cognome@istitutoagnelli.it> Nome Cognome

```

## 6 Creiamo le directory per il logging e auditing

```bash
mkdir log
mkdir audit
```

## 7 Lanciamo il progetto SARP

Lanciamo il server locale di sviluppo e apriamo l'interfaccia di SARP, con il seguente comando

```bash
npm run dev
```

Dopodichè aprite il browser all'indirizzo: `http://localhost:5173/`


Ora che avete clonato la repo, l'ambiente è configurato correttamente e tutte le dipendenze sono installate, potete iniziare a sviluppare.
Nella barra a lato ci sono tutte le sezioni della wiki per iniziare a capire la struttura del progetto.

**Happy coding!**