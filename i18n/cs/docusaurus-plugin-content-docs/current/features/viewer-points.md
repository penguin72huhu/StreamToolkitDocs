---
sidebar_position: 8.3
---

# Body diváků

Diváci se zapisují do docházky a získávají body za sledování vašeho streamu: za psaní do chatu, sledování kanálu, odběry, Bits a dary. Body mohou utratit za odměny, které nastavíte, nebo s nimi hrát minihry (hazard, automat, kostky a plinko). Vše běží v aplikaci: body se ukládají ve vašem počítači a výsledky se zobrazují v OBS.

Twitch a YouTube mají každý vlastní seznam diváků a vlastní pravidla pro body. Odměny a hry jsou pro obě platformy společné.

:::tip
Zapněte přepínač vedle **Body diváků** v levém postranním panelu a pak na kartě **Nastavení** zapněte **Twitch** a/nebo **YouTube**. Body se udělují jen během vysílání.
:::

:::info YouTube
Aplikace nikdy nepíše do chatu YouTube. Na YouTube se všechny výsledky (docházka, dotazy na body, výsledky her) zobrazují jen v overlayích OBS. YouTube vyžaduje [přihlášení jedním kliknutím](../platforms/youtube).
:::

Stránka má sedm karet: **Nastavení**, **Zdroje bodů**, **Příkazy**, **Seznam odměn**, **Hry**, **Diváci** a **Vzhled**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## URL zdrojů pro OBS
Zkopírujte URL z části **URL zdroje pro OBS** v horní části stránky a každou z nich přidejte do OBS jako prohlížeč. Viz [Jak přidat zdroje v OBS](../getting-started/obs-source).

| Zdroj | URL | Co zobrazuje |
|---|---|---|
| Docházka / Dotaz na body | `http://127.0.0.1:7272/points` | Kartu s razítkem, když se divák zapíše do docházky, a malé karty s výsledky příkazů (výsledky z YouTube se zobrazují jen zde) |
| Žebříček | `http://127.0.0.1:7272/points-board?n=10` | Diváky s nejvíce body, Twitch i YouTube v jednom seznamu. `n` určuje, kolik diváků se zobrazí |
| Hry | `http://127.0.0.1:7272/points-games` | Všechny hry jednu po druhé a nahoře herní oznámení |
| Seznam odměn | `http://127.0.0.1:7272/points-rewards` | Všechny zapnuté odměny a jejich cenu, stále viditelné |

:::warning
Karta docházky a hry přehrávají zvuky. Ve vlastnostech prohlížeče zaškrtněte **Ovládat zvuk přes OBS**, jinak zvuk ve streamu nebude slyšet.
:::

## Karta Nastavení
- **Název bodů**: jak se vaše body jmenují, např. „Sušenky“. Používá se v odpovědích v chatu, v OBS a v nadpisu žebříčku.
- **Režimy docházky**: vyberte jeden.
  - **Docházka za stream**: jednou za stream. Dny, kdy nestreamujete, sérii nepřeruší. Když znovu začnete vysílat do 30 minut od konce, počítá se to jako stejný stream.
  - **Denní docházka**: jednou denně, pro streamery, kteří vysílají každý den. Den bez streamu nastavte jako den pauzy (viz **Diváci**), jinak diváci přijdou o sérii.
- **Automatická docházka z chatu**: první zpráva diváka během vysílání ho zapíše do docházky, takže nikdo nemusí psát příkaz docházky. Počítají se i příkazy: divák, jehož první zprávou je `!points`, se nejdřív zapíše a pak uvidí nový stav.
- **Milníky série**: body navíc, když série docházky diváka dosáhne těchto počtů (výchozí 7, 14 a 28). Po posledním milníku se body udělují znovu za každých dalších N v řadě. Jedno vynechání sérii vynuluje.
- **Ignorované účty**: účty, které se nikdy nezapisují do docházky ani nezískávají body, např. jiní chatovací boti. Jeden na řádek.

## Zdroje bodů
Nastavte, kolik bodů dává každá akce. Twitch a YouTube mají oddělená nastavení a každý zdroj lze vypnout.

| Zdroj | Poznámky |
|---|---|
| Docházka za stream / denní docházka | Body za každou docházku |
| Zprávy v chatu | Body za zprávu, s prodlevou a limitem na stream, aby se spamování nevyplácelo |
| Sledování (Twitch) | Jen jednou na osobu |
| Odběr, darované odběry (Twitch) | Za darované odběry dostává body dárce, ne obdarovaní |
| Bits (Twitch) | Body za každých 100 Bits |
| Odběr (YouTube) | Funguje jen u lidí, kteří mají odběry veřejné |
| Nové členství, obnovení členství, darovaná členství (YouTube) | Za darovaná členství dostává body dárce |
| Super Chat, Super Sticker (YouTube) | |
| Dary (platební služby) | Dary přes ECPay, O'Pay, PayPal a Stripe mají jen přezdívku, takže většinu nelze spárovat s divákem v chatu. Ve výchozím stavu vypnuto |

**Bonusy za roli** násobí body za docházku a chat pro odběratele, členy, VIP a moderátory. Bonusy se sčítají násobením (100 × 120 % × 150 % = 180).

## Příkazy
Všechny příkazy sdílejí jednu předponu (výchozí `!`). Každé slovo příkazu lze změnit. Příkazy, které už používá jiná funkce (Chatovací bot, Hudební přání, Losování), se zobrazují červeně.

| Příkaz | Kdo | Co dělá |
|---|---|---|
| `!checkin` | Všichni | Zápis do docházky (není potřeba, když je zapnutá automatická docházka) |
| `!points` | Všichni | Vlastní body. `!points @jméno` zobrazí body někoho jiného |
| `!redeem název odměny` | Všichni | Vyměnit body za odměnu |
| `!shop` | Všichni, **Pouze Twitch** | Vypíše odměny do chatu Twitch. Diváci YouTube místo toho sledují overlay **Seznam odměn** |
| `!addpoints @jméno 100` | Streamer a moderátoři | Přidat body (záporné číslo body ubere) |
| `!setpoints @jméno 500` | Streamer a moderátoři | Nastavit divákovi body |

Výchozí slova příkazů se řídí jazykem aplikace (čínská pro tradiční / zjednodušenou čínštinu, anglická pro ostatní). Slova, která jste sami změnili, zůstanou zachována.

**Textové odpovědi na Twitch**: každý příkaz může odpovídat v chatu Twitch; u každého příkazu to lze vypnout. **Zobrazovat výsledky z Twitch i na obrazovce OBS** zobrazuje výsledky z Twitch také na `/points`.

### Herní příkazy
Seznam herních příkazů jen pro čtení. Tečka je zelená, když je hra zapnutá, a šedá, když je vypnutá. Kliknutím na **Upravit** otevřete danou hru na kartě **Hry**.

### Připnutí v chatu
Sestaví jeden řádek se seznamem příkazů, které mohou vaši diváci používat, připravený k vložení do chatu a připnutí. Klikněte na **Kopírovat** vedle **Twitch** nebo **YouTube**, pošlete řádek do chatu a tuto zprávu připněte.

- Uvedeny jsou jen zapnuté příkazy, které mohou diváci používat. Příkazy pro moderátory se vynechávají, příkaz docházky se vynechá, když je zapnutá automatická docházka, a `!shop` je jen v řádku pro Twitch.
- Když je řádek delší než limit chatu (Twitch 500, YouTube 200 znaků), zobrazí se červená poznámka.

## Karta Seznam odměn
### Odměny
Klikněte na **+ Přidat** a vyplňte:

- **Název odměny** a **Cena**
- **Po výměně**:
  - **Upozornění v OBS (provedete sami)**: na `/points` se zobrazí karta a odměnu splníte sami
  - **Hudební přání (hraje jako další)**: diváci napíšou `!redeem název odměny skladba nebo odkaz`; skladba se zařadí jako další v [Hudebních přáních](./song-request)
  - **Zatočit kolem**: roztočí jedno z vašich [kol štěstí](./turntable)
  - **Přidat čas časovači**: přidá (nebo ubere) sekundy na jednom z vašich [odpočítávacích časovačů](./timer)
- **Na diváka za stream** a **Prodleva** (0 = bez omezení)
- **Vyžaduje vaše schválení**: výměna čeká v části **Čeká na schválení**, dokud ji tlačítkem **Schválit** neschválíte. **Zamítnout** vrátí body
- **Jen během vysílání**

Každá odměna má tlačítko **Otestovat**, které zobrazí její kartu v OBS (nic se neprovede a nikdo neplatí). Přetažením úchytu ⠿ změníte pořadí odměn; overlay seznamu odměn má stejné pořadí.

Pod odměnami jsou **Čeká na schválení** a **Historie výměn**, zvlášť pro Twitch a YouTube.

### Overlay seznamu odměn
`/points-rewards` zobrazuje každou zapnutou odměnu s cenou a vedle nadpisu, jak odměnu vyměnit. Pod odměnami s hudebním přáním je celý příkaz, např. `!redeem Skladba další skladba nebo odkaz`. Vzhled se nastavuje na kartě **Vzhled**.

## Karta Hry
Čtyři hry: **Hazard**, **Automat**, **Kostky** a **Plinko**. Nastavení jsou společná pro Twitch a YouTube.

- Hry fungují jen během vysílání.
- O každém výsledku rozhoduje aplikace; OBS jen přehrává animaci.
- Body se odečtou (a výhra připíše) v okamžiku, kdy se hra zařadí do fronty. Všechny hry sdílejí jednu frontu až pro 20 her; když je plná, divák dostane zprávu, ať to zkusí později, a nic se neodečte.
- Každá hra má **Min. sázka**, **Max. sázka** (0 = bez omezení) a **Prodleva** pro každého diváka. Diváci mohou vsadit `all`.
- Stránka nastavení ukazuje **dlouhodobou návratnost** každé hry. Nad 100 % znamená, že čím víc diváci hrají, tím víc bodů získávají.
- Každá hra má tlačítko **Otestovat**, které přehraje ukázku v OBS.

V horní části karty:

- **Text herních oznámení**: písmo, barva a velikost oznámení nad hrou na `/points-games`, např. „Bob: Fronta her je plná“. Oznámení vždy uvádějí, čí to byl příkaz. Kliknutím na **Otestovat oznámení** projdete ukázky.
- **Zpoždění výsledku v chatu**: výsledky hazardu, automatu a kostek dorazí do chatu Twitch tolik sekund poté, co je zobrazí OBS, aby diváci nečetli výsledek dřív, než ho uvidí ve streamu. Nastavte podle zpoždění svého streamu (na Twitch obvykle 2–10 sekund).

Každá hra má karty **Nastavení** a **Vzhled**.

### Hazard
`!gamble 500`. Nastavte **šanci** na výhru a kolik výhra vyplácí (sázka × výplata). V OBS se hodí mincí. Vzhled: obrázky výhry/prohry, barvy mince a texty.

### Automat
`!slots 500`. Tři válce; tři stejné vyplácejí sázku × násobitel **Trojice** daného symbolu a dva stejné společný násobitel **Dvojice** (0 = nic).

- 3 až 8 symbolů. Každý má **Váhu** (vyšší padá častěji); vedle je zobrazena šance každého z nich. Obrázek symbolu lze vyměnit přímo na místě a pořadí změnit přetažením ⠿.
- Použijte vestavěné symboly nebo nahrajte vlastní obrázky.
- **Obrázek automatu**: vestavěný automat (jeho tři barvy lze změnit) nebo vlastní PNG 1024 × 1024 s průhlednými otvory pro válce. Kliknutím na **Stáhnout šablonu** uvidíte, kam patří otvory a text.
- Zvuk točení, cvaknutí při zastavení a znělku výhry lze zapnout nebo vypnout. Pod každým symbolem lze zobrazit násobitel.

### Kostky
Během vysílání se kolo otevírá automaticky každých N minut (výchozí 30), nebo klikněte na **Otevřít kolo hned**. Diváci sázejí během doby sázek (výchozí 60 sekund):

| Sázka | Příkaz | Vyhrává při |
|---|---|---|
| Liché / Sudé | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Velké / Malé | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| Jedno číslo | `!1` až `!6`, např. `!6 500` | Tomto čísle |

- Diváci mohou v jednom kole podat více sázek, až do hodnoty **Max. na diváka za kolo**. Pro každou sázku nastavíte výplatu.
- Během kola jsou ostatní hry pozastavené a diváci dostanou zprávu, ať to za chvíli zkusí znovu.
- Ukončení vysílání, **Zrušit kolo (vrátit sázky)** nebo zavření aplikace vrátí všechny sázky.
- Na sázky se v chatu neodpovídá. Na Twitch se otevření kola a výsledek oznámí v chatu vždy jednou.
- Hudba při čekání (8 vestavěných skladeb nebo žádná, s nastavením hlasitosti) a zvuk hodu.

### Plinko
`!plinko 500`. Kulička padá přes 8–12 řad kolíků a vyplatí sázku × násobitel přihrádky, do které dopadne. Okraje jsou vzácné a prostřední přihrádky časté; násobitel každé přihrádky nastavujete vy. Divák může pustit až 5 kuliček najednou a další hráč ve frontě nečeká, až se deska zavře a znovu otevře. Plinko nikdy neodpovídá v chatu.

## Karta Diváci
Vyhledávejte diváky, ručně upravujte body a sledujte sérii docházky každého diváka.

- **Dny pauzy** (denní docházka): označte den, kdy se nikdo nemohl zapsat (žádný stream, ban, výpadek proudu). Diváci, kteří ho vynechali, si sérii ponechají. Až 14 dní zpětně.
- **Streamy, které se nepočítají do série** (docházka za stream): zaškrtněte streamy jen pro členy nebo jen pro odběratele. Diváci, kteří je vynechali, si sérii ponechají.

Data diváků se ukládají do samostatného souboru a zálohují se při každém zahájení vysílání (uchovává se posledních 7 záloh). Pokud soubor nelze přečíst, načte se nejnovější záloha a aplikace vás na to upozorní.

## Karta Vzhled
Nahoře vyberte **Docházka / Dotaz na body**, **Žebříček** nebo **Seznam odměn**. Každý má náhled, písmo, barvu a velikost pro každý druh textu, barvy pozadí a vlastní CSS. **Obnovit výchozí** vrátí původní vzhled.

Všechny tři lze sdílet jako [motivy](./themes) a používat ze Steam Workshop. Hry mají vlastní karty **Vzhled** na kartě **Hry** a nejsou součástí motivů.

:::info Zkušební verze
- Zapnutá může být jen jedna hra najednou
- Automat nemůže používat vlastní obrázky (symboly ani obrázek automatu)
- Jen 1 odměna
- Hudba při čekání na kostky: jen vestavěné skladby
- Název bodů nelze změnit (jen výchozí název)
- Žádné vlastní CSS a motivy nelze použít
- Overlaye zobrazují vodoznak: u overlayů docházky a her, když se něco zobrazuje, a u žebříčku a seznamu odměn každých několik minut

Viz [Porovnání zkušební a plné verze](../getting-started/trial-comparison).
:::
