Per poter eseguire il login a SARP dobbiamo importare il nostro account nel DB, per fare questo useremo questo comando:

```bash
node tests/add_user_login.js EMAIL NOME COGNOME
```
Questo script creerà un record nel DB con la nostra mail, il nostro nome, il nostro cognome, un numero di telefono casuale ed imposterà la flag can_login su true in modo da poter fare il login.
