---
title: Articoli
description: L'anagrafica degli articoli - descrizioni, prezzo, IVA, reparto, categoria, immagine, allergeni e traduzioni - anche senza collegamento, con sincronizzazione.
app: Cassa
percorso: Menu ▸ Articoli
pagina: ArticoliOfflinePage, ArticoloAnagPage, ArticoloNeiMenuPage, AllergeniArticoloPage, DescrizioniArticoloPage
---

# Articoli

Qui si crea e si modifica l'anagrafica degli articoli: tutto ciò che si vende, dal caffè alla
bistecca a peso. Ogni articolo ha descrizione, prezzo, aliquota IVA, reparto e categoria, e può
avere un'immagine, gli allergeni, gli ingredienti, le descrizioni in altre lingue e i colori del suo
tasto al banco, e dalla scheda si mette nei menu. La schermata funziona anche
quando la cassa non è collegata: le modifiche restano sul dispositivo e partono appena il
collegamento torna. La usa il titolare o il responsabile.

!!! info "In sintesi"

    - **Dove si trova:** Menu ▸ Articoli
    - **Chi la usa:** titolare / responsabile
    - **Disponibile anche su:** solo cassa

---

## A cosa serve

L'anagrafica articoli è la base di tutto il resto: per vendere un piatto al tavolo lo si mette in
una sezione del [Menu](menu.md); per venderlo al banco basta che sia in una categoria vendibile al
banco. Il prezzo che si scrive qui è quello di un **listino**: la sala del tavolo decide quale
listino si usa (vedi [Sale e tavoli](sale-e-tavoli.md)).

Esempio: il titolare aggiunge la «Tagliata di manzo» venduta a peso, prezzo 45 € al chilo, IVA 10%,
reparto CUCINA, categoria SECONDI, e le segna gli allergeni. In Comanda, toccandola, il cameriere
scrive il peso e la riga si calcola da sola.

## Prima di cominciare

- Le aliquote IVA, i reparti e le categorie in [Tabelle di base](tabelle-di-base.md) (si possono
  anche creare al volo dalla scheda dell'articolo).
- Per gli allergeni: l'elenco degli allergeni sull'impianto. Se è vuoto, il servizio carica da
  solo all'avvio i 14 allergeni del Regolamento UE 1169/2011, anche senza il gestionale Facile; un
  elenco che ha già almeno un allergene non viene toccato.
- Per le traduzioni: l'elenco delle nazioni caricato dal gestionale Facile.

## La schermata

### L'elenco degli articoli

![Articoli](../assets/img/cassa/articoli.png)

- **In alto, la fascia di stato**: un pallino (verde **Online**, giallo **Offline**), sotto il numero
  di modifiche non ancora inviate («Tutto sincronizzato», «1 modifica in attesa», «3 modifiche in
  attesa») e l'esito dell'ultima sincronizzazione. A destra il pulsante **Sincronizza**, la cui
  icona gira mentre la sincronizzazione è in corso.
- **Sotto**, la casella **Cerca per codice o descrizione** e il pulsante **+ Nuovo articolo**.
- **Al centro, la griglia** con le colonne **CODICE**, **DESCRIZIONE**, **FOTO**, **MENU** e **STATO**; in
  **FOTO** l'icona dell'immagine dice che l'articolo ha la foto (con il mouse sopra, *L'articolo ha
  la foto*), anche senza collegamento; nella colonna **STATO** compare **In attesa** per gli
  articoli modificati e non ancora inviati. Gli articoli sono
  in ordine di codice (i codici numerici in ordine di valore: 9 prima di 100); con una ricerca, in
  ordine di pertinenza (prima il codice uguale, poi i codici che cominciano così, poi le
  descrizioni).
- **In fondo**, i numeri di pagina. La griglia non scorre: ogni pagina contiene le righe che entrano
  nello schermo.

Se non c'è nulla compare *Nessun articolo in cache* (o *Nessun articolo per «…»* durante una
ricerca) con «Modifica la ricerca oppure aggiungi un nuovo articolo.».

Toccando una riga si apre la scheda dell'articolo. Toccando l'icona nella colonna **MENU** (con il
mouse sopra, *In quali menu sta, e aggiungilo a una sezione*) si apre direttamente la pagina
[Nei menu](#la-pagina-nei-menu) di quell'articolo.

### La scheda dell'articolo

![Scheda articolo](../assets/img/cassa/articoli-scheda.png)

Ha per titolo il codice dell'articolo (**Nuovo articolo** per uno nuovo, **Copia di …** per una
copia) ed è su tre colonne, senza scorrere:

- a sinistra **Articolo** (codice e descrizioni) e **Prezzo e banco**;
- al centro **Classificazione** (IVA, reparto, categoria) e **Tasto al banco**;
- a destra **Immagine** e **Al cliente e nei menu** (allergeni, ingredienti e lingue, menu).

In fondo: **Elimina** e **Duplica** a sinistra, **Annulla** e **Salva** a destra. Appena cambi
qualcosa, accanto ad **Annulla** compare il pallino arancio con *modifiche non salvate*.

![Allergeni](../assets/img/cassa/articoli-allergeni.png)

![Descrizioni e ingredienti](../assets/img/cassa/articoli-descrizioni.png)

## Campi e indicatori

**Articolo**

| Elemento | Descrizione |
|---|---|
| **Codice \*** | Obbligatorio. Si scrive solo alla creazione; poi non si cambia più. Mentre scrivi la cassa controlla che non sia già usato: se lo è compare in rosso *Codice non disponibile: «…» esiste gia' in anagrafica.* e **Salva** resta spento. |
| **Descrizione \*** | Obbligatoria. Il nome dell'articolo, in maiuscolo. È anche il nome sul tasto al banco. |
| **Descrizione 2** | Facoltativa, in maiuscolo. |

**Prezzo e banco**

| Elemento | Descrizione |
|---|---|
| **Listino** | Il listino del prezzo mostrato sotto, scelto con la [ricerca a tendina](#la-ricerca-a-tendina). Si propone il listino 1; scelto un altro listino il prezzo si ricarica. Se il listino non c'è, dalla tendina lo crei (**Crea listino «…»**). |
| **Venduto a peso** | Bistecche, pesce: in comanda si digita il peso. |
| **Prezzo** / **Prezzo al chilo** | Il prezzo nel listino scelto, a porzione oppure al chilo se l'articolo è venduto a peso. Anche su un articolo nuovo il prezzo scritto si salva insieme all'articolo, al primo salvataggio. |
| **Posizione in PREFERITI** | Il posto dell'articolo nella tessera PREFERITI della [Vendita al banco](vendita-al-banco.md). Vuoto: l'articolo non c'è. |
| **Posizione IN EVIDENZA** | Il posto nella tessera IN EVIDENZA. Vuoto: l'articolo non c'è. |

**Classificazione**

| Elemento | Descrizione |
|---|---|
| **IVA** | L'aliquota IVA. Decide anche su quale reparto della stampante fiscale esce la riga dello scontrino. |
| **Reparto** | Il reparto dell'articolo. |
| **Cat. merceologica** | La categoria merceologica (es. PRIMI, VINI): decide le statistiche e se l'articolo si vede al banco. |

Tutti e tre si scelgono con la [ricerca a tendina](#la-ricerca-a-tendina), e dalla tendina si crea
anche una voce nuova senza lasciare la scheda. Per l'IVA, toccato **Crea aliquota IVA «…»**, la
tendina chiede **Aliquota %** e **Rep. cassa 1-99** (il reparto del registratore telematico su cui
esce la riga di scontrino) e si conferma con **Crea**. Il codice della nuova voce è il primo libero;
la voce creata risulta subito scelta. Per un articolo nuovo IVA, reparto e categoria si propongono
uguali a quelli dell'ultimo articolo salvato su questa cassa.

**Tasto al banco** — come appare l'articolo nella [Vendita al banco](vendita-al-banco.md); si salva
con **Salva**. La stessa card c'è sulla categoria, in [Tabelle di base](tabelle-di-base.md).

| Elemento | Descrizione |
|---|---|
| Anteprima | Il tasto del banco in piccolo: nome, prezzo, colori e foto. Va a capo e taglia il nome come al banco. |
| **Automatico** / **Su misura** | Il modo di scegliere i colori. In **Automatico** un colore fa il tasto intero: la cassa ne ricava la sfumatura e il testo bianco o nero, quello che si legge meglio; accanto all'anteprima una frase dice cosa succede. **Su misura** si scelgono i tre colori uno alla volta. La scheda si apre su **Su misura** quando i colori del tasto non vengono da un colore della tavolozza (per esempio sono stati scelti a mano o nel gestionale Facile). |
| Tavolozza | I colori da toccare. Il primo quadratino, bianco e barrato, è «nessun colore»: il tasto torna bianco come gli altri. Il colore in uso ha il bordo arancio. |
| **Sopra** / **Sotto** / **Testo** | Solo in **Su misura**: i tre colori del tasto (la sfumatura dall'alto in basso e il nome), ognuno col suo campione e il codice. Tocca quello da cambiare, poi un colore della tavolozza oppure scrivi il codice. |
| Codice del colore | Solo in **Su misura**: il codice (es. #1F6F78) del colore scelto fra **Sopra**, **Sotto** e **Testo**. Si applica con Invio, uscendo dalla casella o con **Salva**; un codice non valido non cambia niente. |
| **Tinta unita** | Solo in **Su misura**: sopra e sotto dello stesso colore; **Sopra** diventa **Sfondo** e **Sotto** sparisce. |
| *Si legge bene* / *Si legge poco* / *Non si legge* | Solo in **Su misura**: se il nome si legge sul fondo scelto (verde, giallo, rosso). È un avviso: salvare si può comunque. |
| **Solo l'immagine** | Al banco si vede la foto, senza il nome. Si accende solo se l'articolo ha la foto; senza foto è spento e accanto c'è scritto *serve una foto dell'articolo*. |

Se non tocchi i colori, al salvataggio restano esattamente quelli che c'erano, anche quelli scritti
dal gestionale Facile.

**Immagine**

| Elemento | Descrizione |
|---|---|
| Anteprima | La foto, grande quanto la colonna, oppure *Nessuna immagine per questo articolo.* Su un articolo nuovo: *Bisogna salvare prima: la foto si aggancia al codice dell'articolo.* Massimo 5 MB. Sotto, sempre: *La foto si salva subito, senza Salva.*; dopo **Scegli immagine** o **Rimuovi** compare per qualche secondo **Foto salvata.** o **Foto tolta.** |

**Al cliente e nei menu** — su un articolo nuovo è spenta, con la scritta «Bisogna salvare prima: si
agganciano al codice dell'articolo.» Ogni riga apre una pagina e a destra ne riassume il contenuto.

| Elemento | Descrizione |
|---|---|
| **Allergeni** | Gli allergeni segnati (al più tre nomi, poi *+N*), oppure *nessuno*. Apre la pagina degli allergeni. |
| **Ingredienti e lingue** | Le lingue in cui c'è la descrizione, oppure *solo italiano*. Apre la pagina **Descrizioni e ingredienti**. |
| **Nei menu** | In quante sezioni dei menu sta l'articolo (*1 sezione*, *3 sezioni*), oppure *in nessun menu*. Apre la pagina [Nei menu](#la-pagina-nei-menu). |

**Pagina degli allergeni** — titolo: la descrizione dell'articolo

| Elemento | Descrizione |
|---|---|
| **Allergeni (Reg. UE 1169/2011)** | Una tessera per allergene. «Tocca un allergene per cambiarne lo stato: non contiene -> contiene -> tracce.» Sotto il nome la tessera dice sempre lo stato: **non contiene**, **contiene** (arancione) o **tracce** (ambra). |
| Conteggio e riepilogo | Quanti allergeni ci sono in elenco (es. «14 allergeni in elenco») e il riassunto: «Contiene: …  ·  Tracce di: …» oppure «Nessun allergene segnalato per questo articolo.» |

**Pagina Descrizioni e ingredienti** — «Per l'italiano qui ci sono ingredienti e descrizione estesa:
nome e descrizione restano quelli dell'anagrafica articolo.»

| Elemento | Descrizione |
|---|---|
| Lingua | Una scheda per lingua, intestata con codice e nome della nazione (es. «EN — INGHILTERRA»), con il pulsante **Rimuovi**. Senza lingue: *Nessuna traduzione per questo articolo. Usa «Aggiungi lingua» qui sotto.* |
| **Descrizione** / **Descrizione 2** | Il nome nella lingua scelta; la seconda è facoltativa. |
| **Ingredienti** | Al più 499 caratteri. «Separali con la virgola: «Mozzarella, pomodoro, basilico».» |
| **Descrizione estesa** | La descrizione lunga del piatto. |
| **Aggiungi lingua** | [Ricerca a tendina](#la-ricerca-a-tendina) («scrivi la lingua o il paese»): la lingua scelta si aggiunge come nuova scheda. Le lingue già presenti e l'italiano non ci sono. |

#### La pagina Nei menu

![Nei menu](../assets/img/cassa/articoli-nei-menu.png)

In alto il nome dell'articolo e dove sta già: «Gia' in: Pranzo › Pizze · Cena › Pizze» oppure «Non
e' ancora in nessun menu.» Sotto, tre colonne:

| Elemento | Descrizione |
|---|---|
| **Menu** | I menu dell'impianto; quelli spenti hanno la pastiglia **spento**, quelli dove l'articolo c'è già dicono *gia' in 1 sezione* / *gia' in N sezioni*. Senza menu: «Nessun menu: si creano da Menu, nel menu laterale.» |
| **Sezioni** | Le sezioni del menu toccato, con le sottosezioni rientrate; un segno di spunta su quelle dove l'articolo c'è già. «Questo menu non ha sezioni.» se è vuoto. |
| **Come ci va** | Prima di scegliere: «Scegli il menu e poi la sezione in cui metterlo.» Su una sezione dove c'è già: «C'e' gia'. Supplemento, centro e opzioni si cambiano dalla composizione del menu.» Altrimenti, sotto **In** il percorso della sezione, e i campi qui sotto. |
| **Supplemento** | Quanto si aggiunge al prezzo di listino in quella sezione; sotto, *Prezzo di listino € …* oppure *Nessun prezzo in listino*. |
| **Centro di produzione** | Dove esce il piatto. «Nessun centro = non viene stampato in cucina.» |
| **Opzioni** | **Attivo**, **Consigliato**, **Dal telefono**, **Dal kiosk**. «Spento resta nel menu ma non si sceglie. Telefono e kiosk: si ordina da li'. Consigliato: proposto prima dell'invio.» |

In fondo **Chiudi** torna alla scheda e **Aggiungi** mette l'articolo nella sezione: sotto compare
*Aggiunto in …* e la sezione prende la spunta. Puoi aggiungerlo subito ad altre sezioni.

## Pulsanti e comandi

| Comando | Effetto |
|---|---|
| **Sincronizza** | Invia al servizio le modifiche in attesa e rilegge l'elenco. |
| **+ Nuovo articolo** | Apre una scheda vuota. |
| **Salva** | Salva l'articolo (con prezzo e colori del tasto, se sono cambiati). È spento finché manca la descrizione o, su un articolo nuovo, il codice o se il codice è già usato. Su un articolo nuovo la scheda resta aperta e si sbloccano immagine e **Al cliente e nei menu**; su uno esistente si torna all'elenco. |
| **Annulla** | Torna all'elenco senza salvare. |
| **Duplica** | Apre una scheda nuova (**Copia di …**) con i dati dell'articolo; scrivi il nuovo codice e salva. Al salvataggio vengono copiati anche prezzo, immagine, allergeni e traduzioni. |
| **Elimina** | Elimina l'articolo, dopo conferma. |
| **Scegli immagine** / **Rimuovi** | Carica una foto dal dispositivo / toglie la foto (dopo conferma). L'immagine si salva subito, senza **Salva**, e il segno nella colonna **FOTO** dell'elenco si aggiorna. Su Windows la finestra dei file si apre nella cartella dell'ultima immagine scelta, la prima volta in **Immagini**. |
| **Automatico** / **Su misura**, tavolozza, **Tinta unita**, **Solo l'immagine** | Vedi **Tasto al banco** sopra. |
| Tocco su un allergene | Ne cambia lo stato. **Salva** registra e torna alla scheda; **Annulla** torna senza registrare. |
| **Rimuovi** (lingua) | Toglie la lingua; la cancellazione avviene con **Salva**. |

### La ricerca a tendina

Le caselle che scelgono una voce da un elenco (**Listino**, **IVA**, **Reparto**, **Cat.
merceologica**, **Aggiungi lingua** e, nelle altre schermate, articoli, listini, categorie,
aliquote, registri e depositi) funzionano tutte allo stesso modo:

- a sinistra il codice della voce scelta, poi la descrizione e la freccia;
- toccando la casella si apre sotto la tendina con le voci; scrivendo, la tendina si restringe
  (prima il codice uguale, poi le voci che iniziano così, poi quelle che contengono il testo, che è
  evidenziato in arancio). Se nulla corrisponde compare *Nessun risultato per «…».*;
- tocca una voce per sceglierla; con la tastiera, frecce su e giù per muoversi, Invio per
  scegliere, Esc per chiudere senza cambiare;
- dove si può creare la voce, se quello che hai scritto non c'è compare l'ultima riga **Crea …
  «…»** (es. **Crea listino «TERRAZZA»**): la voce nuova si crea col nome scritto e risulta subito
  scelta.

Gli articoli si cercano fra quelli che la cassa ha sul dispositivo e, con la rete, anche sul
servizio; la tendina ne mostra al più 50: scrivi di più per restringere.

## Come si fa

### Aggiungere un articolo

1. Tocca **+ Nuovo articolo**.
2. Scrivi **Codice \*** e **Descrizione \***.
3. Controlla **IVA**, **Reparto** e **Cat. merceologica** (sono proposti quelli dell'ultimo articolo).
4. Scrivi il **Prezzo**.
5. Tocca **Salva**. La scheda resta aperta e si accendono l'immagine e **Al cliente e nei menu**.
6. Se serve, aggiungi immagine, allergeni, ingredienti e traduzioni.
7. Per venderlo al tavolo tocca **Nei menu** e mettilo in una sezione (vedi sotto).

### Cambiare il prezzo in un listino diverso

1. Tocca l'articolo nell'elenco.
2. Tocca la casella **Listino** e scegli il listino nella tendina.
3. Il prezzo si ricarica: scrivi il nuovo prezzo.
4. Tocca **Salva**.

### Mettere l'articolo in un menu

1. Apri l'articolo e tocca **Nei menu** (oppure, nell'elenco, l'icona nella colonna **MENU**).
2. Tocca il menu nella colonna **Menu**.
3. Tocca la sezione nella colonna **Sezioni**.
4. Se serve, scrivi il **Supplemento**, scegli il **Centro di produzione** e le **Opzioni**.
5. Tocca **Aggiungi**. Compare *Aggiunto in …* e in alto il riepilogo lo elenca.

### Dare un colore al tasto al banco

1. Apri l'articolo.
2. Nella card **Tasto al banco**, con **Automatico** acceso, tocca un colore. L'anteprima mostra il
   tasto.
3. Per scegliere i colori a mano tocca **Su misura**, poi **Sopra**, **Sotto** o **Testo** e un
   colore (o scrivi il codice). Guarda che dica *Si legge bene*.
4. Tocca **Salva**.

### Segnare gli allergeni

1. Apri l'articolo e tocca **Allergeni**.
2. Tocca ogni allergene finché non mostra lo stato giusto (**contiene** o **tracce**).
3. Controlla il riepilogo in alto.
4. Tocca **Salva**. Si torna alla scheda.

### Lavorare senza collegamento

1. Modifica o aggiungi gli articoli come al solito e tocca **Salva**.
2. Compare *Salvato in locale. Verra' sincronizzato quando torna la connessione.*; nell'elenco la
   riga mostra **In attesa** e la fascia in alto conta le modifiche in attesa.
3. Quando la rete torna la sincronizzazione parte da sola; puoi anche toccare **Sincronizza**.
4. A sincronizzazione riuscita la fascia dice «Tutto sincronizzato».

## Controlli e messaggi

| Messaggio | Causa | Cosa fare |
|---|---|---|
| *Il codice articolo e' obbligatorio.* | Articolo nuovo senza codice. | Scrivi il codice. |
| *La descrizione e' obbligatoria.* | Descrizione vuota. | Scrivi la descrizione. |
| *Codice non disponibile: «…» e' gia' usato da un altro articolo. Scegline un altro.* | Il codice è stato preso nel frattempo (anche da un'altra postazione). | Scegli un altro codice. |
| *Offline: la disponibilita' del codice e' verificata solo sulla cache locale.* | Senza rete la cassa controlla il codice solo fra gli articoli che ha sul dispositivo. | Verifica il codice appena torna la rete. |
| *Salvato in locale. Verra' sincronizzato quando torna la connessione.* | Salvataggio senza rete. | Nessuna azione: partirà da solo. |
| *Salvato in locale, ma la sincronizzazione e' fallita: …* / *Prezzo salvato in locale, ma la sincronizzazione e' fallita: …* | Il servizio ha rifiutato l'articolo o il prezzo, o non risponde. | Leggi il motivo, correggi e tocca **Sincronizza**. |
| **Elimina articolo** — *Eliminare l'articolo "…"?* (senza rete: *… Verra' applicato appena torna la connessione.*) | Hai toccato **Elimina**. | **Elimina** o **Annulla**. |
| *Eliminazione salvata in locale. Verra' applicata quando torna la connessione.* | Eliminazione senza rete. | Nessuna azione. |
| *Eliminazione non riuscita: …* | Il servizio ha rifiutato l'eliminazione. | Leggi il motivo. |
| *Niente da sincronizzare.* / *Sincronizzati N articoli.* / *Sincronizzati N, falliti M.* | Esito di **Sincronizza** (nella fascia in alto). | Se ci sono falliti, compare anche l'errore con l'elenco. |
| *Alcuni articoli non sono stati sincronizzati: …* | Una parte delle modifiche è stata rifiutata. | Correggi gli articoli indicati e risincronizza. |
| *Salva prima l'articolo: …* (gli allergeni / le traduzioni / l'immagine si agganciano al suo codice; nei menu entra col suo codice; si duplica una scheda che esiste) | Azione su un articolo non ancora salvato. | Tocca **Salva**. |
| *Il supplemento deve essere un numero.* | Pagina **Nei menu**, **Aggiungi** con un supplemento non valido. | Correggi il supplemento. |
| *Impossibile leggere i menu.* / *Impossibile aggiungere l'articolo alla sezione.* | Pagina **Nei menu**: il servizio non risponde o rifiuta. | Controlla il collegamento e riprova. |
| *Impossibile creare il listino.* | **Crea listino «…»** dalla tendina non è riuscito. | Riprova, o crea il listino in [Tabelle di base](tabelle-di-base.md). |
| *Articolo duplicato, ma non e' stato possibile copiare: … Il resto c'e'.* | Immagine, allergeni o traduzioni non copiati. | Aggiungili a mano sulla copia. |
| *L'articolo da duplicare non esiste piu'.* / *Articolo non trovato.* | L'articolo è stato eliminato nel frattempo. | Torna all'elenco. |
| *Immagine troppo grande (… MB): il limite e' 5 MB.* | Foto oltre 5 MB. | Riduci la foto. |
| **Rimuovi immagine** — *Togliere l'immagine dall'articolo "…"?* | Hai toccato **Rimuovi**. | **Rimuovi** o **Annulla**. |
| *L'aliquota dev'essere una percentuale fra 0 e 100.* | **Crea aliquota IVA «…»** dalla tendina. | Correggi l'aliquota. |
| *Il reparto cassa dev'essere un numero da 1 a 99: e' il reparto del registratore su cui esce la riga di scontrino (alcune stampanti ne hanno meno).* | **Crea aliquota IVA «…»** dalla tendina. | Scrivi un reparto da 1 a 99 che la tua stampante fiscale abbia. |
| *L'elenco allergeni non e' stato ancora caricato su questo impianto.* | Mancano gli allergeni sull'impianto. | L'elenco (i 14 allergeni di legge) lo carica il servizio da solo, al suo avvio, quando è vuoto: fai riavviare il servizio. Se resta vuoto, sull'archivio manca la tabella degli allergeni: va aggiornato l'archivio con Facile, poi si riavvia il servizio. Dalla cassa l'elenco non si carica. |
| *Alcuni allergeni non sono stati salvati: …* | Il servizio ha rifiutato una parte delle modifiche. | Riprova. |
| *L'elenco nazioni non e' caricato su questo impianto: caricalo da Facile, altrimenti non c'e' nessuna lingua da scegliere.* / *L'elenco nazioni e' vuoto su questo impianto: va caricato da Facile.* | Mancano le nazioni. | Caricale dal gestionale Facile. |
| *Non c'e' nessun'altra lingua da aggiungere per questo articolo.* | Tutte le lingue sono già presenti. | — |
| *Alcune descrizioni non sono state salvate: …* | Il servizio ha rifiutato una parte delle traduzioni. | Riprova. |
| *Impossibile caricare gli articoli.* / *Impossibile creare la voce.* / *Impossibile salvare l'immagine dell'articolo.* / *Impossibile rimuovere l'immagine dell'articolo.* / *Impossibile caricare gli allergeni.* / *Impossibile caricare le descrizioni tradotte.* / *Impossibile caricare le categorie merceologiche. (…)* | Il servizio non risponde o rifiuta l'operazione. | Controlla il collegamento e riprova. |
| *Nessun risultato per «…».* / *Elenco vuoto.* | La tendina non trova nulla, o l'elenco è vuoto. | Cambia la ricerca, oppure crea la voce con **Crea …** dove c'è. |

## Note

- **Online** vuol dire che il dispositivo ha una rete, anche solo quella del locale: non garantisce
  che il servizio risponda. Se il servizio non risponde l'articolo resta **In attesa**.
- Senza ricerca l'elenco mostra gli articoli che la cassa ha già sul dispositivo (all'apertura, con
  la rete, ne rilegge i primi 500 dal servizio). Per trovare un articolo che non compare, cercalo:
  con la rete la ricerca interroga anche il servizio.
- Se lo stesso articolo viene modificato su due casse senza collegamento, vale l'ultima modifica
  inviata, senza avvisi.
- Immagine, allergeni e traduzioni **non** funzionano senza collegamento: si salvano direttamente
  sul servizio. La foto dell'articolo è anche quella del piatto sul kiosk.
- L'eliminazione non cancella davvero l'articolo: lo segna come eliminato, e sparisce dagli elenchi.
- Gli articoli creati dalla cassa per vendere i menu interi non compaiono in questo elenco.
- Gli articoli si mettono nei menu anche dalla composizione del [Menu](menu.md); dalla scheda
  dell'articolo si aggiungono soltanto: supplemento, centro e opzioni di una sezione dove l'articolo
  c'è già si cambiano dal menu.
- Gli allergeni si consultano in [Comanda](comanda.md) e possono comparire nel
  [sito del menu](sito-menu.md).

## Vedi anche

- [Tabelle di base](tabelle-di-base.md)
- [Menu](menu.md)
- [Sale e tavoli](sale-e-tavoli.md)
- [Vendita al banco](vendita-al-banco.md)
- [Disponibilità](disponibilita.md)
- [Sito del menu](sito-menu.md)
