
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
<li>The Apple account you choose to use must be the account that you will use on the MacOS machine while exporting the tags (you could log in to the account temporarily).</li>
</ul>
</details>

<details>
<summary>
One or more <b>AirTags</b>, which need to <a href="https://support.apple.com/en-us/101602#:~:text=Hold%20your%20AirTag%20near%20your,your%20AirTag%2C%20then%20tap%20Continue.">already be registered with Apple via the iOS <code>FindMy</code> app</a>
</summary>

<br>
<ul>
<li>Non-Apple produced tags are supported -- anything that is officially supported by FindMy is supported</li>
<li>Currently registration of AirTags requires somebody to have an <code>iOS</code> device (i.e. iPad or iPhone) to register them with Apple</li>
<li>This iOS device is only needed <b>once</b> during AirTag registration.</li>
<li>You need to plan the currently logged in account on the iOS device carefully (you may choose to switch to another account after the initial registration)!</li>
<li>You will need to log in to the <b>same</b> Apple account you used to register them later (<a href="https://github.com/parawanderer/OpenTagViewer/issues/6">issue #6</a>)</li>
<li>You can share your AirTags with (your) other Apple accounts via the FindMy app -- this works as it would usually with Apple devices</li>
<li>If you want to share your AirTags with other Android/OpenTagViewer users, you will need to share your "export zip" with them (see below)</li>
</ul>
</details>

<details>
<summary>
A <b>Mac</b> or <b>MacOS/OSX Virtual Machine</b> of MacOS version <code>Sonoma (14)</code> or <code>LOWER</code> (so: not MacOS <code>Sequoia (15)+</code>!)
</summary>

<br>
<ul>
<li>Check out the project: <a href="https://github.com/sickcodes/Docker-OSX">sickcodes/Docker-OSX</a>, which allows you to set up a <code>MacOS Sonoma (14)</code> VM for free</li>
<li>This Mac is only needed <b>once*</b> to export details about the AirTags for import into the Android App (unless you decouple/reset and re-register the AirTags. Then you will have to complete this process over. This would be an intentional action you take via the FindMy app on an iOS or MacOS device)</li>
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
2. Choose an <a href="https://docs.sidestore.io/docs/advanced/anisette/">Anisette Server</a> (you can <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Change-Anisette-Server">change this later</a>) 🛜
</summary>

<br>

👉 If you want to set up your own custom Anisette server, see <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Your-Own-Anisette-Server">📖this wiki page</a>
</details>

<details>
<summary>
3. Log in to your Apple Account in the app 🍎
</summary>

<br>

You will likely be prompted to enter your 2FA code the first time you connect to the chosen Anisette server.

Only <code>SMS</code> and <code>Trusted Device</code> authentication is currently available.
</details>

<details>
<summary>
4. Generate an export <code>.zip</code> file by using the <a href="https://github.com/parawanderer/OpenTagViewer/releases?q=macos-exporter&expanded=true">MacOS Exporter Tool</a> 🧑‍💻
</summary>

<br>
👉 How to do this is explained in <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-AirTags-From-Mac">📖 this wiki page</a>
</details>

<details>
<summary>
5. Import the <code>.zip</code> file in the OpenTagViewer UI 📁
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