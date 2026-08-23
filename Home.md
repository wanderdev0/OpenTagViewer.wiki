
![opentagviewer_banner](https://github.com/user-attachments/assets/7617b61e-c1a8-495f-b60b-61d983155271)

Welcome to the OpenTagViewer wiki!

This wiki contains a summary of some good-to-know information when it comes to using the OpenTagViewer Android app.


## Prerequisites 🤓

To use the app at this point in time, you're going to need:

<details>
<summary>
Android phone with <a href="https://github.com/parawanderer/OpenTagViewer/releases?q=%22android-app%22&expanded=true">OpenTagViewer app</a> installed
</summary>

<br>

👉 You can find back installation instructions <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Install-App">here</a>
</details>

<details>
<summary>
A (free) <a href="https://account.apple.com/">Apple Account</a> with 2FA enabled either via <code>SMS</code> or <code>Trusted Device</code>
</summary>

<br>
⚠️ Note that other 2FA authentication modes are not currently supported.

You may choose to create a "throwaway" Apple account for this purpose as well. However note that:
<ul>
<li>You need to use this same Apple account while registering the AirTags from an iOS device, making this account the "Owner" (see <a href="https://github.com/parawanderer/OpenTagViewer/issues/6">issue #6</a>)</li>
<li>You can still share the AirTags to (your) other Apple accounts using the "Share this Device" feature in any of the official FindMy apps </li>
<li><b>Reading your tags out of an account must be done as the owner</b> — the account they are registered to. That is the app itself on the iCloud route, or the exporter on the zip route.</li>
<li><b>Locating them afterwards only needs <i>an</i> account.</b> If you imported a zip, the app can be signed in to any valid Apple account — an unrelated free one is fine, and it never needs to be the owner. This is why a zip somebody else exported for you works, and why self-made tags work at all.</li>
</ul>
</details>

<details>
<summary>
One or more <b>AirTags, FindMy Accessories or self-made <a href="https://github.com/seemoo-lab/openhaystack">OpenHaystack</a>-like devices</b> (the former two of which need to <a href="https://support.apple.com/en-us/101602#:~:text=Hold%20your%20AirTag%20near%20your,your%20AirTag%2C%20then%20tap%20Continue.">already be registered with Apple via the iOS <code>FindMy</code> app</a>)
</summary>

<br>
<ul>
<li>☑️ Non-Apple produced tags are supported -- anything that is officially supported by FindMy is supported</li>
<li>☑️ Custom, self-made tags are also supported — <a href="https://github.com/seemoo-lab/openhaystack">OpenHaystack</a> and <a href="https://github.com/dchristl/macless-haystack">Macless Haystack</a>. These were never registered with Apple, so they have no owning account: they go the <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Get-AirTags-into-App">key-file route</a> rather than being read out of iCloud.</li>
<li>Currently registration of AirTags requires somebody to have an <code>iOS</code> device (i.e. iPad or iPhone) to register them with Apple</li>
<li>This iOS device is only needed <b>once</b> during AirTag registration</li>
<li>You need to plan the currently logged in account on the iOS device carefully (you may choose to switch to another account after the initial registration)!</li>
<li>You will need to log in to the <b>same</b> Apple account you used to register them later (<a href="https://github.com/parawanderer/OpenTagViewer/issues/6">issue #6</a>)</li>
<li>You can still share your AirTags with (your) other Apple accounts via the FindMy app -- this works as it would usually with Apple devices</li>
<li>If you want to share your AirTags with other Android/OpenTagViewer users, you send them an "export zip" — which the app itself can now write, so you do not need a computer for that either. See <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Share-Your-Tags">how to share your tags</a>.</li>
</ul>
</details>

<details>
<summary>
A computer to run the exporter on — <b>only if you take the zip route</b>
</summary>

<br>
<ul>
<li><b>Not needed at all if you let the app read your account directly</b> — see the two routes below. This applies to the export route only.</li>
<li><b>Windows, Linux or a Mac.</b> A Mac used to be required, because the exporter read files that only exist on macOS. It reads the same records out of iCloud now, so no Apple hardware is needed at any point.</li>
<li>You will need <b>the screen-lock passcode of one of your Apple devices</b> — its PIN, or a Mac's login password. Not your Apple ID password. (On macOS 14 or older, not even that: the exporter reads that Mac's own files and never signs in.)</li>
<li>This is only needed <b>once*</b>, to export details about the AirTags for import into the Android App — unless you decouple/reset and re-register the AirTags, which is a deliberate action taken from the FindMy app on an iOS or MacOS device.</li>
</ul>
</details>

<br>

##  How to set everything up 🏃

<details>
<summary>
1. Install the <a href="https://github.com/parawanderer/OpenTagViewer/releases?q=%22android-app%22&expanded=true">OpenTagViewer Android app</a> on your phone 📲
</summary>

<br>

👉 You can find back installation instructions <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Install-App">here</a>
</details>

<details>
<summary>
2. Log in to an Apple Account in the app 🍎
</summary>

<br>

You will likely be prompted to enter your 2FA code the first time you log in.

Only <code>SMS</code> and <code>Trusted Device</code> authentication is currently available.

<br>

<b>Which account?</b> If you are going to let the app read your tags out of iCloud (step 3a), this
has to be the account they are registered to. If you are importing a zip (step 3b), it can be any
valid Apple account at all.
</details>

<br>

### 3. Then one of two routes 🔀

**Which one you want depends on what you have** — [the full comparison is
here](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Get-AirTags-into-App).

<details>
<summary>
<b>3a.</b> Let the app read your tags from iCloud 🟢 — <i>no computer needed</i>
</summary>

<br>
For AirTags registered to an Apple account you control. The app signs in, reads them out, and adds
them. New tags you register later appear on their own.

<br><br>
You will need the <b>screen-lock passcode of one of your Apple devices</b> — its PIN or login
password, not your Apple ID password.

<br><br>
👉 <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Connect-Your-iCloud-Account">📖 How to read your tags from iCloud</a>
</details>

<details>
<summary>
<b>3b.</b> Export a <code>.zip</code> on a computer and import it 🔵
</summary>

<br>
For self-made tags, for a zip somebody else exported for you, or if you would rather not sign the
app in to the owning account.

<br><br>
👉 <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-AirTags">📖 Export your AirTags</a>, then
<a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Import-Export-Zip-In-App">📖 import the zip</a>
</details>

<details>
<summary>
4. Profit! 🏆
</summary>

<br>
You will now be able to track your AirTags on your Android phone indefinitely! 🎉🎉
</details>

<br>

> [!TIP]
> **Something not working?** The app can write a log for you —
> [how to export it](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-Logs-From-The-App).

--------------

🆘 In cases of issues or bugs, feel free to open an `Issue` on [this page](https://github.com/parawanderer/OpenTagViewer/issues/new)