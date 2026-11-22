# Anisette Overview

Signing in to an Apple Account needs a bit of extra data alongside your email and password, called **Anisette data**. Apple's own apps produce it on the device you're signing in from. This app can do the same, or it can ask a server to do it for you.

There are 2 options, and you can switch between them at any time:

1. [🔒 On this device](https://github.com/parawanderer/OpenTagViewer/wiki/%5BAnisette%5D-Overview#-on-this-device-default) _**(default)**_
2. [🛜 Remote server](https://github.com/parawanderer/OpenTagViewer/wiki/%5BAnisette%5D-Overview#-remote-server)

<details>
<summary><b>ℹ️ A note on what Anisette data actually is</b></summary>

<br>

Apple expects a sign-in to come from a machine it can recognise. Anisette data is a small set of headers that identify that machine -- a one-time password, a machine identifier, and some timestamps.

The code that produces them is Apple's own. For a new sign-in the app uses Apple's **macOS** version of it (CoreADI, from iTunes 12.8.3): it downloads that one library from Apple and runs it in a small Mac emulator on your phone, rather than reimplementing anything. Since October 2026 Apple only hands out the Find My token to sign-ins that come from a Mac or an iPhone, which is why it has to be the Mac version.

Sessions signed in on an older version of the app keep using what they were signed in with (Apple's Android libraries, from the Apple Music app), because a session only works with the machine that created it.

</details>

-------------

## 🔒 On this device _(default)_

Your phone produces the Anisette data itself. Nothing about signing in reaches anyone else, and no outage elsewhere can stop it.

The first time you sign in, the app downloads one library from Apple's servers: macOS CoreADI, read straight out of Apple's iTunes 12.8.3 disk image (about `3.5 MB` -- only that piece, not the whole disk image). After that it needs no network for this at all.

> [!IMPORTANT]
> Apple ties a sign-in session to whatever produced its Anisette data. Switching between "On this device" and a remote server means Apple sees a **new device**, so you will have to sign in again -- 2FA code and all. This is not a bug, it's how Apple binds the session.

New installs use this by default. If you were already logged in from an older version of the app, you'll stay on your server until you choose to switch (the app will offer once).

-------------

## 🛜 Remote server

A public Anisette server produces the data for you, and the app sends it to Apple as part of your sign-in.

This is how the app worked before (up until version `1.0.5`). Worth knowing:

- **A new sign-in through a server can no longer load your tags' locations.** Since October 2026 Apple only gives the Find My token to sign-ins from a Mac or an iPhone, and a server's sign-in gets everything else. You will be signed in, and every location request will fail.
- The server's operator can see that traffic
- If their server is down, you can't sign in
- You are trusting a third party you probably don't know

If you'd rather use a server anyway, that's a reasonable choice -- e.g. if you already [run your own](https://github.com/parawanderer/OpenTagViewer/wiki/%5BAnisette%5D-How-To:-Your-Own-Anisette-Server).

👉 How to pick or change one is explained in [📖 this wiki page](https://github.com/parawanderer/OpenTagViewer/wiki/%5BAnisette%5D-How-To:-Change-Anisette-Server)

-------------

# Supplying the CoreADI file yourself

**You only need this if the app tells you to.** If sign-in works, skip this section.

If your phone can't download the file from Apple (a network that blocks Apple's download server, for example), the sign-in screen and `Settings` ➡️ `Anisette Provider` say:

> This phone couldn't download a file it needs from Apple (macOS CoreADI).

The sign-in screen shows the download link and offers `Copy download link`, `Choose a file` and `Retry`; Settings offers `Choose a file` and `Copy download link`.

| On the sign-in screen | In Settings ➡️ Anisette Provider |
|:-:|:-:|
| <img src="images/anisette-coreadi-1-sign-in.png" width="280"> | <img src="images/anisette-coreadi-2-settings.png" width="280"> |

### Using it

1. Download the iTunes 12.8.3 disk image from Apple, on a computer or in your phone's browser: [`iTunes12.8.3.dmg`](https://secure-appldnld.apple.com/itunes12/041-56365-20210413-79A5AC6D-6B0A-46EC-B399-5A381183E3BE/iTunes12.8.3.dmg) (the link in the app is the same one)
2. Put it on your phone, if you downloaded it elsewhere
3. Tap `Choose a file` and select the `.dmg`. If you already have the extracted CoreADI library, you can pick that instead
4. The app takes out the one library it needs; you can delete the `.dmg` afterwards

`Retry`, on the sign-in screen, tries Apple's download again, for when the problem was temporary.

> [!IMPORTANT]
> It doesn't matter where the file comes from, because the app doesn't trust it. Both the part of the disk image it reads and the library inside it are checked against `SHA-256` hashes recorded inside OpenTagViewer, and **nothing is used unless they match**. A wrong, tampered or half-downloaded file is rejected.

A remote server is **not** a way around this for a new sign-in: see [Remote server](#-remote-server) above.

-------------

# Supplying your own Apple Music APK (older sessions only)

**Only for a session signed in on an older version of the app** (before the emulated Mac), which keeps using Apple's Android libraries. If the app tells you it can't get those, this is what it means. A new sign-in does not use this file at all.

Apple serves exactly one build of the Apple Music APK at a time. When they replace it, the file the app knows how to read is no longer downloadable.

### The version you need

| | |
|------|------|
| App | Apple Music for Android |
| Version | `4.9.6.1447` |
| Published | `15 April 2025` |

### Where to get it

Any of the usual Android APK archive sites will have older Apple Music builds -- [APKMirror](https://www.apkmirror.com/apk/apple/apple-music/apple-music-4-9-6-1-release/) is the most well-known one.

Make sure you download the version listed above, and the plain `.apk` -- not an `.apkm`/`.xapk` "bundle", which is a different format.

> [!IMPORTANT]
> It doesn't matter much where you download it from, because the app doesn't trust the file. Every library it takes out of the APK is checked against a `SHA-256` hash recorded inside OpenTagViewer, and **nothing is used unless all of them match**. A wrong file, a tampered file, or a half-finished download are all rejected the same way -- you'll get a message saying which library didn't match.

### Using the APK

1. Download the `.apk` onto your Android phone
2. In the app, go to `Settings` ➡️ `Anisette Provider`
3. Make sure the mode is set to `On this device`
4. Tap `Choose a file` and select the downloaded `.apk`
5. The status should go back to `Ready`

The app copies out the 3 libraries it needs and then never reads your file again, so you can delete the `.apk` afterwards.

Switching to a [remote server](https://github.com/parawanderer/OpenTagViewer/wiki/%5BAnisette%5D-How-To:-Change-Anisette-Server) instead costs a re-login, and a new sign-in through a server cannot load locations (see above).

-------------

🆘 In cases of issues or bugs, feel free to open an `Issue` on [this page](https://github.com/parawanderer/OpenTagViewer/issues/new)
