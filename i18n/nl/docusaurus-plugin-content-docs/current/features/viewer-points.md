---
sidebar_position: 8.3
---

# Kijkerspunten

Kijkers checken in en verdienen punten door naar je stream te kijken: door te chatten, te volgen, te abonneren, Bits te sturen en te doneren. Ze kunnen de punten uitgeven aan beloningen die jij instelt, of er minigames mee spelen (gokken, gokkast, dobbelen en plinko). Alles draait in de app: punten worden op je computer opgeslagen en de resultaten verschijnen in OBS.

Twitch en YouTube hebben elk hun eigen kijkerslijst en puntenregels. Beloningen en spellen worden door beide platforms gedeeld.

:::tip
Zet de schakelaar naast **Kijkerspunten** in het linkermenu aan en zet daarna **Twitch** en/of **YouTube** aan op het tabblad **Instellingen**. Punten worden alleen gegeven terwijl je live bent.
:::

:::info YouTube
De app plaatst nooit tekst in de YouTube-chat. Op YouTube verschijnt elk resultaat (check-ins, puntenopvragingen, spelresultaten) alleen op de OBS-overlays. YouTube vereist [inloggen met één klik](../platforms/youtube).
:::

De pagina heeft zeven tabbladen: **Instellingen**, **Puntenbronnen**, **Commando's**, **Beloningenlijst**, **Spellen**, **Kijkers** en **Weergave**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## OBS-bron-URL's
Kopieer de URL's bij **OBS-bron-URL** bovenaan de pagina en voeg ze elk in OBS toe als browserbron. Zie [Bronnen toevoegen in OBS](../getting-started/obs-source).

| Bron | URL | Wat het toont |
|---|---|---|
| Check-in / Punten opvragen | `http://127.0.0.1:7272/points` | Een stempelkaart wanneer een kijker incheckt, en kleine kaartjes met commandoresultaten (YouTube-resultaten verschijnen alleen hier) |
| Ranglijst | `http://127.0.0.1:7272/points-board?n=10` | De kijkers met de meeste punten, Twitch en YouTube in één lijst. `n` bepaalt hoeveel er worden getoond |
| Spellen | `http://127.0.0.1:7272/points-games` | Elk spel, na elkaar, met spelmeldingen bovenaan |
| Beloningenlijst | `http://127.0.0.1:7272/points-rewards` | Alle ingeschakelde beloningen en hun prijs, altijd zichtbaar |

:::warning
De check-inkaart en de spellen spelen geluid af. Vink **Audio bedienen via OBS** aan in de eigenschappen van de browserbron, anders is het geluid niet te horen op je stream.
:::

## Tabblad Instellingen
- **Naam van de punten**: hoe je punten heten, bijv. "Koekjes". Wordt gebruikt in chatantwoorden, in OBS en in de titel van de ranglijst.
- **Incheckmodi**: kies er één.
  - **Inchecken per stream**: één keer per stream. Dagen waarop je niet streamt, breken de reeks niet. Binnen 30 minuten na het stoppen opnieuw live gaan telt als dezelfde stream.
  - **Dagelijks inchecken**: één keer per dag, voor streamers die elke dag live gaan. Stel een dag waarop je niet streamt in als pauzedag (zie **Kijkers**), anders verliezen kijkers hun reeks.
- **Automatisch inchecken via chat**: het eerste bericht van een kijker terwijl je live bent, checkt die kijker in, zodat niemand het incheckcommando hoeft te typen. Commando's tellen ook: een kijker wiens eerste bericht `!points` is, wordt eerst ingecheckt en ziet daarna het nieuwe totaal.
- **Reeksmijlpalen**: extra punten wanneer de incheckreeks van een kijker deze aantallen bereikt (standaard 7, 14 en 28). Na de laatste geeft elke N keer op rij opnieuw punten. Eén keer missen zet de reeks terug op nul.
- **Genegeerde accounts**: accounts die nooit inchecken of punten verdienen, bijv. andere chatbots. Eén per regel.

## Puntenbronnen
Stel in hoeveel punten elke actie oplevert. Twitch en YouTube hebben aparte instellingen, en elke bron kan worden uitgeschakeld.

| Bron | Opmerkingen |
|---|---|
| Inchecken per stream / dagelijks | Punten per check-in |
| Chatberichten | Punten per bericht, met een afkoeltijd en een maximum per stream zodat spammen niet loont |
| Volgen (Twitch) | Maar één keer per persoon |
| Abonnement, cadeau-abonnementen (Twitch) | Cadeau-abonnementen geven punten aan de gever, niet aan de ontvangers |
| Bits (Twitch) | Punten per 100 Bits |
| Abonneren (YouTube) | Werkt alleen voor mensen van wie de abonnementen openbaar zijn |
| Nieuw lid, lidmaatschapsverlenging, cadeaulidmaatschappen (YouTube) | Cadeaulidmaatschappen geven punten aan de gever |
| Super Chat, Super Sticker (YouTube) | |
| Donaties (betaaldiensten) | Donaties via ECPay, O'Pay, PayPal en Stripe hebben alleen een bijnaam, dus de meeste kunnen niet aan een chatkijker worden gekoppeld. Standaard uit |

**Rolbonussen** vermenigvuldigen de check-in- en chatpunten voor abonnees, leden, VIP's en moderators. Bonussen stapelen door te vermenigvuldigen (100 × 120% × 150% = 180).

## Commando's
Alle commando's delen één voorvoegsel (standaard `!`). Je kunt elk commandowoord wijzigen. Commando's die een andere functie al gebruikt (Chatbot, Muziekverzoeken, Weggeefacties) worden in het rood getoond.

| Commando | Wie | Wat het doet |
|---|---|---|
| `!checkin` | Iedereen | Inchecken (niet nodig als automatisch inchecken aan staat) |
| `!points` | Iedereen | Je eigen punten. `!points @naam` toont die van iemand anders |
| `!redeem beloningsnaam` | Iedereen | Een beloning inwisselen |
| `!shop` | Iedereen, **Alleen Twitch** | Toont de beloningen in de Twitch-chat. YouTube-kijkers lezen in plaats daarvan de overlay **Beloningenlijst** |
| `!addpoints @naam 100` | Streamer en MOD's | Punten toevoegen (gebruik een negatief getal om punten af te nemen) |
| `!setpoints @naam 500` | Streamer en MOD's | De punten van een kijker instellen |

De standaard commandowoorden volgen de taal van de app (Chinees voor Traditioneel / Vereenvoudigd Chinees, Engels voor de rest). Woorden die je zelf hebt gewijzigd, blijven behouden.

**Tekstantwoorden op Twitch**: elk commando kan antwoorden in de Twitch-chat; je zet dit per commando uit. **Twitch-resultaten ook op het OBS-scherm tonen** toont Twitch-resultaten ook op `/points`.

### Spelcommando's
Een alleen-lezen lijst van de spelcommando's. De stip is groen als het spel aan staat en grijs als het uit staat. Klik op **Bewerken** om dat spel te openen op het tabblad **Spellen**.

### Vastgezet chatbericht
Maakt één regel met de commando's die je kijkers kunnen gebruiken, klaar om in de chat te plakken en vast te zetten. Klik op **Kopiëren** naast **Twitch** of **YouTube**, stuur de regel in de chat en zet dat bericht vast.

- Alleen ingeschakelde commando's die kijkers kunnen gebruiken staan erin. Staffcommando's worden weggelaten, het incheckcommando wordt weggelaten als automatisch inchecken aan staat, en `!shop` staat alleen in de Twitch-regel.
- Er verschijnt een rode melding als de regel langer is dan de chatlimiet (Twitch 500, YouTube 200 tekens).

## Tabblad Beloningenlijst
### Beloningen
Klik op **+ Toevoegen** en vul in:

- **Naam van beloning** en **Prijs**
- **Na inwisselen**:
  - **OBS-melding (je doet het zelf)**: er verschijnt een kaart op `/points` en je voert de beloning zelf uit
  - **Muziekverzoek (speelt als volgende)**: kijkers typen `!redeem beloningsnaam titel of link`; het nummer wordt als volgende ingepland in [Muziekverzoeken](./song-request)
  - **Aan een draairad draaien**: draait aan een van je [draairaden](./turntable)
  - **Tijd aan timer toevoegen**: voegt seconden toe aan (of haalt ze af van) een van je [afteltimers](./timer)
- **Per kijker per stream** en **Afkoeltijd** (0 = geen limiet)
- **Vereist jouw goedkeuring**: de inwisseling wacht onder **Wacht op goedkeuring** tot je op **Goedkeuren** klikt. **Afwijzen** geeft de punten terug
- **Alleen tijdens live**

Elke beloning heeft een knop **Testen** die de kaart in OBS toont (er wordt niets uitgevoerd en niemand betaalt). Sleep de ⠿-greep om de beloningen te herschikken; de beloningenlijst-overlay volgt dezelfde volgorde.

Onder de beloningen staan **Wacht op goedkeuring** en **Inwisselgeschiedenis**, apart voor Twitch en YouTube.

### Beloningenlijst-overlay
`/points-rewards` toont elke ingeschakelde beloning met de prijs, en naast de titel hoe je inwisselt. Bij muziekverzoekbeloningen staat het volledige commando eronder, bijv. `!redeem Nummer als volgende titel of link`. Het uiterlijk stel je in op het tabblad **Weergave**.

## Tabblad Spellen
Vier spellen: **Gokken**, **Gokkast**, **Dobbelen** en **Plinko**. De instellingen worden gedeeld door Twitch en YouTube.

- Spellen werken alleen terwijl je live bent.
- De app bepaalt elk resultaat; OBS speelt alleen de animatie af.
- Punten worden afgeschreven (en gewonnen) op het moment dat een spel in de wachtrij komt. Alle spellen delen één wachtrij van maximaal 20; als die vol is, krijgt de kijker te horen dat die het later opnieuw moet proberen en wordt er niets afgeschreven.
- Elk spel heeft een **Minimale inzet**, **Maximale inzet** (0 = geen limiet) en een **Afkoeltijd** per kijker. Kijkers kunnen `all` inzetten.
- De instellingenpagina toont de **uitbetaling op lange termijn** van elk spel. Boven 100% betekent dat kijkers meer punten overhouden naarmate ze meer spelen.
- Elk spel heeft een knop **Testen** die een voorbeeld in OBS afspeelt.

Bovenaan het tabblad:

- **Tekst van spelmeldingen**: lettertype, kleur en grootte van de meldingen boven het spel op `/points-games`, bijv. "Bob: De spelwachtrij is vol". Meldingen zeggen altijd van wie het commando was. Klik op **Melding testen** om de voorbeelden te doorlopen.
- **Vertraging van resultaat in chat**: resultaten van gokken, de gokkast en dobbelen verschijnen dit aantal seconden nadat OBS ze toont in de Twitch-chat, zodat kijkers het resultaat niet lezen voordat ze het op de stream zien. Stem dit af op je streamvertraging (meestal 2–10 seconden op Twitch).

Elk spel heeft de tabbladen **Instellingen** en **Weergave**.

### Gokken
`!gamble 500`. Stel de **kans** op winst in en hoeveel een winst uitbetaalt (inzet × uitbetaling). In OBS wordt een munt opgegooid. Weergave: afbeeldingen voor winst/verlies, muntkleuren en tekst.

### Gokkast
`!slots 500`. Drie rollen; drie gelijke symbolen betalen inzet × de vermenigvuldiger **Drie gelijk** van dat symbool, en twee gelijke betalen de gedeelde vermenigvuldiger **Paar** (0 = niets).

- 3 tot 8 symbolen. Elk heeft een **Gewicht** (hoger komt vaker voor); de kans van elk symbool staat ernaast. Wijzig de afbeelding van een symbool ter plekke, of sleep ⠿ om ze te herschikken.
- Gebruik de ingebouwde symbolen of upload je eigen afbeeldingen.
- **Afbeelding gokkast**: de ingebouwde gokkast (je kunt de drie kleuren wijzigen), of je eigen PNG van 1024 × 1024 met doorzichtige openingen voor de rollen. Klik op **Sjabloon downloaden** om te zien waar de openingen en de tekst komen.
- Draaigeluid, stopklikken en een winstdeuntje kunnen aan of uit. De vermenigvuldiger kan onder elk symbool worden getoond.

### Dobbelen
Er opent automatisch elke N minuten een ronde terwijl je live bent (standaard 30), of klik op **Nu een ronde openen**. Kijkers zetten in tijdens de inzettijd (standaard 60 seconden):

| Inzet | Commando | Wint bij |
|---|---|---|
| Oneven / Even | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Hoog / Laag | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| Eén getal | `!1` tot `!6`, bijv. `!6 500` | Dat getal |

- Kijkers kunnen meerdere inzetten in één ronde plaatsen, tot het **Max. per kijker per ronde**. Stel de uitbetaling per inzet in.
- Terwijl er een ronde loopt, worden de andere spellen gepauzeerd en krijgen kijkers te horen dat ze het zo meteen opnieuw moeten proberen.
- Offline gaan, **Ronde annuleren (inzetten terug)** of de app sluiten geeft alle inzetten terug.
- Inzetten krijgen geen chatantwoord. Op Twitch worden het openen van de ronde en het resultaat elk één keer in de chat aangekondigd.
- Wachtmuziek (8 ingebouwde nummers of geen, met volume) en een werpgeluid.

### Plinko
`!plinko 500`. De bal valt door 8–12 rijen pinnen en betaalt inzet × de vermenigvuldiger van het vak waarin hij landt. De randen zijn zeldzaam en de middelste vakken komen vaak voor; je stelt de vermenigvuldiger van elk vak zelf in. Een kijker kan tot 5 ballen tegelijk laten vallen, en de volgende speler in de rij hoeft niet te wachten tot het bord sluit en weer opent. Plinko antwoordt nooit in de chat.

## Tabblad Kijkers
Zoek kijkers, bewerk punten handmatig en bekijk de incheckreeks van elke kijker.

- **Pauzedagen** (dagelijks inchecken): markeer een dag waarop niemand kon inchecken (geen stream, een ban, een stroomstoring). Kijkers die de dag misten, houden hun reeks. Tot 14 dagen terug.
- **Streams die niet meetellen voor reeksen** (inchecken per stream): vink streams aan die alleen voor leden of abonnees waren. Kijkers die ze misten, houden hun reeks.

De kijkersgegevens worden in een eigen bestand opgeslagen en elke keer dat je live gaat geback-upt (de laatste 7 back-ups worden bewaard). Als het bestand niet gelezen kan worden, wordt de nieuwste back-up geladen en laat de app het je weten.

## Tabblad Weergave
Kies bovenaan **Check-in / Punten opvragen**, **Ranglijst** of **Beloningenlijst**. Elk heeft een voorbeeld, lettertype, kleur en grootte voor elk soort tekst, achtergrondkleuren en aangepaste CSS. **Standaard herstellen** zet het uiterlijk terug.

Alle drie kunnen als [thema's](./themes) worden gedeeld en vanuit de Workshop worden toegepast. Spellen hebben hun eigen **Weergave**-tabbladen op het tabblad **Spellen** en maken geen deel uit van thema's.

:::info Beperkingen van de proefversie
- Er kan maar één spel tegelijk aan staan
- De gokkast kan geen eigen afbeeldingen gebruiken (symbolen of afbeelding gokkast)
- Maar 1 beloning
- Wachtmuziek bij dobbelen: alleen ingebouwde nummers
- Naam van de punten niet aan te passen (alleen standaardnaam)
- Geen aangepaste CSS, en thema's kunnen niet worden toegepast
- De overlays tonen een watermerk: op de check-in- en spellenoverlays zolang er iets wordt getoond, en om de paar minuten op de ranglijst en de beloningenlijst

Zie [Vergelijking tussen proefversie en volledige versie](../getting-started/trial-comparison).
:::
