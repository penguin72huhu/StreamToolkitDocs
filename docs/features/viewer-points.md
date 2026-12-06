---
sidebar_position: 8.3
---

# Viewer Points

Viewers check in and earn points by watching your stream: chatting, following, subscribing, cheering and donating. They can spend the points on rewards you set up, or play mini games with them (gamble, slots, dice and plinko). Everything runs inside the app: points are stored on your computer, and results show on OBS.

Twitch and YouTube each have their own viewer list and point rules. Rewards and games are shared by both platforms.

:::tip
Turn on the switch next to **Viewer Points** in the left menu, then turn on **Twitch** and/or **YouTube** on the **Settings** tab. Points are only given while you are live.
:::

:::info YouTube
The app never posts text in YouTube chat. On YouTube, every result (check-ins, point lookups, game results) only shows on the OBS overlays. YouTube needs [one-click sign-in](../platforms/youtube).
:::

The page has seven tabs: **Settings**, **Point Sources**, **Commands**, **Reward list**, **Games**, **Viewers** and **Appearance**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## OBS Source URLs
Copy the URLs from **OBS Source URL** at the top of the page and add each one to OBS as a Browser Source. See [How to Add Sources in OBS](../getting-started/obs-source).

| Source | URL | What it shows |
|---|---|---|
| Check-in / Points lookup | `http://127.0.0.1:7272/points` | A stamp card when a viewer checks in, and small cards with command results (YouTube results only show here) |
| Leaderboard | `http://127.0.0.1:7272/points-board?n=10` | Top viewers by points, Twitch and YouTube in one list. `n` sets how many are shown |
| Games | `http://127.0.0.1:7272/points-games` | Every game, one after another, plus game notices at the top |
| Reward list | `http://127.0.0.1:7272/points-rewards` | All turned-on rewards and their cost, always visible |

:::warning
The check-in card and the games play sounds. Tick **Control audio via OBS** in the browser source properties, or the sound won't be heard on stream.
:::

## Settings Tab
- **Points name**: what your points are called, e.g. "Cookies". It is used in chat replies, OBS and the leaderboard title.
- **Check-in modes**: choose one.
  - **Per-stream check-in**: once per stream. Days you don't stream don't break a streak. Going live again within 30 minutes of ending counts as the same stream.
  - **Daily check-in**: once a day, for streamers who go live every day. On a day you don't stream, set it as a pause day (see **Viewers**), or viewers lose their streak.
- **Auto check-in on chat**: a viewer's first message while you're live checks them in, so nobody needs to type the check-in command. Commands count too: a viewer whose first message is `!points` is checked in first, then sees the new total.
- **Streak milestones**: extra points when a viewer's check-in streak reaches these counts (by default 7, 14 and 28). After the last one, every N more in a row gives points again. Missing once resets the streak.
- **Ignored accounts**: accounts that never check in or earn points, e.g. other chat bots. One per line.

## Point Sources
Set how many points each action gives. Twitch and YouTube have separate settings, and every source can be turned off.

| Source | Notes |
|---|---|
| Per-stream / daily check-in | Points for each check-in |
| Chat messages | Points per message, with a cooldown and a cap per stream so spamming doesn't pay |
| Follow (Twitch) | Only once per person |
| Subscription, gifted subs (Twitch) | Gifted subs give points to the gifter, not the people who receive them |
| Bits (Twitch) | Points per 100 Bits |
| Subscribe (YouTube) | Only works for people whose subscriptions are public |
| New member, membership renewal, gifted memberships (YouTube) | Gifted memberships give points to the gifter |
| Super Chat, Super Sticker (YouTube) | |
| Donations (payment services) | ECPay, O'Pay, PayPal and Stripe donations only have a nickname, so most can't be matched to a chat viewer. Off by default |

**Role bonuses** multiply check-in and chat points for subscribers, members, VIPs and moderators. Bonuses stack by multiplying (100 × 120% × 150% = 180).

## Commands
All commands share one prefix (default `!`). You can change every command word. Commands that another feature already uses (Chat Bot, Song Requests, Giveaways) are shown in red.

| Command | Who | What it does |
|---|---|---|
| `!checkin` | Everyone | Check in (not needed when auto check-in is on) |
| `!points` | Everyone | Your own points. `!points @name` shows someone else's |
| `!redeem reward name` | Everyone | Redeem a reward |
| `!shop` | Everyone, **Twitch only** | Lists the rewards in Twitch chat. YouTube viewers read the **Reward list** overlay instead |
| `!addpoints @name 100` | Streamer and MODs | Add points (use a negative number to take points away) |
| `!setpoints @name 500` | Streamer and MODs | Set a viewer's points |

The default command words follow the app language (Chinese for Traditional / Simplified Chinese, English for the others). Words you changed yourself are kept.

**Twitch text replies**: each command can reply in Twitch chat; turn it off per command. **Also show Twitch results on the OBS overlay** shows Twitch results on `/points` as well.

### Game commands
A read-only list of the game commands. The dot is green when the game is on and grey when it is off. Click **Edit** to open that game on the **Games** tab.

### Chat pin
Builds one line listing the commands your viewers can use, ready to paste in chat and pin. Click **Copy** next to **Twitch** or **YouTube**, send it in chat, then pin that message.

- Only commands viewers can use that are turned on are listed. Staff commands are left out, the check-in command is left out when auto check-in is on, and `!shop` is only in the Twitch line.
- A red note appears when the line is over the chat limit (Twitch 500, YouTube 200 characters).

## Reward list Tab
### Rewards
Click **+ Add** and fill in:

- **Reward name** and **Cost**
- **On redeem**:
  - **OBS notice (you do it yourself)**: a card pops up on `/points` and you fulfil it yourself
  - **Song request, plays next**: viewers type `!redeem reward name song or link`; the song is put next in [Song Requests](./song-request)
  - **Spin a wheel**: spins one of your [wheels](./turntable)
  - **Add timer time**: adds (or removes) seconds on one of your [countdown timers](./timer)
- **Per viewer per stream** and **Cooldown** (0 = no limit)
- **Needs your approval**: the redemption waits under **Waiting for approval** until you **Approve** it. **Reject** refunds the points
- **Only while live**

Each reward has a **Test** button that shows its card on OBS (nothing runs and nobody pays). Drag the ⠿ handle to reorder the rewards; the reward list overlay follows the same order.

Below the rewards are **Waiting for approval** and **Redemption history**, for Twitch and YouTube separately.

### Reward list overlay
`/points-rewards` shows every turned-on reward with its cost, and how to redeem next to the title. Song request rewards get the full command under them, e.g. `!redeem Song next song or link`. Its look is set on the **Appearance** tab.

## Games Tab
Four games: **Gamble**, **Slots**, **Dice** and **Plinko**. Settings are shared by Twitch and YouTube.

- Games only work while you are live.
- The app decides every result; OBS only plays the animation.
- Points are taken (and won) the moment a game joins the queue. All games share one queue of up to 20; when it is full, the viewer is told to try again later and nothing is taken.
- Each game has **Min bet**, **Max bet** (0 = no limit) and a **Cooldown** per viewer. Viewers can bet `all`.
- The settings page shows the **long-run payback** of each game. Over 100% means viewers end up with more points the more they play.
- Each game has a **Test** button that plays a sample on OBS.

At the top of the tab:

- **Game notice text**: font, colour and size of the notices above the game on `/points-games`, e.g. "Bob: The game queue is full". Notices always say whose command it was. Click **Test notice** to cycle through the samples.
- **Chat result delay**: gamble, slots and dice results reach Twitch chat this many seconds after OBS shows them, so viewers don't read the result before they see it on stream. Match your stream delay (usually 2–10 seconds on Twitch).

Each game has **Settings** and **Appearance** tabs.

### Gamble
`!gamble 500`. Set the **chance** of winning and how much a win pays (bet × payout). A coin flips on OBS. Appearance: win/lose pictures, coin colours and text.

### Slots
`!slots 500`. Three reels; three alike pays bet × that symbol's **Triple** multiplier, and two alike pays the shared **Pair** multiplier (0 = nothing).

- 3 to 8 symbols. Each has a **Weight** (higher shows up more often); the chance of each is shown next to it. Change a symbol's picture in place, or drag ⠿ to reorder.
- Use the built-in symbols or upload your own pictures.
- **Machine image**: the built-in machine (you can change its three colours), or your own 1024 × 1024 PNG with see-through reel holes. Click **Download template** to see where the holes and text go.
- Spin sound, stop clicks and a win jingle can be turned on or off. The multiplier can be shown under each symbol.

### Dice
A round opens automatically every N minutes while you're live (default 30), or click **Open a round now**. Viewers bet during the betting time (default 60 seconds):

| Bet | Command | Wins on |
|---|---|---|
| Odd / Even | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Big / Small | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| One number | `!1` to `!6`, e.g. `!6 500` | That number |

- Viewers can place several bets in one round, up to the **Max per viewer per round**. Set the odds for each bet.
- While a round is on, the other games pause and viewers are told to try again shortly.
- Going offline, **Cancel round** or closing the app refunds every bet.
- Bets get no chat reply. On Twitch, the round opening and the result are announced in chat once each.
- Waiting music (8 built-in tracks or none, with volume) and a roll sound.

### Plinko
`!plinko 500`. The ball drops through 8–12 rows of pegs and pays bet × the multiplier of the slot it lands in. Edges are rare and middle slots are common; you set each slot's multiplier. A viewer can drop up to 5 balls at once, and the next player in line doesn't wait for the board to close and reopen. Plinko never replies in chat.

## Viewers Tab
Search viewers, edit points by hand, and see each viewer's check-in streak.

- **Pause days** (daily check-in): mark a day when nobody could check in (no stream, a ban, a power outage). Viewers who missed it keep their streak. Up to 14 days back.
- **Sessions that don't count for streaks** (per-stream check-in): tick members-only or subscriber-only streams. Viewers who missed them keep their streak.

The viewer data is saved in its own file and backed up each time you go live (the last 7 backups are kept). If the file can't be read, the latest backup is loaded and the app tells you.

## Appearance Tab
Choose **Check-in / Points lookup**, **Leaderboard** or **Reward list** at the top. Each has a preview, font, colour and size for each kind of text, background colours, and custom CSS. **Reset to Default** puts the look back.

All three can be shared as [themes](./themes) and applied from the Workshop. Games have their own **Appearance** tabs on the **Games** tab and are not part of themes.

:::info Trial Version Limits
- Only one game can be on at a time
- Slots can't use your own pictures (symbols or machine image)
- Only 1 reward
- Dice waiting music: built-in tracks only
- Points name can't be changed (default name only)
- No custom CSS, and themes can't be applied
- The overlays show a watermark: on the check-in and game overlays while something is showing, and every few minutes on the leaderboard and reward list

See [Trial / Full Version Comparison](../getting-started/trial-comparison).
:::
