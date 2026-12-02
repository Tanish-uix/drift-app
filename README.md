<p align="center">
  <img src="screenshots/drift-mark.svg" width="96" alt="Drift logo">
</p>

<h1 align="center">Drift</h1>

<p align="center">
  <b>Your Android phone and your Windows PC, working as one.</b><br>
  Files, clipboard, photos, notifications, remote control and screen sharing.<br>
  Straight between your two devices, encrypted. No cloud, no account, no tracking.
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download Drift 2.2</b></a> ·
  <a href="#features">Features</a> ·
  <a href="#whats-new-in-22">What's new</a> ·
  <a href="PRIVACY.md">Privacy</a> ·
  <a href="https://www.instagram.com/byte.sizedesign/">Made by @byte.sizedesign</a>
</p>

<p align="center">
  <img src="screenshots/pc-home.png" width="68%" alt="Drift on Windows">
  &nbsp;
  <img src="screenshots/phone-home.png" width="22%" alt="Drift on Android">
</p>

---

## What's new in 2.2

**Drift in the places you already are.** Less opening the app, more just doing the thing.

- **Watch videos inside Drift.** Phone videos play in the PC's Gallery, and PC videos play on the phone
  straight away, streamed, with seeking. No copying first.
- **Share from Drift to any app.** PC photos and videos, received files and clipboard text have a Share button:
  WhatsApp, Instagram, anywhere. Press and hold to pick several PC photos at once, then Share or Save.
- **Right-click → Send to phone** on the PC. In File Explorer, right-click any file (or several) and send it
  straight to the phone. Also under *Send to → Your phone (Drift)*. Turn it off in Settings.
- **What the PC is playing, on your phone.** Spotify, YouTube or any player on the PC shows up on the
  phone's lock screen and notification shade, with the cover art and play/pause/skip. Plus a home-screen widget.
- **Quick access on the phone:** long-press the Drift icon for Trackpad, Colour picker and the PC's screen;
  Quick Settings tiles (Lock PC, Trackpad, PC media); *Send to PC* when you select text in any app;
  Trackpad and Lock PC buttons on Drift's notification; a *Drift* home-screen widget; and your PC in the
  top row of the Share sheet.
- **Quick access on the PC:** right-click the tray icon for Find my phone and Send files to phone;
  **Ctrl+Alt+F** rings your phone (again to stop), **Ctrl+Alt+D** opens Drift; and a login code in a phone
  notification gets a **Copy** button on the PC.
- **Lighter on both.** The phone app is now a 4.5 MB download (was 34 MB), and the PC window frees its memory
  a minute after you close it to the tray. Runs well on older phones and PCs.

Updating? Install the new files over the old ones. Your pairing and settings stay.

## What's new in 2.1

**Make it yours.** Settings → **Look** on either device, and the other follows within a second.

- **Light, Dark or Match system.** Dark mode softens the pastel folders so nothing glares at night.
- **Accent colour:** Ink, Ocean, Forest, Grape, Coral or Rose, or your wallpaper's colours on Android 12+.
  It colours buttons, switches, selections and the folder icons.
- **Home style:** *Folders*, with papers peeking out, or *Tiles*, big colour tiles like app icons.

<p align="center">
  <img src="screenshots/pc-home-dark.png" width="68%" alt="Drift on Windows in Dark mode, Folders">
  &nbsp;
  <img src="screenshots/phone-home-dark.png" width="22%" alt="Drift on Android in Dark mode, Folders">
</p>
<p align="center">
  <img src="screenshots/pc-tiles.png" width="68%" alt="Drift on Windows in Dark mode, Tiles with the Ocean accent">
  &nbsp;
  <img src="screenshots/phone-tiles.png" width="22%" alt="Drift on Android in Dark mode, Tiles with the Ocean accent">
</p>
<p align="center">
  <img src="screenshots/pc-look.png" width="60%" alt="The Look settings: Theme, Home style and Accent colour">
</p>

**2.1.1:** the phone now finds your PC again after it gets a new network address, even on routers that
hide devices from each other.

---

## Download

| | File | Needs |
|---|---|---|
| **Phone** | `Drift-2.2.0.apk` | Android 10 or newer |
| **PC** | `Drift_2.2.0_x64-setup.exe` | Windows 10 (1809+) or Windows 11, 64-bit |

Get both from the **[latest release](../../releases/latest)**. Both are free.

**Install on your PC:** run the setup file. It installs just for you, so no admin password is needed.
Windows may say *"Windows protected your PC"* because Drift is a new app from an independent
maker. Click **More info → Run anyway**.

**Install on your phone:** open the APK on your phone and allow *"Install unknown apps"* for your
browser or file manager when Android asks. (Drift isn't on the Play Store yet.)

**Connect them:** open Drift on the PC and click the QR button. Scan it with Drift on the phone,
then click **Allow** on the PC. That's it: from now on they find each other by themselves.

<details>
<summary>Check the download wasn't tampered with (optional)</summary>

Each release lists SHA-256 checksums in `SHA256SUMS.txt`. In PowerShell on your PC:

```powershell
Get-FileHash .\Drift_2.2.0_x64-setup.exe -Algorithm SHA256
```

The result should match the line in `SHA256SUMS.txt`.
</details>

---

## Features

### Files, clipboard and photos

- **Send files both ways.** Drag onto the PC window or right-click → Send to phone, or Share → Send to PC on the phone. Big files resume after a dropped connection.
- **Copy on one, paste on the other**, in about a second: text, links and images. Password-manager copies are never sent.
- **Your phone's gallery on the PC.** Browse by album, view full size, play videos, or drag photos straight into Figma or Explorer.
- **Screenshots and camera to PC.** New phone screenshots, or photos you take in Drift, land in a PC folder automatically.
- **Browse your PC's files from the phone**, read-only. Off until you turn it on.

<p align="center">
  <img src="screenshots/pc-gallery.png" width="68%" alt="Phone gallery on the PC">
  &nbsp;
  <img src="screenshots/phone-pcfiles.png" width="22%" alt="PC files on the phone">
</p>

### Notifications and calls

- **Phone notifications on the PC**, silent, with quick reply. You choose which apps show up.
- **Music pauses for calls.** Spotify and YouTube on the PC pause when your phone rings and play again after.
- **Focus sync.** When the PC is on Do not disturb or you're presenting, the phone goes quiet too, and the other way round.
- **Find my phone** rings at full volume, even on silent. Phone battery and "download finished" alerts show on the other device.

<p align="center">
  <img src="screenshots/pc-notifications.png" width="68%" alt="Phone notifications on the PC">
</p>

### Control your PC from the phone

- **Media remote:** play/pause, skip, volume, and what's playing, also from the phone's lock screen with cover art.
- **Trackpad and keyboard**, plus voice typing into whatever is open on the PC.
- **Lock, sleep or shut down** the PC (the phone asks first). **Wake it** from sleep on your home network.
- **Open PC apps**, or a one-tap set like "Work mode" (Figma + Chrome + Spotify). Only apps you approve on the PC can be opened.
- **See your PC's screen** live on the phone, with pinch to zoom. And your phone's screen on the PC.

<p align="center">
  <img src="screenshots/phone-pc.png" width="22%" alt="PC remote on the phone">
  &nbsp;
  <img src="screenshots/phone-trackpad.png" width="22%" alt="Trackpad on the phone">
  &nbsp;
  <img src="screenshots/phone-colour.png" width="22%" alt="Camera colour picker">
</p>

### Made for designers

- **Camera colour picker.** Point the phone at anything, tap, and the hex code lands on your PC's clipboard.
- **Colour clipboard.** Copied hex codes show as swatches and build a palette on both devices.
- **Searchable clipboard history** of your last 200 copies, on both devices.

### Works anywhere

- **At home** over Wi-Fi, with Bluetooth as a backup for clipboard, calls and notifications.
- **Finds your PC again** after your router gives it a new address, even on routers that hide devices from each other.
- **Away from home** over mobile data with [Tailscale](https://tailscale.com) on both devices (free for personal use).

---

## Privacy

Drift was built so you never have to trust a server, because there isn't one.

- **Your data only goes between your own two devices.** Nothing passes through the internet or a cloud.
- **Only your paired devices can connect.** Every connection is encrypted, and both sides check each other's certificate.
- **No accounts, no ads, no analytics, no tracking.** The phone app has no Google or third-party reporting libraries.
- **Safe defaults.** Screen control, trackpad and file browsing stay off until you switch them on, on the PC.
- **Private PC folders** (AppData, Drift's own keys) can never be browsed from the phone.
- **Files from the phone carry Windows' safety mark**, so Windows warns before running a received program.
- **Nothing is backed up to the cloud** or copied to a new phone.

<p align="center">
  <img src="screenshots/phone-settings.png" width="22%" alt="Drift settings on the phone">
</p>

**[Read the full safety & privacy report →](PRIVACY.md)**: what was tested, what was found, and what was fixed.

---

## About

Drift is designed and built by **Tanish Kumar**, a designer.

- Instagram: **[@byte.sizedesign](https://www.instagram.com/byte.sizedesign/)**. Say hi, share how you use Drift, or ask for a feature.
- Found a bug? [Open an issue](../../issues/new) with what you did, what you expected and what happened.
  On the PC, *Settings → Copy logs* gives you a log to paste in (it never contains your clipboard or messages).

Drift is free to download and use. The source code is not public. See [LICENSE](LICENSE.md).

© 2026 Tanish Kumar. "Drift" and the Drift logo belong to Tanish Kumar.
