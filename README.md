# Eye Spy 3D

A hidden-object game played inside a Matterport tour of an antique store. Players hear a riddle at each of 14 scan points and must find and click every object it describes (53 in all).

## What is in this repository

| File | What it is |
| --- | --- |
| `mashup_es3d.js` | The game. One script, loaded into MPEmbed as custom JavaScript. Riddles, objects and hints are in the CONTENT block at the top. |
| `HINTS.md` | Every riddle and hint in plain text, for proofreading. |
| `backend/leaderboard.gs` | Google Apps Script for the shared leaderboard, Part 2 sign-ups and feedback. Setup steps are at the top of the file. |
| `dev/mock.html` | A stand-in for MPEmbed, for running the game locally without the real tour. |
| `nadirs/` | Round riddle images for the floor, one per level (`level-01.webp` to `level-14.webp`), in the game's colours: dark leather, cream text, lime highlights and edge. Not loaded by the game; they are uploaded to MPEmbed by hand. |
| `icon-512.png` | The ES3D icon on a transparent background, for the browser tab, itch.io and Discord. |
| `*.mp3` | A recording of each object's name, played when it is found. |

## How the game is loaded

The public game is `https://mpembed.com/show/?m=xqbmbKAYgu6&mpu=3780`. MPEmbed's saved settings load the script from the `main` branch, so whatever is on `main` is live.

To try a version without touching the live game, add it to the link:

```
https://mpembed.com/show/?m=xqbmbKAYgu6&mpu=3780&customjs=https://cdn.jsdelivr.net/gh/ABMvisual/eyespy3d@<commit id>/mashup_es3d.js
```

After merging a change into `main`, open `https://purge.jsdelivr.net/gh/ABMvisual/eyespy3d@main/mashup_es3d.js` once so the live game picks it up straight away (otherwise it can take up to 12 hours).

## Popup films

Each object's popup plays a short silent film over its photo, then holds on the last frame. The films are not on `main`: each level has a branch of its own, `popup-videos-level-01` to `popup-videos-level-14`, because jsDelivr stops serving a branch once it passes 50 MB, and any single file over 20 MB.

- Every object has three files, named after its id: `pink-bo-peep.mp4` (1920 x 1080), `pink-bo-peep-720.mp4` (1280 x 720, used on sideways phones and slow connections), and `pink-bo-peep-tall.mp4` (720 x 1080, vertical, used whenever the screen is upright). H.264, 30 fps, no audio track.
- To replace a film, push the new files to that level's branch under the same names, then put the branch's new commit id in `FILM_VERSIONS` in `mashup_es3d.js`. Asking for an exact version means players never get an out-of-date copy.
- Objects without a film are listed in `NO_FILM`; `FILMS_ON` switches all films off.
- The photo stays underneath, so a missing, blocked, or slow film leaves the popup as it was. Players using reduced motion see photos only.

## To do

- **Website:** the Eye Spy 3D page on abmvisual.com should be purely about the game and its AVCon Indie Games Room feature. It is original IP shared freely with anyone who wants to play, not a promotion for ABM Visual's services. A separate case study can cover the technology and how it was applied.
- **Backend:** deploy `backend/leaderboard.gs` and put its web app URL in `BACKEND_URL`. Until then the leaderboard is per device and sign-ups are not stored.
- **Hints:** all written and in the game. Popup titles use the riddle's highlighted words, set by the script, so the labels typed into MPEmbed no longer show. The name recordings still need checking against the names that changed.
- **Riddle wording:** the floor discs are the master copy, because the recordings follow them. All 14 levels now match their discs word for word, including which words are highlighted. Level 14 uses "spied a tiger", as in the editable disc template.
- **Design:** every visual change is shown as options and chosen before it is built. Settled: charcoal panels, cream text, plain sans-serif, and the Eye Spy 3D logo's lime as the accent. Open: swapping the round riddle discs in `nadirs/` into the tour, the logo on the title screen, and phone-framed or moving photos.
- **Videos:** the short intro plays before the game and the longer demo is in How to play. Each has a wide and an upright (`-tall`) file on the `game-intro` and `game-demo` branches, asked for by exact version (`VIDEO_VERSIONS`). If the intro will not load, the old YouTube one plays instead.
- **Phones:** every popup is one standard size, set in the CSS: a title bar with a 16:9 picture on wide screens, or a 2:3 vertical picture on upright ones.
- **Multiplayer:** shared rooms so friends in different places can play together and talk, most likely as a Discord Activity.

## Copyright

Copyright (c) 2026 ABM visual. All rights reserved. This repository is public only so the game can be delivered to players; it is not open source. See `LICENSE`.
