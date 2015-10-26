# Foowd Platform

## Offerte 

Tutte le operazioni si svolgono intorno all'offerta . 
L'offerta viene creata da un utente produttore. L'offerta ha una quantita minima per permettere la ordine con invio. 
Una quantita massima inviabile.
La quantità massima cioè la disponibilità di prodotto, se le *preferenze* per l'offerta raggiungono il massimo, nessun utente potrà più visualizzare la tale offerta né quindi inserire una preferenza per quel prodotto.

Ad ogni offerta e' possibile associare N tags utili alla ricerca.

### Ciclo di vita offerta
vedi 1
Creata-> Pubblicata  -> Chiusa -> Storico

 *Da decidere: il criterio di passaggio di stati, azioni applicabili sullo stato*


## Preferenze 

Ogni utente puo esprimere una preferenza per un offerta.
Le preferenze sono espresse indicando da una a n quote. La *quota* e' la quantita' minima divisibile di prodotto. Per inviare l'ordine si deve arrivare ad un numero di quote minimo, suddiviso in una o piu preferenze.

Per ogni offerta la Quantità minima e massima sarabbo quindi multipli del valore inserito in quota.

## Creazione Ordini

Per ora la creazione dell'ordine si limita alla comunicazione tramite mail dell'invio dell'ordine del produttore agli interessati.

Quando un utente raggiunge la quota minima insieme ai propri amici puo richiedere la spedizione e diventa capo gruppo.
Vedi [Amici](#amici)

Condizioni Preliminari:

1. Minimo raggiunto
Il bottone di chiusura ordine compare in corrispondenza del prodotto per il quale si raggiunge il minimo richiesto per un ordine, il conto va fatto sommando le preferenze dello stesso prodotto espresse da tutti i propri amici diretti.
2. Indirizzo di spedizione presente
Il bottone NON appare se l'utente non ha specificato l'indirizzo di domicilio (TODO: mostrare un "!" al posto del "+" corredato da un messaggio al click/al passaggio del mouse che dichiari questa mancanza)
3. Conferma della presa di responsabilità
Alla pressione del bottone, mostrare una richiesta di conferma che avvisa che, procedendo con "ok", si accetta di ricevere a casa il pacco e occuparsi di pagarlo (raccogliendo eventualmente i soldi dagli altri partecipanti, se ci sono)


Alla pressione del bottone vengono eseguiti i punti 1, 2 e pianificati i successivi a 24 ore.

1. mail al capogruppo: 

> "Gentile Utente, grazie della disponibilità a ricevere. GNelle prossime 24 ore i membridel gruppo potranno ancora aggiustare le proprie preferenze. Alla fine riceverai conferma e dettagli dell'ordine inviato al produttore.". 

In calce alla mail occorre inserire tutti i disclaimer che specificano chi sono i soggetti coinvolti nell'ordine, che l'ordine dipende in toto dalla accettazione del produttore che dovrà confermare la richiesta e ci sollevano da problemi riguardanti il pagamento, il prodotto, il trasporto, ecc.
 le preferenze degli utenti coinvolti per quel prodotto passano in stato `pending`, gli utenti che hanno espresso precedentemente la preferenza possono collegarsi per aggiungere o rimuovere una preferenza.


2. mail ad altri membri del gruppo:

> "Gentile utente, sei parte di un gruppo con invio merce a breve! Stai ordinando: [elenco prodotti e quantità]. Collegati se intendi modificare le quantità dell'ordinazione."

In calce alla mail occorre inserire tutti i disclaimer che specificano che l0ordine partirà comunque in 24 ore, che le preferenze espresse al momento dell'ordine (allo scadere delle 24 ore) sono vincolanti, che riducendo in qualunque misura il numero di pezzi ordinati l'ordine intero potrebbe saltare per via degli accordi col produttore, chi sono i soggetti coinvolti nell'ordine e ci sollevano da problemi riguardanti il pagamento, il prodotto, il trasporto, ecc.

3. Allo scadere del periodo l'ordine viene confermato, vengono rimosse le preferenze inserite passano in stato `solved`. Parte una mail a TUTTI (ogni membro del gruppo e il produttore) con oggetto "Riepilogo Ordine", con dettaglio del prodotto e l'elenco di tutti i partecipanti con numero quote ordinate, i parziali di spesa, il totale, e coi riferimenti del membro che pagherà/riceverà il pacco e del fornitore (con le info per il pagamento).



## Produttore 


## Gruppi


Lo scopo del gruppo e' quello di permettere l'organizzazione per la ordine.
Alla creazione dell'offerta viene creato un gruppo corrispondente non acora attivos
*La ordine è gli utenti del gruppo (inseriti nel gruppo per la preferenza) possono inserirsi per la quantita inserita nella preferenza o anche per meno.* (Vedi 4)
Fino a quando l orine non e' ancora stato creato gli utenti si aggiungono e si tolgono e possono modificare la quantita.
Una volta conluso si invia l'ordine la ordine passa in stato Concluso e si inibisce la possibilità di togliersi e inserirsi.


I gruppi vengono creati  cercando di aggragare utenti localmente vicini che hanno espresso preferenze sufficienti a creare un ordine per piu di un offerta.
Per ogni offerta possono essere creati N gruppi. Ogni gruppo puo fare riferimento a piu di un offerta. Ogni gruppo puo arrivare ad una solo ordine. 


Per ora l'idea è di creare un'unico gruppo automaticamente riferito ad una sola offerta:
arrivati ad un numero minimo di preferenze (*da definire algoritmo per il calcolo di questo minimo*) per un offerta viene attivato il gruppo corrispondete gruppo che sara visibile solo a tutti gli utenti che hanno espresso preferenza.


Ogni gruppo deve eleggere un capo gruppo che si occupa della spedizione.
Il capogruppo viene proposto già dal sistema, resta modificabile.

## Amici

Grazie al plugin di elgg [Friend Request](https://elgg.org/plugins/384965) le amicizie di Elgg funzionano con il meccanismo delle amicizie di facebook. Non ci sono follwers come prevede di base Elgg, ma il rapporto è biunivoco se la tua amicizia viene accettata automaticamente chi ti accettà è tuo amico.


I collegamenti di amicizia tra utenti Elgg vengono usati per creare gruppi tra utenti amici che hanno espresso la stessa preferenza.
In pratica un offerta per cui le preferenze proprie insieme a quelle dei propri amici raggiungono la quantità minima, si puo inviare l'orgine.
Vedi [Creazione Ordini](#creazione-ordini)



# Struttura Piattaforma


Di seguito la descrizione tecnica della struttura della piattaforma, le informazioni contenute in questa pagina non sono per dare un idea
generale di come è implmentata la piattafroma.
La piattaforma è coposta da due moduli principali:

1. Il primo che implementa le funzionalità di base di creazione e gestione dell¿offerta
2. Il secondo basato su piattaforma open source ELGG che ha lo scopo di fornire il supporto per utenti  e gruppi. 





## Modulo gestione Offerta


Il modulo comprende una collezione di API per la gestione delle offerte e delle preferenze espresse su di esse.
Le API sono implementate  al di fuori del software ELG per renderle il più possibile modulare e in futuro integrabile con diversi tipi di client.
In particolare si basano su un database a esterno a quello di ELGG e forniriscono
delle funzionalità per gestire eseguire operazioni sulle offerte.

### Struttura Database

[Struttura Database](OfferteDB.pdf)


### Funzionalità per gestione delle offerte

Di seguito le funzionalità base per la gestione delle offerete 

### Gestione utente

Nonostante per la gestione degli utenti ci si appoggia totalmente ad Elgg mantenimo una copia degli utenti inseriti in Elgg nel nostro DB.
Questo per due motivi

* diventa necessario legare alcune 



## Plugin Elgg

### Plug-in Offerte

### Plug-in Utenti

### Plug-in Theme




