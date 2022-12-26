## Modello di deployment
In produzione il deployment di SARP avviene:
- utilizzando l'adapter node di sveltekit: questo crea un'applicazione node.js
- utilizzando NGINX come reverse proxy in HTTPS: questo garantisce flessibilità nell'implementare delle feature esterne a SARP (ex: anti-DDOS)

## Passi per il deployment

Per effettuare il deployment di SARPprocedere nel seguente modo:

1. preparare un server (docker, VM, bare metal) con ubuntu server
2. installare node e npm aggiornati
3. installare nginx
4. creare i certificati (o usare quello di produzione) SSL
```bash
creare il certificato SSL con
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout localhost.key -out localhost.crt
cp localhost.crt /etc/ssl/certs/
cp localhost.key /etc/ssl/private/
```
5. installare i file di config di NGINX prendendoli dalla directory utils/nginx/config
6. creare un symlink al file desiderato (.sarp per produzione, .maintenance per la manutenzione)
7. creare un gruppo SARP (groupadd SARP)
8. creare un utente SARP (useradd -m -g SARP -G www-data SARP)
9. cambiare utente
```bash
su - SARP
```
10. in /home/SARP creare una directory SARP_runtime
11. creare in SARP_runtime le directory log e audit
12. copiare il file SARP.DB in SARP_runtime
13. creare la directory static e copiare le directory faq e changelog dallo sviluppo
14. copiare il file schema.prisma
15. copiare il file package.json
16. copiare il file .env
17. installare le dipendenze
```bash
npm i
```
18. creare il prisma client
```bash
npx prisma generate
```
19. aggiungere al .bashrc di SARP
```bash
export PORT=3000
export ORIGIN=https://localhost:5173
```
20. copiare il contenuto di SARP_buil in SARP_runtime
21. copiare il file SARP_runtime/client/maintenance/index.html in /var/www/html 
22. far partire SARP
```bash
node index.js
```

