# Mafia Role Dealer

A web and Android app for the Mafia party game: deals roles and helps the host run the game. One HTML file, no dependencies, English and Ukrainian interface.

## Getting started

- **Play online:** https://ludens101.github.io/Mafia-Role-Dealer/ (or open `index.html` locally in a browser).
- **Pro version** with tournament scoring and match history: https://ludens101.github.io/Mafia-Role-Dealer/pro.html
- **Android:** [get it on Google Play](https://play.google.com/store/apps/details?id=io.github.ludens101.mafiaroledealer)
- **Android 8.0 or newer, without Google Play:** [download the APK](https://github.com/Ludens101/Mafia-Role-Dealer/raw/main/Android%20version/Mafia-Role-Dealer.apk). It works offline and needs no permissions.
- **Privacy policy:** https://ludens101.github.io/Mafia-Role-Dealer/privacy.html

## Features

- **Players:** 6 to 20, with optional names for each seat number (editable during the game on the cards and in the host table); one click shuffles the named players over the seat numbers.
- **Modes:**

  | Mode | Roles | Min. players |
  |---|---|---|
  | Simple | Mafia, civilians | 6 |
  | Classic | Don, mafia, sheriff, civilians | 6 |
  | Night city | Classic + doctor, beauty | 8 |
  | Chaos | Night city + maniac | 10 |
  | Custom | Any roles | 6 |

- **Dealing:** one by one (each player reveals their own card) or to everyone at once.
- **Host mode:**
  - rounds: Day 1 (introductions) → Night 1 → Day 2 → …;
  - night actions and don/sheriff checks; every choice is required from night 1 on;
  - nominations in order, with vote counts; from day 2 on the vote result must be chosen;
  - tied votes: if a majority agrees, all tied players are voted out at once;
  - killed, voted-out and removed players;
  - round history and undo;
  - automatic win detection.
- The game is saved on the device and survives a page reload.

## Pro version

[`pro.html`](https://ludens101.github.io/Mafia-Role-Dealer/pro.html) adds tournament scoring and match history on top of everything above:

- **Score sheet** after each game, following section 7 of the [mafgame.org rules](https://mafgame.org/pages/rules): +0.75 for a win, best move of the first killed player (+0.25 / +0.4), judge extras (with the 2.0 cap), disqualification (−0.5) and team loss ruling (−0.75).
- **Host points and notes:** the host can add or deduct points for any player at any moment of the game and keep notes on each player; both go into the score sheet, the game log and the match history.
- **Match history** with a player rating (named players), including first-night compensation (7.5).
- History lives in the browser's `localStorage`; export it as JSON (copy or file) and import it on another device.

## Android app

Available on [Google Play](https://play.google.com/store/apps/details?id=io.github.ludens101.mafiaroledealer) and as an APK. Both are built from the regular version (`index.html`) and adapted for phones:

- tabs for the host panel, the players and the game history;
- deal buttons always at the bottom of the screen;
- roles hidden from the recent apps screen and from screenshots;
- the screen stays on during the game;
- vibration feedback, the system Back button, the phone's language and font size.

The Google Play version and the APK are signed differently: to switch from one to the other, uninstall the app first.

## Українською

Веб- і Android-застосунок для гри «Мафія»: роздає ролі (6–20 гравців, кілька режимів) і допомагає ведучому відстежувати дні, ночі, перевірки, висунутих на голосування, вибулих гравців і переможця.

- **Грати онлайн:** https://ludens101.github.io/Mafia-Role-Dealer/ (або відкрийте `index.html` у браузері).
- **Pro-версія** з балами за правилами mafgame.org, балами й нотатками ведучого та історією матчів: https://ludens101.github.io/Mafia-Role-Dealer/pro.html
- **Android:** [застосунок у Google Play](https://play.google.com/store/apps/details?id=io.github.ludens101.mafiaroledealer&hl=uk)
- **Android 8.0 і новіші, без Google Play:** [APK](https://github.com/Ludens101/Mafia-Role-Dealer/raw/main/Android%20version/Mafia-Role-Dealer.apk), працює офлайн і не просить дозволів.
- **Політика конфіденційності:** https://ludens101.github.io/Mafia-Role-Dealer/privacy.html
