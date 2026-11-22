# How to read your tags from iCloud

**No computer, no zip file.** The app signs in to the Apple account your tags are registered to,
reads them out of it, and adds them.

This is the shorter of the [two ways to get tags into the app](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Get-AirTags-into-App).
It only works for tags on an Apple account you control — self-made tags were never on one, so they
go the [file route](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Import-Export-Zip-In-App).

## What you need

- **The Apple account the tags are registered to**, with 2FA by SMS or trusted device
- **The screen-lock passcode of one Apple device on that account** — its PIN or login password.
  **Not your Apple ID password.**

> [!NOTE]
> **Why a device passcode?** Apple keeps the keys to your tags in your keychain, locked behind the
> passcode of one of your devices. Nothing can read them without it — not this app, not Apple's own
> support. It is used once, on your phone, and is not stored.

## Where to start it

Any of these, all the same flow:

- the **Setup** shown after your first sign-in — its last step, *Get your tags* ➡️ **Connect tags from iCloud**
- **Settings ➡️ Apple iCloud link ➡️ Connect tags from iCloud**, at any time
- the **My Devices** screen — *Fetch my tags from my Apple account*
- the **Read your tags from iCloud?** prompt over the map, if the app offers it (older installs)

| Setup's last step | Settings ➡️ Apple iCloud link |
|------|------|
| <img src="images/setup-3-tags.png" width="260" alt="Setup: get your tags"/> | <img src="images/icloud-link-unlinked.png" width="260" alt="Apple iCloud link, not linked"/> |

## Step 1 — Unlock your Apple keychain

The app lists the devices on your account it can unlock through, with when each was added. Pick one
whose passcode you actually know, and enter that device's screen-lock passcode — **not your Apple
ID password**.

| 1a. Pick a device | 1b. Enter its passcode | 1c. If it is not accepted |
|------|------|------|
| ![pick a device](images/icloud-1-which-device.png) | ![enter the passcode](images/icloud-2-enter-passcode.png) | ![passcode rejected](images/icloud-3-wrong-passcode.png) |

**If it says the passcode was not accepted**, try the same one again first — the check genuinely
does fail and then work. After that, make sure you are not entering your Apple ID password, and
going back to choose a different device is fine. You get three attempts.

## Steps 2 and 3 — Your tags, and the bit worth reading

Everything on the account that can be located shows up. Then the app tells you what signing in has
just added to your Apple account.

| 2. What is on your account | 3. This app is now a device on it |
|------|------|
| ![tags found](images/icloud-4-tags-found.png) | ![device registered](images/icloud-5-device-registered.png) |

**That second screen is the one worth stopping on.** Signing in adds the app to your Apple account's
device list, as a `MacBookPro` with a serial beginning `0PENTAGV`. The screen shows you the exact
one this install registered — each install picks its own last four characters. Apple shows the entry
beside "If you do not recognise this device", so it looks like something to tidy up — **removing it
signs the app out**, and you would set this up again from the beginning.

More on that, including what to do if you find several:
[What this registers on your Apple account](https://github.com/parawanderer/OpenTagViewer/wiki/What-This-App-Registers-On-Your-Apple-Account).

---

## If it does not work

| "No tags found" | "Could not tell whether this can be unlocked" |
|------|------|
| ![no tags](images/icloud-6-no-tags.png) | ![service unsure](images/icloud-7-service-unsure.png) |

**No tags found** — the account was read and had nothing locatable on it. Usually the tags are
registered to a **different** Apple account than the one you signed in with: the one you first
paired them from. Tags that were *shared* with you by somebody else do not count, since only the
owning account can read them out.

**Could not tell** — Apple did not give a usable answer. Generally a service having a bad day
rather than anything about your account, and worth trying again later.

### "Apple refused the request" or a `503` error

**Update the app.** Between late August and mid-September 2026 Apple started refusing sign-ins
from this app — and from every other app of its kind, including AltStore, SideStore and Macless
Haystack — because of how they identified themselves. It had nothing to do with your Apple ID,
your password, your network or your device, and no setting fixed it.

It is fixed. If you are on an older build, sign-in will keep failing until you update. If you are
on the current version and still see a `503`, that is worth reporting.

### Something else

The log will say more than the screen does.

👉 **[How to export logs from the app](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-Logs-From-The-App)**, then
[report a problem](https://github.com/parawanderer/OpenTagViewer/issues/new?template=app-bug.yml)
with that file attached.

---

## Afterwards

New tags you register later appear on their own, and renaming a tag in Apple's Find My is
reflected here. There is nothing to re-export and nothing to keep in step by hand.

**Settings ➡️ Apple iCloud link** then says *Linked to your Apple account*. From there:

- **Check for new tags** reads the account again straight away, with no passcode.
- **Unlink my Apple account** makes the app forget its keys for your account, which stops it
  reading the account. It does **not** remove the app's entry from your Apple device list; remove
  that in Find My or your Apple ID settings if you want it gone. Linking again needs a device
  passcode again. Your tags stay in the app either way.

<img src="images/icloud-link-linked.png" width="260" alt="Apple iCloud link, linked"/>

If you would rather not stay signed in to the owning account, you can
[export your tags to a file](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Share-Your-Tags)
and import that instead — after which the app can be signed in to any Apple account at all.
