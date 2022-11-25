# Inizializziamo il DB con prisma

Il database di SARP si basa su SQLite che genera un file .db che contiene tutto il nostro db.

Ovviamente questo file non viene tracciato da git perchè potrebbero esserci dei problemi se vengono eseguite delle modifche allo schema o vengono immessi dati scorretti, per questa ragione ogni volta che cloniamo il progetto per la prima volta dobbiamo generare il file .db con l'aiuto di prisma.

```bash
npm i # Installiamo le dipendenze
prisma migrate dev --name init  # Creaiamo una migrazione del nostro DB, ossia il file .db aggiornato con l'ultimo schema presente su git
```

Quindi installiamo tutte le dipendenze che ci servono per far funzionare il DB e creare la migrazione poi con prisma creiamo la migrazione(più informazioni [qui](https://www.prisma.io/docs/concepts/components/prisma-migrate/get-started))

Ora che abbiamo il nostro DB aggiornato dobbiamo riempirlo con degli utenti.

Quindi creaimo dei tipi di utente e dei ruoli attraverso il seguente comando:

```bash
node tests/fill_role.js
```

Questo comando crea 3 ruoli: "Studente", "Professore", "Tutor aziendale" e 2 tipi di utente: "Utente", "Amministratore".

Ora che abbiamo dei ruoli e dei tipi da assegnare ai nostri utenti dobbiamo riempire il DB di utenti creati casualmente, usiamo il seguente comando:

```bash
node tests/fill_user.js
```

Se vogliamo avere una sicurezza in più possiamo aprire prisma studio che ci permette di vedere il contenuto delle tabelle nel DB, per farlo facciamo il seguente comando: 

```bash
npx prisma studio
```

Si aprirà l'interfaccia di prisma e ora possiamo navigare nel nostro db
