---
title: Disponibilità
description: Segna un piatto come esaurito, sospeso o fuori stagione e gestisci le porzioni disponibili, con l'avviso di scorte basse.
app: Cassa
percorso: Menu ▸ Disponibilità
pagina: DisponibilitaPage
---

# Disponibilità

Qui si dichiara che un piatto è finito, sospeso o fuori stagione, e si possono contare le porzioni
disponibili per la serata. In Comanda quel piatto smette di essere ordinabile e il cameriere vede
perché. La usa il titolare, il responsabile di sala o la cucina che comunica cosa è finito.

!!! info "In sintesi"

    - **Dove si trova:** Menu ▸ Disponibilità
    - **Chi la usa:** titolare / responsabile di sala
    - **Disponibile anche su:** solo cassa (l'effetto si vede anche sul palmare)

---

## A cosa serve

Alle nove il pescato è finito: invece di avvisare a voce ogni cameriere, lo si segna **Esaurito**
con il motivo «finito il pescato». Da quel momento in Comanda, sulla cassa e sul palmare, il piatto
compare spento con la scritta **ESAURITO** e, sotto, il motivo, e non si può più aggiungere.

Si possono anche contare le porzioni: la cucina prepara 12 porzioni di lasagna; scrivi 12 come
quantità **Iniziale**, accendi **Esaurisci da solo** e una soglia di avviso di 3. Ogni porzione
inviata in cucina viene contata; sotto le 3 rimaste in Comanda compare «ULTIME N», a zero il piatto
diventa esaurito da solo.

## Prima di cominciare

- L'articolo deve esistere in [Articoli](articoli.md).

## La schermata

![Disponibilità](../assets/img/cassa/disponibilita.png)

- **A sinistra, l'elenco** (**DISPONIBILITÀ** e il numero di voci): una tessera per voce con il
  nome del piatto, il codice, lo stato e la validità (es. «123 · Esaurito - sempre» oppure
  «123 · Sospeso - 20/10/2026»), e il motivo se c'è. Le voci che bloccano il piatto stanno in cima e
  portano la pastiglia dello stato. In fondo **+ Nuova voce**.
- **A destra, la scheda** della voce toccata, su due colonne: **Piatto e validità** e lo stato con
  le scorte. Finché non scegli nulla compare **Tocca una voce** con «Qui si dichiara che un piatto
  e' finito, sospeso o fuori stagione. In comanda quel piatto smette di essere ordinabile - e si
  vede perche'.»

In testa alla scheda il nome del piatto e la validità («Sempre - non scade» oppure «Solo per il
gg/mm/aaaa»). In fondo **Elimina voce**, **Annulla** e **Salva**.

## Campi e indicatori

**Piatto e validità**

| Elemento | Descrizione |
|---|---|
| **Articolo \*** | Il piatto, scelto con la [ricerca a tendina](articoli.md#la-ricerca-a-tendina) («Scrivi il piatto»). Si sceglie solo su una voce nuova. |
| **Vale sempre** | «Spento, vale solo per la giornata scelta qui sotto - il giorno dopo il piatto torna ordinabile da solo.» Si sceglie solo su una voce nuova. |
| **Giorno** | Compare se **Vale sempre** è spento: il giorno di validità. |
| **Motivo** | Es. «finito il pescato». «Compare in elenco e sulla tessera del piatto esaurito, in cassa e sul palmare: e' quello che il cameriere ripete al tavolo.» Il motivo compare sotto il bollo **ESAURITO** della tessera in Comanda (cassa e palmare tablet) e nella linguetta Menu del palmare; toccando il piatto esaurito in Comanda compare l'avviso con il motivo (*Orata e' esaurito: finito il pescato.*). |

**Stato**

| Elemento | Descrizione |
|---|---|
| **Disponibile** / **Esaurito** / **Sospeso** / **Fuori stagione** | Lo stato del piatto. Con **Esaurito**, **Sospeso** o **Fuori stagione** il piatto non si può ordinare. Una voce nuova parte da **Esaurito**. |

**Scorte**

| Elemento | Descrizione |
|---|---|
| **Iniziale** | Le porzioni disponibili. Zero: il piatto non è gestito a porzioni. |
| **Uscite** | Non modificabile. Le porzioni mandate in cucina: cresce quando una riga parte per la cucina e cala se la riga viene stornata. Su una voce che vale sempre le uscite si sommano giorno dopo giorno: non si azzerano a mezzanotte. |
| **Avvisa sotto** | «Sotto la soglia di avviso la cassa segnala le scorte basse, prima che il piatto finisca davvero.» In Comanda il piatto mostra «ULTIME N». Zero: nessun avviso. |
| **Esaurisci da solo** | «Consumata la quantita' iniziale, il piatto passa a Esaurito da se'.» |

Le porzioni rimaste sono: **Iniziale** meno **Uscite**.

**Più voci per lo stesso piatto**

Lo stesso piatto può avere più voci valide insieme, per esempio una che vale sempre e una solo per
oggi. In questo caso vale **la più restrittiva**, ovunque: in cassa, al banco, sul palmare, al kiosk
e negli avvisi della mappa della sala. Prima la voce esaurita; se nessuna lo è, quella con le scorte
basse e meno porzioni; se no, fra quelle con le porzioni contate, quella che ne ha meno. Motivo e
porzioni mostrati sono quelli della voce che vale.

## Pulsanti e comandi

| Comando | Effetto |
|---|---|
| **+ Nuova voce** | Apre una scheda vuota (stato **Esaurito**, **Vale sempre** acceso). |
| Casella **Articolo \*** | Apre la tendina degli articoli (vedi [La ricerca a tendina](articoli.md#la-ricerca-a-tendina)). |
| **Salva** | Salva la voce. Spento finché non è scelto l'articolo. |
| **Annulla** | Rimette la scheda com'era; su una voce nuova, chiude la scheda. |
| **Elimina voce** | Elimina la voce, dopo conferma: il piatto torna disponibile. |

## Come si fa

### Segnare un piatto esaurito per stasera

1. Tocca **+ Nuova voce**.
2. Tocca la casella **Articolo \*** e scegli il piatto.
3. Spegni **Vale sempre** e controlla che il **Giorno** sia oggi.
4. Lascia lo stato **Esaurito** e scrivi il **Motivo**.
5. Tocca **Salva**. La voce compare in cima all'elenco; in Comanda il piatto è spento con la
   scritta **ESAURITO** e, sotto, il motivo.

### Rimettere in vendita un piatto

1. Tocca la voce nell'elenco.
2. Tocca **Disponibile** (oppure **Elimina voce**).
3. Tocca **Salva**. Il piatto torna ordinabile.

### Contare le porzioni

1. Crea la voce del piatto con stato **Disponibile**.
2. In **Iniziale** scrivi le porzioni (es. 12) e in **Avvisa sotto** la soglia (es. 3).
3. Accendi **Esaurisci da solo**.
4. Tocca **Salva**. Man mano che le porzioni vanno in cucina, **Uscite** cresce; sotto la soglia
   in Comanda compare «ULTIME N», a zero il piatto diventa esaurito.

### L'esistenza di magazzino

Un articolo **gestito a magazzino** in Facile che qui non ha una voce valida oggi prende la sua
disponibilità dall'esistenza di Facile: esistenza, meno l'ordinato dei clienti, meno l'impegnato,
meno i piatti già partiti in cucina sui conti ancora aperti. Compare come «Disp. N» sulle tessere
della [Vendita al banco](vendita-al-banco.md).

- Il deposito si sceglie in [Impostazioni ▸ Dati ditta](impostazioni.md#dati-ditta), alla voce
  **Deposito della disponibilità**.
- A zero l'articolo risulta **Esaurito** solo se in Facile è acceso il blocco delle vendite sotto
  esistenza; altrimenti si continua a vendere.
- Appena crei una voce per l'articolo, vale la voce e non più l'esistenza.

## Controlli e messaggi

| Messaggio | Causa | Cosa fare |
|---|---|---|
| *L'articolo e' obbligatorio.* | Voce senza articolo. | Scegli l'articolo. |
| *Le quantita' devono essere numeri validi.* | Una quantità non è un numero. | Correggi le quantità (usa il punto per i decimali). |
| *Il punto vendita dev'essere un numero maggiore o uguale a zero.* / *Il canale dev'essere un numero maggiore o uguale a zero.* | Dati interni non validi. | Ricrea la voce. |
| *Articolo non trovato in anagrafica.* | Il codice scelto non esiste più in anagrafica. | Scegli un altro articolo. |
| **Modifiche non salvate** — *La scheda di "…" ha modifiche non salvate. Vuoi abbandonarle?* | Hai cambiato voce senza salvare. | **Abbandona** o **Resta qui**. |
| **Elimina disponibilita** — *Eliminare definitivamente questa disponibilita per l'articolo "…"? L'articolo torna disponibile come tutti gli altri.* | Hai toccato **Elimina voce**. | **Elimina** o **Annulla**. |
| *Un'altra postazione ha modificato questi dati prima di te: adesso vedi la versione aggiornata, rifai la modifica e salva.* | Modifica concorrente (anche dal conteggio automatico delle porzioni). | Rifai la modifica. |
| *Un'altra postazione ha eliminato questi dati mentre li stavi modificando: non ci sono piu' e non c'e' niente da salvare.* | Voce eliminata altrove. | Nessuna azione. |
| *Impossibile caricare le disponibilita.* / *Impossibile salvare la disponibilita.* / *Impossibile eliminare la disponibilita.* | Il servizio non risponde o rifiuta l'operazione. | Controlla il collegamento e riprova. |

## Note

- Articolo, validità (sempre o giorno) non si cambiano su una voce già salvata: per cambiarli
  elimina la voce e creane una nuova.
- Un piatto esaurito resta visibile in Comanda, spento: non viene mai nascosto.
- Lo stato non vale per il [sito del menu](sito-menu.md): è una copia del menu fatta quando lo si pubblica.
- Una voce per un giorno vale solo quel giorno. Non tenere per lo stesso piatto una voce
  **Vale sempre** e una del giorno: in Comanda vale quella «sempre», mentre le porzioni impegnate si
  contano su quella del giorno.

## Vedi anche

- [Comanda](comanda.md)
- [Menu](menu.md)
- [Articoli](articoli.md)
- [Sito del menu](sito-menu.md)
