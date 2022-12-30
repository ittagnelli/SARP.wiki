# RBAC
- SARP implementa un semplice ma efficace sistema RBAC per l'accesso protetto alle risorse del sistema
- Mutua il concetto di Firewall e ACL dal mondo del networking
- Sono definite quest entità principali:
  - **Risorsa**: una qualsiasi risorsa che deve essere protetta (menu, viste, etc..)
  - **Azione**: un'azione che può essere svolta sulal risorsa
  - **Ruolo**: ruolo che ha acesso alla risorsa per una data azione
 
## ACL e Policy

- Per definire tutte le polici di accesso a SARP si utilizza un file in formato yaml
- Il file da editare è posizionato qui: `server_static/rbac` e si chiama `acl.yml'

Il formato del file è il seguente:

```yaml
---
# menu reources don't have CRUD acl but just view
risorsa:
  view:
    - ruolo1
    - ruoloN
  create:
    - ruolo1
    - ruoloN
  read:
    - ruolo1
    - ruoloN
  update:
    - '*'
  delete:
```

- In questo modo è molto facile definire le ACL per ils istema RBAC, aggiungerne di nuove e manutenere quelle esistenti
- Da notare che il ruolo **'*'** significa che l'azione sulla risorsa può essere eseguita da chiunque
- Mentre al contrario l'assenza di ruoli (caso delete:) significa che l'azione NON può essere eseguita da nessuno

## Generazione del file policy.js

- Il file `acl.yml` viene automaticamente convertito in un file `policy.js` che poi viene usato da SARP
- Per fare la conversione basta eseguire manualmente
```bash
npm run policy
```

- Il file viene anche automaticamente generato durante la fase di buil e di development
- Importante notare che è possibile aggiornare il file **acl.yml** e generare **policy.js** a runtime e SARP immediatamente leggerà il nuovo set di ACL

## Utilizzo

- Vediamo un esempio di utilizzo.
- Per esempio vigliamo che il menu **Home** sia visualizzato da chiunque, mentre il menu **Utenti** solo da ADMIN
- Per far ciò definiamo le seguenti ACL

```yaml
---
# menu reources don't have CRUD acl but just view
menu_home:
  view:
    - '*'

menu_utenti:
  view:
    - ADMIN
``` 

- Il sistema RBAC è implementato in una semplicissima (per ora) classe chiamata **RBAC** presente nel file rbac.js
- Basta istanziarla (è un singleton) e chiamare il metodo `grant(role, action, resource)`
- Questo metodo restituiesce **true** se l'utente con ruolo *role* può eseguire l'azione *action* sulla risorsa *resource*
- In caso contrario restituisce false (da qui l'analogia con le ACL del firewall)

```js
//file: nav_menu.svelte
 
import { RBAC } from '../../../js/rbac';
import { user_ruolo } from '../../../js/helper';
import { page } from '$app/stores';


let firewall = new RBAC();
let ruolo = user_ruolo($page.data);

{#if resource && firewall.grant(ruolo, 'view', resource)}
    <li class="nav-item dropdown">
    	    <a
		    class="nav-link dropdown-toggle"
		    href="#navbar-base"
            .......
            .......
            ........
    </li>
{/if}

```
- In questo modo il menu viene visualizzato solo se la props resource esiste e il l'utente ha un ruolo (memorizzato nella sessione) che è autorizzato ad eseguire l'azione(in questo caso **view**) sulla risorsa (resource)

## Conclusioni

- Il sistema è semplice, facile da modificare e da implementare
- Al  momento è implementato solo il metodo *grant* ma è possibile che in release successive vengano aggiunti altri metodi
 

