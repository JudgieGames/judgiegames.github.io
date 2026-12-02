# Judgie Games website (GitHub Pages)

The policy pages Google Play needs for Spaghettify, plus a small studio home page. Plain HTML, no build step.

## Where it goes

Make a **public** repository on the JudgieGames GitHub account named exactly **`judgiegames.github.io`**. Upload everything in this folder to it (the files, not the folder around them). Then go to Settings › Pages and set Source to "Deploy from a branch", branch `main`, folder `/ (root)`. The site appears at https://judgiegames.github.io/ within a few minutes.

It has to be this repository: AdMob only reads `app-ads.txt` at the root of a site, and a project page such as `/SpaghettifyAlphaV1/` is not a root.

## Fill these in first

| Blank | Files | What to put |
|---|---|---|
| `[CONTACT EMAIL]` | every page | The email players and Google can reach you at. Use the same one as Play Console. |
| `[MAILING ADDRESS]` | privacy.html, terms.html | Your contact address. It can be a PO box. Use the same one Play Console shows. |
| (done) | app-ads.txt | Filled with your AdMob publisher ID, pub-7841686529601295. If AdMob's own app-ads.txt line ever differs, paste AdMob's. |

Check that nothing in square brackets is left before you upload.

## Links for Play Console

| Play Console field | Link |
|---|---|
| App content › Privacy policy | https://judgiegames.github.io/spaghettify/privacy.html |
| Data safety › Data deletion URL | https://judgiegames.github.io/spaghettify/data-deletion.html |
| Store listing › Website | https://judgiegames.github.io/spaghettify/ |
| Store listing › Email | your contact email |

The game links to the same addresses (from v455 on: the warning screen and the bottom of the Options page, both in `src/page.html`). If you ever move the pages, change them in both places.

## When to update the pages

- **Changed terms or policy:** edit the date at the top of the page, and change `LEGAL_V` in the game (the warning screen's script in `src/page.html`) to the new date. Players then see a line saying the terms changed, the next time they open the game.
- **New data collected** (online play, accounts, analytics, a new ad network): update privacy.html and the Data safety form together. Google checks that they match.
- **New third-party art, music, models or data:** add them to credits.html.

## The Android app

The links open in the phone's browser. If the app kit has the `@capacitor/browser` plugin, they open in a browser tab over the game instead; the game uses it when it's there.

AD PRIVACY (bottom of the Options page) only shows where Google says players must be able to change their ad choices (Europe, the UK, Switzerland). It needs the AdMob plugin's `showPrivacyOptionsForm` (in @capacitor-community/admob 6 and later).
