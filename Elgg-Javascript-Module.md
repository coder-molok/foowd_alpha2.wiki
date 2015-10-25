# Javascript - Elgg Modules

In Elgg il caricamento dei moduli avviene principalmente tramite `require`.
Nel corso dello sviluppo tra i moduli creati quelli di carattere piu' generale vengono qui esplicati per semplicita' e promemoria.

## SERVICES

* script - path: `foowd_utility/js/foowd-services.js`
* nome modulo require: `foowdServices`

questo modulo funge da ponte con le chiamate `REST` implementate grazie al plugin di ELGG `Web Services`.
Una lista delle chiamate disponibili a tale servizio e' visualizzabile all'url
````
<sito_elgg>/services/api/rest/json/?method=system.api.list
````
(per ottenere una visualizzazione nitida utilizzo `postman` in visualizzazione `pretty`).

>> NB: la maggior parte dei metodi ritornano $.ajax(). Per non cadere in errore suggerisco l'uso di $.when().



#### Di seguito i principali metodi:

* **getPictureUrl(obj)** , ritorna un url da inserire come parametro `src` nel tag `<img src="...">`, pertanto a un'immagine sorgente.

obj e' un oggetto che puo' contenere le seguenti combinazioni di proprieta': ... ancora da terminare ...
