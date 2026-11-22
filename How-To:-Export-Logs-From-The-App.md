# How to export logs from the app

**If you have been asked for a log, or you are about to report a problem, this is how to get one.**

The button is hidden by default, because most people never need it. Turning it on takes two taps.

---

## 1. Make the problem happen first

**Before exporting, not after.** The log keeps only the last 500 lines, so anything older has
already scrolled away. If the app crashed, reopen it and do the thing that crashed it again.

## 2. Turn it on, and export it

**Settings** → **Enable debug data** (at the bottom, under **App**), then back on the map open the
**⋮** menu in the top right → **Export Logs**, and choose where to save it.

| Settings → App → Enable debug data | Map ⋮ → Export Logs |
|------|------|
| ![enable debug data](images/logs-1-enable-debug-data.png) | ![export logs](images/logs-2-export-logs.png) |

## 3. Read it before you send it

**Nothing is removed from this file.** It is a raw Android log, and it can contain your Apple ID,
your device names, tag names, serial numbers, and anything a notification happened to say while it
was recording.

Open it, skim it, and take out anything you would not put on a public page. Nothing anybody needs
in order to help you requires those.

> [!WARNING]
> **Never paste your Apple ID password, a verification code, or a device passcode.** No answer to
> any problem requires them, and none of them belong in a log in the first place.

## 4. Attach it to a report

👉 **[Report a problem with the app](https://github.com/parawanderer/OpenTagViewer/issues/new?template=app-bug.yml)**

The form asks for a few other things — your app version, your phone, and what you were doing. All
of it helps, and the log helps most.

---

## What else the toggle does

**Enable debug data** is not only about logs. With it on, the app also shows the underlying values
on a tag's own screen and in its location history — beacon and naming-record identifiers, the raw
model and product ids, pairing dates, battery readings.

Useful when a tag is behaving oddly and you are trying to describe *which* tag and *what* it
claims to be. Harmless to leave on, and easy to forget about — turning it back off afterwards is
only a matter of taste.

## Where the log actually comes from

It is the Android system log (`logcat`), filtered to this app and trimmed to its last 500 lines. It
is not written continuously to a file, which is why exporting it *after* restarting the app usually
produces nothing useful — the interesting part is gone.

## The desktop exporter is different

If your problem is with the **exporter** on a computer rather than the app, its log comes from a
different place, and the window's **Save logs…** button takes the obvious identifiers out for you
before writing the file.

👉 [Report a problem with the exporter](https://github.com/parawanderer/OpenTagViewer/issues/new?template=exporter-bug.yml)
