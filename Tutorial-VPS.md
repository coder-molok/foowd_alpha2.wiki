> Questa e' solo una prima stesura


Tutorial VPS
=============

Tutorial scritto da `Simone Scardoni`.

Questo tutorial si prefigge due scopi:

- creare un ambiente di lavoro `from scratch` su una **VPS**
- suggerire alcuni trucchi per rendere piu agevole il lavoro dello sviluppatore

Prima d'iniziare tieni presente che questa pagina nasce sotto forma di appunti personali, pertanto alcune parti potrebbero risultare leggermente imprecise o interpretabili. 



VPS
----

La VPS deve essere di tipo linux, e partiro' da due presupposti:

- che sia possibile accedere via ssh come utente root (o altro utente che goda di privilegi d'Amministratore)
- che siano installati i seguenti pacchetti: sudo vim screen traceroute git curl unzip rsync 
- che sia gia' stato installato uno stack `LAMP` (a volte e' gia' presente di default, altrimenti installare:
apache2 php5 php5-cli php5-dev php5-mysql php-pear php5-mcrypt php5-gd php5-curl php5-xdebug php5-memcache php5-memcached php5-readline mysql-server)

Se hai soddisfatto i requisiti sopra elencati allora possiamo partire!

Anzitutto voglio spiegare una cosa: al di la dell'impiego della VPS, per mia abitudine cerco di limitare l'impiego dell'utente root e seppur noioso da gestire inizialmente, evito anche che i programmi possano essere eseguiti di default da tutti gli utenti.

Perche' questo? da un lato per sicurezza e dall'altro perche' con una buona logica il lavoro diventa facilmente scalabile. Se in futuro nascera' la necessita' di aggiungere sviluppatori lo si potra' fare serenamente e senza timore che qualcuno combini disastri semplicemente perche' __aveva i permessi d'amministratore__ !!!

Ricordo due comandi che l'amministratore potrebbe trovare utili per controllare utenti e gruppi:

- `compgen -u` , per elencare tutti gli utenti presnti nella macchina
- `compgen -g` , per elencare tutti i gruppi presnti nella macchina

Fatta questa doverosa premessa, da qui in avanti supporro' che sia stato eseguito l'accesso via ssh come utente root.


### Permessi PHP, APACHE e WWW

per quanto detto sopra risulta importante che PHP, APACHE e la directory di lavoro (`www`) siano un ecosistema isolato: in questo modo gli script php potranno fare danni soltanto all'interno della directory `www` senza paura di compromettere l'intero `file system`.


Anzitutto scoprire con quale utente viene eseguito apache:

````
echo "<?php echo exec('whoami');" > /var/www/html/apacheuser.php
````

nel browser vai alla pagina `<tuo ip>/apacheuser.php` e visualizzerai l'utente apache che spesso e', guarda a caso, `apache`. Ora che hai scoperto l'utente, il file non ti serve piu

````
rm /var/www/html/apacheuser.php
````

inoltre meglio sapere di quali gruppi e' membro

````
groups apache
````

e anche in questo caso l'unico gruppo a cui appartiene e' `apache`.


Ora passiamo a controllare i permessi della diectory che apache utilizza come host (la directory potrebbe cambiare in base alle impostazioni)

````
ls -l /var/www/ | grep html
````

un output potrebbe essere del tipo 

````
drwxr-xr-x 3 root root 4096 Sep  9 22:32 html
````

sostanzialmente chiunque puo' eseguire, l'owner e' `root` con tutti i permessi, mentre il gruppo `root`  e' sia in lettura che in esecuzione. Invece chiunque puo' eseguire tale file (quindi anche il server apache). Questa sarebbe la configurazione piu sicura, perche' in sostanza soltanto gli amministratori possono gestirlo.

Questo significa che se uno script php contiene una riga del tipo 

````
<?php file_put_contents('./hello.html', 'Hello Worls!!');
````

allora accedendo a quello script via browser il file `hello.html` non verra' modificato o creato, in quanto `apache` non ha alcun permesso nella directory `html`!!!

Per rimediare basterebbe aggiungere il gruppo `apache` alla directory, dandogli anche permessi di scrittura, ma come best practice preferisco creare un nuovo gruppo che assumera' tale funzione:

````
groupadd http-web
````

>NB: puoi scegliere qualsiasi nome, ma a quel punto devi modificare di conseguenza gli script di sincronizzazione

#Non e' obbligatorio, ma per mantenersi coerenti con gli script di sincronizzazione di questo progetto e' necessario anche aggiungere un nuovo utente `http-web` DA RIVEDERE

ora modifichiamo i proprietari della cartella `html`:

````
chown -R :http-web /var/www/html/
````

ora modifichiamo i permessi della cartella `html`:

````
chmod -R 771 /var/www/html/
````

In questo caso ho modificato i permessi del gruppo, perche' spesso lavoro direttamente sulla VPS di SVILUPPO, e voglio che il mio utente abbia tutti i permessi (per comodita' anche il mio utente appartiene al gruppo `http-web`).

Infine aggiungiamo l'utente `apace` al gruppo `http-web`

````
usermod -G http-web apache
````

(controllare con `groups apache`).

Per rendere effettive le modifiche riavviare apache server

````
/etc/init.d/httpd restart
````

(il comando puo' cambiare in base all'installazione).

Ora tutto dovrebbe essere andato a buon fine, permettendo cosi' agli script php di creare, rimuovere e modificare tutti i files!

> Tip 
> se pensi di usare lo script di sincronizzazione `foowdSynch.sh` allora e' necessario creare anche l'utente `http-web`



### Creare un utente

Come anticipato, la best practice e' che ogni sviluppatore abbia un suo utente, con specifici permessi. Dato che tutti gli sviluppatori dovranno avere gli stessi permessi, il trick sara' di gestire tali permessi su un gruppo, e assegnare ciascuno sviluppatore a tale gruppo.

In un mondo ideale il gruppo sarebbe `developers` e si aggiungerebbe esso alla directory `html`, ma in questo tutorial bastera' utilizzare il gia' creato gruppo `http-web`.

Credo un nuovo utente, diciamo `testuser` e lo aggiungo al gruppo

````
adduser testuser
usermod -G http-web testuser
````

L'utente appena creato deve potersi loggare alla VPS: la scelta migliore e' quella di usare una coppia di chiavi rsa (eventualmente basta impostargli una password ssh).

L'utente deve creare una sua coppia di chiavi mediante

````
ssh-keygen -t rsa
````

seguendo le istruzioni lo sviluppatore trovera' una coppia di chiavi (pubblica e privata) nella directory `~/.ssh` della propria macchina.

Passare via mail o in altro modo la chiave pubblica (quella senza l'estensione `.pub`) all'amministratore della VPS.

L'amministratore deve poi aggiungere tale chiave al file `authorized_keys` di tale utente:

````
cat <chiave pubblica sviluppatore> | ssh root@ip "mkdir -p /home/<username sviluppatore>/.ssh && cat >>  /home/<username sviluppatore>/.ssh/authorized_keys"
````

oltre a copiare la chiave, ssh esige che siano ben impostati i permessi, pertanto l'amministratre deve andare nella home dello sviluppatore (il suo username sara' indicato con `<username>`) e digitare

````
chown <username>:<username> .ssh && chmod 700 .ssh
chown <username>:<username> .ssh/authorized_keys && chmod 600 .ssh/authorized_keys
````


Ora il gioco e' fatto, e sara' possibile per lo sviluppatore loggarsi via ssh:

````
ssh <username>@<ip>
````

o qualora si sia scelto un nome specifico per le chiavi:

````
ssh -i <path chiave privata> <username>@<ip>
````


Con questo abbiamo terminato il lato gestionale.

#### EXTRA GESTIONE

per alcuni script che utilizzano `sudo` (ad esempio se si volesse utilizzare `foowdSynch.sh`) e' possibile snellire il lavoro impostando adeguatamente `sudoers`.

Questo non e' obbligatorio, ma lo scrivo per chiunque voglia trarne vantaggio:

aprire `sudoers`

````
visudo
````

aggiungere gruppi di utenti, comandi e abilitarne l'uso con `sudo` SENZA password

````
# gruppo utenti autorizzati (eventualmente si potrebbe semplicemente usare il gruppo http-web)
User_Alias      FOOWDDEVELOPERS = <lista utenti/sviluppatori>
# elenco dei comandi da runnare per la sincronizzazione
Cmnd_Alias      FOOWDCMD = /usr/bin/unzip, /usr/bin/rsync, /bin/chmod, /usr/bin/npm, /usr/bin/coffee, /usr/bin/stylus, /usr/bin/bower, /usr/bin/composer

FOOWDDEVELOPERS ALL=(ALL:ALL) NOPASSWD: FOOWDCMD
````

**Nota Bene:**

dopo aver apportato le modifiche e' NECESSARIO chiudere il file `sudoers` per renderle effettive e tastabili. 

Pertanto se si prova a settare un nuovo permesso e lo si testa su un altro terminale mentre il `sudoers` e' ancora aperto, sicuramente non funzionera'!!!


### Installazione 

per questo rimando al [Tutorial-Sviluppo](Tutorial-Sviluppo) di questa Wiki.

L'unica nota che sottolineo per lo sviluppatore e' di utilizzare il branch `dev`, mi raccomando! (`git checkout dev`).



````
cat <chiave privata sviluppatore> | ssh root@ip "KUSER=enomis && KDIR=/home/${KUSER}/.ssh && KDIRA=${KDIR}/authorized_keys && mkdir -p ${KDIR} && cat >> ${KDIRA} && chown ${KUSER}:${KUSER} ${KDIR} && chmod 700 ${KDIR} && chown ${KUSER}:${KUSER} ${KDIRA} && chmod 600 ${KDIRA}"
````