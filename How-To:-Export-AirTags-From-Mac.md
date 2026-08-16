# Exporting AirTag Data from Mac (superseded)

> [!WARNING]
> **A Mac is no longer required, and this page is no longer the place to start.**
>
> From exporter `1.1.0` the same records are read out of **iCloud**, so the wizard runs on Windows
> and Linux as well — and on macOS 15+, which this page could never help with.
>
> 👉 **[How To: Export AirTags](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-AirTags)** — start here
>
> 👉 **[How To: Export AirTags With The CLI](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-AirTags-With-The-CLI)** — the same thing without a window
>
> **The page keeps its name deliberately.** Exporter versions already downloaded open this exact
> URL from their "Need Help?" button, and a GitHub wiki does not redirect a renamed page — so
> renaming it would break help for everyone still running an older copy.
>
> It is kept for the same reason its content is still true: the macOS-local route works, and is
> still what the exporter uses on macOS 14 or older, where it asks for no Apple ID at all. The
> screenshots below are of the older app; that flow is unchanged.

There are 2 general strategies that can be used:

1. [Use the MacOS UI Export Wizard](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-AirTags-From-Mac#macos-export-wizard--recommended) (Recommended)
2. [Export the tags Manually](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-AirTags-From-Mac#extract-airtag-data-and-create-zip-file-manually)

The simplest of which is [using the MacOS Export App](https://github.com/parawanderer/OpenTagViewer/releases?q=macos-exporter&expanded=true) to generate an export zip for you.

Import steps for inside of the Android App can be found back [here](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Import-Export-Zip-In-App)

<details>
<summary><b>ℹ️ A note on why this is needed</b></summary>

What this process achieves is that it uses the Mac's cache files (that are stored on disk) to get access to the private key that is needed to query Apple's FindMy network for location details about the AirTag. Currently this is the best known way to get these private keys, because no public API has been made available by Apple for interacting with the FindMy network in any way (and neither has anybody reverse engineered Apple's API for obtaining these keys).

But if in the future a better means of obtaining the keys becomes available, this will be sure to be incorporated in the app to skip this rather cumbersome step.
</details>

-------------

### Prerequisites

A `Mac` or `MacOS VM` with Operating System version **AT MOST** `Sonoma (14)`, where you are logged in as an Apple user who has access to your AirTags and can see them listed in the [Mac FindMy app](https://support.apple.com/en-gb/guide/findmy-mac/fmm53101237/4.0/mac/14.0).

Check out the project [sickcodes/Docker-OSX](https://github.com/sickcodes/Docker-OSX) which allows you to set up a `MacOS Sonoma (14)` VM for free on Windows or Linux.

**OR** use the manual approach and check out the "[Extract AirTag data and create zip file Manually](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-AirTags-From-Mac#extract-airtag-data-and-create-zip-file-manually)" section if you want to use `MacOS 15+`.


> [!IMPORTANT]
> Note that only the "Owner" Apple Account of an AirTag can export that AirTag. This means you need to (temporarily is fine) log in on your MacOS as the same Apple account that was used to register the AirTags on iOS while exporting the AirTags. (See [issue #6](https://github.com/parawanderer/OpenTagViewer/issues/6))



## MacOS Export Wizard (⭐ Recommended)

This is recommended simply because this process should take less work/time when using this Wizard.

You can install the app from [here](https://github.com/parawanderer/OpenTagViewer/releases?q=macos-exporter&expanded=true)

### Installation + Usage:

<details>
<summary>1. 📁 Download the <a href="https://github.com/parawanderer/OpenTagViewer/releases?q=macos-exporter&expanded=true" target="_blank">latest available zip</a> named <code>OpenTagViewer-ExportWizardMacOS-&lt;version&gt;-&lt;arch&gt;.zip</code></summary>
<br>

You will want to select the correct app for your Architecture:

- Choose `ARM64` for Apple Silicon architectures `M1`/`M2`/`M3`/... (probably what you have if you bought a Sonoma Mac)
- Choose `X64` for Intel architectures `x86_64` (probably what you have if you're using QEMU or an old upgraded Mac)

![image](https://github.com/user-attachments/assets/a5a46534-4a0f-4b95-b16b-eaae38d74ece)

You can also try downloading **both**, and you will see which version is compatible in the UI after unzipping the file on your Mac:

![image](https://github.com/user-attachments/assets/d25c26bd-a5d0-4d95-b080-9a50a7e0ae5c)


</details>

<details>
<summary>2. 📁 Unzip and run the app (double-click the OpenTagViewer icon)</summary>

<br>
After Unzipping, locate the app with the icon:

![image](https://github.com/user-attachments/assets/de9019ab-051e-447f-b6fe-f577e3ff65d6)

</details>

<details>
<summary>3. ⚠️ Whitelist OpenTagViewer app</summary>

<br>
You will get a warning about the app coming from an "unknown developer"

Follow [this official guide](https://support.apple.com/en-gb/guide/mac-help/mh40616/mac) to add an exception for the app.

![image](https://github.com/user-attachments/assets/1bb6dfc8-060f-4e2e-8d91-3d401c0cf1a3)

![424820923-44481118-7130-4dbd-82f7-e196afaada4d](https://github.com/user-attachments/assets/93927530-2580-4e87-9269-b0a3a21c6f08)

This will prompt you to enter your password to confirm adding an exception, and then confirm in a second popup box:

![424821305-0f5f3ea1-fa56-4eba-8216-50bb1477bc1f](https://github.com/user-attachments/assets/9c637494-ebaf-42c3-9239-a81c25ffd596)


</details>

<details>
<summary>4. 🔓 Enter your password when prompted</summary>

<br>
Afterwards, the app will launch and prompt you for your password:


![image](https://github.com/user-attachments/assets/6b228b6a-8319-4971-af8f-6a9d3d145fae)



</details>

<details>
<summary>
5. ✅ Choose Devices to export to Android
</summary>

<br>
The app will show the list of devices that you can export to your Android device.

Select the devices you would like to export by clicking on them in the list, and click `Confirm`.


![image](https://github.com/user-attachments/assets/317ed65f-1e4f-41de-8cb1-55b10a944f90)

![image](https://github.com/user-attachments/assets/87329748-36ee-4bb3-93d2-11c316597382)


</details>

<details>
<summary>
6. 🗂️ Save as zip file
</summary>

<br>
Save the zip file somewhere, such that you can import it on your Android phone afterwards.

You can e.g. upload this file to a Cloud Storage app like Google Drive, so that you can download it from the Cloud Storage app on your Android Phone for importing purposes.

![image](https://github.com/user-attachments/assets/00902c75-94d8-4fbe-81f6-1027aac61637)

</details



Done! <br>


To import it in the app, see <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Import-Export-Zip-In-App">📖 this wiki page</a>.
If you'd like to share your devices with other people using this OpenTagViewer app, you can share this same `.zip` with them.

> [!IMPORTANT]
> If you'd like to share your AirTags with other people using the `OpenTagViewer` app, then you can share the same `.zip` file with them -- they will be able to see all the same devices you chose to export via the app.
>
> Ensure you only share your export `.zip` with trusted people, as the export contains everything needed to permanently track your AirTags, unless you reset them.


## Extract AirTag data and create zip file Manually

The alternative to using the MacOS App is to compile a Zip file manually. This is the only option if you are on `MacOS 15+`.

A multitude of decoder scripts are available to decode the necessary data.

Some examples:

- Repo [`pajowu/beaconstorekey-extractor`](https://github.com/pajowu/beaconstorekey-extractor) for `MacOS 15+`
- [`airtag_decryptor.py`](https://github.com/parawanderer/OpenTagViewer/tree/main/python#airtag_decryptorpy) -- the same script used by the MacOS Export Wizard (`MacOS <= 14`).
- [`airtag-decryptor.swift`](https://gist.github.com/airy10/5205dc851fbd0715fcd7a5cdde25e7c8) by [airy10](https://gist.github.com/airy10) on which the above script is based (`MacOS <= 14`)
- [`airtag-decryptor.swift`](https://gist.github.com/YeapGuy/f473de53c2a4e8978bc63217359ca1e4) by [Matus](https://gist.github.com/YeapGuy) (`MacOS <= 14`)

After decrypting the files, you have to compose your own `.zip` file. The steps for doing that are described in <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Manually-Export-AirTags">📖 this wiki page</a>

To import it in the app, see <a href="https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Import-Export-Zip-In-App">📖 this wiki page</a>
