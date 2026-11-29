# PRE.COMPILE

A mobile-first companion app for the solo mode of the **Compile** card game, covering all 45 protocols from Main 1–3 and Aux 1–3.

Pick an official solo scenario, lock in a trio for you and the BOT, then play on your real table. The app tracks your campaign, achievements and favourite trios.

![PRE.COMPILE draft screen](docs/hero.jpg)

**Version 2.5.2** · created by [dbkungfu@bgg](https://boardgamegeek.com/user/dbkungfu) · works offline once added to your home screen

---

## Features

### Pick a scenario in two taps
All 12 official solo scenarios (6 Regular, 6 Advanced) plus a custom BOT. Tap a level to preview it, then tap again or **▶ START**.

![Choosing a scenario](docs/scenario.gif)

### 107 ready-made combos
Each combo has a category, a flavour line and **Tips** on how the cards work together. Use the suggestion, shuffle for another, or browse them all.

**Own only one or two Main boxes?** Tick just the sets you own and you'll only see combos you can play: 13 per Main box, and 36 for any two. **How to › Combos** can also filter by box.

![Choosing a combo](docs/combo.gif)

### Swap any protocol
Tap any card in the VS table to swap it. Protocols you've never played are marked **NEW**.

![Swapping a protocol](docs/swap.gif)

### Battle screen
Tap **BATTLE** once both trios are locked: the protocols slide in, VS slams down, then **FIGHT**. Tap a combo name to see its details.

![Battle screen](docs/battle.gif)

### Log the result
Tap **I WON** or **BOT WON** and rate your trio. You go back to setup with the next level ready, or the same level to retry.

![Logging a result](docs/result.gif)

### Also included
- **Scenario bar** showing the BOT's cards played, Control rule and card rule
- **Auto Repick Bot Combo** when your combo shares a protocol with the BOT's
- **Campaign stars** (36 in total) and **16 achievements**
- **Record page** with match history, win rates and favourite trios
- **How to** with the solo rules, a play-area diagram, game terms and a printable combo list
- **Sound and vibration** (turn off with the speaker button)

---

## How to use

**Try the demo:** https://dbkungfu.github.io/pre-compile/ (nothing to install). For your own copy, see [Deploy](#deploy).

1. **Set up:** tick the sets you own and choose Regular or Advanced.
2. **Choose a level:** tap LVL 1–6, then tap it again or ▶ START. ✦ builds a custom BOT.
3. **Pick your 3:** use the suggested combo, browse All combos, or tap a card to swap it.
4. **Tune the BOT** if you like, with BOT combo or by tapping a BOT card.
5. **BATTLE:** play the match on your table.
6. **Log it:** tap I WON or BOT WON.

Tap **New match** to leave a match at any time.

---

## Run it on your computer

1. Open the latest release: https://github.com/dbkungfu/pre-compile/releases/latest
2. Under **Assets**, click **Source code (zip)**, then unzip it.
3. Double-click **`index.html`** to open it in your browser.

Tips:
- **Chrome** or **Edge** work best.
- Bookmark the page, and use the same browser each time, since each browser keeps its own records.
- To update, download the latest release again and replace the folder. Your records aren't stored in the folder.
- To install it as an app or use it offline on your phone, put it online instead (see [Deploy](#deploy)).

## Deploy

### Option 1: GitHub Pages (recommended)

You need a free GitHub account (https://github.com/signup).

1. Open https://github.com/dbkungfu/pre-compile and click **Fork**, then **Create fork**.
2. In your copy, open **Settings › Pages**.
3. Set **Source** to **Deploy from a branch**, choose **main** and **/ (root)**, then click **Save**.
4. In a minute or two, your site is live at **https://YOUR-USERNAME.github.io/pre-compile/**.

**Is there a new version?** Your version is the number next to the logo in the app (for example **v2.5.2**). The latest is under **Releases** on https://github.com/dbkungfu/pre-compile. Your fork's GitHub page also says **"X commits behind"** when there's an update.

**To update:**
1. Open your fork on GitHub, then click **Sync fork** › **Update branch**.
2. After a minute or two, close and reopen the app on your phone. Check that the version number now matches.

Updating doesn't touch your records.

### Option 2: Netlify Drop

Drag the app folder onto https://app.netlify.com/drop. To update, open the site in Netlify, go to **Deploys**, and drag the folder in again.

### Install on your phone

Open your site and choose **Add to Home Screen** from the browser menu or Share button. On iPhone, use **Chrome** (see below).

---

## Your data

Nothing is sent anywhere. Records stay on your device.

| Browser | Records |
|---|---|
| Android, desktop Chrome/Edge | In the browser, plus an optional save folder |
| iPhone **Chrome** (recommended) | In the browser, so export a backup now and then |
| iPhone **Safari** | ⚠ May not be kept between visits |
| Firefox, Safari on Mac | In the browser, so export a backup now and then |

> **⚠ iPhone: use Chrome, not Safari.** In testing, Safari lost the records between visits, but Chrome on the same iPhone kept them. If you stay on Safari, export after each session.

Each device, browser and site keeps its own records.

### Save folder (optional, Android and desktop)

Go to **Record › Link folder** and choose a folder such as Documents. The app then saves `precompile-records.json` there after every match, so:
- clearing browser data won't wipe your records
- you can copy the file to another device

If the browser asks again later, tap **Reconnect** (a gold dot on the Record tab means it's needed).

### Back up

**Record › Save & backup › Export file**. On a phone, save it from the share sheet (iPhone: **Save to Files**). On iPhone, a reminder appears after 5 matches without a backup.

### Restore or move to a new device

**Record › Restore from file**, then choose your backup or save-folder file. It **merges** with what's there: new matches are added and duplicates are skipped.

### Start over

**Record › Match history › Clear history** erases all matches, stats, stars and achievements, but keeps favourites. This can't be undone, so export first.

---

## Combos

Combos live in `combos.json` and are built into `index.html`. Each one shows which AI model designed it:

| Designed by | Combos |
|---|---|
| Claude Opus 5.5 | 83 |
| gpt-6.2-astra (Codex) | 21 |
| GPT-6 (Codex) | 3 |

Every combo was checked against all 270 card texts. The combos haven't all been play-tested, so treat them as ideas to try.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app |
| `combos.json` | The combo library (used when hosted) |
| `svg/` | Combo icons (optional; also built into `index.html`) |
| `sw.js` | Makes the app work offline |
| `bg.jpg`, icons, `site.webmanifest` | Background and home-screen icons |
| `docs/` | Pictures for this README |

---

## License

PRE.COMPILE is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE.md): free to use, copy, change and share for noncommercial purposes.

Compile is a card game by its publisher. PRE.COMPILE is a fan-made companion by [**dbkungfu@bgg**](https://boardgamegeek.com/user/dbkungfu), not affiliated with or endorsed by the publisher.
