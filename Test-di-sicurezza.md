In questa sezione della wiki puoi trovare tutti i test di sicurezza a cui viene sottoposta SARP

### Lista dei test

* [XSS (Cross Site Scripting)](https://cwe.mitre.org/data/definitions/79.html)
* [Directory Traversal](https://cwe.mitre.org/data/definitions/22.html)
* [SQL Injection](https://cwe.mitre.org/data/definitions/89.html)
* [Parameter Tampering](https://owasp.org/www-community/attacks/Web_Parameter_Tampering)
* RFI (Remote File Inclusion)


### Tool utilizzati

Dirb -> Directory Traversal
Unauthorized login -> Script custom scritto in python che prova a scrivere un payload su un endpoint e determina se la risposta è 200, 500 o 302. La risposta corretta è 302 perchè ci sta portando verso il login(non siamo loggati)
XSS -> Script custom con Axios per cercare di caricare dei dati XSS nel server. 

### Risultati attuali

LAST UPDATE: 20/01/23

| Test     |    Risultato  |
|----------|:-------------:|
| XSS      |  Fallito([Issue #43](https://github.com/ittagnelli/SARP/issues/43)) |
| Dirb     |   Passato   |
| Unauthorized | Passato |
| CSRF policy  | Non funzionante   |

# Esecuzione manuale dei test

utils/security/directory_traversal.sh HOST -> Avvia il test del directory traversal

utils/security/unuthorized_exploit.py HOST -> Avvia il test per testare la protezione delle route

utils/security/xss/all.sh HOST -> Avvia il test XSS per alcuni endpoints

# Esecuzione automatica dei test

TODO

# Protezioni utilizzate

Sveltekit: 

- CSP policy
- CSRF policy(non funzionante)
- Protezione delle route per gli utenti non loggati

[Nginx custom](https://github.com/theraw/The-World-Is-Yours) con le seguenti features:

- GeoIP blocking(non implementato ancora)
- Anti-DDoS con blocco dell'ip in iptables
- Bot detection
- Directory traversal protection
- Anti Remote file inclusion
- Log degli attacchi