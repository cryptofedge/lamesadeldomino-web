# Maintaining lamesadeldomino.com

This repo is the public website (GitHub Pages, `CNAME` → lamesadeldomino.com). Everything in it is public.
The game's source code lives in a separate private repo; only the finished build is copied in here.

## What lives where

| Thing | Where | In this repo? |
|---|---|---|
| Website, privacy page, Play Store art | this repo | yes |
| Game build players get (`/play/` and the password-protected `/demo/`) | `demo/app/` | yes (built copy only) |
| Game **source code** | private repo `cryptofedge/la-mesa-del-domino`, folder `game-web/` (its `README.md` explains the code) | **no** |
| Android app project + `.aab` | `Downloads\lamesadeldomino-android\` | **no** |
| Play Store **upload key** + its passwords | `Documents\lamesadeldomino-keys\` | **never**: copy by USB / Drive only |

The Play Store app only opens https://lamesadeldomino.com/play/, so pushing a new game build here updates the app too.
A new Android upload is only needed if the wrapper changes (see `play-store/LAUNCH-GUIDE.md`).

## Moving to a new computer

1. Copy `Documents\lamesadeldomino-keys\` and `Downloads\lamesadeldomino-android\` to the same paths on the new computer
   (USB or Google Drive, never GitHub). Without the key, no future Play update can be signed.
2. Install Git and Node.js (v20 or newer), then clone the game source, and the site inside it as `website/`
   (the deploy step expects `game-web/` and `website/` side by side):
   `git clone https://github.com/cryptofedge/la-mesa-del-domino.git LaMesaDelDomino`, then inside that folder
   `git clone https://github.com/cryptofedge/lamesadeldomino-web.git website`
3. Set your Git name and email (commits so far are by `Eclat Universe <cryptofedge@gmail.com>`):
   `git config --global user.name "Eclat Universe"` and `git config --global user.email "cryptofedge@gmail.com"`

## Updating the game

Change the code in `game-web/src/` (the private repo), then from `game-web/`:

```
npm install            # first time only
npm run dev            # play it locally while you work (http://localhost:5173)
npm run check          # the game's self-checks: rules, layout, tilt, online sync…
npm run typecheck
npm run build
npm run deploy:site    # copies the build into website/demo/app and writes website/play/index.html
```

`deploy:site` replaces the old build and refuses to finish if any third-party branding slipped into it.
Then test locally (any static server from `website/`, open `/play/`, play a hand, check the browser console),
commit and push **both** repos: the source in the private repo, the build in this one.
The live site (and the Play Store app) updates about a minute after this repo is pushed.

## Game rules (as built in October 2026)

- Pase corrido **+25**: you play, the other three (partner included) pass, and you can still play. Not on a tranque.
- Me acuesto **+50**: going out with a double (including the double blank). No official rulebook defines it; this
  interpretation comes from *acostarse* = playing a double. Change it in `src/rules.ts` if the table plays it differently.
- Capicúa **+25**: going out with a non-double that fits both open ends.
- A bonus that reaches 200 wins the match right away. Values are constants at the top of `src/rules.ts`.

### Testing bonuses without waiting for them

In a running solo match, the browser console can set up any position:

```js
// your last tile 2-5, open ends 2 and 5 → capicúa
__mesaSetup({hands:[['2-5'],['6-6','1-1'],['4-4','0-1'],['0-0','1-4']], chain:[['2-3',2,3,3],['3-5',3,5,1]], turn:0, scores:[0,0]})
```

`chain` entries are `[tile, leftEnd, rightEnd, seat]`. Seat 0 is you, 2 is your partner. Vibration only fires on phones.
