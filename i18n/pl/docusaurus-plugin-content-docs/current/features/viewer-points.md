---
sidebar_position: 8.3
---

# Punkty widzów

Widzowie potwierdzają obecność i zdobywają punkty za oglądanie Twojego streamu: za pisanie na czacie, obserwowanie, subskrypcje, Bitsy i donacje. Punkty mogą wydać na ustawione przez Ciebie nagrody albo zagrać za nie w minigry (hazard, jednoręki bandyta, kości i plinko). Wszystko działa w aplikacji: punkty są przechowywane na Twoim komputerze, a wyniki pokazują się w OBS.

Twitch i YouTube mają osobne listy widzów i osobne zasady przyznawania punktów. Nagrody i gry są wspólne dla obu platform.

:::tip
Włącz przełącznik obok **Punkty widzów** na lewym pasku bocznym, a następnie włącz **Twitch** i/lub **YouTube** na karcie **Ustawienia**. Punkty są przyznawane tylko podczas transmisji na żywo.
:::

:::info YouTube
Aplikacja nigdy nie pisze na czacie YouTube. Na YouTube wszystkie wyniki (obecności, sprawdzanie punktów, wyniki gier) pokazują się tylko w nakładkach OBS. YouTube wymaga [logowania jednym kliknięciem](../platforms/youtube).
:::

Strona ma siedem kart: **Ustawienia**, **Źródła punktów**, **Komendy**, **Lista nagród**, **Gry**, **Widzowie** i **Wygląd**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## Adresy źródeł OBS
Skopiuj adresy z sekcji **Adres źródła OBS** u góry strony i dodaj każdy z nich w OBS jako źródło przeglądarki. Zobacz [Jak dodać źródła w OBS](../getting-started/obs-source).

| Źródło | Adres URL | Co pokazuje |
|---|---|---|
| Obecność / Sprawdzanie punktów | `http://127.0.0.1:7272/points` | Kartę z pieczątką, gdy widz potwierdza obecność, oraz małe karty z wynikami komend (wyniki z YouTube pokazują się tylko tutaj) |
| Ranking | `http://127.0.0.1:7272/points-board?n=10` | Widzów z największą liczbą punktów, Twitch i YouTube na jednej liście. `n` określa, ilu widzów jest pokazywanych |
| Gry | `http://127.0.0.1:7272/points-games` | Wszystkie gry, jedna po drugiej, plus komunikaty gier u góry |
| Lista nagród | `http://127.0.0.1:7272/points-rewards` | Wszystkie włączone nagrody i ich ceny, widoczne cały czas |

:::warning
Karta obecności i gry odtwarzają dźwięki. Zaznacz **Kontroluj dźwięk przez OBS** we właściwościach źródła przeglądarki, w przeciwnym razie dźwięk nie będzie słyszalny na streamie.
:::

## Karta Ustawienia
- **Nazwa punktów**: jak nazywają się Twoje punkty, np. „Ciasteczka”. Nazwa jest używana w odpowiedziach na czacie, w OBS i w tytule rankingu.
- **Tryby obecności**: wybierz jeden.
  - **Obecność na stream**: raz na transmisję. Dni bez streamu nie przerywają serii. Ponowne wejście na żywo w ciągu 30 minut od zakończenia liczy się jako ta sama transmisja.
  - **Obecność dzienna**: raz dziennie, dla streamerów nadających codziennie. Dzień bez streamu oznacz jako dzień przerwy (zobacz **Widzowie**), inaczej widzowie stracą serię.
- **Automatyczna obecność z czatu**: pierwsza wiadomość widza podczas transmisji potwierdza jego obecność, więc nikt nie musi wpisywać komendy obecności. Komendy też się liczą: widz, którego pierwszą wiadomością jest `!points`, najpierw dostaje obecność, a potem widzi nowy stan punktów.
- **Kamienie milowe serii**: dodatkowe punkty, gdy seria obecności widza osiągnie te liczby (domyślnie 7, 14 i 28). Po ostatnim punkty są przyznawane ponownie co kolejne N z rzędu. Jedna nieobecność zeruje serię.
- **Ignorowane konta**: konta, które nigdy nie dostają obecności ani punktów, np. inne boty czatu. Jedno na linię.

## Źródła punktów
Ustaw, ile punktów daje każda akcja. Twitch i YouTube mają osobne ustawienia, a każde źródło można wyłączyć.

| Źródło | Uwagi |
|---|---|
| Obecność na stream / obecność dzienna | Punkty za każdą obecność |
| Wiadomości na czacie | Punkty za wiadomość, z odstępem i limitem na transmisję, żeby spam się nie opłacał |
| Obserwowanie (Twitch) | Tylko raz na osobę |
| Subskrypcja, subskrypcje w prezencie (Twitch) | Za subskrypcje w prezencie punkty dostaje darczyńca, a nie obdarowani |
| Bitsy (Twitch) | Punkty za każde 100 Bitsów |
| Subskrypcja (YouTube) | Działa tylko u osób, których subskrypcje są publiczne |
| Nowe wspieranie, przedłużenie wspierania, wspieranie w prezencie (YouTube) | Za wspieranie w prezencie punkty dostaje darczyńca |
| Super Chat, Super Sticker (YouTube) | |
| Donacje (usługi płatnicze) | Donacje przez ECPay, O'Pay, PayPal i Stripe mają tylko pseudonim, więc większości nie da się dopasować do widza na czacie. Domyślnie wyłączone |

**Bonusy za rolę** mnożą punkty za obecność i czat dla subskrybentów, wspierających, VIP-ów i moderatorów. Bonusy sumują się przez mnożenie (100 × 120% × 150% = 180).

## Komendy
Wszystkie komendy mają wspólny prefiks (domyślnie `!`). Każde słowo komendy można zmienić. Komendy używane już przez inną funkcję (Bot czatu, Zamawianie utworów, Losowania) są wyświetlane na czerwono.

| Komenda | Kto | Co robi |
|---|---|---|
| `!checkin` | Wszyscy | Potwierdza obecność (niepotrzebne, gdy włączona jest automatyczna obecność) |
| `!points` | Wszyscy | Własne punkty. `!points @nazwa` pokazuje punkty innej osoby |
| `!redeem nazwa nagrody` | Wszyscy | Wymienia punkty na nagrodę |
| `!shop` | Wszyscy, **Tylko Twitch** | Wypisuje nagrody na czacie Twitch. Widzowie YouTube korzystają zamiast tego z nakładki **Lista nagród** |
| `!addpoints @nazwa 100` | Streamer i moderatorzy | Dodaje punkty (liczba ujemna odejmuje punkty) |
| `!setpoints @nazwa 500` | Streamer i moderatorzy | Ustawia punkty widza |

Domyślne słowa komend zależą od języka aplikacji (chińskie dla chińskiego tradycyjnego / uproszczonego, angielskie dla pozostałych). Słowa zmienione przez Ciebie zostają zachowane.

**Odpowiedzi tekstowe na Twitch**: każda komenda może odpowiadać na czacie Twitch; można to wyłączyć dla każdej komendy osobno. **Pokazuj wyniki z Twitch także na ekranie OBS** pokazuje wyniki z Twitch również na `/points`.

### Komendy gier
Lista komend gier tylko do odczytu. Kropka jest zielona, gdy gra jest włączona, i szara, gdy jest wyłączona. Kliknij **Edytuj**, aby otworzyć tę grę na karcie **Gry**.

### Przypięta wiadomość
Tworzy jedną linię z komendami, których mogą używać Twoi widzowie, gotową do wklejenia na czacie i przypięcia. Kliknij **Kopiuj** obok **Twitch** lub **YouTube**, wyślij ją na czacie, a następnie przypnij tę wiadomość.

- Wymienione są tylko włączone komendy dostępne dla widzów. Komendy dla obsługi są pomijane, komenda obecności jest pomijana, gdy włączona jest automatyczna obecność, a `!shop` jest tylko w linii dla Twitch.
- Gdy linia przekracza limit czatu (Twitch 500, YouTube 200 znaków), pojawia się czerwona uwaga.

## Karta Lista nagród
### Nagrody
Kliknij **+ Dodaj** i wypełnij:

- **Nazwa nagrody** i **Cena**
- **Po wymianie**:
  - **Powiadomienie w OBS (wykonujesz sam)**: na `/points` pojawia się karta, a nagrodę realizujesz samodzielnie
  - **Zamówienie utworu (gra jako następny)**: widzowie wpisują `!redeem nazwa nagrody utwór lub link`; utwór trafia jako następny do [Zamawiania utworów](./song-request)
  - **Zakręć kołem**: kręci jednym z Twoich [kół fortuny](./turntable)
  - **Dodaj czas do timera**: dodaje (lub odejmuje) sekundy na jednym z Twoich [timerów odliczających](./timer)
- **Na widza na transmisję** i **Odstęp** (0 = bez limitu)
- **Wymaga twojej akceptacji**: wymiana czeka w sekcji **Czeka na akceptację**, dopóki jej nie zatwierdzisz przyciskiem **Akceptuj**. **Odrzuć** zwraca punkty
- **Tylko podczas transmisji**

Każda nagroda ma przycisk **Testuj**, który pokazuje jej kartę w OBS (nic się nie wykonuje i nikt nie płaci). Przeciągnij uchwyt ⠿, aby zmienić kolejność nagród; nakładka listy nagród zachowuje tę samą kolejność.

Pod nagrodami znajdują się **Czeka na akceptację** i **Historia wymian**, osobno dla Twitch i YouTube.

### Nakładka listy nagród
`/points-rewards` pokazuje każdą włączoną nagrodę z ceną, a obok tytułu informację, jak ją wymienić. Pod nagrodami z zamówieniem utworu widnieje pełna komenda, np. `!redeem Utwór następny utwór lub link`. Wygląd ustawia się na karcie **Wygląd**.

## Karta Gry
Cztery gry: **Hazard**, **Jednoręki bandyta**, **Kości** i **Plinko**. Ustawienia są wspólne dla Twitch i YouTube.

- Gry działają tylko podczas transmisji na żywo.
- O każdym wyniku decyduje aplikacja; OBS tylko odtwarza animację.
- Punkty są pobierane (i wypłacane) w chwili, gdy gra trafia do kolejki. Wszystkie gry mają jedną wspólną kolejkę na maksymalnie 20 gier; gdy jest pełna, widz dostaje informację, żeby spróbował później, i nic nie jest pobierane.
- Każda gra ma **Min. stawka**, **Maks. stawka** (0 = bez limitu) i **Odstęp** dla każdego widza. Widzowie mogą postawić `all`.
- Strona ustawień pokazuje **długoterminowy zwrot** każdej gry. Ponad 100% oznacza, że im więcej widzowie grają, tym więcej punktów im przybywa.
- Każda gra ma przycisk **Testuj**, który odtwarza przykład w OBS.

U góry karty:

- **Tekst komunikatów gier**: czcionka, kolor i rozmiar komunikatów nad grą na `/points-games`, np. „Bob: Kolejka gier jest pełna”. Komunikaty zawsze podają, czyja to była komenda. Kliknij **Testuj komunikat**, aby przejrzeć przykłady.
- **Opóźnienie wyniku na czacie**: wyniki hazardu, jednorękiego bandyty i kości trafiają na czat Twitch tyle sekund po pokazaniu ich w OBS, żeby widzowie nie przeczytali wyniku, zanim zobaczą go na streamie. Ustaw tyle, ile wynosi opóźnienie Twojego streamu (na Twitch zwykle 2–10 sekund).

Każda gra ma karty **Ustawienia** i **Wygląd**.

### Hazard
`!gamble 500`. Ustaw **szansę** wygranej i wysokość wypłaty (stawka × wypłata). W OBS rzucana jest moneta. Wygląd: obrazy wygranej/przegranej, kolory monety i teksty.

### Jednoręki bandyta
`!slots 500`. Trzy bębny; trzy takie same symbole wypłacają stawkę × mnożnik **Trójka** danego symbolu, a dwa takie same — wspólny mnożnik **Para** (0 = nic).

- Od 3 do 8 symboli. Każdy ma **Wagę** (im wyższa, tym częściej wypada); obok widać szansę każdego z nich. Obraz symbolu można zmienić na miejscu, a kolejność — przeciągając ⠿.
- Użyj wbudowanych symboli albo prześlij własne obrazy.
- **Obraz automatu**: wbudowany automat (można zmienić jego trzy kolory) albo własny plik PNG 1024 × 1024 z przezroczystymi otworami na bębny. Kliknij **Pobierz szablon**, aby zobaczyć, gdzie mają być otwory i tekst.
- Dźwięk kręcenia, kliknięcia zatrzymania i melodię wygranej można włączyć lub wyłączyć. Pod każdym symbolem można pokazać mnożnik.

### Kości
Runda otwiera się automatycznie co N minut podczas transmisji (domyślnie 30), albo kliknij **Otwórz rundę teraz**. Widzowie obstawiają w czasie przyjmowania zakładów (domyślnie 60 sekund):

| Zakład | Komenda | Wygrywa przy |
|---|---|---|
| Nieparzyste / Parzyste | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Duże / Małe | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| Jedna liczba | od `!1` do `!6`, np. `!6 500` | Tej liczbie |

- Widzowie mogą postawić kilka zakładów w jednej rundzie, do wartości **Maks. na widza na rundę**. Dla każdego zakładu ustawiasz wypłatę.
- Podczas rundy pozostałe gry są wstrzymane, a widzowie dostają informację, żeby spróbowali za chwilę.
- Zakończenie transmisji, **Anuluj rundę (zwrot stawek)** lub zamknięcie aplikacji zwraca wszystkie stawki.
- Zakłady nie dostają odpowiedzi na czacie. Na Twitch otwarcie rundy i wynik są ogłaszane na czacie po jednym razie.
- Muzyka oczekiwania (8 wbudowanych utworów lub brak, z regulacją głośności) i dźwięk rzutu.

### Plinko
`!plinko 500`. Kulka spada przez 8–12 rzędów kołków i wypłaca stawkę × mnożnik przegródki, w której wyląduje. Brzegi zdarzają się rzadko, a środkowe przegródki często; mnożnik każdej przegródki ustawiasz sam. Widz może zrzucić do 5 kulek naraz, a kolejny gracz w kolejce nie czeka, aż plansza się zamknie i otworzy ponownie. Plinko nigdy nie odpowiada na czacie.

## Karta Widzowie
Wyszukuj widzów, ręcznie edytuj punkty i sprawdzaj serię obecności każdego widza.

- **Dni przerwy** (obecność dzienna): oznacz dzień, w którym nikt nie mógł potwierdzić obecności (brak streamu, ban, awaria prądu). Widzowie, którzy go opuścili, zachowują serię. Do 14 dni wstecz.
- **Transmisje niewliczane do serii** (obecność na stream): zaznacz transmisje tylko dla wspierających lub tylko dla subskrybentów. Widzowie, którzy je opuścili, zachowują serię.

Dane widzów są zapisywane w osobnym pliku, a kopia zapasowa jest tworzona przy każdym wejściu na żywo (przechowywanych jest 7 ostatnich kopii). Jeśli pliku nie da się odczytać, wczytywana jest najnowsza kopia zapasowa, a aplikacja Cię o tym informuje.

## Karta Wygląd
Wybierz u góry **Obecność / Sprawdzanie punktów**, **Ranking** lub **Lista nagród**. Każda z nich ma podgląd, czcionkę, kolor i rozmiar dla każdego rodzaju tekstu, kolory tła oraz własny CSS. **Przywróć domyślne** przywraca wygląd.

Wszystkie trzy można udostępniać jako [motywy](./themes) i stosować ze Steam Workshop. Gry mają własne karty **Wygląd** na karcie **Gry** i nie są częścią motywów.

:::info Wersja próbna
- Naraz może być włączona tylko jedna gra
- Jednoręki bandyta nie może używać własnych obrazów (symboli ani obrazu automatu)
- Tylko 1 nagroda
- Muzyka oczekiwania w kościach: tylko wbudowane utwory
- Nie można zmienić nazwy punktów (tylko domyślna)
- Brak własnego CSS i nie można stosować motywów
- Nakładki wyświetlają znak wodny: na nakładkach obecności i gier, gdy coś jest wyświetlane, a na rankingu i liście nagród co kilka minut

Zobacz [Porównanie wersji próbnej i pełnej](../getting-started/trial-comparison).
:::
