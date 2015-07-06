
# Tutorial per Sviluppatori e Amministratori piattaforma

# ELGG Amministrazione

per quanto concerne la parte elgg vi sono varie sfumature da prendere in considerazione.

## Pannello Admin

ovvero la `Dashboard`. L'unico plugin che ha configurazioni impostabili dal pannello e' `foowd_utility`.

Per raggiungere tali impostazioni andare su `Configure-Settings > Utility Foowd`.

Nel pannello raggiunto e' possibile inserire:
- URL API;
- Elenco dei Tags;
- Impostare il livello di Debug (per sviluppatori);
- Impostre la visualizzazione del popup *"register_error()"* impostando la voce di Debug con la spunta;

## Tags

Nel caso vengano cancellati per sbaglio, e' stata impostata una directory di backup all'interno di `/mod_elgg/foowd_utility/views/default/plugins/foowd_utility/`, dove vengono salvate in formato json le sette piu' recenti versioni dei tags (per giorno).

Qualora si voglia ripristinare una di queste, basta copiarla in `/mod_elgg/foowd_utility/views/default/plugins/foowd_utility/` e salvarla come `tags.json` in modo da sovrascrivere la precedente.



## Javascript

qualora si volesse utilizzare l'implementazione `AMD` con `Requirejs` , ho messo a disposizione i seguenti files:

- [utility.settings.amd.js](../mod_elgg/foowd_utility/js/utility.settings.amd.js) , che permette di utilizzare i settings impostati. 
    
    Definito in [start.php](../mod_elgg/foowd_utility/start.php) viene richiamato in require con stringra `utility-settings`

- [foowd.pages.amd.js](../mod_elgg/foowd_utility/js/foowd.pages.amd.js) , che permette raccoglie l'elenco delle pagine impostate nei plugins.
    
    Definito in [start.php](../mod_elgg/foowd_utility/start.php) viene richiamato in require con stringra `utility-settings`



## Php

gli script php di carattere generale sono impostati nel plugin `foowd_utility`, in particolare sottolineo la presenza delle seguenti **classi**:

- [Param.php](../mod_elgg/foowd_utility/classes/Uoowd/Param.php) , che racchiude tutti i parametri di carattere generale, condivisi anche con altri plugin della serie `foowd_*`





## Visualizzazione Log

Agli amministratori e' permesso visualizzare l'elenco di tutti i log, in ordine cronologico inverso, andando alla pagina

- [http://www.foowd.eu/elgg/foowd_utility/log/](http://www.foowd.eu/elgg/foowd_utility/log/)


## Salvataggio Immagini

Attualmente le immagini relative all'offeta vengono salvate in una directory sorella di `/elgg/`, secondo lo schema

````
/offerImg/User-{guid}/{offer-id}/
                                |-medium/img
                                |-small/img
                                |-immagine_originale
                                |-crop.json (serve per tenere i parametri di ritaglio)
````



## Problemi nelle View e Javascript

Generalmente quando non si riesce a visualizzare una view, specialmente se appena create, l'errore e' attribuibile alla cache di Elgg.
Pertanto andare nella `Dashboard` e nel widget del `Control Panel` e cliccare 

    Flush the caches



# Installazione Ambiente per sviluppo api_offerte 

## Prerequisiti

* php 5.4
* git command line client  ([Windows Link](http://git-scm.com/download/win) )
* apache server
* mysql server

## Clone del repository 

Dalla tua  cartella di lavoro (una qualsiasi di vostra scelta d'ora in poi chiamo `<workspace>` ) copia  il progetto dal repository con 

	git clone https://github.com/coder-molok/foowd_alpha2


a questo punto avrai  nella cartella `foowd_alpha2` un clone del repository.


## Configurazione Apache

Per il funzionameno di Slim è necessario attivare il module Rewrite. 

Vedi [tutorial](http://www.webdevdoor.com/php/mod_rewrite-windows-apache-url-rewriting/)


## Installazione delle librerie php

per gestire le dipendenze ho usato [composer](https://getcomposer.org/).

E' necessario installare un piccolo script queste le [info complete](https://getcomposer.org/doc/00-intro.md)

In breve su windows scaricare ed installare [Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe) 


Entrare nella cartella `<workspace>/foowd_alpha2/api_offerte/app/` e lancuiare su linux il comando 

	 composer install



Dovrebbe partire un programma di installazione che crea nella cartella una cartella `vendor/` con tutte le dipendenze.

## Installazione e Configurazione Propel

Per gestire le operazioni di scrittura e lettura dal database in PHP ho deciso di utilizzare l'ORM `Propel`.
Questo framework permette di scrivere velocemente tutto il codice PHP per relazionarsi con il database.

In particolare propone anche una serie di tool per creare automaticamente a partire da una descrizione delle tue tabelle 
sia l'sql per creare le tabelle nel DB sia il codice PHP corrispondente per maneggiarle.

Vedi [Tutorial](http://propelorm.org/documentation/02-buildtime.html)

Nella cartella versionata ho gia inserito i due file per la connessione e lo `schema.xml` che chiaramente andra aggiornandosi.

Per prima cosa è necessario quando si lavora poter richiamare lo scrip `propel` da qualsiasi directory quindi è comodo mettere nella variabile di ambiente  PATH

 `<workspace>/foowd_alpha2/api_offerte/app/vendor/propel/propel/bin/`


Questa cartella dovrebbe esistere se finito correttamente passo precedente. 


Poi è necessario creare su Mysql un database  `foowd_api` dando tutti i permessi a `foowd` con psw `mangioBENE`

	create database foowd_api
	GRANT ALL ON foowd_api TO 'foowd'@'localhost' IDENTIFIED BY 'mangioBENE'

E' poi necessario aggiungere un'opzione nella tabella offers, pertanto sempre da mysql digitare

	 USE `foowd_api`; 
	 ALTER TABLE `offer` CHANGE `modified` `modified` TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP;

A questo punto possiamo prima di tutto creare gli script `sql` lanciando da  `<workspace>/foowd_alpha2/api_offerte/data/`

	propel sql:build

questo dovrebbe creare una cartella `generated-sql\ ` con all interno gli script per generare il database.
con 	
	propel sql:insert

se tutto è ok dovrebbero generarsi le tabelle.


Poi è possibile creare le classi vere e proprie.
	
	propel model:build

che crea la cartella `generated-classes`


Infine è necessare creare lo script di configurazione

	propel config:convert

che crea la cartella `generated-config`


Il file `index.php` richiama per funzionare il codice cosi generato.



## Testare funzionamento 

A questo punto dovrebbe essere sufficiente copiare la cartella `api_offerte` nell'apache `htdocs`

Per verificare il funzionamento di SLIM andare al link 

	http://localhost/api_offerte/public_html/

Dovrebbe apparire una pagina di test con un pulsante per creare delle offerte random, e un link per vedere il json di tutte le offerte. 

## Ricapitolando

Al momento per il modulo api_offerte ho scelto di usare

* SLIM per la gestione delle chiamate REST
* Propel come ORM
* Composer per il build e il caricamento delle librerie


## Elenco Comandi

Qui di seguito elencare i comandi necessari per rendere operativi i commit, qualora ve ne sia bisogno.

1. Aggiornare Autoload di composer,

	dalla directory `foowd_alpha2/api_foowd/app` lanciare il comando

	````
	composer update
	````

2. Aggiornare Classi Propel,
	
	dalla directory `foowd_alpha2/api_foowd/app/data` lanciare il comando
	
	````
	propel model:build (se propel e' un comando riconosciuto)
	../vendor/bin/propel model:build (se propel non e' stato inserito nel path di sistema)
	````
	successivamente utilizzare il comando del punto **1** per aggiornare l'autoload delle classi tramite composer.

3. Refresh della cache di elgg,

	andare al link `<sito elgg>/upgrade`.

	Questo comando puo' tornare utile anche in fase di sviluppo qualora stranamente non appaiano delle view appena create.
	

Per rendere meno prolissi i messaggi del commit, consiglio di esplicitare i comandi da lanciare inserendoli dentro una parentesi quadra, ad esempio

*"[1] Aggiunta Classe per la gestione del gruppo"*

il numero **1** dentro la quadra indica che deve essere lanciato il comando 1 di questa lista, ovvero quello per l'aggiornamento dell'autoload di composer.



# Dettagli API

allo stato attuale il `<path>` principale per svolgere le richieste è `<percorso personale>/public_html/api/`.

Poichè l'obbiettivo è principalmente quello di interagire con le entità Elgg che si creeranno durante la vita del sito, si è deciso di associare a ciascuna entità un'opportuna classe nel servizio API, all'interno della quale verranno svolte le operazioni API relative a quella specifica entità.

Nelle routes, il primo elemento dopo il `<path>` rappresenta proprio l'entità, ovvero l'oggetto da invocare, pertanto scrivere:

`<path>/offers`

rispecchierà l'azione di chiamare un'opportuna classe, in base a quanto deciso nel file `offerte.php`: in questo caso la **classe ApiOffer** presente dentro la cartella actions.

Le routes di Slim in questo caso lavorano solo sulle richieste GET e POST, in particolare:

- le richieste GET preleveranno i dati solamente dall'URL
- le richieste POST riceveranno i parametri internamente al body in formato json.

In entrambi i casi deve essere presente almeno la chiave **type** che rappresenta il metodo della classe. Ad esempio 

`<path>/offers?type=create&Id=12`

genererà la creazione di un'istanza della **classe ApiOffer**, che si occuperà di chiamare il **metodo create**. 
Tutti i parametri sono istanziati come membri della stdClass che ho sempre chiamato **$data**. Pertanto seguendo l'esempio 

````
echo $data->type; //produce "create"
echo $data->Id; // produce "12"
````

per rendere più agile la collaborazione con propel, tutti i dati inerenti le tabelle hanno come nome il **nomePhp** impostato in propel,
pertanto impostare 

`<path>/offers?Publisher=12` ,fa capire subito che tale dato servirà per svolgere qualche operazione relativa al **campo publisher** della tabella offer (il phpName nello *schema.xml* e' proprio Publisher, seguendo la convenzione CamelCase).


## Convenzioni sui Messaggi API

per avere un modello piuttosto coerente e che trasporti informazioni efficienti, ho pensato che mediamente i messaggi di ritorno dovrebbero essere in formato json, e contenere le seguenti specifiche:

### Errori
la chiave sara' `errors`, e potra' a sua volta contenere le seguenti chiavi:

- *status* , che indica il codice del tipo di richiesta svolta (post 201, get 200)

- *msg*, lo specifico messaggio di ritorno

- *field*, piu' esattamente il nome del campo della tabella.

    questo errore sorge mentre si svolgono controlli sulla validita' del dato inserito, e il suo valore dovrebbe essere un messaggio d'avvertimento che potrebbe essere mostrato nel Form di elgg.

     Es:

    i tags dovrebbero essere singole parole, pertanto se nel form inserissi come tag "tanta roba", allora tenendo conto che nella tabella il campo e' "tag", si visualizzera' un errore simile al seguente
    ````
    {"errors":{"tag":"I tag possono solo essere singole parole separate da virgola"}}
    ````

### Risposta

la chiave e' `response` e dovrebbe contenere solo **TRUE** o **FALSE**.

### Body

la chiave `body` contiene un oggetto json, che rappresenta i dati utili ritornati alla richiesta esterna (Plugin Elgg nel nostro caso).


## Struttura Database

![Struttura DB](OfferteDB.svg)


#  Plugin Foowd_Offerte

tutte le richieste al servizio API vengono affidate alla classe `API`, in `classes/Foowd/`. Tale classe si basa sull'impiego di **Curl**, pertanto è necessario che il SERVER supporti tale modulo. Qualora cosi' non fosse, la classe e' stata progettata per essere facilmente riadattabile all'impiego di altri moduli (come ad esempio *HttpRequest*).

L'implementazione di `API` e' basilare, e attualmente in essa e' presente il solo metodo **Request**, da invocare secondo il comando

````
$r = \Foowd\API::Request($url, $method, $data);

// e utilizzare ad esempio

id($r->response){ ... #code ... }

````

dove troviamo:

- `$url` , parametro relativo al `<path>` e nel quale e' possibile aggiungere i parametri secondo la classica chiamata GET. In ogni caso, i parametri mediante URL verranno acquisiti dal server API solamente per le richieste di tipo GET.

- `$method` , GET o POST.

- `$data` , un array di dati da passare come corpo della richiesta. In ogni caso, i parametri passati in questo modo verranno acquisiti dal server API solamente per le richieste di tipo POST.

- `$r->response` , TRUE o FALSE a seconda del buon fine della chiamata.

Specifico che e' la classe stessa a svolgere le codifiche e decodifiche del formato json.

La classe ritorna tutti i dati forniti dal servizio API.


# Considerazioni


## Classe Action

dato che a mio avviso l'implementazione degli actions form in ELGG risulta relativamente dispersiva, ho creato la classe virtuale `Action` presente in `classes/Foowd`:

>questa classe ha lo scopo di raccogliere una serie di strumenti che verranno riutilizzati piu o meno in ogni form.

Inoltre le estensioni della classe conterranno una serie di parametri atti a svolgere validazioni e altre operazioni utili, associando tali parametri all'entita' specifica: vedi `FormAdd` che in maniera tortuosa fissa, relativamente all'entita' **offer**, tutti i dati necessari alla validazione del form, ritorno di errori e interazione al servizio API.


## NOTA PERSONALE

per rendere piu' sinergica e coerente la validazione dei dati sia lato plugin che lato API, potrebbe essere utile creare una classe statica contenente tutti i metodi di validazione che vorremo utilizzare.

Ad esempio i metodi `isCash(...)` e `isTag(...)`: definire tutte le validazioni in una sola classe da tenere sia nel server API che all'interno del plugin Elgg creerebbe un flusso di validazioni coerente.


