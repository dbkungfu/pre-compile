# PRE.COMPILE

A mobile-first companion app for the solo mode of the **Compile** card game. It covers all 45 protocols from Main 1–3 and Aux 1–3.

Pick an official solo scenario, lock in a trio for you and the BOT, then play the match on your real table. The app tracks your campaign, achievements and favourite trios as you go.

![PRE.COMPILE draft screen](docs/hero.jpg)

**Version 2.3.1** · created by [dbkungfu@bgg](https://boardgamegeek.com/user/dbkungfu) · single-file web app · works offline once added to your home screen

---

## Features

### Pick a scenario in two taps
The 12 official solo scenarios, 6 Regular and 6 Advanced, plus a custom BOT. Tap a level to preview the BOT's protocols, cards played and Control rule. Tap the level again, or **▶ START**, to begin.

![Choosing a scenario](docs/scenario.gif)

### 71 ready-made combos
Every combo has a category (Aggressive, Defensive, Control, Engine, Stealth, Tempo, Comeback, Fun or Beginner), a one-line flavour text, and **Tips** on how the cards work together. Use the suggested combo, shuffle for another, or browse the full list, sorted by category and name. After you choose, the app scrolls back to the VS table.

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
| Claude Opus 5.5 | 56 |
| gpt-6.2-astra (Codex) | 12 |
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

## Deploy to Netlify

1. Go to https://app.netlify.com/drop.
2. Drag this folder onto the page.
3. To update the site later, open it in Netlify, go to **Deploys**, and drag the folder in again.

On your phone, open the site and use **Add to Home Screen** to install it so it works offline.

## Your data

Nothing is sent anywhere. Where your records live depends on your browser:

- **Android (Chrome, Samsung) and desktop Chrome/Edge:** open **Record** and tap **Link save folder**. PRE.COMPILE saves `precompile-records.json` to that folder after every match, and reads it on the next launch. If the browser asks again, tap **Reconnect folder**. Until a folder is linked, the Record page stays locked, but your matches are kept and are added to the file when you link one.
- **iPhone and other browsers:** these can't link a folder, so records are saved in the browser. Use **Record › Export file** now and then (on iPhone: Share › Save to Files). After 5 new matches, the Record page reminds you.

To move to another device, use **Export file** on the old one. On the new one, tap **Restore from file** and choose that file. The export uses the same format as the save-folder file, so you can restore from either. Older backups work too.

---

## License

PRE.COMPILE is licensed under the [PolyForm Noncommercial License 1.0.0](LICENSE.md). You may use, copy, change and share it for noncommercial purposes. Commercial use is not allowed.

Compile is a card game by its publisher. PRE.COMPILE is a fan-made companion, created by [**dbkungfu@bgg**](https://boardgamegeek.com/user/dbkungfu), and is not affiliated with or endorsed by the publisher.
