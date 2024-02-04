<h1 style="text-align: center">Benvenuto nel Wiki SARP</h1>

In questa wiki puoi trovare un'introduzione generale al progetto SARP(Scuola Agnelli Resource Planning).

# Passi per iniziare a sviluppare su SARP

## 0 Rimozione vecchio nodejs e installazione versione aggiornata

Per prima cosa è necessario rimuovere le vecchie versioni di nodejs eventualmente presenti sul proprio sistema

```bash
sudo apt purge nodejs
sudo apt-get update && sudo apt-get install -y ca-certificates curl gnupg
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key | sudo gpg --dearmor -o /etc/apt/keyrings/nodesource.gpg
NODE_MAJOR=20
echo "deb [signed-by=/etc/apt/keyrings/nodesource.gpg] https://deb.nodesource.com/node_$NODE_MAJOR.x nodistro main" | sudo tee /etc/apt/sources.list.d/nodesource.list
sudo apt-get update && sudo apt-get install nodejs -y
```
 
Se tutto è andato a buon fine ora nodeJS e npm sono disponibili. Verifica le versioni con i seguenti comandi

```bash
$ node --version
v20.11.0

$ npm --version
10.2.4
```

## 1 Installazione dipendenze

Per questo progetto sarà necessario aver installato git, nodejs ed SQLite.

Installa i tool con i seguenti comandi, in funzione del tuo  OS:

Ubuntu:

```bash
sudo apt update
sudo apt install git sqlite3 curl
wget -O /tmp/node18.tar.xz https://nodejs.org/dist/v18.12.1/node-v18.12.1-linux-x64.tar.xz
tar xJvf /tmp/node18.tar.xz -C /tmp
sudo cp -Rv /tmp/node-v18.12.1-linux-x64/* /usr/
sudo npm i -g npm@latest
```

Se tutto è andato bene dovreste avere installato node e npm.
Verificate con il seguente comando

```bash
node --version //v18.12.1 o simile
npm --version // 9.2.0 o simile


ahimè oppure Windows 11:

```powershell
winget install -e --id OpenJS.NodeJS
winget install -e --id Git.Git
```
SQLite lo potete scaricare da [qui](https://www.sqlite.org/2022/sqlite-tools-win32-x86-3400000.zip)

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