# Sviluppo e Aggiornamento

una volta completati gli step preliminari del [Tutorial Sviluppo](Tutorial-Sviluppo) il lavoro degli sviluppatori consta di due fasi

* modificare il codice di propria competenza e committare i cambiamenti
* aggiornare la vps



## Modifica Codice

per quanto concerne i [Moduli Elgg](../tree/master/mod_elgg) al fine di semplificare il codice si e' scelto di usare dei compilatori per la generazioni di alcuni files di estensione specifica.

Ciascun compilatore ed eventuali suoi plugin sono installabili via `npm` e per rendere agile il lavoro si suggerisce vivamente di installarli globalmente con l'opzione `-g`:

`npm install <nome_package> -g`


In dettaglio:


#### Stylus

`npm install -g stylus nib rupture jeet`

preprocessore per fogli di stile.

compila i files `*.styl` per creare uno o piu `*.css`

#### Handlebars

`npm install -g stylus nib rupture jeet`

genera templates javascript.

Compila i files `*.handlebars` per creare uno o piu `*.js` in versione **AMD**

#### Coffee-Script

`npm install -g coffee-script`

preprocessore per generare files javascript; impiegato perche' automatizza il falso impiego di classi javascript.

compila i files `*.coffee` per creare uno o piu `*.js`


### Task

ciascuno di questi compilatori offre delle interessanti opzioni, come ad esempio il monitoraggio per l'autocompilazione: opzione `watch`. Allo sviluppatore la scelta su come impiegare questi strumenti.

Per fare in modo che ciascuno sviluppatore possa opportunamente compilare files presenti in plugin non di sua competenza, in ciascun folder e' stato inserito uno script nominato `foowdTask.sh` (deve avere i permessi d'esecuzione)(es. [foowdTask di foowd_theme](../tree/master/mod_elgg/foowd_theme/foowdTask.sh). I task ivi presenti sono molto intuitivi, ma tra tutti il piu importante e' il task `updateAll`, lanciabile mediante il comando

`./foowdTask updateAll`

Ciascun Sviluppatore **DEVE** inserire in questo task tutti i comandi necessari alla generazione dei files del plugin. In questo modo se ad esempio devo aggiornare il plugin `foowd_theme` senza averci mai lavorato, so che mi basta svolgere le azioni

````
cd <foowd_theme path>
./foowdTask.sh updateAll
````

ed avro' aggiornato tutto. E' compito dello sviluppatore mantenere aggiornato questo script.




Aggiornamento VPS
==================

per aggiornare tutto il codice in sostanza bisogna:

1. aggiornare il repository git
2. copiare i files negli opportuni path impostando i permessi necessari
3. eseguire tutti i comandi necessari alla generazione dei files relativi ai compilatori
    - composer
    - propel
    - stylus
    - handlebars
    - coffee-script

anche in questo caso sara' lo sviluppatore a scegliere come effettuare queste procedure. Uno script di riferimento per l'automatizzazione di queste procedure e'

[foowdSynch.sh](../blob/master/script/foowdSync.sh)

questo particolare esempio dovrebbe essere lanciato da dentro la directory del repository.

In aggiunta potrebbe essere necessario impostare i permessi dei files: anche in questo caso uno script di riferimento e'

[set_www_perm.sh](../blob/master/script/set_www_perm.sh)

>NB:
>
>il file foowdSynch.sh chiama indirettamente gli script di stylus, handlebar e coffee-script: se l'utente non ha gli adeguati permessi, questi potrebbero fallire nel tentativo di generazione e salvataggio degli otuput.
>
>Per ovviare a questo vi sono due strade
>
>1. aggiungere "sudo" all'interno di ciascun "foowdTask.sh", e dare i permessi di sudo via `sudoers` ai binari di compilazione
>2. eseguire direttamente gli script con `sudo`, ad esempio `sudo foowdSync.sh`, impostando opportunamente i permessi di questi via `visudo` (ad esempio aggiungendo la riga `user host=(root) NOPASSWD:<abs path of foowdSync.sh>`)