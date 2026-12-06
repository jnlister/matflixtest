# Matflix for Android

The whole app is `www/index.html`. GitHub builds it into an APK for you; nothing needs installing on your computer.

## Get the APK
1. Create a free GitHub account and a new repository (Add file > Upload files works fine).
2. Upload everything in this folder, **including the hidden `.github` folder**. If your browser won't drag it in, create the file `.github/workflows/build-apk.yml` in the GitHub web editor and paste the contents in.
3. Open the repository's **Actions** tab. The "Build APK" workflow runs automatically (or press Run workflow). It takes about 5 minutes.
4. Open the finished run, download **matflix-apk** from Artifacts, and unzip it to get `app-debug.apk`.
5. Copy it to your phone, open it, and allow "install unknown apps" when asked.

## If videos show Error 153
YouTube needs the app to present a real-looking web address. The app uses `matflix.example.com` (set in `capacitor.config.json` as `server.hostname`). Nothing is ever sent to that address; it only appears in the request header YouTube checks. If 153 appears:
- Use the "Try standard player" button in the player (the app defaults to YouTube's alternate embed).
- Or change `hostname` to a domain you own (it doesn't need to point anywhere), commit, and let the build run again.
- "Watch on YouTube" always works as a last resort.

## Updating the app
Replace `www/index.html` with a new version and commit; a new APK is built automatically.

## Remote-control (Android TV) mode
The app detects it is running as an app and switches to a 10-foot layout: big tiles, a clear white focus outline, D-pad navigation, Back closes the player, and the remote's play/pause, next/previous and fast-forward/rewind keys work in the player. The build also registers the app with the Google TV home screen, with a banner image from `resources/banner.png`.
