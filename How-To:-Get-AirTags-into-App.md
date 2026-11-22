# How to get your AirTags into the App

**There are two ways now. Start from what you have:**

| What you have | Route |
| --- | --- |
| **AirTags or Find My accessories, on an Apple account you control** | either — [connect iCloud](#-the-short-way-connect-your-icloud-account) is the short one |
| **Self-made tags** — [OpenHaystack](https://github.com/seemoo-lab/openhaystack), [Macless Haystack](https://github.com/dchristl/macless-haystack) and similar | [export a zip](#-the-export-way-make-a-zip-on-a-computer). These were never on an Apple account, so there is nothing for the app to read out of one |
| **A zip somebody else exported for you** | [import it](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Import-Export-Zip-In-App) — the tags are on *their* account, not yours |

> [!NOTE]
> **Two different sign-ins, and mixing them up is the most common confusion here.**
>
> **Reading the tags out of an account happens once, and must be done as the owner** — the account
> the tags are registered to. That is the exporter, on a computer, on the zip route; or the app
> itself, on the iCloud route.
>
> **Locating them afterwards only needs *an* account.** The app asks Apple's network where a tag
> has been seen, and that question just has to come from somebody signed in. On the zip route the
> app can therefore be signed in to **any valid Apple account** — an unrelated free one made for
> the purpose is fine, and it never needs to be the owner.
>
> Which is why self-made tags work at all: they have no owner account, and the app signs in with
> whatever account you give it.

---

## 🟢 The short way: **Fetch my tags from my Apple account**

**For tags registered to an Apple account you control.**

**Needs:** that account, and the screen-lock passcode of one Apple device on it.

The app signs in, reads your tags out of your account, and adds them. That is the whole process.

Three things it gets you beyond skipping the export:

- **new tags appear on their own** — register an AirTag later and it turns up, with no second export
- **renaming is instant** — rename a tag in Apple's Find My and the app follows
- **no computer at any point**

This route cannot work for self-made tags — there is no Apple account holding them to read from.

<img src="images/icloud-0-offer-on-map.png" width="300" alt="icloud 0 offer on map"/>

> [!TIP]
> **The app offers this to you.** After your first sign-in, the last step of **Setup** is
> *Get your tags* ➡️ **Connect tags from iCloud**. If you were signed in before Setup existed, a
> *"Read your tags from iCloud?"* prompt over the map offers it instead. Declining is not final —
> it is under **Settings ➡️ Apple iCloud link** afterwards, and on the **My Devices** screen.

👉 **[Connect your iCloud account](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Connect-Your-iCloud-Account)**

> [!NOTE]
> **You will be asked for a device's screen-lock passcode.** That is not your Apple ID password —
> it is the PIN or login password of an iPhone, iPad or Mac on the account. Apple keeps the keys
> to your tags locked behind it, and nothing can read them without it. It is used once, on your
> phone, and is not stored.

## 🔵 The export way: **Import tags from a file**

**Needs:** any computer — Windows, Linux or a Mac — for a one-time export.

You run the exporter once, it writes a `.zip`, and you move that to your phone and import it.

**The app still signs in to an Apple account** — see the note above; that is how anything gets
located at all. What changes is what it does with it: on this route the app never reads your
account's contents. The reading happened once, on the computer, and what reaches your phone is the
file that came out of it.

Use this if:

- you would rather not sign the app in to your Apple account
- somebody else owns the tags and is sending you an export
- your tags were never on an Apple account — [OpenHaystack](https://github.com/seemoo-lab/openhaystack)
  and similar self-made tags
- the iCloud route did not work on your account

Two steps:

1. **[⬆️ Export your AirTags](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-AirTags)** — from any computer
2. **[⬇️ Import the zip into the App](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Import-Export-Zip-In-App)**

> [!WARNING]
> **The zip holds the keys to your tags.** Anybody who has it can locate them, for as long as those
> tags exist. Exports are password-protected by default for exactly that reason. Keep the passcode
> with the file, send it by a different route than the zip itself, and never attach either to a bug
> report.

---

## Which one should I use?

| | Connect iCloud | Export a zip |
| --- | --- | --- |
| A computer is needed | ❌ no | ✅ once |
| The app signs in to an Apple account | ✅ yes | ✅ yes — always, on both routes |
| …and it must be the account that **owns** the tags | ✅ yes | ❌ **no — any valid account, even an unrelated free one** |
| Something signs in as the owner, once | ✅ the app | ✅ the exporter, on the computer |
| The app reads your iCloud account's contents | ✅ yes | ❌ no, only the file |
| A device's screen-lock passcode | ✅ yes | ✅ on the iCloud export route; ❌ on a Mac's own files |
| Works for self-made tags | ❌ no | ✅ yes |
| Works for tags somebody else exported for you | ❌ no | ✅ yes |

**Both routes add an entry to your Apple account's device list**, and they are not the same kind
of thing:

- **`0PENTAGV…`, the app — do not remove this one.** It *is* the app's session. Removing it
  signs the app out and you start again.
- **`0PENTAGX…`, the exporter — remove it whenever you like.** It signed in once to write your
  zip and has no further part in anything.

The last four characters differ per install, so match on the first eight.

Apple shows both beside "If you do not recognise this device", which is why they look alike. The
app explains this on screen when you connect; the full version, including what to do about several
of them, is here:
[What this registers on your Apple account](https://github.com/parawanderer/OpenTagViewer/wiki/What-This-App-Registers-On-Your-Apple-Account).

<img src="images/import-1-my-devices-empty.png" width="300" alt="import 1 my devices empty"/>

**In the app, both routes are the two buttons on the empty My Devices screen:** *Fetch my tags
from my Apple account*, and *Import tags from a file*. Once you have tags, they are under
**Settings ➡️ Apple iCloud link** and the **⋮** menu ➡️ **Import**.

---

## I own the tags and want to give them to somebody else

**You do not need a computer for this either, and you are on the wrong page.**

If you have an Android phone and the AirTags are on your Apple account, the app can do the whole
thing: connect your iCloud account, then export the tags you want to share as a `.zip` from the
**My Devices** list and send that file to whoever is going to view them. They import it and never
touch your Apple account.

👉 **[Share your tags with somebody else](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Share-Your-Tags)**

> [!WARNING]
> **Sharing the zip gives away the ability to locate those tags, permanently.** It is not a view
> that can be revoked — whoever holds the file can find those tags for as long as they exist, and
> the only way to undo it is to unregister the tag from your Apple account and register it again.
> Send it to people you would hand a key to.

## Can I use both?

Yes, and they mix. A zip import for a self-made tag alongside tags read from your account is fine,
and neither replaces what you already have. Both can be run more than once.
