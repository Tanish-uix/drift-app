# Drift: privacy and safety

Drift connects two devices you own. This page explains what it can see, where that goes, and how
it was tested before release.

## The short version

- Drift has **no servers**. Your phone and your PC talk directly to each other, encrypted.
- Drift has **no accounts, analytics, ads or usage reporting**. It doesn't phone home.
- **Only devices you've paired** (by scanning a QR code and clicking Allow on the PC) can connect.
- The most powerful features (controlling the PC, browsing its files) are **off until you turn them on**.

## What Drift can see, and why

| Drift touches | Why | Where it goes |
|---|---|---|
| Files you send | To send them | Only to your other device |
| Your clipboard | Copy on one, paste on the other | Only to your other device. Copies from password managers are skipped |
| Your phone's photos | Gallery on the PC | Only to your PC, when you open Gallery there |
| Phone notifications | To show them on the PC | Only to your PC, and only from apps you choose |
| Call state (ringing / in a call / idle) | To pause PC music during calls | Only to your PC. Drift never sees who's calling |
| Your PC's screen | When you choose "See your PC's screen" | Only to your phone, never recorded. No sound is ever sent |
| What the PC is playing (title, artist, cover) | PC media on the phone's lock screen | Only to your phone, while it's connected. Turn it off in phone Settings |
| Login codes in phone notifications | A "Copy" button on the PC's notification | Only on your PC, inside that notification. Never stored or logged |

Drift does **not** read your contacts, call log, SMS, location, accounts or advertising ID.

## Where things are kept

- **Pairing keys:** on the phone, in Android's hardware-backed keystore. On the PC, in your own
  Windows profile (`%APPDATA%\Drift`), readable only by your account.
- **Clipboard history:** your last 200 text copies, on each device. *Clear history* on both
  Clipboard screens deletes it.
- **Logs:** on each device, for troubleshooting. They record events like "sent a file
  (photo.jpg)", never clipboard text, message contents or passwords. They leave your device only
  if you copy and send them yourself.
- **No cloud backup.** Drift's data is excluded from Android backups and phone-to-phone transfer.

## Network

- Every connection uses TLS with certificates pinned at pairing, checked on both ends.
- The PC app listens on one port (47821) and answers only paired phones. Anyone else on your
  Wi-Fi gets "not paired".
- The PC announces itself on your home network (its name and Drift's port) so your phone can find
  it. That's the only thing others on your Wi-Fi can see.
- If the phone can't find your PC that way (some routers block it), it briefly checks the devices on
  its own Wi-Fi for Drift's port. It opens and closes a connection, sends nothing, and only connects
  to the PC whose security certificate matches your pairing. It never looks beyond your Wi-Fi.
- Away from home, Drift works through Tailscale, a private network between your own devices.
  Drift doesn't add any other servers.

## How it was tested (v2.0)

Before release, both apps were checked on a real phone (Android 16), an Android emulator and a
Windows 11 PC:

- **No hidden connections.** Every web address in both apps was reviewed, and the PC app's live
  network connections were listed: its only connection was to the paired phone.
- **No tracking libraries.** The phone app was checked for Google and third-party reporting code.
  One QR-scanning library that included Google usage reporting was **replaced** with an offline
  one (ZXing), which also made the app 24 MB smaller.
- **Outsiders are refused.** Every PC endpoint was tried without pairing: all refused. Pairing
  codes are random, single-use, expire in 5 minutes and still need your click on the PC.
- **Files can't escape their folder.** Names like `..\..\evil.exe` are cleaned, and saving never
  overwrites an existing file.
- **Private PC folders are protected.** AppData and Drift's own keys can't be browsed from the
  phone, even by typing their path (this was found and **fixed** during testing).
- **Hostile input is ignored.** Links like `javascript:`, `file:` or system settings pages sent to
  the PC are refused; only normal web links open. Garbage and oversized messages never crash it.
- **Safer received files.** Files from the phone get Windows' "came from another device" mark, so
  Windows warns before running a received program.
- **Older phones.** Android's compatibility checker found four crashes that would have hit
  Android 10 and 11. All were **fixed** before release.

### Checked again for v2.1

Themes add one small message between your devices: the chosen look (theme, accent, home style
and when it was picked). Nothing else is shared, and nothing leaves your two devices.

- **Broken or unknown theme messages are ignored**, including made-up colours or values; an
  older Drift ignores the whole message.
- **A wrong clock can't take over.** A device whose clock ran a year ahead could keep undoing
  the other's choice. This was found during testing and **fixed**.
- **Stress tested** on a real phone: 31 changes in a quarter of a second ended in sync, with no
  crash and no extra battery use at rest.

### Checked again for v2.1.1

- **Finding a moved PC stays private.** The phone's Wi-Fi check only runs after your PC can't be
  reached at its known addresses, stays inside your own Wi-Fi, sends no data, and slows down to once
  every 10 minutes while your PC is off. It connects only to the PC whose certificate matches your
  pairing.

### Checked again for v2.2

- **Sharing out uses Android's own share sheet.** Drift hands a temporary copy to the app you pick; it is
  cleared the next time you share, and nothing is shared until you choose an app.
- **Right-click → Send to phone** adds one entry for your Windows account only (no admin), and the
  uninstaller removes it. It can be turned off in Settings.
- **Keyboard shortcuts** (Ctrl+Alt+F, Ctrl+Alt+D) never read other keys you type; if another app already
  uses them, Drift leaves them alone. They can be turned off in Settings.
- **Login codes:** only digits in a notification that talks about a code; prices, card and phone numbers are
  skipped. The code is copied only when you click the button, and the PC's toast stays silent.
- **PC media on the phone** sends only what Windows already shows in its own media controls, and only while
  the phone is connected and has it turned on. No audio is ever sent.
- **Text selected in another app** with *Send to PC* goes to the PC's clipboard (or opens there, if it's a
  link); the phone's own clipboard is left as it was.

## Questions or a security problem?

Message [@byte.sizedesign](https://www.instagram.com/byte.sizedesign/) on Instagram, or open an
issue on this page. For a security problem, please message privately first so it can be fixed
before it's public.
