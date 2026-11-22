# How to Install the OpenTagViewer App

The steps involved in this process are as follows:

1. ⬇️ [Download & Install](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Install-App#1-%EF%B8%8F-download--install)
2. 👤 [Login to Apple Account](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Install-App#2--login-to-apple-account)
3. 🏷️ [Add your AirTags](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Install-App#3-%EF%B8%8F-add-your-airtags)

## 1. ⬇️ Download & Install

| 1a. Navigate to the [Releases page](https://github.com/parawanderer/OpenTagViewer/releases?q=%22android-app%22&expanded=true) on your Android Phone, and download the `.apk` file for latest version of the App: `OpenTagViewer-<version>.apk` | 1b. Navigate to your `Downloads` folder and click on the downloaded `OpenTagViewer-<version>.apk` listing | 1c. Choose the "`Install`" option |
|-----|-----|-----|
|![1_step](https://github.com/user-attachments/assets/44950745-7703-4326-94d4-ef605dce8a1f)|![2_step](https://github.com/user-attachments/assets/af37ccd1-e568-4344-9e70-b4b5241adaf1)|![3_step](https://github.com/user-attachments/assets/5a96b463-da42-4873-930d-551f07948a70)|

<br>

## 2. 👤 Login to Apple Account

After installing the app, open it up for the first time.

| 2a. Choose your `Language` and `Map Provider` — both can be changed later in Settings | 2b. Log in with your Apple Account, then choose how Apple should send your code <br> (only `SMS` and `Trusted Device` are supported) | 2c. Enter the 6-digit code |
|-----|-----|-----|
|![choose language and map provider](images/first-run-language-and-map.png)|![sign in to your Apple account](images/login-1-welcome.png)|![enter the verification code](images/login-3-2fa-code.png)|

> [!NOTE]
> **There is no Anisette server to choose any more.** Older versions asked for one here, and it
> was the step people most often got stuck on. The app now produces that data on your phone, by
> downloading one file from Apple the first time. If your phone can't download it, the app says so
> and lets you supply the file yourself — see [Anisette Overview]([Anisette]-Overview). A server is
> no longer a way around that: a new sign-in through one can't load your tags' locations.

| 2d. A short **Setup** after your first sign-in | |
|-----|-----|
| <img src="images/setup-1-nearby.png" width="260" alt="Setup: tags near you"/> | Allow **Bluetooth and location**, so the app can show when a tag is close by and ring it, and show where you are on the map. Then choose whether to **check GitHub once a day for new versions** (off unless you say yes), and finally **connect your tags from iCloud**, or do that later. Every step can be skipped, and all of it can be changed later in Settings. It is only shown once. |

**Which Apple account?** Any valid one, unless you are going to let the app read your tags out of
iCloud — in which case it has to be the account the tags are registered to. See
[the two routes](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Get-AirTags-into-App).

<br>

## 3. 🏷️ Add your AirTags

**Two ways now**, and which you want depends on what you have:

- **Let the app read them from your Apple account** — no computer at all.
  [How to do that](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Connect-Your-iCloud-Account)
- **Export a `.zip` on a computer and import it** — for self-made tags, for an export somebody
  sent you, or if you would rather not sign the app in to the owning account.
  [Export](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-AirTags), then
  [import](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Import-Export-Zip-In-App)

👉 [Which one should I use?](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Get-AirTags-into-App)

<br>

## Updating

New versions are published on the [Releases page](https://github.com/parawanderer/OpenTagViewer/releases?q=%22android-app%22&expanded=true). Download the new `.apk` and install it over the old one — **don't uninstall first**, which deletes your tags and their history.

If you turned on update checks (in Setup, or **Settings ➡️ App ➡️ App updates**), the app checks GitHub once a day and shows *"Version X is out"* on the map when there is a newer one; **Update** opens its release page. The app never downloads or installs anything itself.
