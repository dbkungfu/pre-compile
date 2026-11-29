# PRE.COMPILE

A mobile-first companion app for the solo mode of the **Compile** card game. It covers all 45 protocols from Main 1–3 and Aux 1–3.

Pick an official solo scenario, lock in a trio for you and the BOT, then play the match on your real table. The app tracks your campaign, achievements and favourite trios as you go.

![PRE.COMPILE draft screen](docs/hero.jpg)

**Version 2.5.0** · created by [dbkungfu@bgg](https://boardgamegeek.com/user/dbkungfu) · single-file web app · works offline once added to your home screen

---

## Features

### Pick a scenario in two taps
The 12 official solo scenarios, 6 Regular and 6 Advanced, plus a custom BOT. Tap a level to preview the BOT's protocols, cards played and Control rule. Tap the level again, or **▶ START**, to begin.

![Choosing a scenario](docs/scenario.gif)

### 107 ready-made combos
Every combo has a category (Aggressive, Defensive, Control, Engine, Stealth, Tempo, Comeback, Fun or Beginner), a one-line flavour text, and **Tips** on how the cards work together. Use the suggested combo, shuffle for another, or browse the full list, sorted by category and name. After you choose, the app scrolls back to the VS table.

**Only own one Main box?** 39 combos need just one box: 13 each for Main 1, Main 2 and Main 3. With any **two** Main boxes you can play 36 combos: 13 from each box, plus 10 that mix the two. Tick only the sets you own and the app shows only combos you can play. **How to › Combos** has a filter for them, and tags each one-box combo with a gold **MAIN 2 ONLY** style label.

![Choosing a combo](docs/combo.gif)

### Swap any protocol
Tap any card in the VS table to swap it. The swap screen groups protocols by set, in their own colours and icons, and marks the ones you've never played. Swapping BOT protocols makes a scenario easier, as the official rulesheet suggests.

![Swapping a protocol](docs/swap.gif)

### Battle screen
Once both trios are locked, tap **BATTLE**. Protocols slide in one by one, player then BOT, and land with an elastic crash. Then VS appears and **FIGHT** fills the screen. Each side shows its combo name and category; tap a combo to see its details.

![Battle screen](docs/battle.gif)

### Log the result and keep going
Tap **I WON** or **BOT WON**, rate your trio and save it as a favourite if you like. The app takes you back to setup with the next level ready after a win, or the same level after a loss.

![Logging a result](docs/result.gif)

### Also included
- **Scenario bar** at the top during a match: cards the BOT plays, its Control rule, and whether its cards use their commands (Advanced) or only their values (Regular).
- **Auto Repick Bot Combo**: if your combo shares a protocol with the BOT's, the app picks a new BOT combo for you.
- **Campaign stars**: up to 3 stars per level, 36 in total.
- **16 achievements** that unlock as you play.
- **Record page**: match history, win rates, favourite trios, a save folder on Android and desktop, and export and import of a records file.
- **How to**: a short version of the official solo rules, a play-area diagram, game terms, common mistakes, and a **Combos** page that lists every combo by category, with an Export PDF button for a printable copy.
- **Sound and vibration**, which you can turn off with the speaker button.

---

## How to use

1. **Set up.** Tick the sets you own and choose Regular or Advanced.
2. **Choose a level.** Tap LVL 1–6 to preview it, then tap it again or ▶ START. ✦ lets you build a custom BOT.
3. **Pick your 3.** Use the suggested combo, browse All combos, or tap any of your cards to swap it.
4. **Tune the BOT** if you want. Use BOT combo, or tap a BOT card to swap it.
5. **BATTLE.** Play the match on your table, following the scenario bar at the top.
6. **Log it.** Tap I WON or BOT WON. The app takes you back to setup for the next match.

Use **New match** on the draft page to leave a match at any time.

---

## Combos

The combos are stored in `combos.json` and built into `index.html`. Each one records which AI model designed it, and the app shows that credit with the combo:

| Designed by | Combos |
|---|---|
| Claude Opus 5.5 | 83 |
| gpt-6.2-astra (Codex) | 21 |
| GPT-6 (Codex) | 3 |

Every combo was checked against the full card text of all 270 cards: each card it mentions exists, no two combos share the same trio, and the sets match its protocols.

---

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app. Open it in a browser, or deploy this folder. |
| `combos.json` | The combo library. When the site is hosted, the app reads this file. When you open `index.html` straight from the folder, it uses the copy built into the page. |
| `svg/` | One icon per combo. |
| `sw.js` | Service worker that makes the app work offline. |
| `bg.jpg`, icons, `site.webmanifest` | Background image and home-screen icons. |
| `docs/` | Images and animations for this README. |

## Run it on your computer

You don't need to install anything to use PRE.COMPILE on a desktop or laptop.

### 1. Download it

1. Open https://github.com/dbkungfu/pre-compile.
2. Click the green **Code** button, then **Download ZIP**.
3. Unzip it: right-click the file and choose **Extract All** on Windows, or double-click it on a Mac. You get a folder called `pre-compile-main`. Move it anywhere you like, such as Documents.

To get a newer version later, download the ZIP again and replace the folder. Your records aren't stored in the folder, so they're safe.

### 2. Open it

Double-click **`index.html`** in the folder. PRE.COMPILE opens in your web browser and is ready to play.

- **Chrome** or **Edge** works best, because they can also save your records to a folder.
- Tip: bookmark the page so you can open it again in one click.
- Use the same browser each time. Each browser keeps its own records.

If you'd like to install it as an app or use it offline on your phone, use the online version at https://dbkungfu.github.io/pre-compile/ instead.

### 3. Keep your records safe

- Records save in your browser automatically. In Chrome or Edge you can also link a save folder (optional) under **Record**, so a backup file is kept in a folder such as Documents.
- In other browsers, use **Record › Export file** now and then.

Records from your phone don't appear on your computer automatically. Use **Export file** on one and **Restore from file** on the other (see [Your data](#your-data)).

## Deploy

### Option 1: GitHub Pages (recommended)

The app files sit at the root of this repo, so GitHub can host them as they are.

1. Push the latest files to GitHub.
2. In the repo, open **Settings › Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose the **main** branch and the **/ (root)** folder, then tap **Save**.
5. After a minute or two the site is live at **https://dbkungfu.github.io/pre-compile/**. The link also shows at the top of the Pages settings.

Every push to `main` updates the site automatically. If your phone still shows the old version, close the app and open it again; the offline cache refreshes when the version number changes.

### Option 2: Netlify Drop

1. Go to https://app.netlify.com/drop.
2. Drag this folder onto the page.
3. To update the site later, open it in Netlify, go to **Deploys**, and drag the folder in again.

### Install on your phone

Open the site and use **Add to Home Screen** from the browser's menu or Share button. On iPhone, open the site in **Chrome** (see [Your data](#your-data) for why). The app then opens full screen and works offline.

## Your data

Nothing is sent anywhere. Match history, favourites, achievements and settings stay on your device.

| Browser | Where records are kept |
|---|---|
| Android (Chrome, Samsung Internet), desktop Chrome/Edge | In the browser, plus an optional `precompile-records.json` in a folder you choose |
| iPhone: **Chrome** (recommended) | In the browser only, so export a backup now and then |
| iPhone: **Safari** | ⚠ Records may not be kept between visits (see below) |
| Firefox, Safari on Mac | In the browser only, so export a backup now and then |

> **⚠ iPhone users: use Chrome, not Safari.**
> In testing on an iPhone, Safari didn't keep PRE.COMPILE's records between visits, so every match had to be exported and restored again. Chrome on the same iPhone kept them with no problem. Install **Google Chrome** from the App Store and open the site there.
> If you do use Safari, tap **Record › Export file** after each session and **Restore from file** the next time you open the app.

Each copy of the app keeps its own records. Your phone and computer don't share data, and neither do the GitHub Pages site, the Netlify site, or `index.html` opened from a folder.

### Save folder (optional, Android and desktop)

Your records always save in the browser, and the Record page works without a folder. On Android (Chrome, Samsung Internet) and desktop Chrome/Edge, you can also link a save folder for extra safety:

- **Safe if browser data is cleared:** your records live in a real file, so clearing history or cookies won't wipe them.
- **Easy to move:** copy `precompile-records.json` to another phone or computer and restore it there.
- **Automatic:** it saves after every match and loads when you open the app, so there's nothing to export.

To link one, open **Record** and tap **Link folder** on the tip at the top, or use **Record › Save & backup › Link save folder**. Choose a folder such as **Documents** or **Download**, and allow access. If the browser asks for permission again on a later launch, tap **Reconnect**. A gold dot on the Record tab means it's needed. Use **Change folder** or **Unlink** under **Save & backup**. Tap ✕ on the tip if you don't want a folder.

### Back up

Go to **Record › Save & backup** and tap **Export file**. This saves `precompile-records-YYYY-MM-DD.json`:

- **iPhone:** the share sheet opens. Choose **Save to Files** and pick a folder such as iCloud Drive.
- **Android:** the share sheet opens. Save it to My Files or Drive, or send it to yourself.
- **Desktop:** the file downloads.

On iPhone and other browsers without a save folder, a reminder appears on the Record page after 5 new matches without a backup. **Copy as text** copies the same backup as text, for when a file isn't possible.

### Restore or move to a new device

1. On the new device, open PRE.COMPILE and go to **Record**. On Android or desktop before a folder is linked, use the button on the Record screen.
2. Tap **Restore from file**. Your phone's file picker opens.
3. Choose your backup file or a `precompile-records.json` from a save folder.

Restoring **merges**; it doesn't overwrite. New matches are added, matches you already have are skipped, favourites are combined, and achievements are kept. Backups from older versions of the app work too. On Android or desktop, link a save folder afterwards so the restored records are saved to a file as well.

### Start over

**Record › Match history › Clear history**, then **Delete**, erases every match, along with your stats, campaign stars and achievements. Favourites are kept. This can't be undone, so tap **Export file** first if you might want them back.

---

## License

PRE.COMPILE is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE.md). You may use, copy, change and share it for noncommercial purposes. Commercial use is not allowed.

Compile is a card game by its publisher. PRE.COMPILE is a fan-made companion, created by [**dbkungfu@bgg**](https://boardgamegeek.com/user/dbkungfu), and is not affiliated with or endorsed by the publisher.
