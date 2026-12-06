---
sidebar_position: 8.3
---

# Punti spettatori

Gli spettatori segnano la loro presenza e guadagnano punti guardando la tua diretta: scrivendo in chat, seguendo, abbonandosi, inviando Bits e donando. Possono spendere i punti nei premi che imposti o usarli nei minigiochi (scommessa, slot machine, dadi e plinko). Tutto funziona all'interno dell'app: i punti sono salvati sul tuo computer e i risultati appaiono su OBS.

Twitch e YouTube hanno ciascuno il proprio elenco di spettatori e le proprie regole per i punti. Premi e giochi sono condivisi tra le due piattaforme.

:::tip
Attiva l'interruttore accanto a **Punti spettatori** nel menu a sinistra, poi attiva **Twitch** e/o **YouTube** nella scheda **Impostazioni**. I punti vengono assegnati solo mentre sei in live.
:::

:::info YouTube
L'app non pubblica mai testo nella chat di YouTube. Su YouTube, ogni risultato (presenze, consultazioni dei punti, risultati dei giochi) appare solo negli overlay OBS. YouTube richiede l'[accesso con un clic](../platforms/youtube).
:::

La pagina ha sette schede: **Impostazioni**, **Fonti di punti**, **Comandi**, **Elenco premi**, **Giochi**, **Spettatori** e **Aspetto**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## URL delle fonti OBS
Copia gli URL da **URL sorgente OBS** in cima alla pagina e aggiungili uno per uno a OBS come fonte browser. Vedi [Come aggiungere fonti su OBS](../getting-started/obs-source).

| Fonte | URL | Cosa mostra |
|---|---|---|
| Presenza / Consultazione punti | `http://127.0.0.1:7272/points` | Una tessera con i timbri quando uno spettatore segna la presenza, e piccole schede con i risultati dei comandi (i risultati di YouTube appaiono solo qui) |
| Classifica | `http://127.0.0.1:7272/points-board?n=10` | Gli spettatori con più punti, Twitch e YouTube in un unico elenco. `n` imposta quanti ne vengono mostrati |
| Giochi | `http://127.0.0.1:7272/points-games` | Tutti i giochi, uno dopo l'altro, con gli avvisi dei giochi in alto |
| Elenco premi | `http://127.0.0.1:7272/points-rewards` | Tutti i premi attivi e il loro costo, sempre visibili |

:::warning
La tessera delle presenze e i giochi riproducono suoni. Spunta **Controlla audio tramite OBS** nelle proprietà della fonte browser, altrimenti il suono non si sentirà in diretta.
:::

## Scheda Impostazioni
- **Nome dei punti**: come si chiamano i tuoi punti, ad es. "Biscotti". Viene usato nelle risposte in chat, su OBS e nel titolo della classifica.
- **Modalità presenza**: scegline una.
  - **Presenza per live**: una volta per live. I giorni in cui non fai live non interrompono la serie. Tornare in live entro 30 minuti dalla fine conta come la stessa live.
  - **Presenza giornaliera**: una volta al giorno, per chi fa live tutti i giorni. In un giorno in cui non fai live, impostalo come giorno di pausa (vedi **Spettatori**), altrimenti gli spettatori perdono la serie.
- **Presenza automatica in chat**: il primo messaggio di uno spettatore mentre sei in live registra la sua presenza, così nessuno deve scrivere il comando di presenza. Anche i comandi contano: uno spettatore il cui primo messaggio è `!points` viene prima registrato come presente e poi vede il nuovo totale.
- **Traguardi di serie**: punti extra quando la serie di presenze di uno spettatore raggiunge questi numeri (di default 7, 14 e 28). Dopo l'ultimo, ogni N presenze consecutive in più danno di nuovo punti. Saltarne una azzera la serie.
- **Account ignorati**: account che non segnano mai la presenza e non guadagnano punti, ad es. altri chat bot. Uno per riga.

## Fonti di punti
Imposta quanti punti dà ogni azione. Twitch e YouTube hanno impostazioni separate, e ogni fonte può essere disattivata.

| Fonte | Note |
|---|---|
| Presenza per live / giornaliera | Punti per ogni presenza |
| Messaggi in chat | Punti per messaggio, con un'attesa e un limite per live così lo spam non conviene |
| Follow (Twitch) | Solo una volta per persona |
| Abbonamento, abbonamenti regalati (Twitch) | Gli abbonamenti regalati danno punti a chi regala, non a chi li riceve |
| Bits (Twitch) | Punti ogni 100 Bits |
| Iscrizione (YouTube) | Funziona solo per chi ha le iscrizioni pubbliche |
| Nuovo iscritto, rinnovo iscrizione, iscrizioni regalate (YouTube) | Le iscrizioni regalate danno punti a chi regala |
| Super Chat, Super Sticker (YouTube) | |
| Donazioni (servizi di pagamento) | Le donazioni di ECPay, O'Pay, PayPal e Stripe hanno solo un nickname, quindi la maggior parte non può essere collegata a uno spettatore della chat. Disattivato di default |

**Bonus per ruolo** moltiplica i punti di presenza e di chat per abbonati, iscritti, VIP e moderatori. I bonus si sommano moltiplicandosi (100 × 120% × 150% = 180).

## Comandi
Tutti i comandi condividono lo stesso prefisso (di default `!`). Puoi cambiare la parola di ogni comando. I comandi già usati da un'altra funzione (Chat bot, Richieste musicali, Estrazioni) sono mostrati in rosso.

| Comando | Chi | Cosa fa |
|---|---|---|
| `!checkin` | Tutti | Segna la presenza (non serve con la presenza automatica attiva) |
| `!points` | Tutti | I tuoi punti. `!points @nome` mostra quelli di un'altra persona |
| `!redeem nome premio` | Tutti | Riscatta un premio |
| `!shop` | Tutti, **Solo Twitch** | Elenca i premi nella chat di Twitch. Gli spettatori di YouTube guardano invece l'overlay **Elenco premi** |
| `!addpoints @nome 100` | Streamer e MOD | Aggiunge punti (usa un numero negativo per toglierli) |
| `!setpoints @nome 500` | Streamer e MOD | Imposta i punti di uno spettatore |

Le parole di comando predefinite seguono la lingua dell'app (cinese per cinese tradizionale / semplificato, inglese per le altre). Le parole che hai cambiato tu vengono mantenute.

**Risposte di testo su Twitch**: ogni comando può rispondere nella chat di Twitch; puoi disattivarlo per singolo comando. **Mostra anche i risultati di Twitch nella schermata OBS** mostra i risultati di Twitch anche su `/points`.

### Comandi dei giochi
Un elenco di sola lettura dei comandi dei giochi. Il pallino è verde quando il gioco è attivo e grigio quando è spento. Fai clic su **Modifica** per aprire quel gioco nella scheda **Giochi**.

### Messaggio fissato in chat
Crea una riga con i comandi che i tuoi spettatori possono usare, pronta da incollare in chat e fissare. Fai clic su **Copia** accanto a **Twitch** o **YouTube**, inviala in chat e poi fissa quel messaggio.

- Vengono elencati solo i comandi attivi utilizzabili dagli spettatori. I comandi dello staff sono esclusi, il comando di presenza è escluso quando la presenza automatica è attiva, e `!shop` compare solo nella riga di Twitch.
- Compare una nota rossa quando la riga supera il limite della chat (Twitch 500, YouTube 200 caratteri).

## Scheda Elenco premi
### Premi
Fai clic su **+ Aggiungi** e compila:

- **Nome del premio** e **Costo**
- **Dopo il riscatto**:
  - **Avviso in OBS (lo fai tu)**: compare una scheda su `/points` e sei tu a soddisfare il premio
  - **Richiesta brano (suona subito dopo)**: gli spettatori scrivono `!redeem nome premio titolo o link`; il brano viene messo come prossimo in [Richieste musicali](./song-request)
  - **Gira una ruota**: fa girare una delle tue [ruote](./turntable)
  - **Aggiungi tempo al timer**: aggiunge (o toglie) secondi a uno dei tuoi [timer con conto alla rovescia](./timer)
- **Per spettatore per live** e **Attesa** (0 = nessun limite)
- **Richiede la tua approvazione**: il riscatto resta in **In attesa di approvazione** finché non fai clic su **Approva**. **Rifiuta** rimborsa i punti
- **Solo durante la live**

Ogni premio ha un pulsante **Prova** che mostra la sua scheda su OBS (non viene eseguito nulla e nessuno paga). Trascina la maniglia ⠿ per riordinare i premi; l'overlay dell'elenco premi segue lo stesso ordine.

Sotto i premi ci sono **In attesa di approvazione** e **Cronologia riscatti**, separati per Twitch e YouTube.

### Overlay dell'elenco premi
`/points-rewards` mostra ogni premio attivo con il suo costo, e accanto al titolo come riscattarlo. I premi di richiesta brano mostrano sotto il comando completo, ad es. `!redeem Brano successivo titolo o link`. Il suo aspetto si imposta nella scheda **Aspetto**.

## Scheda Giochi
Quattro giochi: **Scommessa**, **Slot machine**, **Dadi** e **Plinko**. Le impostazioni sono condivise tra Twitch e YouTube.

- I giochi funzionano solo mentre sei in live.
- L'app decide ogni risultato; OBS riproduce solo l'animazione.
- I punti vengono scalati (e vinti) nel momento in cui una giocata entra in coda. Tutti i giochi condividono un'unica coda di massimo 20; quando è piena, allo spettatore viene detto di riprovare più tardi e non viene scalato nulla.
- Ogni gioco ha **Puntata minima**, **Puntata massima** (0 = nessun limite) e un'**Attesa** per spettatore. Gli spettatori possono puntare `all`.
- La pagina delle impostazioni mostra il **ritorno a lungo termine** di ogni gioco. Oltre il 100% significa che più gli spettatori giocano, più punti si ritrovano.
- Ogni gioco ha un pulsante **Prova** che riproduce un esempio su OBS.

In cima alla scheda:

- **Testo degli avvisi dei giochi**: font, colore e dimensione degli avvisi sopra il gioco su `/points-games`, ad es. "Bob: La coda dei giochi è piena". Gli avvisi dicono sempre di chi era il comando. Fai clic su **Prova avviso** per scorrere gli esempi.
- **Ritardo del risultato in chat**: i risultati di scommessa, slot machine e dadi arrivano nella chat di Twitch questo numero di secondi dopo che OBS li mostra, così gli spettatori non leggono il risultato prima di vederlo in diretta. Impostalo come il ritardo della tua diretta (di solito 2–10 secondi su Twitch).

Ogni gioco ha le schede **Impostazioni** e **Aspetto**.

### Scommessa
`!gamble 500`. Imposta la **probabilità** di vincita e quanto paga una vittoria (puntata × vincita). Su OBS viene lanciata una moneta. Aspetto: immagini di vittoria/sconfitta, colori della moneta e testi.

### Slot machine
`!slots 500`. Tre rulli; tre uguali pagano la puntata × il moltiplicatore **Tris** di quel simbolo, e due uguali pagano il moltiplicatore comune **Coppia** (0 = niente).

- Da 3 a 8 simboli. Ognuno ha un **Peso** (più è alto, più spesso esce); la probabilità di ciascuno è mostrata accanto. Cambia l'immagine di un simbolo direttamente, o trascina ⠿ per riordinarli.
- Usa i simboli integrati o carica le tue immagini.
- **Immagine della slot**: la slot integrata (puoi cambiarne i tre colori) o un tuo PNG 1024 × 1024 con i fori dei rulli trasparenti. Fai clic su **Scarica modello** per vedere dove vanno i fori e il testo.
- Il suono della rotazione, i clic di arresto e il jingle di vincita si possono attivare o disattivare. Il moltiplicatore può essere mostrato sotto ogni simbolo.

### Dadi
Un round si apre automaticamente ogni N minuti mentre sei in live (di default 30), oppure fai clic su **Apri un round ora**. Gli spettatori puntano durante il tempo delle puntate (di default 60 secondi):

| Puntata | Comando | Vince con |
|---|---|---|
| Dispari / Pari | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Alto / Basso | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| Un numero | da `!1` a `!6`, ad es. `!6 500` | Quel numero |

- Gli spettatori possono fare più puntate in un round, fino al **Massimo per spettatore a round**. Imposta la vincita di ogni puntata.
- Mentre è in corso un round, gli altri giochi sono in pausa e agli spettatori viene detto di riprovare tra poco.
- Terminare la live, **Annulla round (rimborsa puntate)** o chiudere l'app rimborsa tutte le puntate.
- Le puntate non ricevono risposta in chat. Su Twitch, l'apertura del round e il risultato vengono annunciati in chat una volta ciascuno.
- Musica d'attesa (8 tracce integrate o nessuna, con volume) e un suono di lancio.

### Plinko
`!plinko 500`. La pallina cade attraverso 8–12 file di pioli e paga la puntata × il moltiplicatore della casella in cui atterra. I bordi sono rari e le caselle centrali sono comuni; il moltiplicatore di ogni casella lo imposti tu. Uno spettatore può lanciare fino a 5 palline alla volta, e il giocatore successivo in coda non aspetta che il tabellone si chiuda e si riapra. Plinko non risponde mai in chat.

## Scheda Spettatori
Cerca gli spettatori, modifica i punti a mano e guarda la serie di presenze di ciascuno.

- **Giorni di pausa** (presenza giornaliera): segna un giorno in cui nessuno ha potuto segnare la presenza (niente live, un ban, un blackout). Gli spettatori che l'hanno saltato mantengono la serie. Fino a 14 giorni indietro.
- **Live che non contano per le serie** (presenza per live): spunta le live riservate agli iscritti o agli abbonati. Gli spettatori che le hanno saltate mantengono la serie.

I dati degli spettatori sono salvati in un file a parte e ne viene fatto un backup ogni volta che vai in live (vengono conservati gli ultimi 7 backup). Se il file non può essere letto, viene caricato il backup più recente e l'app ti avvisa.

## Scheda Aspetto
Scegli **Presenza / Consultazione punti**, **Classifica** o **Elenco premi** in alto. Ognuno ha un'anteprima, font, colore e dimensione per ogni tipo di testo, colori di sfondo e CSS personalizzato. **Ripristina predefiniti** riporta l'aspetto originale.

Tutti e tre possono essere condivisi come [temi](./themes) e applicati dal Workshop. I giochi hanno le proprie schede **Aspetto** nella scheda **Giochi** e non fanno parte dei temi.

:::info Limiti della versione di prova
- Si può attivare un solo gioco alla volta
- La slot machine non può usare immagini tue (simboli o immagine della slot)
- Solo 1 ricompensa
- Musica di attesa dei dadi: solo brani integrati
- Il nome dei punti non si può cambiare (solo quello predefinito)
- Niente CSS personalizzato, e non si possono applicare temi
- Gli overlay mostrano una filigrana: negli overlay di presenze e giochi mentre è visibile qualcosa, e ogni pochi minuti nella classifica e nell'elenco premi

Vedi [Confronto tra versione di prova e versione completa](../getting-started/trial-comparison).
:::
