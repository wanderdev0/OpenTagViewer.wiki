Welcome to the OpenTagViewer wiki! 

This wiki contains a summary of some good-to-know information when it comes to using the OpenTagViewer Android app.


## Prerequisites 🤓

To use the app at this point in time, you're going to need:

- Android phone with [OpenTagViewer app installed](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Install-App)
- A (free) [Apple Account](https://account.apple.com/) with 2FA enabled either via `SMS` or `Trusted Device`
- One or more **AirTags**, which need to [already be registered with Apple via the iOS `FindMy` app](https://support.apple.com/en-us/101602#:~:text=Hold%20your%20AirTag%20near%20your,your%20AirTag%2C%20then%20tap%20Continue.)
  - Currently this requires somebody to have an `iOS` device (i.e. iPad or iPhone) to register them. 
  - This iOS device is only needed **once** during AirTag registration.
  - The owner of some iOS device can also simply share "their" AirTags with your (new) Apple Account after registering them.
- A **Mac** or **MacOS Virtual Machine** of MacOS/OSX version `Sonoma (14)` or **LOWER** (so: not MacOS `Sequoia (15)`!). 
  - Check out the project [sickcodes/Docker-OSX](https://github.com/sickcodes/Docker-OSX) which allows you to set up a `MacOS Sonoma (14)` VM for free
  - This Mac is only needed **once** to export details about the AirTags for import into the Android App


##  How to set everything up 🏃

1. Install the [OpenTagViewer Android app](https://github.com/parawanderer/OpenTagViewer/releases?q=%22android-app%22&expanded=true) on your phone
2. Choose an [Anisette Server](https://docs.sidestore.io/docs/advanced/anisette/) (you can [change this later](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Change-Anisette-Server))
   - If you want to set up your own custom Anisette server, see [📖this wiki page](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Your-Own-Anisette-Server)
3. Log in to your [Apple Account](https://account.apple.com/) in the app
   - You will likely be prompted to enter your 2FA code the first time you connect to the chosen Anisette server
   - Only `SMS` and `Trusted Device` authentication is currently possible
4. Generate an export `.zip` file by using the [MacOS Exporter Tool](https://github.com/parawanderer/OpenTagViewer/releases?q=macos-exporter&expanded=true) as explained in [📖 this wiki page](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-AirTags-From-Mac#opentagviewer-macos-export-app--recommended)
5. Import the `.zip` file in the OpenTagViewer UI as explained in [📖 this wiki page](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Import-Export%E2%80%90Zip-In-App)
6. Profit! You will now be able to track your AirTags on your Android phone indefinitely
