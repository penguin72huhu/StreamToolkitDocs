---
sidebar_position: 8
---

# Donatiemeldingen

Toont een melding met afbeelding, geluid, naam van de donateur, bedrag en bericht wanneer iemand doneert.

## OBS-bron-URL

```
http://127.0.0.1:7272/donate-alert
```

Kopieer de URL bovenaan de pagina **Instellingen voor Donatiemeldingen** en voeg deze in OBS toe als browserbron. Zie [Bronnen toevoegen in OBS](../getting-started/obs-source).

:::warning
Meldingen spelen een geluid af. Vink **Audio bedienen via OBS** aan in de eigenschappen van de browserbron, anders is het geluid niet te horen op de stream.
:::

Gebruik de schakelaar naast **Donatiemeldingen** in de linkerzijbalk om meldingen aan of uit te zetten. Zolang deze uit staat, worden er geen meldingen getoond (ook geen testmeldingen), maar donaties worden nog wel vastgelegd op het [Donatiebord](./sponsors).

Komen er meerdere donaties kort na elkaar binnen, dan worden de meldingen in een wachtrij gezet en na elkaar getoond.

{/* TODO: 截圖 — 贊助通知設定頁 */}

## Tabblad Instellingen

### Platform koppelen

Vink de platforms aan die een melding moeten activeren: **Twitch**, **YouTube**, **PayPal**, **Stripe**, **O'Pay**, **ECPay**. Een groen bolletje betekent dat het platform verbonden is; anders toont de rij **(niet verbonden)**. Deze selectievakjes gelden alleen voor meldingen, niet voor de Donatiebalk of het Donatiebord.

**Twitch ⚙️** (wordt getoond als Twitch verbonden en aangevinkt is):

1. Kies **Bits en abonnementen meetellen**, **Alleen Bits meetellen** of **Alleen abonnementen meetellen**
2. **Herabonnementen meetellen**: of herabonnementen een melding activeren (wordt getoond als abonnementen worden meegeteld)
3. **Minder dan [N] Bits worden niet meegeteld**: vink dit aan en vul een minimum in, zodat kleinere cheers geen melding activeren (wordt getoond als Bits worden meegeteld)
4. Klik op **Opslaan**

**YouTube ⚙️**:

- **Kijkersnamen tonen in plaats van @handles**: alleen beschikbaar nadat je je hebt aangemeld met Google.
- **Meegetelde gebeurtenissen**: **Super Chat**, **Super Sticker**, **Nieuw lid**, **Lidmaatschapsverlenging**, **Cadeaulidmaatschap**, **Juwelen**. Voor **Juwelen** is aanmelden met Google vereist.

Als de YouTube-livechat niet gekoppeld is, toont de rij **Geen chat-URL verbonden** met **Automatisch verbinden** (aanmelden met Google vereist) en **Handmatig invoeren** (brengt je naar het veld voor de chat-URL in Instellingen). Is er een lidmaatschapsgebeurtenis aangevinkt maar zijn er geen lidmaatschapsprijzen ingesteld, klik dan op **⚠ Geen lidmaatschapsprijzen** om ze in te stellen. Zie [YouTube-instellingen](../platforms/youtube-settings).

Zie [PayPal](../payments/paypal), [Stripe](../payments/stripe), [O'Pay](../payments/opay) en [ECPay](../payments/ecpay) om PayPal, Stripe, O'Pay of ECPay te koppelen.

### Instellingen

| Veld | Beschrijving |
|-------|-------------|
| **Automatisch omrekenen naar eigen valuta** | Standaard aan. Toont het bedrag omgerekend naar de **Donatievaluta** die is ingesteld op de pagina Instellingen. |
| **Weergaveduur** | Hoe lang elke melding in beeld blijft, in seconden. Standaard: 6. |

### Voorlezen

Vink **Donatieberichten voorlezen** aan en de melding in OBS leest het bericht van de donateur voor met de ingebouwde stemmen van Windows. Je hoeft niets te installeren in de app. Berichten worden in het geluid van de melding zelf voorgelezen, dus **Audio bedienen via OBS** geldt ook voor ze.

| Veld | Beschrijving |
|------|--------------|
| **Platform koppelen** | Van welke platforms donaties worden voorgelezen. |
| **Uitgesproken tekst** | Wat er wordt voorgelezen. `{name}` = naam van de donateur, `{amount}` = bedrag, `{message}` = bericht. Laat leeg voor de standaardtekst. |
| **Zonder bericht** | **Alleen naam en bedrag** of **Niet voorlezen**. |
| **Minimumbedrag** | Donaties onder dit bedrag (in je eigen valuta) worden niet voorgelezen. 0 = alles voorlezen. |
| **Maximaal voorlezen** | Lange berichten worden ingekort tot dit aantal tekens. Links en emoji worden nooit voorgelezen. |
| **Geblokkeerde woorden** | Eén woord per regel. Als de naam of het bericht er een bevat: **Alles overslaan** of **Alleen dat woord overslaan**. |
| **Stem** | De talen die nu voorgelezen kunnen worden, en welke Windows-stem elke taal voorleest (**Automatisch** kiest bij voorkeur een vrouwenstem). **Snelheid**, **Toonhoogte** en **Volume** gelden voor allemaal. |
| **Voorbeeld** | Vul een testnaam en testbericht in en klik op **▶ Afspelen** om het te horen. Er wordt niets naar OBS gestuurd. |
| **Sneltoets voorlezen overslaan** | Stopt het voorlezen dat bezig is. **Huidige voorlezing overslaan** doet hetzelfde met een klik. |

Elk deel van de zin wordt in zijn eigen taal voorgelezen: de uitgesproken tekst in de taal van de app, en de naam en het bericht van de donateur in de taal waarin ze geschreven zijn.

:::warning Alleen geïnstalleerde talen worden voorgelezen
Alleen talen waarvoor een stem in Windows is geïnstalleerd, kunnen worden voorgelezen. Ze staan onder **Talen die nu voorgelezen kunnen worden**. Een bericht in een andere taal wordt overgeslagen (de rest van de zin wordt wel voorgelezen). Wil je meer talen laten voorlezen, voeg dan hun stemmen toe in Windows, zie hieronder.
:::

<a id="windows-voices"></a>

### Spraaktalen toevoegen in Windows

1. Klik in de app op **Spraakinstellingen van Windows openen** (onder **Stem**). Je kunt ook zelf in Windows **Instellingen** → **Tijd en taal** → **Spraak** openen.
2. Klik onder **Stemmen beheren** op **Stemmen toevoegen**.
3. Vink de gewenste talen aan en klik op **Toevoegen**. Windows downloadt ze, wat een paar minuten kan duren.
4. Klik terug in de app op **Opnieuw detecteren**. De nieuwe talen verschijnen onder **Talen die nu voorgelezen kunnen worden**.

Verschijnt een taal niet na **Opnieuw detecteren**, start Stream Toolkit dan opnieuw. Verschijnt hij dan nog steeds niet, voeg de taal toe via **Instellingen** → **Tijd en taal** → **Taal en regio** → **Een taal toevoegen**, controleer of **Tekst-naar-spraak** is aangevinkt en probeer het opnieuw.

:::note
- Voor het toevoegen van stemmen is een internetverbinding nodig, en mogelijk wordt om beheerdersrechten gevraagd.
- De "natuurlijke stemmen" die je toevoegt in de instellingen van Verteller werken alleen in Verteller en kunnen niet door andere apps worden gebruikt.
- Sommige talen hebben alleen een mannenstem. Dan wordt die stem gebruikt.
:::

:::info Proefversie
Voorlezen is alleen beschikbaar in de volledige versie.
:::

## Tabblad Weergave

### Voorbeeld

Het voorbeeld gebruikt dezelfde pagina als de OBS-bron. Gebruik de kleurkiezer naast **Voorbeeld** om de achtergrond van het voorbeeld te wijzigen en klik op **▶ Animatie opnieuw** om de meldingsanimatie opnieuw af te spelen.

### Uniforme stijl / Per platform apart

- **Uniforme stijl**: alle platforms gebruiken dezelfde meldingsstijl.
- **Per platform apart**: elk platform heeft een eigen stijl. Kies het platform met de knoppen eronder (**Twitch**, **YouTube**, **O'Pay**, **ECPay**, **PayPal**, **Stripe**) en bewerk de instellingen. Bij de eerste keer overschakelen nemen platforms die je nog niet hebt aangepast de huidige uniforme stijl over, elk met een eigen kleur voor de aftelbalk.

**Standaard herstellen** zet de stijl die je bewerkt terug naar de standaardstijl.

### Afbeelding

- **Afbeelding kiezen**: kies een afbeelding uit het assetbeheer. Zonder afbeelding wordt een hartje-emoji getoond. **Wissen** verwijdert de afbeelding.
- **Afbeeldingsgrootte**: 1–400 px.
- **Afbeeldingspositie**: **Links**, **Rechts**, **Boven** of **Onder**.

### Geluid

Kies een ingebouwd geluid: **Geen**, **Belletje** (standaard), **Munt**, **Bel**, **Plop**, **Fanfare**. Klik op **▶** om te luisteren. Klik op **Geluid kiezen** om je eigen geluidsbestand uit het assetbeheer te gebruiken.

### Tekstweergave

- **Standaard**: bedrag, naam van de donateur en bericht worden op aparte regels getoond.
- **Aangepaste tekst**: schrijf je eigen regel. Gebruik `{name}` voor de naam van de donateur en `{amount}` voor het bedrag, bijv. `Bedankt {name} voor je donatie van {amount}!`

### Tekst en kleur

- **Tekst**: stel lettertype, grootte en kleur in voor **Bedrag**, **Naam van donateur** en **Bericht** (plus **Aangepaste tekst** in de modus Aangepaste tekst).
- **Kleur**: **Achtergrond**, **Schaduw** en **Aftelbalk**.

### Aangepaste CSS

Klap **Aangepaste CSS** uit om de CSS te bewerken van de stijl die je bewerkt (uniform of het gekozen platform). **Standaard herstellen** zet de sjabloon-CSS terug en **Assets beheren** opent het assetbeheer. Hier kun je ook Steam Workshop-thema's toepassen. Zolang een thema is toegepast, is de CSS alleen-lezen. Zie [Thema's](./themes).

## Meldingen testen

Klik op de pagina **Instellingen** op **Testmelding** naast **Donatieplatformkoppeling**:

1. Vul **Testnaam**, **Testbericht** en **Testbedrag** in en kies een **Testplatform**
2. Klik op **Testmelding versturen**

In het gedeelte **YouTube Super Chat-test** kun je een ruwe **Bedragtekst** invullen (bijv. `$5.00`, `¥500`, `NT$150`) en op **Test-Super Chat versturen** klikken om het verwerken van bedragen en het omrekenen van valuta te testen.

:::note
Een testmelding wordt behandeld als een echte donatie: deze wordt ook toegevoegd aan de [Donatiebalk](./donate) en het [Donatiebord](./sponsors) als die platforms daar zijn aangevinkt.
:::

:::info Proefversie
Aangepaste CSS is alleen beschikbaar in de volledige versie. Echte betaaldiensten (PayPal / Stripe / O'Pay / ECPay) en de YouTube-lidmaatschapsgebeurtenissen en Juwelen kunnen niet worden gebruikt in de proefversie, en de melding toont een watermerk in OBS. Zie [Vergelijking tussen proefversie en volledige versie](../getting-started/trial-comparison).
:::

## Veelgestelde vragen

**Q: Geen geluid op de stream?**
Controleer of **Audio bedienen via OBS** is aangevinkt in de eigenschappen van de browserbron en of de bron niet is gedempt in de OBS-mixer. Controleer ook of **Geluid** niet op **Geen** staat.

**Q: Ik heb de OBS-bron later toegevoegd. Worden eerdere meldingen opnieuw afgespeeld?**
Nee. Een nieuw geopende bron toont alleen meldingen die binnenkomen nadat hij verbinding heeft gemaakt.
