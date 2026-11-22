# Importing Export-Zip into App 📱

Any `.zip` file exported by any of the following means:
- Using the [Exporter app](https://github.com/parawanderer/OpenTagViewer/releases?q=exporter&expanded=true) -- Windows, Linux or macOS -- as described [here](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-AirTags)
- Using the [CLI](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Export-AirTags-With-The-CLI)

Can be imported on any android device via the OpenTagViewer UI:

1. Sign in to an Apple account, then open the **⋮** menu in the top right of the map (or on **My Devices**) and tap **Import**
2. Choose **OpenTagViewer exporter tags**
3. Select your `my-exported-files.zip` file
4. If the exporter locked it, enter the code it showed you. The devices are now imported!

| 1. ⋮ ➡️ Import | 2. OpenTagViewer exporter tags | 3. Select your file | 4. Devices are now imported! |
|---------|---------|---------|---------|
| <img src="images/logs-2-export-logs.png" width="220" alt="the map's menu, with Import"/> | <img src="images/import-2-chooser.png" width="220" alt="the import chooser"/> | ![screenshot_import](https://github.com/user-attachments/assets/ee4529ca-5e5f-44a8-a141-4e5505a4dcea) | ![screenshot_postimport](https://github.com/user-attachments/assets/16936dd6-a7bb-4d1b-b959-cdca16e43969) |

On an empty **My Devices** screen, the **Import tags from a file** button goes straight to step 3.

The same chooser also takes an **OpenHaystack key** (a `.keys` file) and **Google Find Hub** trackers ([experimental](https://github.com/parawanderer/OpenTagViewer/wiki/%5BGoogle%5D-How-To:-Find-Hub-Trackers)).
