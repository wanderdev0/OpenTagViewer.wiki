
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
<li>The Apple account you choose to use must be the account that owns the tags — it is the one you sign the exporter in with (or the one your Mac is signed into, on macOS 14 or older).</li>
</ul>
</details>

<details>
<summary>
One or more <b>AirTags</b>, which need to <a href="https://support.apple.com/en-us/101602#:~:text=Hold%20your%20AirTag%20near%20your,your%20AirTag%2C%20then%20tap%20Continue.">already be registered with Apple via the iOS <code>FindMy</code> app</a>
</summary>

<br>
<ul>
<li>☑️ Non-Apple produced tags are supported -- anything that is officially supported by FindMy is supported</li>
<li>Currently registration of AirTags requires somebody to have an <code>iOS</code> device (i.e. iPad or iPhone) to register them with Apple</li>
<li>This iOS device is only needed <b>once</b> during AirTag registration</li>
<li>You need to plan the currently logged in account on the iOS device carefully (you may choose to switch to another account after the initial registration)!</li>
<li>You will need to log in to the <b>same</b> Apple account you used to register them later (<a href="https://github.com/parawanderer/OpenTagViewer/issues/6">issue #6</a>)</li>
<li>You can still share your AirTags with (your) other Apple accounts via the FindMy app -- this works as it would usually with Apple devices</li>
<li>If you want to share your AirTags with other Android/OpenTagViewer users, you will need to share your "export zip" with them (see below)</li>
</ul>
</details>

<details>
<summary>
A computer to run the exporter on — <b>any</b> computer, since exporter <code>1.1.0</code>
</summary>

<br>
<ul>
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
2. Log in to your Apple Account in the app 🍎
</summary>

<br>

You will likely be prompted to enter your 2FA code the first time you log in.

Only <code>SMS</code> and <code>Trusted Device</code> authentication is currently available.
</details>

<details>
<summary>
3. Generate an export <code>.zip</code> file by using the <a href="https://github.com/parawanderer/OpenTagViewer/releases?q=exporter&expanded=true">Exporter Tool</a> 🧑‍💻
</summary>

<br>
👉 How to do this is explained in <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-AirTags">📖 this wiki page</a>
</details>

<details>
<summary>
4. Import the <code>.zip</code> file in the OpenTagViewer UI 📁
</summary>

<br>
👉 The process of importing the <code>.zip</code> is explained in <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Import-Export-Zip-In-App">📖 this wiki page</a>
</details>

<details>
<summary>
6. Profit! 🏆
</summary>

<br>
You will now be able to track your AirTags on your Android phone indefinitely! 🎉🎉
</details>

--------------

🆘 In cases of issues or bugs, feel free to open an `Issue` on [this page](https://github.com/parawanderer/OpenTagViewer/issues/new)