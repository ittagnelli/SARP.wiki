<h1 style="text-align: center">Benvenuto nella wiki SARP</h1>

In questa wiki puoi trovare un'introduzione generale al progetto SARP(Scuola Agnelli Resource Planning).

Per questo progetto sarà necessario aver installato git, nodejs ed SQLite.

Ubuntu:


```bash
sudo apt install git sqlite3
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash - &&\
sudo apt-get install -y nodejs
```

Fedora:

```bash
sudo dnf install git sqlite3 nodejs
```

Arch: 

```bash
sudo pacman -Sy git sqlite3 nodejs
```

Windows 11:

```powershell
winget install -e --id OpenJS.NodeJS
winget install -e --id Git.Git
```
SQLite lo potete scaricare da [qui](https://www.sqlite.org/2022/sqlite-tools-win32-x86-3400000.zip)

Per iniziare clonate la repository ed installata le dipendenze del progetto con il seguente comando:

```bash
git clone https://github.com/ittagnelli/SARP.git # Clona la repo in SARP
cd SARP
npm i # Installa le dipendenze
```

Ora che avete clonato la repo, l'ambiente è configurato correttamente e tutte le dipendenze sono installate, potete iniziare a sviluppare.
Nella barra a lato ci sono tutte le sezioni della wiki per iniziare a capire la struttura del progetto.

**Happy coding!**