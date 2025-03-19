# Manually Export AirTags from a Mac (or MacOS VM)

You can manually export AirTag data from a Mac (or MacOS VM) to a `.zip` file to then be able to import it into the `OpenTagViewer` app.

This process is relatively straightforward. 

Making this more automated via a nice UI-interface is pending.

### Prerequisites

A `Mac` or `MacOS VM` with Operating System version **AT MOST** `Sonoma (14)`, where you are logged in as an Apple user who has access to your AirTags and can see them listed in the [Mac FindMy app](https://support.apple.com/en-gb/guide/findmy-mac/fmm53101237/4.0/mac/14.0). 

Check out the project [sickcodes/Docker-OSX](https://github.com/sickcodes/Docker-OSX) allows you to set up a `MacOS Sonoma (14)` VM for free on Windows or Linux.


## Process

Summarized:

1. [Download & Run Script ⬇️](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Manually-Export-AirTags#1-%EF%B8%8F-download--run-script)
2. [Create some new folder 📂](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Manually-Export-AirTags#2--create-some-new-folder)
3. [Copy Files from extracted data 🖨️](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Manually-Export-AirTags#3-%EF%B8%8F-copy-files-from-extracted-data)
4. [Verify Folder Structure 👨‍💻](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Manually-Export-AirTags#4--verify-folder-structure)
5. [Zip the Contents 🤐](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Manually-Export-AirTags#5--zip-the-contents)
6. [Import inside App 📱](https://github.com/parawanderer/OpenTagViewer/wiki/How-To:-Manually-Export-AirTags#6--import-inside-app)


### 1. Download & Run Script ⬇️


Download this script: [airtag-decryptor.swift](https://gist.github.com/airy10/5205dc851fbd0715fcd7a5cdde25e7c8). E.g. using `wget`:
```bash
wget https://gist.githubusercontent.com/airy10/5205dc851fbd0715fcd7a5cdde25e7c8/raw/87ed8dcc14a31f1748cce3214d5793583e007d24/airtag-decryptor.swift
```

And execute the script by running this command in the terminal

```bash
swift airtag-decryptor.swift
```

The script will open a folder once it is complete, and this folder will contain the decrypted cache data. 


The folder structure should contain files in this format
Where `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX` and `YYYYYYYY-YYYY-YYYY-YYYY-YYYYYYYYYYYY` are random UUIDs):

```
<generated output folder>/
├── BeaconNamingRecord/
│   ├── XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX/
│   │   └── YYYYYYYY-YYYY-YYYY-YYYY-YYYYYYYYYYYY.plist
│   └── ...
├── OwnedBeacons/
│   ├── XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX.plist
│   └── ...
└── ...
```

### 2. Create some new folder 📂


Create some new folder anywhere and with any chosen name, e.g. `my-exported-files`


### 3. Copy Files from extracted data 🖨️


From the folder that was created in step 2, copy all of the following files/folders into your `my-exported-files` folder (you can ignore all the other folders like `BeaconEstimatedLocation`, `CKTokens`, `KeyAlignmentRecords`, etc.):

1. Everything in the `BeaconNamingRecord` folder
2. Everything in the `OwnedBeacons` folder

Inside the `my-exported-files` folder, you should now have just the two folders: `BeaconNamingRecord` and `OwnedBeacons`

Add a file: `OPENTAGVIEWER.yml` with this content in the `my-exported-files` folder:

```yaml
version: 1.0.0
via: Manually Created Zip File Following Wiki Guide
sourceUser: <your name goes here>
exportTimestamp: <go to this page: https://currentmillis.com/ and copy the big number starting in 17423...>
```
1. Replace `<your name goes here>` with your name: e.g. `shane@wander.dev`
2. Replace `<go to this page: https://currentmillis.com/ and copy the big number starting in 17423...>` with the Unix Time in Milliseconds. You can get this number from this website: [currentmillis.com](https://currentmillis.com/)

Example content looks like this:

```yaml
version: 1.0.0
via: Manually Created Zip File Following Wiki Guide
sourceUser: shane@wander.dev
exportTimestamp: 1742348341938
```

### 4. Verify Folder Structure 👨‍💻


Verify that the file structure you have in your `my-exported-files` now looks like this

```
my-exported-files/
├── BeaconNamingRecord/
│   ├── <UUID>/
│   │   └── <UUID>.plist
│   ├── <UUID>/
│   │   └── <UUID>.plist
│   └── ...
├── OwnedBeacons/
│   ├── <UUID>.plist
│   ├── <UUID>.plist
│   └── ...
└── OPENTAGVIEWER.yml
```


### 5. Zip the Contents 🤐


While inside of the `my-exported-files` folder, select everything and zip it into a `.zip` file of any name, e.g. `my-exported-files.zip`


### 6. Import inside App 📱


This file can now be imported on any android device via the OpenTagViewer UI:

|Step 1: Login to Apple Account & Open top-right Drop-down|Step 2: Select your `my-exported-files.zip` file|Step 3: Devices are now imported!|
|---------|---------|---------|
|![screenshot_preimport](https://github.com/user-attachments/assets/65bee90c-328c-44ea-bd67-a33ba4afe7c7)|![screenshot_import](https://github.com/user-attachments/assets/ee4529ca-5e5f-44a8-a141-4e5505a4dcea)|![screenshot_postimport](https://github.com/user-attachments/assets/16936dd6-a7bb-4d1b-b959-cdca16e43969)|


