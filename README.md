# Redact Pal

Helps you get your name, address and phone number removed from data broker websites: a list of brokers with their opt-out pages, guided mode that walks you through them one by one, pre-written removal emails, progress tracking and 39 themes.

- Runs entirely in the browser (installable as a home-screen app). Hosted on GitHub Pages at **https://gravyfbg.github.io/Redact-Pal/**.
- Your details and progress are saved on each device. Sign in with Google to also keep a copy in one file in your own Google Drive, **Redact Pal - data.json**, so the app works the same on every device you use.
- Google access uses the `drive.file` permission only: the app can open the file it created, nothing else in your Drive.
- Works offline: the app, fonts and themes are kept on the phone. Changes made offline sync when you're back online and signed in.
- No server, no AI, no ads, no tracking.

## Files
Everything sits at the top level of the repo:
`index.html`, `config.js`, `sw.js`, `manifest.webmanifest`, `privacy.html`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `README.md`.

Never upload personal files (backup codes or backup files, the client-secret JSON from Google Cloud). The repo is public.

## Google Cloud setup
Nothing to change. Redact Pal uses the same Google Cloud project and sign-in client as Budget Pal and Recipe Pal. Google only checks the address without the `/Redact-Pal/` part, `https://gravyfbg.github.io`, which is already listed under Authorized JavaScript origins.

Privacy policy: https://gravyfbg.github.io/Redact-Pal/privacy.html. If Google asks for it on the consent screen, add it in Google Cloud Console → Google Auth Platform → Branding.

## About the key in config.js
`config.js` holds the Google sign-in client ID, an API key and the project number. They're meant to be public in a browser app and only work from the addresses listed in Google Cloud. None of them gives access to anyone's Drive: that always takes the person's own Google sign-in, and then only to Redact Pal's own file. Redact Pal doesn't use the API key today (it never opens the Google file picker), it's there to match the other apps. Never put the OAuth **client secret** in the repo.

## First run
1. Open the site → **Continue with Google** (red bar at the top, or Settings › Backup).
2. To bring over what's in the Claude version: in the Claude version, Settings › Backup › **Copy Backup Code** (or Save Backup File). Then here, Settings › Backup › **Enter Backup Code** (or Load Backup File).
3. Add to home screen: Chrome ⋮ → **Install app** (or **Add to home screen**). On iPhone: Safari → Share → **Add to Home Screen**.

On another device, just sign in with the same Google account: the app finds the Drive file and loads it. If that device already has its own data, it asks which copy to keep.

## Your data
- Don't edit **Redact Pal - data.json** by hand or move it to the trash. Drive keeps earlier versions (Drive → the file → **Manage versions**).
- The newest change wins: whichever device changed something most recently is the copy that's kept.
- Settings › Backup also makes a backup code or a backup file.
- Theme, animations, page size and full screen are saved per device.
- Clear all saved data erases this device's copy and moves the Drive file to the trash.

## Updating
Upload the changed files to the repo. Each release bumps the `?v=` number on `config.js` in `index.html`, the cache name in `sw.js`, and `APP_VERSION` in `index.html`, and adds an entry to the top of `CHANGELOG` in `index.html` (shown in Settings › Update log). Data in Drive is never touched by an update.

## Troubleshooting
- **"Chrome blocked the sign-in window":** tap the button again; sign-in has to start from a tap.
- **"Access blocked" / "redirect_uri_mismatch":** the Authorized JavaScript origin in Google Cloud doesn't match `https://gravyfbg.github.io` exactly (no slash at the end, and no `/Redact-Pal/`).
- **"Changes are waiting to sync":** Google sign-ins last an hour. Tap Continue with Google to renew it.
