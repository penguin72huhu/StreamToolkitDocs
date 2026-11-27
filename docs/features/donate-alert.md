---
sidebar_position: 8
---

# Donation Alerts

Pops up an alert with an image, sound, donor name, amount and message when someone donates.

## OBS Source URL

```
http://127.0.0.1:7272/donate-alert
```

Copy the URL from the top of the **Donation Alerts Settings** page and add it to OBS as a Browser Source. See [How to Add Sources in OBS](../getting-started/obs-source).

:::warning
Alerts play a sound. Tick **Control audio via OBS** in the browser source properties, or the sound won't be heard on stream.
:::

Use the switch next to **Donation Alerts** in the left sidebar to turn alerts on or off. While it is off, no alerts are shown (test alerts included), but donations are still recorded on the [Donation Board](./sponsors).

When several donations arrive close together, the alerts are queued and shown one after another.

{/* TODO: 截圖 — 贊助通知設定頁 */}

## Settings Tab

### Integrated Platform

Tick the platforms that should trigger an alert: **Twitch**, **YouTube**, **PayPal**, **Stripe**, **O'Pay**, **ECPay**. A green dot means the platform is connected; otherwise the row shows **(Not connected)**. These checkboxes only affect alerts, not the Donation Goal Bar or Donation Board.

**Twitch ⚙️** (shown when Twitch is connected and ticked):

1. Choose **Count Bits and subscriptions**, **Count Bits only** or **Count subscriptions only**
2. **Count Resubscriptions**: whether resubscriptions trigger an alert (shown when subscriptions are counted)
3. **Below [N] Bits are not counted**: tick it and enter a minimum so smaller cheers don't trigger an alert (shown when Bits are counted)
4. Click **Save**

**YouTube ⚙️**:

- **Show viewer names instead of @handles**: only available once you sign in with Google.
- **Counted events**: **Super Chat**, **Super Sticker**, **New member**, **Membership renewal**, **Gifted membership**, **Jewels**. **Jewels** needs Google sign-in.

If the YouTube live chat is not linked, the row shows **Chat URL not connected** with **Auto-connect** (needs Google sign-in) and **Enter manually** (takes you to the chat URL field in Settings). If a membership event is ticked but no membership prices are set, click **⚠ No membership prices** to go set them. See [YouTube Settings](../platforms/youtube-settings).

To connect PayPal, Stripe, O'Pay or ECPay, see [PayPal](../payments/paypal), [Stripe](../payments/stripe), [O'Pay](../payments/opay) and [ECPay](../payments/ecpay).

### Settings

| Field | Description |
|-------|-------------|
| **Auto-convert to my currency** | On by default. Shows the amount converted to the **Donation Currency** set on the Settings page. |
| **Display Duration** | How long each alert stays on screen, in seconds. Default: 6. |

### Text-to-Speech

Tick **Read donation messages aloud** and the alert in OBS reads the donor's message out loud, using the voices built into Windows. There is nothing to install in the app. Messages are read in the alert's own audio, so **Control audio via OBS** applies to them too.

| Field | Description |
|-------|-------------|
| **Integrated Platform** | Which platforms' donations are read aloud. |
| **Spoken line** | What is read. `{name}` = donor name, `{amount}` = amount, `{message}` = message. Leave empty for the default. |
| **When there is no message** | **Read name and amount only** or **Don't read**. |
| **Minimum amount** | Donations below this amount (in your own currency) are not read. 0 = read all. |
| **Read at most** | Long messages are cut to this many characters. Links and emoji are never read. |
| **Blocked words** | One word per line. When the name or message contains one: **Skip the whole message** or **Skip just that word**. |
| **Voice** | The languages that can be read now, and which Windows voice reads each one (**Auto** prefers a female voice). **Speed**, **Pitch** and **Volume** apply to all of them. |
| **Preview** | Enter a test name and message and click **▶ Play** to hear it. Nothing is sent to OBS. |
| **Skip speech hotkey** | Stops the speech that is playing. **Skip current speech** does the same with a click. |

Each part of the line is read in its own language: the spoken line in the app's language, and the donor's name and message in the language they are written in.

:::warning Only installed languages are read
Only languages that have a voice installed in Windows can be read. They are listed under **Languages it can read now**. A message in any other language is skipped (the rest of the line is still read). To read more languages, add their voices in Windows, see below.
:::

<a id="windows-voices"></a>

### Adding Voice Languages in Windows

1. In the app, click **Open Windows speech settings** (under **Voice**). You can also open Windows **Settings** → **Time & language** → **Speech** yourself.
2. Under **Manage voices**, click **Add voices**.
3. Tick the languages you want and click **Add**. Windows downloads them, which can take a few minutes.
4. Back in the app, click **Detect again**. The new languages appear under **Languages it can read now**.

If a language doesn't show up after **Detect again**, restart Stream Toolkit. If it still doesn't, add the language in **Settings** → **Time & language** → **Language & region** → **Add a language**, make sure **Text-to-speech** is ticked, then try again.

:::note
- Adding voices needs an internet connection and may ask for administrator permission.
- The "natural voices" you add in Narrator settings only work in Narrator and can't be used by other apps.
- Some languages only come with a male voice. Then that voice is used.
:::

:::info Trial Version
Text-to-Speech is only available in the full version.
:::

## Appearance Tab

### Preview

The preview uses the same page as the OBS source. Use the color picker next to **Preview** to change the preview background, and click **▶ Replay animation** to play the alert animation again.

### Unified Style / Per Platform

- **Unified Style**: all platforms use the same alert style.
- **Per Platform**: each platform has its own style. Pick the platform with the buttons below (**Twitch**, **YouTube**, **O'Pay**, **ECPay**, **PayPal**, **Stripe**) and edit its settings. When you first switch, platforms you haven't customized copy the current unified style, each with its own countdown bar color.

**Reset to Default** restores the default style for the style you are editing.

### Image

- **Choose Image**: pick an image from the asset manager. Without one, a heart emoji is shown. **Clear** removes the image.
- **Image Size**: 1–400 px.
- **Image Position**: **Left**, **Right**, **Top** or **Bottom**.

### Sound

Pick a built-in sound: **None**, **Chime** (default), **Coin**, **Bell**, **Pop**, **Fanfare**. Click **▶** to listen. Click **Choose Sound** to use your own sound file from the asset manager.

### Text Display

- **Default**: amount, donor name and message are shown on separate lines.
- **Custom Text**: write your own line. Use `{name}` for the donor name and `{amount}` for the amount, e.g. `Thanks {name} for donating {amount}!`

### Text and Color

- **Text**: set font, size and color for **Amount**, **Donor Name** and **Message** (plus **Custom Text** in Custom Text mode).
- **Color**: **Background**, **Shadow** and **Countdown Bar**.

### Custom CSS

Expand **Custom CSS** to edit the CSS of the style you are editing (unified or the selected platform). **Reset to Default** restores the template CSS, and **Manage Assets** opens the asset manager. Steam Workshop themes can also be applied here. While a theme is applied, the CSS is read-only. See [Themes](./themes).

## Testing Alerts

On the **Settings** page, click **Test Alert** next to **Donation Platform Integration**:

1. Fill in **Test Name**, **Test Message** and **Test Amount**, choose a **Test Platform**
2. Click **Send Test Alert**

The **YouTube Super Chat Test** section lets you enter a raw **Amount String** (e.g. `$5.00`, `¥500`, `NT$150`) and click **Send Test Super Chat** to test amount parsing and currency conversion.

:::note
A test alert is handled like a real donation: it is also added to the [Donation Goal Bar](./donate) and the [Donation Board](./sponsors) if those platforms are ticked there.
:::

:::info Trial Version
Custom CSS is only available in the full version. Real payment gateways (PayPal / Stripe / O'Pay / ECPay) and the YouTube membership events and Jewels can't be used in the trial, and the alert shows a watermark in OBS. See [Trial / Full Version Comparison](../getting-started/trial-comparison).
:::

## FAQ

**Q: No sound on stream?**
Check that **Control audio via OBS** is ticked in the browser source properties and that the source isn't muted in the OBS mixer. Also check that **Sound** isn't set to **None**.

**Q: I added the OBS source late. Will it replay earlier alerts?**
No. A newly opened source only shows alerts that arrive after it connects.
