# Come configurare correttamente git

Per creare un commit sulla repo di SARP è necessario usare l'account istituzionale, quindi dobbiamo configurare correttamente Git con le nostre credenziali.

Per prima cosa aggiungiamo il nostro username e la nostra email così git saprà l'autore del commit

```bash
git config --global user.name NOSTROUSERNAME
git config --global user.email NOSTRAEMAIL
```

Sostituire i campi con le proprie credenziali.

Ora se stiamo usando Linux come OS dobbiamo impostare un credential helper in modo che il nostro token venga salvato nel computer e non sia necessario immetterlo ogni volta.

```bash
git config --global credential.helper store
```

Se state usando Windows questa operazione viene fatta in automatico al primo push