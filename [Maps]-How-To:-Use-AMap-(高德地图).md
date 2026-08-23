# How To: Use AMap (高德地图)

OpenTagViewer can render maps with [**AMap (高德地图)**](https://lbs.amap.com/) instead of Google Maps. This is
mainly useful in mainland China, where Google Maps is not reachable and where AMap's
coverage is far better.

Unlike Google Maps, **OpenTagViewer does not ship an AMap API key**. You supply your own.

## Why you have to bring your own key

AMap issues Android API keys per developer account, and each key is bound to a specific
**package name** and **app signing fingerprint**. Their terms also expect the holder of a
key to be the operator of the app using it.

That means a single bundled key would not work anyway as it would only authorise builds
signed with the exact certificate it was registered against. And whoever registered it
would be carrying the usage quota and compliance responsibility for every install of the
app worldwide. Registering one also requires a mainland Chinese account with real-name
verification (实名认证), which this project's current maintainer does not have.

So AMap works the same way the Anisette server does: you provide the value, the app stores
it locally, and nothing is shared with anyone.

> [!TIP]
> If you only use Google Maps, you can ignore this page entirely. AMap is off unless you
> choose it.

## What you need

- An [**AMap Open Platform**](https://lbs.amap.com/api) account (`lbs.amap.com`). Signing in with Alipay, Taobao or
  the AMap mobile app works. First-time users are prompted for real-name verification,
  which generally needs a Chinese ID and phone number.
- The **package name** and **SHA1 fingerprint** of the OpenTagViewer build you are running.
  The app shows you both (see below).

## Steps

### 1. Get your package name and SHA1 out of the app

In OpenTagViewer, go to **Settings → Map Provider → AMap**. Because no key is stored yet,
the app takes you straight to the API key dialog.

| Settings → Map Provider | The API key dialog |
|------|------|
| ![map provider setting](images/settings-3-map-provider.png) | ![AMap API key dialog](images/settings-4-amap-key.png) |

That dialog displays something like:

```
Package Name: dev.wander.android.opentagviewer
SHA1: A1:B2:C3:D4:...
```

Tap **Copy package name and SHA1**.

> [!IMPORTANT]  
> These are read from the app that is actually installed on your phone, so they are always
> correct for your build. A debug build you compiled yourself will show a different package
> name and a different SHA1 from an official release — that is expected, and you need the
> values this dialog shows you, not values from anywhere else.

### 2. Create a key on the AMap console

1. Sign in at [lbs.amap.com](https://lbs.amap.com) and open the **Console (控制台)**
2. Go to **Application Management (应用管理) → Create New App (创建新应用)**
3. Click **Add Key (添加Key)**
4. Choose **Android 平台 SDK** as the platform
5. Paste in the **package name (Package)** and **SHA1 (发布版安全码 SHA1)** you copied

AMap generates the key immediately.

### 3. Paste the key back into OpenTagViewer

Paste it into the **AMap API Key** field and confirm. The map provider switches to AMap
once a key is present.

## Notes and troubleshooting

> **Blank or grey map after entering a key.** 

Almost always a mismatch between the package
name and SHA1 registered on the AMap console and the build you are running. Re-copy both
from the dialog and check them against the key's configuration. Remember that reinstalling
a self-built debug APK signed with a different keystore changes the SHA1.

> **Pins in the wrong place.** 

Mainland China mandates the GCJ-02 ("Mars coordinates")
offset, and AMap expects coordinates in that system. OpenTagViewer converts for you, so
[report it as a bug](https://github.com/parawanderer/OpenTagViewer/issues) if pins are consistently off by a few hundred metres.

> **Privacy.** 

The AMap SDK has its own data collection practices, governed by AMap's privacy
policy rather than this app's. It is only initialised if you have supplied a key and
selected AMap as your provider.

## Credits

AMap support was contributed by [@SadGare](https://github.com/SadGare), along with the map
provider abstraction that made it possible to add without rewriting the map screen.
