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

La creazione dell'ordine prevede le seguenti fasi e azioni:

1. Quando un utente preme la creazione dell'ordine e si prende carico della spedizione viene inviata un mail a tutti i gli utenti suoi amici che 
hanno data una preferenza per quel prodotto. le preferenze degli utenti coinvolti per quel prodotto passano in stato `in invio`

//TODO Inserire testo mail

2. Dall'invio della mail c'è un periodo di (**DA STABILIRE** per ora 24 ore ) in cui viene permesso all'utente di modificare la preferenza espressa.
Aumentandola e diminuendola 

3. Allo scadere del periodo l'ordine viene confermato, vengono rimosse le preferenze inserite passano in stato `inviate`.
Viene inviata una mail a tutti gli utenti che hanno ancora almeno una preferenza per quel prodotto, di conferma dell'onvio

//TODO inserire testo mail

Per ora:

**ANCHE SE, A FRONTE DI RIMOZIONE PREFERENZE PRIMA DELLA SCADENZA, NON VIENE RAGGIUNTA LA QUOTA MINIMA, L'ORDINE PASSA SEMPRE IN FASE 3**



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
generale di come è implmentata la piattafroma per dettagli tecnivi vedi [Tutorial Sviluppo](https://github.com/coder-molok/foowd_alpha2/wiki/Tutorial-Sviluppo)
La piattaforma è coposta da due moduli principali:

1. Il primo che implementa le funzionalità di base di creazione e gestione dell¿offerta
2. Il secondo basato su piattaforma open source ELGG che ha lo scopo di fornire il supporto per utenti  e gruppi. 



## Modulo gestione Offerta


Il modulo comprende una collezione di API per la gestione delle offerte e delle preferenze espresse su di esse.
Le API sono implementate  al di fuori del software ELG per renderle il più possibile modulare e in futuro integrabile con diversi tipi di client.
In particolare si basano su un database a esterno a quello di ELGG e forniriscono
delle funzionalità per gestire eseguire operazioni sulle offerte.

### Funzionalità per gestione delle offerte

Di seguito le funzionalità base per la gestione delle offerete e 


### Gestione utente

Nonostante per la gestione degli utenti ci si appoggia totalmente ad Elgg mantenimo una copia degli utenti inseriti in Elgg nel nostro DB.
Questo per due motivi

* diventa necessario legare alcune 



## Plugin Elgg

### Plug-in Offerte

### Plug-in Utenti

### Plug-in Theme





