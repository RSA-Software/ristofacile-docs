---
title: Gratta e Vinci
description: Vendere i Gratta e Vinci con il lettore di codici a barre e pagare le vincite al banco, anche insieme a un acquisto, con il prelievo sul registratore e la chiusura di cassa che le conta.
app: Cassa
percorso: Menu ▸ Vendita ▸ Mappa della sala ▸ Vendita al banco ▸ FUNZIONI ▸ PAGA VINCITE
pagina: BancoPage (finestra Paga vincite), ContoPage (incasso del banco)
---

# Gratta e Vinci

Nel bar-tabacchi la cassa vende i Gratta e Vinci leggendo il biglietto con il lettore di codici a
barre, e paga le vincite dalla finestra **Paga vincite** della [Vendita al banco](vendita-al-banco.md).
La vincita vale come contanti dati dal cliente: se vince 20 € e con 10 compra altri biglietti, basta
un'operazione sola. Serve al cassiere della tabaccheria.

!!! info "In sintesi"

    - **Dove si trova:** nella [Vendita al banco](vendita-al-banco.md): il lettore vende i biglietti; **FUNZIONI** ▸ **PAGA VINCITE** paga le vincite
    - **Chi la usa:** cassiere
    - **Disponibile anche su:** solo cassa (il palmare non legge i biglietti e non paga le vincite)

---

## A cosa serve

Il tabaccaio fa due lavori con i Gratta e Vinci:

- **vende i biglietti**: passa il biglietto sotto il lettore e la cassa batte il gioco giusto, al suo
  prezzo, una riga per biglietto;
- **paga le vincite**: il cliente porta un biglietto vincente; lo leggi, tocchi l'importo vinto e la
  cassa ti dice quanto dargli.

Esempio: il cliente vince 20 €, ne vuole 10 in contanti e con gli altri 10 compra due biglietti da
5 €. Leggi i due biglietti nuovi, apri **PAGA VINCITE**, leggi il biglietto vincente e tocca
**€ 20,00**, poi **CONFERMA** e **INCASSA**: la finestra dell'incasso mostra *Vincite −€ 20,00* e
*Resto € 10,00*. Con **SCONTRINO** esce lo scontrino dei soli due biglietti venduti; subito dopo la
cassa manda al registratore un **prelievo** di 20 € (la vincita intera) e tu dai 10 € al cliente. A
fine giornata la chiusura di cassa toglie le vincite pagate dai contanti attesi nel cassetto, e il
conto del cassetto torna.

## Prima di cominciare

- Il **servizio** installato nel locale deve essere aggiornato alla versione con le vincite. Con un
  servizio vecchio la cassa risponde *Il servizio va aggiornato per pagare le vincite: non è stato
  registrato niente.*
- **Un articolo per ogni gioco**, da [Articoli](articoli.md) (**+ Nuovo articolo**):
    - **Codice**: le **prime 4 cifre** del codice del biglietto, cioè il numero del gioco (per
      esempio `3127`);
    - **Descrizione**: il nome del gioco, come vuoi vederlo nel carrello e sullo scontrino;
    - **Prezzo**: il prezzo del biglietto, nel listino usato al banco;
    - **IVA**: l'aliquota dei Gratta e Vinci (sono esenti, art. 74), con il reparto della stampante
      fiscale che usi per loro. Nel dubbio chiedi al commercialista;
    - la **categoria merceologica** deve essere una di quelle che si vedono al banco: pastiglia
      **RistoFacile** accesa in [Tabelle di base](tabelle-di-base.md).
- Un **lettore di codici a barre** collegato alla cassa, programmato come **tastiera** con il
  suffisso **Invio** (non Tab).
- Facoltativo: gli importi dei tasti della finestra, in [Impostazioni](impostazioni.md#pagamento-con-carta)
  ▸ **Pagamento con carta** ▸ **Gratta e Vinci** (vedi [Impostare i tasti degli importi](#impostare-i-tasti-degli-importi)).
- Per il prelievo sul registratore: la stampante fiscale di questa cassa
  ([Impostazioni](impostazioni.md#stampanti-fiscali) ▸ **Stampanti fiscali**). Quali marche fanno il
  prelievo è scritto nelle [Note](#note).

## La schermata

![Paga vincite](../assets/img/cassa/gratta-e-vinci.png)

La finestra **Paga vincite** si apre sopra la vendita al banco con **FUNZIONI** ▸ **PAGA VINCITE**.
Mentre è aperta, il lettore resta acceso: un biglietto passato sotto il lettore è una vincita da
pagare, non una vendita.

- **In alto** il titolo **Paga vincite** e, a destra in grande, il totale delle vincite in elenco.
  Sotto, la riga *Leggi il biglietto col lettore e tocca l'importo vinto, oppure tocca solo
  l'importo. Al massimo € 500,00 per biglietto.*
- Dopo la lettura di un biglietto compare un riquadro con il bordo azzurro: *Biglietto
  3127-0644567-058: tocca l'importo vinto*, con la **X** a destra.
- **A sinistra** i tasti degli importi (**€ 1,00**, **€ 2,00** … **€ 500,00**) e, sotto,
  **Altro importo** con **AGGIUNGI**.
- **A destra** l'elenco **VINCITE**, con il **Totale** in fondo.
- **In fondo** **ANNULLA** e **CONFERMA**. Sopra i due pulsanti possono comparire le note descritte
  in [Campi e indicatori](#campi-e-indicatori).

![Vincite sulla vendita al banco](../assets/img/cassa/gratta-e-vinci-banco.png)

Quando la vendita ha delle righe, **CONFERMA** lascia le vincite sulla vendita: nella vendita al
banco, sotto il **TOTALE**, compare la riga **VINCITE** con l'importo in verde (per esempio
*−€ 20,00*). Il totale resta quello della vendita, perché lo scontrino non cambia.

![Incasso con le vincite](../assets/img/cassa/gratta-e-vinci-incasso.png)

Nella finestra **Incasso**, sotto i pagamenti, compare la riga **Vincite** e il **Mancano** o il
**Resto** ne tengono conto.

## Campi e indicatori

| Elemento | Descrizione |
|---|---|
| **Paga vincite** e importo | Il totale delle vincite in elenco. |
| Riquadro del biglietto | Il biglietto appena letto, che aspetta l'importo: gioco, mazzetta e biglietto (*3127-0644567-058*). Il prossimo tasto d'importo toccato è la sua vincita. |
| Tasti degli importi | Predefiniti: 1, 2, 3, 5, 10, 15, 20, 25, 30, 50, 100, 200, 250 e 500 euro. Si cambiano per ogni cassa in Impostazioni. |
| **Altro importo** | Un importo che non ha il suo tasto, con la virgola per i decimali (*12,50*). Il punto non vale. |
| **VINCITE** | Una riga per vincita: l'importo e, se il biglietto è stato letto, gioco, mazzetta e biglietto (*€ 20,00 · 3127-0644567-058*); solo l'importo se hai toccato un tasto senza leggere il biglietto. Il cestino rosso toglie la riga. A elenco vuoto si legge *Nessuna vincita: leggi un biglietto o tocca un importo.* |
| **Totale** | La somma dell'elenco. |
| Nota *Il pagamento di prima potrebbe essere registrato: ripetilo con CONFERMA. L'elenco non si può cambiare finché non è ripetuto o annullato.* | Il servizio non ha risposto al pagamento: vedi [Ripetere un pagamento senza risposta](#ripetere-un-pagamento-senza-risposta). |
| Nota *Il servizio ha rifiutato il pagamento: non è stato registrato niente. Correggi l'elenco (togli il biglietto o l'importo rifiutato) e conferma di nuovo.* | Il servizio ha detto di no (per esempio un biglietto già pagato): niente è registrato. |
| Nota *Vincite del conto di prima: il conto le ha già contate come contanti. CONFERMA le paga (registro e prelievo); svuotando l'elenco si tolgono senza pagarle. Non se ne aggiungono altre.* | Vincite di una vendita già incassata, il cui pagamento non è andato a buon fine. |
| **VINCITE** (vendita al banco, sotto il **TOTALE**) | Le vincite in attesa sulla vendita, in verde. Toccala per riaprire la finestra. Diventa **VINCITE DA PAGARE** quando sono le vincite di una vendita già incassata, non ancora pagate, e **VINCITE DA PAGARE A PARTE** quando la vendita l'ha incassata un'altra cassa. |
| Nota sotto il totale del banco | *Vincita registrata; il registratore non ha il prelievo.* Resta a video per qualche secondo. |
| **Vincite** (finestra **Incasso**) | Le vincite della vendita, in verde, contate come contanti dati dal cliente. |
| **Mancano € …** / **Resto € …** (finestra **Incasso**) | Quanto deve ancora dare il cliente, o quanto dargli, vincite comprese. |
| *La cassa automatica darà € … dopo lo scontrino* (finestra **Incasso**) | Con la cassa automatica, quando le vincite superano la spesa: la differenza la eroga la macchina dopo lo scontrino. Al suo posto non compare il **Resto**. |

## Pulsanti e comandi

| Comando | Effetto |
|---|---|
| Biglietto sotto il lettore, vendita al banco | Aggiunge una riga del gioco al prezzo di listino, un biglietto per riga. |
| **FUNZIONI** ▸ **PAGA VINCITE** | Apre la finestra **Paga vincite** con le vincite già in attesa sulla vendita. |
| Tocco su **VINCITE** sotto il **TOTALE** | Riapre la finestra. |
| Biglietto sotto il lettore, finestra aperta | La cassa chiede al servizio se il biglietto è già stato pagato; se no, compare il riquadro del biglietto che aspetta l'importo. |
| Tasto d'importo | Aggiunge la vincita all'elenco: del biglietto letto, se c'è, altrimenti senza biglietto. |
| **AGGIUNGI** (o **Invio** nel campo) | Aggiunge l'importo scritto in **Altro importo**. |
| **X** sul riquadro del biglietto | Toglie il biglietto letto senza aggiungere niente. |
| Cestino sulla riga | Toglie la vincita dall'elenco. |
| **ANNULLA** | Chiude la finestra senza cambiare niente: le vincite della vendita restano come erano. |
| **CONFERMA**, vendita vuota | Paga subito, dopo la domanda *Pagare € … di vincite?* (**Paga** / **Annulla**). |
| **CONFERMA**, vendita con righe | Lascia le vincite sulla vendita: si pagano all'incasso. Con l'elenco svuotato toglie le vincite in attesa. |

## Come si fa

### Vendere un Gratta e Vinci

1. Nella vendita al banco passa il biglietto sotto il lettore.
2. Nel carrello compare una riga del gioco, al prezzo del biglietto.
3. Passa gli altri biglietti: ognuno fa la sua riga. Se passi due volte lo stesso biglietto compare
   *Biglietto già letto* e la riga non si aggiunge.
4. Batti, se serve, gli altri articoli e incassa come sempre con **INCASSA**.

Il biglietto si vende sempre uno per riga e al prezzo di listino: **PER** e il prezzo impostato con
**CAMBIA PREZZO** non valgono, e il **+** sulla riga di un biglietto non aggiunge pezzi. Se il
lettore non legge un biglietto puoi toccare la tessera del gioco: la riga si vende come un articolo
qualunque, senza il numero del biglietto.

### Pagare una vincita senza acquisto

1. Nella vendita al banco, con il carrello vuoto, tocca **FUNZIONI** ▸ **PAGA VINCITE**.
2. Passa il biglietto vincente sotto il lettore: compare *Biglietto …: tocca l'importo vinto*.
3. Tocca l'importo vinto: la vincita entra nell'elenco **VINCITE**.
4. Per altri biglietti vincenti dello stesso cliente ripeti i passi 2 e 3.
5. Tocca **CONFERMA** e, alla domanda *Pagare € … di vincite?*, **Paga**.
6. La cassa registra la vincita e manda il prelievo al registratore. Poi compare *Dai € … al
   cliente.*: dai i contanti dal cassetto. Con la cassa automatica i contanti li dà la macchina.

### Pagare una vincita e vendere nella stessa operazione

1. Batti **prima** quello che il cliente compra (biglietti col lettore, altri articoli con le tessere).
   Con il carrello vuoto, infatti, **CONFERMA** pagherebbe subito la vincita.
2. Tocca **FUNZIONI** ▸ **PAGA VINCITE**, passa il biglietto vincente e tocca l'importo vinto.
3. Tocca **CONFERMA**: la finestra si chiude e sotto il **TOTALE** compare **VINCITE** con
   l'importo.
4. Tocca **INCASSA**: compare la riga **Vincite** e, sotto, il **Resto** da dare al cliente oppure
   quanto **Mancano**.
5. Se mancano soldi, tocca **CONTANTI** (o la carta) come per ogni incasso: il campo si riempie con
   quello che manca.
6. Tocca **SCONTRINO**. Lo scontrino porta solo gli articoli venduti; subito dopo la cassa manda al
   registratore il prelievo dell'intera vincita.
7. Dai al cliente il **Resto** mostrato.

### Pagare con la cassa automatica

Con una cassa automatica su questa postazione la macchina chiede al cliente solo quello che le
vincite non coprono, e non gli chiede mai l'importo della vincita.

- **Le vincite superano la spesa** (vince 20, spende 10): nella finestra **Incasso** non manca niente
  e compare *La cassa automatica darà € 10,00 dopo lo scontrino*. Tocca **SCONTRINO**: la macchina
  non chiede denaro e, dopo lo scontrino, eroga i 10 €.
- **Le vincite non bastano** (vince 2, spende 5): compare *Mancano € 3,00*. Tocca **CONTANTI**, poi
  **SCONTRINO**: la macchina chiede 3 € al cliente e dà il resto delle sue banconote.
- **Solo la vincita**, senza acquisto: dopo **Paga** la macchina eroga l'intera vincita.

Se la macchina non eroga, la cassa ti dice se dare i contanti dal cassetto o se prima controllare
la macchina: vedi [Controlli e messaggi](#controlli-e-messaggi). Il resto dell'incasso con la
cassa automatica funziona come nel [Conto](conto.md#incassare-con-la-cassa-automatica).

### Pagare una vincita senza leggere il biglietto

1. In **Paga vincite** tocca direttamente l'importo, senza passare il biglietto. Per un importo che
   non ha il suo tasto scrivilo in **Altro importo** (per esempio *12,50*) e tocca **AGGIUNGI**.
2. Prosegui con **CONFERMA** come sopra.

Senza la lettura la cassa non può controllare se quel biglietto è già stato pagato.

### Ripetere un pagamento senza risposta

Se il servizio non risponde mentre paga le vincite, non si sa se la vincita è stata registrata.
Ripetere il pagamento è sicuro: **la stessa vincita non si registra mai due volte**.

- **Vincita senza acquisto.** La finestra resta aperta con la nota del pagamento da ripetere e l'elenco bloccato.
  Quando la connessione torna tocca **CONFERMA**: *Ripetere il pagamento di € … di vincite? Se era
  già registrato non si registra due volte.* ▸ **Paga**. Non dare i contanti al cliente prima che il
  pagamento sia andato.
- **Vincita dentro un incasso.** Dopo lo scontrino compare *Il pagamento delle vincite (€ …) non ha
  avuto risposta…* con **Ripeti** e **Più tardi**. **Ripeti** riprova subito; **Più tardi** lascia
  le vincite sul banco come **VINCITE DA PAGARE**: si ripetono da **FUNZIONI** ▸ **PAGA VINCITE** ▸
  **CONFERMA**. Finché non sono pagate, **INCASSA** di una nuova vendita si ferma.

I pagamenti da ripetere restano salvati sulla cassa anche se esci dal banco o l'app si chiude: alla
riapertura del banco la cassa li ripropone.

### Togliere una vincita o rinunciare

- **Una vincita sbagliata:** toccale il cestino nell'elenco.
- **Tutte le vincite in attesa:** in **Paga vincite** togli tutte le righe e tocca **CONFERMA**,
  oppure tocca **RESET** sulla vendita al banco (toglie righe e vincite, dopo la conferma).
- **Un pagamento senza risposta:** **ANNULLA** chiede prima *Il pagamento di € … potrebbe essere già
  registrato. Se lo annulli e lo rifai, gli importi battuti a mano si pagano due volte. Annullare lo
  stesso?* (**Annulla il pagamento** / **Torna indietro**).

### Impostare i tasti degli importi

1. Apri [Impostazioni](impostazioni.md#pagamento-con-carta) ▸ **Pagamento con carta**.
2. Nel riquadro **Gratta e Vinci** scrivi gli importi separati da punto e virgola, con la virgola
   per i decimali (per esempio `1;2;5;10;2,50`).
3. Tocca **Salva**. Compare *Importi dei tasti vincite salvati su questa cassa.* e il campo mostra
   l'elenco ripulito.

Gli importi non validi o sopra i 500 euro si scartano, l'elenco si ordina e i doppi si tolgono.
Svuotando il campo tornano gli importi predefiniti. Gli importi valgono solo per questa cassa.

### Controllare le vincite a fine giornata

1. Apri [Impostazioni](impostazioni.md#fine-giornata) ▸ **Fine giornata**.
2. Nella fase **Chiusura cassa** leggi **Vincite pagate**, in negativo, e **Atteso nel cassetto**;
   sotto: *fondo + contanti incassati (…) − vincite pagate (…)*.
3. Conta il cassetto e chiudi la giornata come sempre. Anche il riepilogo stampato della chiusura
   cassa riporta la riga *Vincite pagate*.

## Controlli e messaggi

| Messaggio | Causa | Cosa fare |
|---|---|---|
| *Biglietto già letto* | Lo stesso biglietto è già nella vendita. | Niente: la riga c'è già. Passa il biglietto successivo. |
| *Un biglietto si vende uno per volta: leggi il biglietto successivo* | Hai toccato **+** sulla riga di un biglietto. | Passa sotto il lettore l'altro biglietto. |
| *Il prezzo del Gratta e Vinci è quello stampato* | Hai provato a cambiare il prezzo della riga di un biglietto. | Il prezzo si corregge sull'articolo del gioco, in [Articoli](articoli.md). |
| *Il biglietto si vende uno per volta al prezzo di listino: «3 PER» annullato* (o *il prezzo di € … annullato*) | Avevi impostato **PER** o un prezzo prima di leggere il biglietto. | Niente: il biglietto è battuto al suo prezzo, una riga sola. |
| *Gioco … non presente: crea l'articolo con codice …* | Non c'è un articolo con il codice del gioco. | Crea l'articolo in [Articoli](articoli.md), con le prime 4 cifre del biglietto come codice. |
| *Gioco … non trovato al banco: e' l'articolo …, che non e' in una categoria con «RistoFacile» acceso.* | L'articolo del gioco c'è, ma la sua categoria non si vede al banco. | Accendi **RistoFacile** sulla categoria in [Tabelle di base](tabelle-di-base.md), o sposta l'articolo in un'altra categoria. |
| *Il codice … non è un Gratta e Vinci: qui si leggono solo i biglietti vincenti.* | In **Paga vincite** hai passato un codice che non è un biglietto. | Chiudi la finestra per vendere l'articolo, o passa il biglietto vincente. |
| *Biglietto già pagato il … alle …: € ….* | Il biglietto risulta già pagato, su questa o su un'altra cassa. | Non pagarlo di nuovo. |
| *Non si è potuto controllare se il biglietto … è già stato pagato: leggilo di nuovo.* | Il servizio non ha risposto al controllo. | Controlla la connessione e ripassa il biglietto. |
| *Tocca prima l'importo del biglietto …, poi leggi il prossimo.* | Hai passato un altro biglietto mentre il primo aspettava l'importo. | Tocca l'importo del primo (o toglilo con la **X**), poi ripassa il secondo. |
| *Il biglietto … è già nell'elenco.* | Il biglietto è già fra le vincite da pagare. | Niente. |
| *Il biglietto … non ha l'importo: tocca l'importo vinto, oppure toglilo.* | **CONFERMA** con un biglietto letto senza importo. | Tocca l'importo o togli il biglietto con la **X**. |
| *Il tabaccaio può pagare al massimo 500,00 € per biglietto: sopra si prenota in ricevitoria.* | L'importo supera il limite per biglietto. | La vincita non si paga al banco. |
| *Al massimo 20 vincite in un pagamento: conferma queste, poi continua.* | L'elenco ha già 20 vincite. | Conferma queste e paga le altre con una nuova apertura della finestra. |
| *Scrivi l'importo vinto con la virgola, per esempio 12,50.* | In **Altro importo** non c'è un numero valido. | Correggi l'importo. |
| *Pagare € … di vincite?* (**Paga** / **Annulla**) | **CONFERMA** con la vendita vuota. | **Paga** per pagare subito. |
| *Dai € … al cliente.* | Vincita senza acquisto pagata, senza cassa automatica. | Dai i contanti dal cassetto. |
| *Biglietto … già pagato il … (… €).* | Il servizio ha rifiutato il pagamento: il biglietto è stato pagato intanto, anche da un'altra cassa. Non è registrato niente. | Togli il biglietto dall'elenco e conferma di nuovo. |
| *Il servizio va aggiornato per pagare le vincite: non è stato registrato niente.* | Il servizio del locale è di una versione precedente. | Fai aggiornare il servizio. |
| *Pagamento delle vincite: il servizio non ha dato una risposta, non si sa se la vincita è registrata. …* | Connessione caduta o servizio fermo durante il pagamento. | Non dare ancora i contanti: ripeti il pagamento (vedi [Ripetere un pagamento senza risposta](#ripetere-un-pagamento-senza-risposta)). |
| *Il pagamento delle vincite (€ …) non ha avuto risposta. …* (**Ripeti** / **Più tardi**) | Come sopra, dopo lo scontrino di una vendita con vincite. | **Ripeti**, oppure **Più tardi** e ripeti da **PAGA VINCITE**. |
| *Il pagamento di prima potrebbe essere registrato: ripetilo con CONFERMA.* | Hai provato a cambiare l'elenco di un pagamento rimasto senza risposta. | Tocca **CONFERMA** per ripeterlo. |
| *Le vincite del conto di prima (€ …) non sono ancora pagate: pagale o toglile da FUNZIONI, PAGA VINCITE, poi incassa questa vendita.* | **INCASSA** con le vincite di una vendita precedente non ancora pagate. | Pagale da **PAGA VINCITE** ▸ **CONFERMA**, poi incassa. |
| *Prima paga o togli le vincite del conto di prima, poi aggiungi le nuove.* | Hai aggiunto una vincita mentre ci sono quelle di una vendita precedente. | Paga o togli prima quelle. |
| *Le vincite (€ …) non sono state pagate, ma il conto le ha già contate come contanti: restano sul banco. …* | Dopo lo scontrino il servizio ha rifiutato le vincite (per esempio un biglietto già pagato). | Da **PAGA VINCITE** togli quella rifiutata e conferma le altre. Togliendole tutte, alla chiusura di cassa mancherà il loro importo. |
| *Le vincite (€ …) non sono state pagate: restano sul banco, da pagare a parte.* | La vendita l'ha incassata un'altra cassa. | Pagale con la vendita vuota da **PAGA VINCITE**, oppure contale nella prossima vendita (**INCASSA** chiede *Contarle come contanti in questa vendita?*). |
| *Ci sono vincite di un conto già chiuso (€ …) non ancora pagate: …* / *Il pagamento di € … di vincite non aveva avuto risposta prima di lasciare il banco …* | Alla riapertura del banco: un pagamento era rimasto in sospeso. | Ripetilo con **CONFERMA**. |
| *Il prelievo non è uscito sul registratore. La vincita è registrata in RistoFacile.* (**Riprova** / **Lascia stare**) | Il registratore ha rifiutato il prelievo: di sicuro non è uscito. | **Riprova**; se insiste, **Lascia stare**: la vincita è registrata e il cliente si paga lo stesso. |
| *Il registratore non ha risposto: controlla sul giornale se il prelievo di € … è uscito. Se non c'è, rimandalo.* (**Rimanda** / **Lascia stare**) | Non si sa se il prelievo è uscito. | Guarda il giornale del registratore: se il prelievo non c'è, **Rimanda**; se c'è, **Lascia stare**. |
| *Il nuovo invio del prelievo non ha avuto risposta: controlla sul giornale del registratore se il prelievo è uscito. …* | Il nuovo invio del prelievo è rimasto senza risposta. | Controlla il giornale del registratore. |
| *La vincita è registrata in RistoFacile, ma il registratore non ha il prelievo: …* | Il registratore di questa cassa non fa il prelievo (vedi [Note](#note)). Compare la prima volta dopo l'apertura dell'app; poi solo la nota breve sotto il totale. | Niente: le vincite le conta la chiusura di cassa di RistoFacile. |
| *La vincita è registrata in RistoFacile, ma il prelievo non è stato fatto: nessuna stampante fiscale.* | Nessuna stampante fiscale configurata per questa cassa. | Sistema la stampante fiscale in [Impostazioni](impostazioni.md#stampanti-fiscali). |
| *La cassa automatica non ha erogato le vincite: dai € … dal cassetto.* | La macchina non ha dato niente. | Dai i contanti dal cassetto. |
| *Controlla la cassa automatica prima di dare contanti: l'erogazione di € … delle vincite potrebbe essere avvenuta.* | Non si sa se la macchina ha dato il denaro. | Guarda la macchina prima di dare contanti: rischi di pagare due volte. |
| *Il biglietto … risulta già pagato il …: toglilo dalle vincite. Niente è stato incassato.* | All'incasso, prima dello scontrino, la cassa ricontrolla i biglietti. | Togli il biglietto da **PAGA VINCITE**, poi incassa. |
| *Con le vincite il conto non va in camera: chiudilo con lo scontrino o la fattura, oppure togli prima le vincite.* | **Camera** scelto su una vendita con vincite. | Usa lo scontrino o la fattura. |
| *La cassa automatica ha già incassato denaro su questa vendita: le vincite non si possono più cambiare. Finisci prima l'incasso.* | La macchina ha già preso denaro su questa vendita. | Finisci l'incasso, poi paga le altre vincite a parte. |
| *Paga o togli prima le vincite* | **SOSPENDI** con vincite in attesa. | Incassa la vendita o togli le vincite, poi sospendi. |
| *Non c'e' niente da incassare: le vincite senza vendita si pagano da FUNZIONI, PAGA VINCITE, CONFERMA.* | **INCASSA** con solo vincite e nessun articolo. | Paga da **PAGA VINCITE** ▸ **CONFERMA**. |
| *Le vincite in attesa (€ …) non sono state pagate e verranno tolte. Uscire?* (**Esci** / **Resta**) | Esci dal banco (**HOME**, menu laterale, tasto indietro di Android) con vincite in attesa. | **Resta** e incassa, oppure **Esci** e le vincite si tolgono. |
| *Aspetta l'esito del pagamento delle vincite.* | Provi a uscire mentre il pagamento è in corso. | Aspetta la risposta. |
| *Le vincite non si sono potute salvare sul dispositivo: non uscire dal banco finché non sono pagate.* | La cassa non è riuscita a salvare le vincite in sospeso. | Resta sul banco finché le vincite non sono pagate. |

## Note

- **Lo scontrino non contiene la vincita.** La vincita non diventa mai una riga negativa dello
  scontrino: abbasserebbe i corrispettivi. Per il fisco la vincita è un'uscita di cassa e sul
  registratore un **prelievo**, mandato dopo lo scontrino per l'importo intero delle vincite.
- **Il prelievo, marca per marca.** Il prelievo si fa sui registratori **RCH** e **RCHWeb**, **3i**,
  **DTR**, **Custom** (XON-XOFF), **Epson**, **Axon**, **Ditron** ed **Edit**. Sui **CustomWeb** il
  prelievo non c'è: la vincita si registra lo stesso, la cassa lo dice con un avviso la prima volta
  e poi con una nota breve, e le vincite le conta la chiusura di cassa di RistoFacile.
- **Il cliente si paga sempre.** Qualunque cosa succeda al prelievo (non fatto, rifiutato, senza
  risposta), la vincita resta registrata e i contanti al cliente si danno lo stesso: il problema
  riguarda solo il registratore, da controllare sul suo giornale.
- **Epson ferma da giorni.** Un registratore Epson che da qualche giorno non fa la chiusura
  giornaliera (periodo inattivo) rifiuta tutti i comandi, anche il prelievo, con l'errore 17 finché
  non si fa la Z.
- **Un biglietto si paga una volta sola**, anche da casse diverse: il servizio rifiuta un biglietto
  già pagato. La cassa non controlla le cifre di controllo del biglietto e non sa se un biglietto ha
  vinto né quanto: registra l'importo che tocchi.
- **Limiti.** Al massimo 500 € per biglietto (sopra la vincita si prenota in ricevitoria) e 20
  vincite in un pagamento.
- **Il biglietto letto.** Il codice ha 16 cifre: 4 del gioco, 7 della mazzetta, 3 del biglietto e 2
  di controllo; la cassa accetta anche i codici da 24 cifre. A video il biglietto si legge come
  *gioco-mazzetta-biglietto* (*3127-0644567-058*).
- **Le vincite in attesa stanno solo su questa cassa**, non sulla vendita registrata nel servizio:
  per questo **SOSPENDI** si ferma, riprendendo un'altra vendita in attesa la cassa chiede prima di
  toglierle (**Togli e riprendi** / **Resta qui**) e uscendo dal banco chiede *Vincite in attesa*.
  Restano salvati sulla cassa, invece, i pagamenti rimasti senza risposta e le vincite di una
  vendita già incassata non ancora pagate: tornano alla riapertura del banco, anche dopo la
  chiusura dell'app.
- **Nel registro del titolare.** Un prelievo riuscito compare nel registro del
  [Controllo](impostazioni.md#controllo) fra i prelievi dalla cassa.
- **Fattura sì, camera no.** Una vendita con vincite si chiude con lo scontrino, con la fattura o
  senza documento; non si addebita in camera.

## Vedi anche

- [Vendita al banco](vendita-al-banco.md)
- [Conto](conto.md)
- [Articoli](articoli.md)
- [Tabelle di base](tabelle-di-base.md)
- [Impostazioni](impostazioni.md) (Pagamento con carta, Stampanti fiscali, Cassa automatica, Fine giornata)
