Troubleshoots
=============

Raccolta di problemi e risoluzioni che possono avvenire.

Site
-----

***

#### errore 404 su <sito>/mod/foowd_utility/js/utility.settings.amd.js

quando si verifica questo errore e' perche' alla prima installazione e' necessario salvare almeno una volta i setting di **foowd_utility**. Per dettagli vedi [Tutorial installazione#step-aggiuntivo](Tutorial_installazione.md#step-aggiuntivo)


Propel
------

***

#### Can't connect to local MySQL server through socket '/Applications/XAMPP/xamppfiles/var/mysql/mysql.sock'

in genere e' dovuto ad un errore nel parametro `dsn` di `propel.json`. Dopo averlo modificato, potrebbe negare l'accesso all'utente `foowd`: in tal caso rivedere il [tutorial di sviluppo](Tutorial_installazione.md).


***

#### SQLSTATE[28000] [1045] Access denied for user 'foowd'@'localhost' (using password: YES)

problema di configurazione lato mysql: tipicamente non si sono impostati i corretti permessi. Provare con 
````
create database foowd_api
GRANT ALL ON foowd_api TO 'foowd'@'localhost' IDENTIFIED BY 'mangioBENE'
````
NB:

suggerisco di controllare che la password di `elgg` in `<elgg>/engine/config.php` sia la stessa di `propel.json` : in teoria possono essere differenti, ma allora i permessi andrebbero garantiti per entrambe le password, cosa che probabilmente crea inituili problemi.

La diversita' nelle password e' dovuta al fatto che la password sul server e' differente da quella nel repo, semplicemente per motivi di sicurezza.


***

#### Cannot fetch TableMap for ...

controllare di aver eseguito i comandi

````
da data/

propel diff
propel migrate
propel model:build

da app/
composer dump-autoload
````

***
#### Unable to execute INSERT statement [INSERT INTO order (id) VALUES (:p0)]

Errore dovuto a problemi nella sql. Controllare che i parametri inseriti siano corretti. In caso questo non bastasse controllare la "sql" facendo attenzione ai caratteri come gli apici inversi **`** , infatti potrebbero esserci problemi di incompatibilita' con delle chiavi native di mysq. 

Ad esempio nominando una tabella `order` propel esegue una query del tipo
````
'INSERT INTO order (%s) VALUES (%s)'
````
mentre la query corretta per non creare conflitto con la chiave nativa `order` dovrebbe essere
````
'INSERT INTO `order` (%s) VALUES (%s)'
````

quei semplici apici inversi fanno un'infinita differenza!



JAVASCRIPT
----------

#### SyntaxError: expected expression, got '>'

errore che in genere si presenta a causa di codice javascript malformato. In tal caso controllare i moduli che vengono caricati nella pagina. Un esempio potrebbe essere il seguente:

````
var obj = {"key":"Val"}
alert(obj->key);
````

l'errore e' dovuto alla sintassi: il `->` si usa in php! la scrittura corretta sarebbe

````
alert(obj.key) 
// oppure
alert(obj['key'])
````

***

#### Error: Script error for: masonry , http://requirejs.org/docs/errors.html#scripterror

(stesso discorso per moduli `handlebars`, etc.)

tipicamente quando compare "requirejs" il problema e' dovuto a:

* errata sintassi dei moduli require
* completa assenza dello script 
* errore di path: require non trova lo script

Ad esempio quando si usa `rsync` nello svolgere l'update dal repository git, le cartelle `vendor`, `node_modules` , `bower_components` etc. vengono cancellate.

Nel caso lo script di sincronizzazione [foowdSync.sh](../../script/foowdSync.sh) fallisca si puo' incorrere in questo problema. 

Un tentativo puo' essere quello di eseguire da ciascuna cartella gli specifici comandi per i rispettivi `dependencies manager`. Esempio: da `foowd_theme` lanciare
````
bower install --allow-root
````
nel caso manchi `masonry`.



ELGG
-----

***

#### Entity row missing guid or type

Capita quando un'entita' viene salvata in modo errato. In tal caso svolgere i seguenti passi:

1. andare sul file `/engine/classes/Elgg/Database/EntityTable.php (riga 550 circa)` e qui stampare la guid, sincerandosi del problema
2. successivamente andare sul database di elgg, alla tabella **elgg_entities** e modificare direttamente il campo per renderlo nuovamente compatibile
3. per sicurezza, su elgg controllare l'oggetto relativo a quella guid per capire se e' il caso di tenerlo o se va eliminato. Qualora fossi sicuro di doverlo eliminare, posso anche svolgere un'eliminazione diretta su database al punto (2)


