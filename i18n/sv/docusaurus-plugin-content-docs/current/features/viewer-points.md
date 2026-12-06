---
sidebar_position: 8.3
---

# Tittarpoäng

Tittare checkar in och tjänar poäng genom att titta på din sändning: genom att chatta, följa, prenumerera, cheera och donera. Poängen kan de lägga på belöningar som du har skapat, eller spela minispel med (hasardspel, enarmad bandit, tärning och plinko). Allt körs i appen: poängen sparas på din dator och resultaten visas i OBS.

Twitch och YouTube har var sin tittarlista och egna poängregler. Belöningar och spel delas av båda plattformarna.

:::tip
Slå på reglaget bredvid **Tittarpoäng** i vänstermenyn och slå sedan på **Twitch** och/eller **YouTube** på fliken **Inställningar**. Poäng delas bara ut medan du sänder live.
:::

:::info YouTube
Appen skriver aldrig i YouTube-chatten. På YouTube visas alla resultat (incheckningar, poängkoll, spelresultat) bara i OBS-overlayerna. YouTube kräver [inloggning med ett klick](../platforms/youtube).
:::

Sidan har sju flikar: **Inställningar**, **Poängkällor**, **Kommandon**, **Belöningslista**, **Spel**, **Tittare** och **Utseende**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## OBS-källornas URL:er
Kopiera URL:erna under **OBS-källadress** högst upp på sidan och lägg till var och en i OBS som en webbläsarkälla. Se [Hur man lägger till källor i OBS](../getting-started/obs-source).

| Källa | URL | Vad den visar |
|---|---|---|
| Incheckning / Poängkoll | `http://127.0.0.1:7272/points` | Ett stämpelkort när en tittare checkar in, och små kort med kommandoresultat (YouTube-resultat visas bara här) |
| Topplista | `http://127.0.0.1:7272/points-board?n=10` | Tittarna med flest poäng, Twitch och YouTube i en lista. `n` anger hur många som visas |
| Spel | `http://127.0.0.1:7272/points-games` | Alla spel, ett i taget, plus spelmeddelanden överst |
| Belöningslista | `http://127.0.0.1:7272/points-rewards` | Alla påslagna belöningar och deras pris, alltid synliga |

:::warning
Incheckningskortet och spelen spelar upp ljud. Markera **Styr ljud via OBS** i webbläsarkällans egenskaper, annars hörs inte ljudet i sändningen.
:::

## Fliken Inställningar
- **Namn på poängen**: vad dina poäng heter, t.ex. ”Kakor”. Används i chattsvar, i OBS och i topplistans rubrik.
- **Incheckningslägen**: välj ett.
  - **Incheckning per sändning**: en gång per sändning. Dagar du inte sänder bryter ingen svit. Går du live igen inom 30 minuter efter att du avslutat räknas det som samma sändning.
  - **Daglig incheckning**: en gång om dagen, för den som sänder varje dag. En dag du inte sänder markerar du som pausdag (se **Tittare**), annars förlorar tittarna sin svit.
- **Automatisk incheckning via chatt**: en tittares första meddelande medan du är live checkar in hen, så ingen behöver skriva incheckningskommandot. Kommandon räknas också: en tittare vars första meddelande är `!points` checkas först in och ser sedan sin nya summa.
- **Svitmilstolpar**: extrapoäng när en tittares incheckningssvit når dessa antal (som standard 7, 14 och 28). Efter den sista ger varje ytterligare N i rad poäng igen. En missad gång nollställer sviten.
- **Ignorerade konton**: konton som aldrig checkar in eller får poäng, t.ex. andra chattbottar. Ett per rad.

## Poängkällor
Ange hur många poäng varje handling ger. Twitch och YouTube har separata inställningar, och varje källa kan stängas av.

| Källa | Kommentar |
|---|---|
| Incheckning per sändning / daglig incheckning | Poäng för varje incheckning |
| Chattmeddelanden | Poäng per meddelande, med nedkylning och ett tak per sändning så att spam inte lönar sig |
| Följ (Twitch) | Bara en gång per person |
| Prenumeration, gåvoprenumerationer (Twitch) | För gåvoprenumerationer får givaren poängen, inte mottagarna |
| Bits (Twitch) | Poäng per 100 Bits |
| Prenumerera (YouTube) | Fungerar bara för personer vars prenumerationer är offentliga |
| Nytt medlemskap, förnyat medlemskap, gåvomedlemskap (YouTube) | För gåvomedlemskap får givaren poängen |
| Super Chat, Super Sticker (YouTube) | |
| Donationer (betaltjänster) | Donationer via ECPay, O'Pay, PayPal och Stripe har bara ett smeknamn, så de flesta kan inte kopplas till en tittare i chatten. Av som standard |

**Rollbonus** multiplicerar incheckning- och chattpoäng för prenumeranter, medlemmar, VIP:ar och moderatorer. Bonusar staplas genom multiplikation (100 × 120 % × 150 % = 180).

## Kommandon
Alla kommandon delar ett prefix (standard `!`). Du kan ändra varje kommandoord. Kommandon som en annan funktion redan använder (Chattbot, Låtönskningar, Utlottningar) visas i rött.

| Kommando | Vem | Vad det gör |
|---|---|---|
| `!checkin` | Alla | Checka in (behövs inte när automatisk incheckning är på) |
| `!points` | Alla | Dina egna poäng. `!points @namn` visar någon annans |
| `!redeem belöningsnamn` | Alla | Lös in en belöning |
| `!shop` | Alla, **Endast Twitch** | Listar belöningarna i Twitch-chatten. YouTube-tittare läser i stället overlayen **Belöningslista** |
| `!addpoints @namn 100` | Streamer och moderatorer | Lägg till poäng (ett negativt tal drar av poäng) |
| `!setpoints @namn 500` | Streamer och moderatorer | Ange en tittares poäng |

Standardorden för kommandon följer appens språk (kinesiska för traditionell / förenklad kinesiska, engelska för övriga). Ord du själv har ändrat behålls.

**Textsvar på Twitch**: varje kommando kan svara i Twitch-chatten; det kan stängas av per kommando. **Visa även Twitch-resultat i OBS-överlägget** visar Twitch-resultat på `/points` också.

### Spelkommandon
En skrivskyddad lista över spelkommandona. Pricken är grön när spelet är på och grå när det är av. Klicka på **Redigera** för att öppna spelet på fliken **Spel**.

### Fäst i chatten
Bygger en rad med de kommandon dina tittare kan använda, redo att klistra in i chatten och fästa. Klicka på **Kopiera** bredvid **Twitch** eller **YouTube**, skicka raden i chatten och fäst sedan meddelandet.

- Bara påslagna kommandon som tittare kan använda listas. Kommandon för moderatorer utelämnas, incheckningskommandot utelämnas när automatisk incheckning är på, och `!shop` finns bara på Twitch-raden.
- En röd anmärkning visas när raden är längre än chattens gräns (Twitch 500, YouTube 200 tecken).

## Fliken Belöningslista
### Belöningar
Klicka på **+ Lägg till** och fyll i:

- **Belöningsnamn** och **Pris**
- **Vid inlösen**:
  - **OBS-avisering (du gör det själv)**: ett kort visas på `/points` och du uppfyller belöningen själv
  - **Låtönskning (spelas härnäst)**: tittare skriver `!redeem belöningsnamn låt eller länk`; låten läggs härnäst i [Låtönskningar](./song-request)
  - **Snurra ett snurrhjul**: snurrar ett av dina [snurrhjul](./turntable)
  - **Lägg till tid på timern**: lägger till (eller drar av) sekunder på en av dina [nedräkningstimrar](./timer)
- **Per tittare per sändning** och **Nedkylning** (0 = ingen gräns)
- **Kräver ditt godkännande**: inlösen väntar under **Väntar på godkännande** tills du klickar på **Godkänn**. **Avvisa** återbetalar poängen
- **Bara under live**

Varje belöning har en **Testa**-knapp som visar dess kort i OBS (inget körs och ingen betalar). Dra i handtaget ⠿ för att ändra ordningen på belöningarna; belöningslistans overlay följer samma ordning.

Under belöningarna finns **Väntar på godkännande** och **Inlösningshistorik**, separat för Twitch och YouTube.

### Belöningslistans overlay
`/points-rewards` visar varje påslagen belöning med sitt pris, och bredvid rubriken hur man löser in. Under låtönskningsbelöningar visas hela kommandot, t.ex. `!redeem Låt nästa låt eller länk`. Utseendet ställs in på fliken **Utseende**.

## Fliken Spel
Fyra spel: **Hasardspel**, **Enarmad bandit**, **Tärning** och **Plinko**. Inställningarna delas av Twitch och YouTube.

- Spelen fungerar bara medan du sänder live.
- Appen avgör varje resultat; OBS spelar bara upp animationen.
- Poäng dras (och vinster betalas ut) i samma ögonblick som ett spel hamnar i kön. Alla spel delar en kö på upp till 20; när den är full får tittaren veta att försöka igen senare, och inget dras.
- Varje spel har **Minsta insats**, **Högsta insats** (0 = ingen gräns) och en **Nedkylning** per tittare. Tittare kan satsa `all`.
- Inställningssidan visar varje spels **återbetalning på sikt**. Över 100 % betyder att tittarna får fler poäng ju mer de spelar.
- Varje spel har en **Testa**-knapp som spelar upp ett exempel i OBS.

Överst på fliken:

- **Text för spelmeddelanden**: typsnitt, färg och storlek på meddelandena ovanför spelet på `/points-games`, t.ex. ”Bob: Spelkön är full”. Meddelandena säger alltid vems kommando det var. Klicka på **Testa meddelande** för att bläddra igenom exemplen.
- **Fördröjning av resultat i chatten**: resultat från hasardspel, enarmad bandit och tärning når Twitch-chatten så här många sekunder efter att OBS visat dem, så att tittarna inte läser resultatet innan de ser det i sändningen. Matcha din sändningsfördröjning (oftast 2–10 sekunder på Twitch).

Varje spel har flikarna **Inställningar** och **Utseende**.

### Hasardspel
`!gamble 500`. Ställ in **vinstchansen** och hur mycket en vinst ger (insats × utbetalning). Ett mynt singlas i OBS. Utseende: vinst-/förlustbilder, myntfärger och texter.

### Enarmad bandit
`!slots 500`. Tre hjul; tre lika ger insats × den symbolens **Tretal**-multiplikator, och två lika ger den gemensamma **Par**-multiplikatorn (0 = ingenting).

- 3 till 8 symboler. Var och en har en **Vikt** (högre dyker upp oftare); chansen för varje visas bredvid. Byt en symbols bild direkt på plats, eller dra ⠿ för att ändra ordningen.
- Använd de inbyggda symbolerna eller ladda upp egna bilder.
- **Maskinbild**: den inbyggda maskinen (du kan ändra dess tre färger) eller en egen PNG på 1024 × 1024 med genomskinliga hål för hjulen. Klicka på **Ladda ner mall** för att se var hålen och texten ska sitta.
- Snurrljud, stoppklick och vinstmelodi kan slås på eller av. Multiplikatorn kan visas under varje symbol.

### Tärning
En runda öppnas automatiskt var N:e minut medan du är live (standard 30), eller klicka på **Öppna en runda nu**. Tittare satsar under satsningstiden (standard 60 sekunder):

| Insats | Kommando | Vinner på |
|---|---|---|
| Udda / Jämnt | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Högt / Lågt | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| Ett tal | `!1` till `!6`, t.ex. `!6 500` | Det talet |

- Tittare kan lägga flera insatser i en runda, upp till **Max per tittare och runda**. Ställ in utbetalningen för varje insats.
- Medan en runda pågår pausas de andra spelen och tittarna får veta att försöka igen strax.
- Att gå offline, **Avbryt rundan (insatser tillbaka)** eller att stänga appen återbetalar alla insatser.
- Insatser får inget chattsvar. På Twitch meddelas rundans öppning och resultatet i chatten en gång vardera.
- Väntemusik (8 inbyggda spår eller ingen, med volym) och ett kastljud.

### Plinko
`!plinko 500`. Kulan faller genom 8–12 rader med piggar och ger insats × multiplikatorn för facket den hamnar i. Kanterna är ovanliga och mittfacken vanliga; du ställer in varje facks multiplikator. En tittare kan släppa upp till 5 kulor åt gången, och nästa spelare i kön behöver inte vänta på att brädet stängs och öppnas igen. Plinko svarar aldrig i chatten.

## Fliken Tittare
Sök efter tittare, ändra poäng för hand och se varje tittares incheckningssvit.

- **Pausdagar** (daglig incheckning): markera en dag då ingen kunde checka in (ingen sändning, en avstängning, ett strömavbrott). Tittare som missade den behåller sin svit. Upp till 14 dagar bakåt.
- **Sändningar som inte räknas i sviter** (incheckning per sändning): bocka för sändningar endast för medlemmar eller endast för prenumeranter. Tittare som missade dem behåller sin svit.

Tittardata sparas i en egen fil och säkerhetskopieras varje gång du går live (de senaste 7 säkerhetskopiorna sparas). Om filen inte kan läsas laddas den senaste säkerhetskopian, och appen meddelar dig.

## Fliken Utseende
Välj **Incheckning / Poängkoll**, **Topplista** eller **Belöningslista** överst. Var och en har förhandsvisning, typsnitt, färg och storlek för varje sorts text, bakgrundsfärger och anpassad CSS. **Återställ standard** återställer utseendet.

Alla tre kan delas som [teman](./themes) och tillämpas från Workshop. Spelen har egna **Utseende**-flikar på fliken **Spel** och ingår inte i teman.

:::info Testversion
- Bara ett spel kan vara på åt gången
- Enarmad bandit kan inte använda egna bilder (symboler eller maskinbild)
- Bara 1 belöning
- Väntemusik för tärningar: bara inbyggda spår
- Poängnamnet kan inte ändras (bara standardnamnet)
- Ingen anpassad CSS, och teman kan inte tillämpas
- Overlayerna visar en vattenstämpel: på incheckning- och speloverlayerna medan något visas, och med några minuters mellanrum på topplistan och belöningslistan

Se [Jämförelse mellan testversion och fullständig version](../getting-started/trial-comparison).
:::
