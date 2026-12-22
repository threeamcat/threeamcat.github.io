# threeamcat.github.io

The website of **3AM Cat**, served by GitHub Pages at <https://threeamcat.github.io>.
It loads nothing from other sites: no trackers, no cookies, no external fonts. Made on 2026-12-21, in the same way as snowburner.github.io.

## Publish it (one time)

1. On GitHub, create a free organization named **`threeamcat`** (the `+` menu, then "New organization", then the Free plan).
   If the name is taken, choose another one and replace `threeamcat.github.io` everywhere in this folder (the game's bundle ID `io.github.threeamcat.game` can stay as it is).
2. In that organization, create a **public** repository named exactly **`threeamcat.github.io`**. Leave it empty: no README, no licence, no .gitignore.
3. In this folder, run:
   ```
   git remote add origin https://github.com/threeamcat/threeamcat.github.io.git
   git push -u origin main
   ```
4. In the repository, open **Settings, then Pages**. Set the source to "Deploy from a branch", the branch to `main` and the folder to `/ (root)`. Tick **Enforce HTTPS** once it is offered.
5. After a minute or two, open <https://threeamcat.github.io>, <https://threeamcat.github.io/privacy.html> and <https://threeamcat.github.io/app-ads.txt>.

## Where the addresses go

| Field | Address |
|---|---|
| App Store Connect: Privacy Policy URL | `https://threeamcat.github.io/privacy.html` |
| App Store Connect: Support URL | `https://threeamcat.github.io/support.html` |
| App Store Connect: Marketing URL | `https://threeamcat.github.io/` |
| AdMob: Privacy & messaging, the app's privacy policy | `https://threeamcat.github.io/privacy.html` |
| Google Play Console: App content, Privacy policy | `https://threeamcat.github.io/privacy.html` |
| Google Play Console: Store settings, Website | `https://threeamcat.github.io/` |
| Google Play Console: Store settings, Email | the same address as in `privacy.html` |

AdMob reads `app-ads.txt` from the root of the website that the store page names as the developer's site, so the Marketing URL (App Store) and the website (Google Play) must be `https://threeamcat.github.io/`. AdMob checks it within about a day after the app is in the store and linked in AdMob.

## What is in this folder

| File | What it is |
|---|---|
| `index.html` | The home page: what the game is, five pictures from a phone, what is good to know. |
| `privacy.html` | The privacy policy of the game on iPhone and Android and of this website. |
| `support.html` | Help: how to play, saved games, videos, Premium, settings, languages, deleting data. |
| `app-ads.txt` | The line AdMob asks for, with the publisher ID of the board's AdMob account (the same as Snowburner's). |
| `404.html` | The page for addresses that do not exist. |
| `assets/` | Icon, logo and pictures from the game (`3am-cat`), `site.css`, and the game's font Baloo 2 under the SIL Open Font License (the licence file is next to it). |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are. |

## When something changes

- The iPhone or Android version is out: turn the grey buttons on the home page into links to the store pages.
- The privacy policy changes: change the date at the top of `privacy.html`.
- The game gets a shop, a new kind of ad, a new language or a share button on the iPhone: say so in `privacy.html` and `support.html`.
