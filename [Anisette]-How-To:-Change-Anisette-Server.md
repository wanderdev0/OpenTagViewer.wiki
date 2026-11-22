# Choosing Anisette Server

> [!WARNING]
> **You probably don't want a server.** The app makes this data on your phone by default (**On this device**), and that is the only way a new sign-in can load your tags' locations. The usual public servers, SideStore's included, run Apple's Android code, and since October 2026 Apple gives the Find My token only to sign-ins from a Mac or an iPhone: you can sign in through them, but locations will not load. A server would have to produce macOS Anisette data, and we don't know of one that does yet. See [Host Your Own Anisette Server](https://github.com/parawanderer/OpenTagViewer/wiki/%5BAnisette%5D-How-To:-Your-Own-Anisette-Server).

You don't need to choose a server: the app only shows the server field on the sign-in screen when it can't produce the data on your phone. To use one anyway, open `Settings` ➡️ `Anisette Provider` and set the mode to `Remote server`. You will have to sign in again.

The screenshots below are from an older version of the app.

The server suggested in this field is [SideStore's server](https://sidestore.io/).


You can select a different "suggested" server from the drop-down (the list here is based on [this repo](https://github.com/SideStore/anisette-servers) managed by SideStore), or provide your own URL in the box

The server input box will require you to press the "completed"/✅ key on the keyboard when entering a custom URL. It will then try to send a HTTP request to the URL trying to see if the server is available.

| Default Values | Choose Your Own Server And Click Confirm | Server Can't Be Reached (choose a different server in this case) |
|------|------|------|
|![screenshot_login_server_default](https://github.com/user-attachments/assets/f1a22adb-abcb-4086-8984-fb30640cc69a)|![screenshot_login_server_default1](https://github.com/user-attachments/assets/041e29c0-11e5-48f1-8cd6-ffe97ee22d8d)|![screenshot_login_server_default2](https://github.com/user-attachments/assets/de33bd47-c7a8-42ee-9cb6-d2e63adaf4cb)|

 



### Changing Anisette Server after Login


After already having logged in, you can change your Anisette Server via the Settings page:


| Step 1  | Step 2 | Step 3 |
| ------------- | ------------- | ------------- |
| ![screenshot_change_anisette_url_1](https://github.com/user-attachments/assets/5c74f826-e2fd-4253-93a1-c370e0e48401) | ![screenshot_change_anisette_url_2](https://github.com/user-attachments/assets/fdabc1bc-f79b-4ae9-8011-5d0053a07471) | ![screenshot_change_anisette_url_3](https://github.com/user-attachments/assets/7c628920-431a-4f0e-aaee-be3cff047353) |

