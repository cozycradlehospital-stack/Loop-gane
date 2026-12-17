# Loop Rush – multiplayer racing

Static site (no build step). Files: `index.html`, `config.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`.
Multiplayer runs on Supabase Realtime (no database tables needed). Put your keys in `config.js`.

## Deploy
Upload all files to GitHub (top level, not in a folder), then import the repo in Vercel (no build command).

## Play
- Create a room, share the code or invite link (up to 5 humans). The host picks a track and loops (1-5, one lap is about 3-4 minutes), then starts. CPU drivers fill the grid to 9 cars.
- Keyboard: arrows/WASD, Space or Shift for nitro. Phone (landscape): steer buttons, auto-gas, BRAKE and NITRO.
- Nitro: a few bolts per lap. Bonus bolts sit on shortcuts.
- Shortcuts: dirt roads (narrower, slightly slower) marked by an orange gantry.
- Police: 2 patrol cars wait beside the road and chase you. Touch one and you are busted (stopped about 2 seconds), then you get 9 seconds of immunity.
- CPU drivers use nitro, take shortcuts, dodge each other, and some ram. Contact slows every car involved.

## Fullscreen on phones
- Android Chrome: the fullscreen button works.
- iPhone/iPad Safari cannot go fullscreen from a web page. Tap Share, then "Add to Home Screen", and open the game from that icon. It then runs fullscreen in landscape.
