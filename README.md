# ToppaSound Demo

### Life gave me lemons. Here's the lemonade.

This is the official download of the ToppaSound demo for Android, from Sim2K.

**Read the whole story on Sim2K's #HACKEDLIVE page:** [claude.ai/artifact/S6np2aejwmgSsSDsYCtRSz](https://claude.ai/artifact/S6np2aejwmgSsSDsYCtRSz) (tap **ToppaSound demo**). Its download button links here.

## The lemons: right now, ToppaSound.com can't be trusted

It's my own website, and I don't want to say this. But it's the right thing to do. Someone hacked my accounts and took over my website's domain, ToppaSound.com, the home of the app I've been building. While it's out of my hands, it could be used in a bad way, and I don't want anyone hurt by it.

- Please don't go to ToppaSound.com until this page or [Sim2K's #HACKEDLIVE page](https://claude.ai/artifact/S6np2aejwmgSsSDsYCtRSz) says it's safe to do so, and don't trust anything it shows you or asks you for.
- And please don't email any address ending in `@toppasound.com`: mail sent there doesn't reach me right now.

The whole story is being told live on X: #HACKEDLIVE on [Sim2K's X](https://x.com/sim2k).

## The lemonade: try the ToppaSound demo

So I'm making the best of the worst situation. Since I have to warn you about my own website, I might as well tell you what ToppaSound is about. And I'm putting out a demo of the app, so you can test it and tell me what you think on X: [Sim2K](https://x.com/sim2k).

The ToppaSound demo is yours to try until **24 December 2026 at 12:00 UTC** (midday UK time). After that it stops working and shows a thank-you screen, and you can uninstall it.

## What ToppaSound does

Talk over your music like a radio DJ: start your music in any music app, hold **TALK**, and the music dips while your voice comes through. Let go and it fades back up.

- Every feature is unlocked in the demo: TALK over any music app, DJ sounds, your own recorded pads, echo on your voice, voice level and music dip, now playing and beat pads.
- Two themes, Vinyl Lounge and Signal. The full app has more.
- No ads, no payments, no sign-in.
- Works best with a Bluetooth speaker or a speaker plugged into your phone.

## Get the ToppaSound demo

**[Download the ToppaSound demo](https://github.com/Sim2K/ToppaSound-Demo-Public/raw/main/ToppaSound-Demo.apk)** (ToppaSound-Demo.apk, 7.7 MB, Android 8 or newer). Not for iPhone.

It's the only file next to this page: [ToppaSound-Demo.apk](https://github.com/Sim2K/ToppaSound-Demo-Public/blob/main/ToppaSound-Demo.apk). This repo holds just this page and the app, no source code.

## How to install it, step by step

The demo isn't on Google Play, so Android installs it as a file you download. This is called sideloading. It's safe when the file comes from a source you trust and its fingerprints match. Here's how:

1. **Download it on your Android phone** with the button above. Your browser may warn that "this type of file can harm your device". It shows that for every app file from outside Google Play. Because you got it from this page, tap **Download anyway**.
2. **Open the file**, either from the download notification or from **Files → Downloads**.
3. **Allow this install.** Android will say your phone isn't allowed to install unknown apps from this source. Tap **Settings**, turn on **Allow from this source**, go back, and tap **Install**.
4. **Google Play Protect** may offer to scan the app, or say it doesn't recognise the developer. That's normal for an app that isn't on Google Play yet, and letting it scan is fine. If it says the app is **harmful**, don't install it: check the fingerprints below and tell me on X.
5. **Turn the setting back off.** On most phones that's **Settings → Apps → Special app access → Install unknown apps**, then your browser or Files app, then off.
6. **Open ToppaSound Demo** and allow the microphone.

It installs as its own app, **ToppaSound Demo**. To remove it, long-press its icon and tap **Uninstall**.

## What it asks for, and why

| Access | Needed? | Why |
|---|---|---|
| Microphone | Yes | It carries your voice to the speaker. Your voice isn't recorded unless you record a sound yourself, and recordings stay on your phone. |
| Notification access | Only if you turn on **now playing** | It reads the song title from your music app's notification, on your phone only. |
| Do Not Disturb access | Only if you choose to silence notifications while you play | It keeps notification sounds out of your set while you play. |

It never asks for your contacts, location, camera, photos, text messages, accounts, accessibility access or device admin.

## Check your copy is genuine (checksums)

A checksum (SHA-256) is a fingerprint of the file. If even one byte changes, the number changes completely. So if your number matches the one here, you have exactly the file I published.

- **File SHA-256:** `f3db2f75fcd25876b203e9f35b4c29990f1e4329848957840b3d3d1365ac8e49`
- **Signing certificate SHA-256:** `7e7409399778b27931a448c09aba7f5375e5c10218321e252bef7134b53f99d8`

**How to check the file:**

- **Windows:** open PowerShell in your Downloads folder and run
  `Get-FileHash .\ToppaSound-Demo.apk -Algorithm SHA256`
- **Mac:** open Terminal and run
  `shasum -a 256 ~/Downloads/ToppaSound-Demo.apk`
- **Linux:** `sha256sum ToppaSound-Demo.apk`
- **Android:** use any file-hash checker app from Google Play, and pick SHA-256.

Compare the whole number, not just the start.

**How to check the signing certificate (advanced):**
with the Android SDK build tools, run `apksigner verify --print-certs ToppaSound-Demo.apk`. The line `Signer #1 certificate SHA-256 digest` must match the number above. Android also refuses to update an installed app with a copy signed by a different key, so a tampered copy can't quietly replace the real one.

If either number doesn't match, delete the file: it isn't the real demo.

## What to be aware of

- **Only download it from this repo**, from the download button on [Sim2K's #HACKEDLIVE page](https://claude.ai/artifact/S6np2aejwmgSsSDsYCtRSz), or from links on Sim2K's X and Instagram. Never download it from ToppaSound.com, and don't go there until this page or the #HACKEDLIVE page says it's safe.
- **If someone sends you a copy**, for example in a chat app, check the fingerprints before you open it.
- **There's one demo:** "ToppaSound Demo", version 1.3.35 Demo, app id `uk.toppasound.app.demo`. Any other "ToppaSound" file claiming to be a newer demo isn't from me unless it's on this page.
- **Warning signs of a fake:** the real demo never asks for accessibility access, device admin, text messages, contacts, a password or a payment, and it never asks you to install another app. If an app called ToppaSound asks for any of these, uninstall it.

Downloaded from this page, with matching fingerprints, this is the genuine ToppaSound demo, built and signed by Sim2K, and it's safe to install.

## Stay in touch

Follow Sim2K on [X](https://x.com/sim2k) and [Instagram](https://www.instagram.com/sim2k) for news, and tell me what you think.
