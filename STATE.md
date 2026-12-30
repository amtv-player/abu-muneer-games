# Abu Muneer Games app — build state (30 Dec 2026, 17:18)

## Done
- APK built + signed: /workspace/app/AbuMuneerGames-1.0.apk (17.1 MB)
  package com.abumuneer.games, versionCode 1, versionName 1.0, minSdk 23, targetSdk 34, no native code.
  keystore /workspace/app/keystore.jks alias games pass abumuneer2026 — KEEP, every update must be signed with it.
- Source: /workspace/app/android (Java, no androidx); web app /workspace/app/www copied into android/assets/www.
- Build: /workspace/app/build.sh (build-tools /workspace/build/sdk/android-14, platform android-35, javac from /tmp/jdk — re-download Temurin 11 if /tmp is wiped).
- 26 homebrew games: NES 10, GB/GBC 7, GBA 6, SNES 3. Licence + author per game in www/games.json and on the in-app credits screen.
- UI Arabic RTL: game grid with covers + platform chips, device-check screen, add-your-own-game (SAF picker + files/roms folder), locked rows for PS2 (prepared, needs stronger phone) / PS3 / Xbox 360 / Xbox One, update banner (version.json -> download -> install via UpdateProvider).
- Verified so far: APK badging (label Arabic, launcher ok, 26 roms, 111 files, apksigner v1+v2 ok); home screen render (/downloads/home1.png); NES Nova the Squirrel boots and renders its title screen in headless Chrome (/downloads/s2_nova.png); loader requests fceumm/gambatte/mgba/snes9x cores, all 200.

## Next (in order)
1. Verify the other 25 games actually boot: /workspace/test/seq2.js (puppeteer + google-chrome, resumable via /tmp/results.json, screenshots /tmp/gs_<slug>.png). IMPORTANT: kill stray chrome first (`ps -eo pid,comm | awk '$2 ~ /^chrome/ {print $1}' | xargs -r kill -9`), then run 4-6 games per bash call (waits 4s + 5.5s). Earlier attempts crashed because dozens of orphaned chrome processes exhausted memory.
2. Hosting for delivery + self-update: this agent has no GitHub connection. Needs main to publish repo amtv-player/abu-muneer-games with releases/latest/download/AbuMuneerGames.apk + version.json {versionCode, versionName, apkUrl}; app.js VERSION_URL already points there.
3. PS1 games: none bundled yet (pcsx_rearmed core is in the APK, PS1 section exists). No legally redistributable PS1 homebrew with a prebuilt ROM found yet; needs a targeted search (PSXDEV, itch.io PS1 jam, net yaroze with explicit licence) — do not bundle anything unclear.
4. Real-device install not tested (no device/emulator here).

## Rebuild
cd /workspace/app && ./build.sh
