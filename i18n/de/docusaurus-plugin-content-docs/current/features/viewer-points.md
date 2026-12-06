---
sidebar_position: 8.3
---

# Zuschauerpunkte

Zuschauer checken ein und sammeln Punkte, indem sie deinen Stream schauen: durch Chatten, Folgen, Abonnieren, Cheeren und Spenden. Die Punkte können sie für von dir eingerichtete Belohnungen ausgeben oder damit Minispiele spielen (Glücksspiel, Spielautomat, Würfeln und Plinko). Alles läuft in der App: Die Punkte werden auf deinem Computer gespeichert, und die Ergebnisse erscheinen in OBS.

Twitch und YouTube haben jeweils eine eigene Zuschauerliste und eigene Punkteregeln. Belohnungen und Spiele gelten für beide Plattformen gemeinsam.

:::tip
Schalte den Schalter neben **Zuschauerpunkte** in der linken Seitenleiste ein und aktiviere dann **Twitch** und/oder **YouTube** im Tab **Einstellungen**. Punkte werden nur vergeben, während du live bist.
:::

:::info YouTube
Die App schreibt nie in den YouTube-Chat. Auf YouTube erscheinen alle Ergebnisse (Check-ins, Punkteabfragen, Spielergebnisse) nur in den OBS-Overlays. Für YouTube ist die [Ein-Klick-Anmeldung](../platforms/youtube) nötig.
:::

Die Seite hat sieben Tabs: **Einstellungen**, **Punktequellen**, **Befehle**, **Belohnungsliste**, **Spiele**, **Zuschauer** und **Aussehen**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## OBS-Quellen-URLs
Kopiere die URLs unter **OBS-Quellen-URL** oben auf der Seite und füge jede davon in OBS als Browserquelle hinzu. Siehe [Quellen in OBS hinzufügen](../getting-started/obs-source).

| Quelle | URL | Was angezeigt wird |
|---|---|---|
| Check-in / Punkteabfrage | `http://127.0.0.1:7272/points` | Eine Stempelkarte, wenn ein Zuschauer eincheckt, und kleine Karten mit Befehlsergebnissen (YouTube-Ergebnisse erscheinen nur hier) |
| Rangliste | `http://127.0.0.1:7272/points-board?n=10` | Die Zuschauer mit den meisten Punkten, Twitch und YouTube in einer Liste. `n` legt fest, wie viele angezeigt werden |
| Spiele | `http://127.0.0.1:7272/points-games` | Alle Spiele nacheinander, dazu Spielhinweise oben |
| Belohnungsliste | `http://127.0.0.1:7272/points-rewards` | Alle aktivierten Belohnungen mit ihrem Preis, immer sichtbar |

:::warning
Die Check-in-Karte und die Spiele spielen Sounds ab. Aktiviere in den Eigenschaften der Browserquelle **Audio über OBS steuern**, sonst ist der Sound im Stream nicht zu hören.
:::

## Tab „Einstellungen“
- **Name der Punkte**: wie deine Punkte heißen, z. B. „Kekse“. Wird in Chat-Antworten, in OBS und im Titel der Rangliste verwendet.
- **Check-in-Modi**: Wähle einen aus.
  - **Check-in pro Stream**: einmal pro Stream. Tage, an denen du nicht streamst, unterbrechen keine Serie. Gehst du innerhalb von 30 Minuten nach dem Ende wieder live, zählt das als derselbe Stream.
  - **Täglicher Check-in**: einmal pro Tag, für Streamer, die täglich live gehen. Markiere einen Tag ohne Stream als Pausentag (siehe **Zuschauer**), sonst verlieren die Zuschauer ihre Serie.
- **Auto-Check-in beim Chatten**: Die erste Nachricht eines Zuschauers, während du live bist, checkt ihn ein, sodass niemand den Check-in-Befehl eintippen muss. Befehle zählen auch: Ein Zuschauer, dessen erste Nachricht `!points` ist, wird zuerst eingecheckt und sieht dann den neuen Stand.
- **Serien-Meilensteine**: Zusatzpunkte, wenn die Check-in-Serie eines Zuschauers diese Anzahl erreicht (standardmäßig 7, 14 und 28). Nach dem letzten gibt es alle weiteren N in Folge erneut Punkte. Einmal verpasst setzt die Serie zurück.
- **Ignorierte Konten**: Konten, die nie einchecken oder Punkte erhalten, z. B. andere Chat-Bots. Eines pro Zeile.

## Punktequellen
Lege fest, wie viele Punkte jede Aktion bringt. Twitch und YouTube haben getrennte Einstellungen, und jede Quelle lässt sich abschalten.

| Quelle | Hinweise |
|---|---|
| Check-in pro Stream / täglicher Check-in | Punkte für jeden Check-in |
| Chatnachrichten | Punkte pro Nachricht, mit Abklingzeit und Obergrenze pro Stream, damit sich Spammen nicht lohnt |
| Follow (Twitch) | Nur einmal pro Person |
| Abo, verschenkte Abos (Twitch) | Bei verschenkten Abos bekommt der Schenkende die Punkte, nicht die Beschenkten |
| Bits (Twitch) | Punkte pro 100 Bits |
| Abonnieren (YouTube) | Funktioniert nur bei Personen, deren Abos öffentlich sind |
| Neue Kanalmitgliedschaft, Verlängerung, verschenkte Mitgliedschaften (YouTube) | Bei verschenkten Mitgliedschaften bekommt der Schenkende die Punkte |
| Super Chat, Super Sticker (YouTube) | |
| Spenden (Zahlungsdienste) | Spenden über ECPay, O'Pay, PayPal und Stripe haben nur einen Spitznamen, daher lassen sich die meisten keinem Chat-Zuschauer zuordnen. Standardmäßig aus |

**Rollenbonus** vervielfacht die Check-in- und Chatpunkte für Abonnenten, Mitglieder, VIPs und Moderatoren. Boni werden multipliziert (100 × 120 % × 150 % = 180).

## Befehle
Alle Befehle teilen sich ein Präfix (Standard `!`). Jedes Befehlswort kann geändert werden. Befehle, die bereits eine andere Funktion nutzt (Chat-Bot, Musikwünsche, Verlosungen), werden rot angezeigt.

| Befehl | Wer | Was er tut |
|---|---|---|
| `!checkin` | Alle | Einchecken (nicht nötig, wenn Auto-Check-in an ist) |
| `!points` | Alle | Die eigenen Punkte. `!points @Name` zeigt die Punkte von jemand anderem |
| `!redeem Belohnungsname` | Alle | Eine Belohnung einlösen |
| `!shop` | Alle, **Nur Twitch** | Listet die Belohnungen im Twitch-Chat auf. YouTube-Zuschauer schauen stattdessen auf das Overlay **Belohnungsliste** |
| `!addpoints @Name 100` | Streamer und Mods | Punkte hinzufügen (eine negative Zahl zieht Punkte ab) |
| `!setpoints @Name 500` | Streamer und Mods | Die Punkte eines Zuschauers festlegen |

Die Standard-Befehlswörter richten sich nach der App-Sprache (Chinesisch bei traditionellem / vereinfachtem Chinesisch, Englisch bei allen anderen). Selbst geänderte Wörter bleiben erhalten.

**Textantworten auf Twitch**: Jeder Befehl kann im Twitch-Chat antworten; das lässt sich pro Befehl abschalten. **Twitch-Ergebnisse auch im OBS-Overlay zeigen** zeigt Twitch-Ergebnisse zusätzlich auf `/points` an.

### Spielbefehle
Eine schreibgeschützte Liste der Spielbefehle. Der Punkt ist grün, wenn das Spiel an ist, und grau, wenn es aus ist. Klicke auf **Bearbeiten**, um das Spiel im Tab **Spiele** zu öffnen.

### Chat-Pin
Erstellt eine Zeile mit den Befehlen, die deine Zuschauer nutzen können, fertig zum Einfügen und Anpinnen im Chat. Klicke auf **Kopieren** neben **Twitch** oder **YouTube**, sende die Zeile im Chat und pinne diese Nachricht an.

- Es werden nur aktivierte Befehle aufgeführt, die Zuschauer nutzen können. Mod-Befehle fehlen, der Check-in-Befehl fehlt bei aktivem Auto-Check-in, und `!shop` steht nur in der Twitch-Zeile.
- Ist die Zeile länger als das Chat-Limit (Twitch 500, YouTube 200 Zeichen), erscheint ein roter Hinweis.

## Tab „Belohnungsliste“
### Belohnungen
Klicke auf **+ Hinzufügen** und fülle aus:

- **Name der Belohnung** und **Preis**
- **Beim Einlösen**:
  - **OBS-Hinweis (du erledigst es selbst)**: Auf `/points` erscheint eine Karte, und du erfüllst die Belohnung selbst
  - **Musikwunsch (wird als Nächstes gespielt)**: Zuschauer schreiben `!redeem Belohnungsname Song oder Link`; der Song wird in den [Musikwünschen](./song-request) als Nächstes eingereiht
  - **Glücksrad drehen**: dreht eines deiner [Glücksräder](./turntable)
  - **Timer verlängern**: fügt einem deiner [Countdown-Timer](./timer) Sekunden hinzu (oder zieht welche ab)
- **Pro Zuschauer pro Stream** und **Abklingzeit** (0 = keine Begrenzung)
- **Braucht deine Freigabe**: Die Einlösung wartet unter **Wartet auf Freigabe**, bis du sie mit **Freigeben** bestätigst. **Ablehnen** erstattet die Punkte
- **Nur während des Streams**

Jede Belohnung hat eine Schaltfläche **Testen**, die ihre Karte in OBS zeigt (es wird nichts ausgeführt und niemand zahlt). Ziehe am Griff ⠿, um die Belohnungen neu anzuordnen; das Belohnungslisten-Overlay übernimmt dieselbe Reihenfolge.

Unter den Belohnungen befinden sich **Wartet auf Freigabe** und **Einlöseverlauf**, jeweils getrennt für Twitch und YouTube.

### Belohnungslisten-Overlay
`/points-rewards` zeigt jede aktivierte Belohnung mit ihrem Preis und neben dem Titel, wie man einlöst. Unter Musikwunsch-Belohnungen steht der vollständige Befehl, z. B. `!redeem Song Nächster Song oder Link`. Das Aussehen legst du im Tab **Aussehen** fest.

## Tab „Spiele“
Vier Spiele: **Glücksspiel**, **Spielautomat**, **Würfeln** und **Plinko**. Die Einstellungen gelten für Twitch und YouTube gemeinsam.

- Spiele funktionieren nur, während du live bist.
- Die App entscheidet jedes Ergebnis; OBS spielt nur die Animation ab.
- Punkte werden abgezogen (und Gewinne gutgeschrieben), sobald ein Spiel in die Warteschlange kommt. Alle Spiele teilen sich eine Warteschlange mit bis zu 20 Plätzen; ist sie voll, wird der Zuschauer gebeten, es später noch einmal zu versuchen, und es wird nichts abgezogen.
- Jedes Spiel hat **Mindesteinsatz**, **Höchsteinsatz** (0 = keine Begrenzung) und eine **Abklingzeit** pro Zuschauer. Zuschauer können `all` setzen.
- Die Einstellungsseite zeigt die **langfristige Auszahlungsquote** jedes Spiels. Über 100 % bedeutet, dass Zuschauer umso mehr Punkte haben, je mehr sie spielen.
- Jedes Spiel hat eine Schaltfläche **Testen**, die ein Beispiel in OBS abspielt.

Oben im Tab:

- **Text der Spielhinweise**: Schriftart, Farbe und Größe der Hinweise über dem Spiel auf `/points-games`, z. B. „Bob: Die Spiel-Warteschlange ist voll“. Hinweise nennen immer, wessen Befehl es war. Klicke auf **Hinweis testen**, um die Beispiele durchzuschalten.
- **Ergebnisverzögerung im Chat**: Ergebnisse von Glücksspiel, Spielautomat und Würfeln erscheinen so viele Sekunden nach der Anzeige in OBS im Twitch-Chat, damit Zuschauer das Ergebnis nicht lesen, bevor sie es im Stream sehen. Stelle hier deine Stream-Verzögerung ein (auf Twitch meist 2–10 Sekunden).

Jedes Spiel hat die Tabs **Einstellungen** und **Aussehen**.

### Glücksspiel
`!gamble 500`. Lege die **Gewinnchance** fest und wie viel ein Gewinn auszahlt (Einsatz × Auszahlung). In OBS wird eine Münze geworfen. Aussehen: Gewinn-/Verlustbilder, Münzfarben und Texte.

### Spielautomat
`!slots 500`. Drei Walzen; drei gleiche zahlen Einsatz × den **Dreier**-Multiplikator dieses Symbols, zwei gleiche den gemeinsamen **Paar**-Multiplikator (0 = nichts).

- 3 bis 8 Symbole. Jedes hat ein **Gewicht** (höher = erscheint öfter); daneben steht die jeweilige Chance. Das Bild eines Symbols lässt sich direkt austauschen, die Reihenfolge per Ziehen am ⠿ ändern.
- Nutze die eingebauten Symbole oder lade eigene Bilder hoch.
- **Automatenbild**: der eingebaute Automat (seine drei Farben sind änderbar) oder ein eigenes PNG mit 1024 × 1024 und durchsichtigen Walzenfenstern. Klicke auf **Vorlage herunterladen**, um zu sehen, wo die Fenster und der Text hingehören.
- Drehgeräusch, Stopp-Klicks und Gewinnmelodie lassen sich ein- und ausschalten. Der Multiplikator kann unter jedem Symbol angezeigt werden.

### Würfeln
Während du live bist, öffnet sich alle N Minuten automatisch eine Runde (Standard 30), oder klicke auf **Jetzt eine Runde starten**. Zuschauer setzen während der Wettzeit (Standard 60 Sekunden):

| Wette | Befehl | Gewinnt bei |
|---|---|---|
| Ungerade / Gerade | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Hoch / Niedrig | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| Eine Zahl | `!1` bis `!6`, z. B. `!6 500` | Genau dieser Zahl |

- Zuschauer können in einer Runde mehrere Wetten abgeben, bis zu **Max. pro Zuschauer und Runde**. Für jede Wette legst du die Auszahlung fest.
- Während eine Runde läuft, pausieren die anderen Spiele, und Zuschauer werden gebeten, es gleich noch einmal zu versuchen.
- Offline gehen, **Runde abbrechen (Einsätze zurück)** oder das Schließen der App erstattet alle Einsätze.
- Wetten bekommen keine Chat-Antwort. Auf Twitch werden der Rundenstart und das Ergebnis je einmal im Chat angekündigt.
- Wartemusik (8 eingebaute Titel oder keine, mit Lautstärke) und ein Würfelgeräusch.

### Plinko
`!plinko 500`. Die Kugel fällt durch 8–12 Reihen von Stiften und zahlt Einsatz × den Multiplikator des Fachs, in dem sie landet. Ränder sind selten, mittlere Fächer häufig; den Multiplikator jedes Fachs legst du fest. Ein Zuschauer kann bis zu 5 Kugeln auf einmal fallen lassen, und der nächste Spieler in der Warteschlange muss nicht warten, bis das Brett schließt und wieder öffnet. Plinko antwortet nie im Chat.

## Tab „Zuschauer“
Zuschauer suchen, Punkte von Hand bearbeiten und die Check-in-Serie jedes Zuschauers ansehen.

- **Pausentage** (täglicher Check-in): Markiere einen Tag, an dem niemand einchecken konnte (kein Stream, ein Bann, ein Stromausfall). Zuschauer, die ihn verpasst haben, behalten ihre Serie. Bis zu 14 Tage zurück.
- **Streams, die nicht für Serien zählen** (Check-in pro Stream): Hake Streams nur für Mitglieder oder nur für Abonnenten an. Zuschauer, die sie verpasst haben, behalten ihre Serie.

Die Zuschauerdaten werden in einer eigenen Datei gespeichert und jedes Mal gesichert, wenn du live gehst (die letzten 7 Sicherungen bleiben erhalten). Lässt sich die Datei nicht lesen, wird die neueste Sicherung geladen, und die App weist dich darauf hin.

## Tab „Aussehen“
Wähle oben **Check-in / Punkteabfrage**, **Rangliste** oder **Belohnungsliste**. Jedes hat eine Vorschau, Schriftart, Farbe und Größe für jede Textart, Hintergrundfarben und eigenes CSS. **Standard wiederherstellen** setzt das Aussehen zurück.

Alle drei lassen sich als [Themes](./themes) teilen und aus dem Workshop anwenden. Spiele haben eigene **Aussehen**-Tabs im Tab **Spiele** und sind nicht Teil von Themes.

:::info Testversion
- Es kann nur ein Spiel gleichzeitig aktiv sein
- Der Spielautomat kann keine eigenen Bilder verwenden (Symbole oder Automatenbild)
- Nur 1 Belohnung
- Wartemusik beim Würfeln: nur integrierte Titel
- Punktename nicht änderbar (nur Standardname)
- Kein eigenes CSS, und Themes können nicht angewendet werden
- Die Overlays zeigen ein Wasserzeichen: bei den Check-in- und Spiel-Overlays, während etwas angezeigt wird, und bei Rangliste und Belohnungsliste alle paar Minuten

Siehe [Vergleich zwischen Testversion und Vollversion](../getting-started/trial-comparison).
:::
