# Javascript - Elgg Modules

In Elgg il caricamento dei moduli avviene principalmente tramite `require`.
Nel corso dello sviluppo tra i moduli creati quelli di carattere piu' generale vengono qui esplicati per semplicita' e promemoria.

## SERVICES

* script - path: `foowd_utility/js/foowd-services.js`
* nome modulo require: `foowdServices`

questo modulo funge da ponte con le chiamate `REST` implementate grazie al plugin di ELGG [Web Services](http://learn.elgg.org/en/latest/guides/web-services.html).
Una lista delle chiamate disponibili a tale servizio e' visualizzabile all'url
````
<sito_elgg>/services/api/rest/json/?method=system.api.list
````
(per ottenere una visualizzazione nitida utilizzo `postman` in visualizzazione `pretty`).

>NB: la maggior parte dei metodi ritornano $.ajax(). Per non cadere in errore suggerisco l'uso di $.when().

In generale i metodi ritornano un oggetto secondo lo schema prestabilito da `Web Services`

|proprieta'|descrizione|
|----------|-----------|
|status (int)| `0` se non sono stati trovati errori, `-1` in caso contrario |
|message (str)|(opzionale) messaggio, in genere del `Web Service` |
|result (obj)| oggetto contenente la risposta. In genere questi contiene: |
|            | `response (bool)` , convalida di successo o insuccesso (stabilito secondo gli script sviluppati da noi di foowd)|
|            | `msg (str)`, messaggio d'aiuto per identificare eventuali errori |
|            | *ulteriori parametri relativi alla specifica richiesta verranno esplicati per ciascuna*|


**RICHIAMARE IL MODULO**
esempio:
````
<script>
require(['foowdServices', 'jquery'], function(serv, $){
	var obj = { offerId: 54, size: 'small' };
	$.when(serv.getPictureUrl(obj)).then(function(data){
                var url = data.result.picture;
		$('body').append('<img src="'+url+'"/>')
	})
</script>
````

#### Di seguito i principali metodi:

***

````
getPictureUrl(object context) - GET
````
ritorna un url da inserire come parametro `src` nel tag `<img src="...">`, pertanto a un'immagine sorgente.
**context:**

| specifica | descrizione |
|-----------|-------------|
| size (required)  | Dimensioni del crop: small - medium - big |
|userId  | Id Elgg dell'utente |
|offerId | Name of the person to be greeted by the API |
|type    | Se uso solo offerId non necessario, altrimenti avatar - profile |
| sub1   | Sottodirectory dopo type |
| COMBINAZIONI | { offerId , size } { userId , type , size } { userId , type , sub1 , size } |

|Risposta: | Proprieta' extra |
|----------|-----------------|
|result (obj) | oltre alle proprieta' specificate a inizio sezione : |
|       | `picture (str)` : url dell'immagine |

esempio:
````
<script>
require(['foowdServices', 'jquery'], function(serv, $){
	var obj = { offerId: 54, size: 'small' };
	$.when(serv.getPictureUrl(obj)).then(function(data){
                var url = data.result.picture;
		$('body').append('<img src="'+url+'"/>')
	})
</script>
````

***

````
getPicture(object context) - GET
````
come `getPictureUrl` , ma nel caso in cui l'immagine esiste, `result.picture` e' l'immagine come stringa, non il suo url.


***

````
getFriendsOf(string|number context) - POST - Return: object {status: # , result: {} }
````
questo metodo funziona solo per utenti loggati, e in ogni caso ritorna un oggetto con chiave `result`.


| specifica | descrizione |
|-----------|-------------|
|context | puo' essere una stringa o un numero contenente la `guid` lato elgg di un Utente. Se non specificato allora viene uilizzata la `guid` dell'utente loggato. |
|Risposta: | Proprieta' extra |
|result (obj) | oltre alle proprieta' specificate a inizio sezione : |
|       | `userId (num)` : id elgg dell'utente |
|       | `friends(array)`  : array contenente la lista di id elgg degli utenti amici |

esempio:
````
<script>
require(['foowdServices', 'jquery'], function(serv, $){
	$.when(serv.getFriendsOf()).then(function(data){
		var friends = data.restult.friends
                ...
                ...
	})
</script>
````