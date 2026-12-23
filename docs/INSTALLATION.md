# ScreenRide setup — start here on a new phone

[Home](../README.md) · [AI setup prompt](AI_SETUP.md) · [Troubleshooting](#troubleshooting) · [Disclaimer](../DISCLAIMER.md)

You must set up **each phone separately**. Copying ScreenRide's APK from another phone or computer does not install KingInstaller, start Shizuku, authorize debugging, or transfer Android's screen-sharing permission.

**Use ScreenRide only while safely parked. This version does not automatically stop mirroring when the vehicle moves.**

## What you need

| Item | Where to get it / why you need it |
| --- | --- |
| Android Auto-compatible phone and car | First confirm ordinary Android Auto works. Google's current requirement is Android 11 or newer; Android Auto is integrated into supported phones. Search your phone's Settings for **Android Auto**. [Google's requirements](https://support.google.com/androidauto/answer/6348019?hl=en) |
| ScreenRide APK | [Download ScreenRide 1.1.1](https://github.com/Archrayx/ScreenRide-releases/releases/download/v1.1.1/ScreenRide-1.1.1.apk), the first public preview. [Release notes and SHA-256 checksums](https://github.com/Archrayx/ScreenRide-releases/releases/tag/v1.1.1). Requires a **64-bit Android system** (ARM64 or x86_64); 32-bit-only devices are unsupported. GitHub's **Code → Download ZIP** is documentation, not an installable app. |
| KingInstaller | [Official releases](https://github.com/fcaronte/KingInstaller/releases/latest). Helps install ScreenRide so Android Auto can discover it. |
| Shizuku, if needed | [Google Play](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api) or [official download choices](https://shizuku.rikka.app/download/). Used by KingInstaller's alternative installation method. |
| Wi-Fi for Shizuku's phone-only setup | Connect the phone to a trusted Wi-Fi network while pairing and starting Shizuku. Wireless debugging is separate from wireless Android Auto. |

Use the **main/personal profile** you normally use with the car for all three apps. A work profile, system clone, or secondary user can have separate apps and permissions. Root, Android Studio, and the Desktop Head Unit computer program are not needed for this guide.

### Moving from a private test build

Public 1.1.1 uses a dedicated ScreenRide release signing key. Earlier privately shared 1.1 APKs used an Android debug key, so Android cannot install this public APK over them. **New users can skip this section.**

If you have one of those test builds, stop mirroring and note your wallpaper choice first. You can keep your current working build, or explicitly choose to uninstall it and install the public APK through KingInstaller. Uninstalling removes ScreenRide's saved preferences and local diagnostics; you will need to select your wallpaper and approve sharing again. An AI assistant should explain this and wait for your choice before uninstalling anything. Future public updates will retain the release key for normal updates.

### Check the download, if using a computer

Download `SHA256SUMS.txt` from the **same release** as the APK. In the folder containing the APK, Windows PowerShell users can run `Get-FileHash .\ScreenRide-1.1.1.apk -Algorithm SHA256`; macOS users can run `shasum -a 256 ScreenRide-1.1.1.apk`; Linux users can run `sha256sum ScreenRide-1.1.1.apk`. The result must match that APK's line in the checksum file. If it differs, do not install that file. A checksum checks downloaded bytes; it is not a compatibility guarantee or a Google endorsement. No computer is required for the phone-only setup below.

## 1. Download and install KingInstaller

1. On the **phone**, open [KingInstaller's latest release](https://github.com/fcaronte/KingInstaller/releases/latest).
2. Expand **Assets**, if collapsed. Download the file ending in **`.apk`**, not **Source code (zip)** or **Source code (tar.gz)**. The filename can include a version number.
3. Open the downloaded APK from the browser's download notification or **Files → Downloads**.
4. If Android says this source cannot install apps, open the prompt's **Settings**, enable **Allow from this source** for the browser or file manager you just used, and go back. This permission is specific to that app.
5. Tap **Install**, handle any device-authentication prompt yourself, and open **KingInstaller**.

**Check:** KingInstaller opens on the phone. Download ScreenRide's APK to the same phone's **Downloads** folder, but select it inside KingInstaller in the next step rather than installing it directly from Files.

Review Android's security warnings. This guide does not require disabling Play Protect or skipping a scan. If Android identifies an app as harmful or blocks installation, investigate the warning and download source before continuing. [About Play Protect](https://support.google.com/android/answer/2812853?hl=en)

## 2. Try KingInstaller's regular installation

KingInstaller's current developer guidance recommends trying its regular **Classic** method first. This requires no Shizuku or debugging setup.

1. In KingInstaller, tap the APK/file selection control and choose **ScreenRide's `.apk`** from Downloads. Do not accidentally select the KingInstaller APK.
2. Leave **Shizuku Trick**, **Root Trick**, and other special installation switches off. Tap **Install**.
3. If Android requests permission for **KingInstaller** to install unknown apps, grant **Allow from this source** to KingInstaller and return. This is separate from the browser/file-manager permission in step 1.
4. Complete the Android installation prompt and open ScreenRide once.
5. Search phone Settings for **Android Auto**, open **Customize launcher**, and look for **ScreenRide Auto**. Enable its checkbox if present.

**If ScreenRide is listed:** skip to [step 6](#6-connect-the-car-and-start-mirroring). You do not need Shizuku for this successful installation.

**If it is missing:** continue below. The Shizuku method was verified on our OnePlus test phone. KingInstaller currently recommends Classic for Samsung on Android 16/17 because its Shizuku route can fail there. Other manufacturers also differ; see the [current compatibility notes](https://github.com/fcaronte/KingInstaller). Neither method guarantees compatibility on every phone.

## 3. Install Shizuku and unlock Developer options

1. Install **Shizuku** from [Google Play](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api) or its [official downloads](https://shizuku.rikka.app/download/). If using its APK, install it normally using the permission flow in step 1.
2. Open Shizuku. Allow its notifications if requested; the pairing-code entry uses a notification.
3. Open phone **Settings → About phone** and find **Build number**. On Samsung it is usually under **Software information**; some OnePlus phones put it under **Version**. Menu labels vary.
4. Tap **Build number seven times**. Enter your phone PIN/password if Android asks. Look for the developer-enabled message.
5. Return to Settings and search for **Developer options**. Open it, keep its main switch on, and enable **USB debugging** as directed by Shizuku's setup. Accept the prompt only on your own device.

**Check:** Developer options is available. Phone Developer options is different from Android Auto's developer menu. You do not need to choose a debug app or turn on **Wait for debugger**. [Android's Developer options guide](https://developer.android.com/studio/debug/dev-options)

## 4. Pair and start Shizuku — Android 11 or newer

1. Connect to trusted Wi-Fi. In Developer options, enable **Wireless debugging** and review its network prompt.
2. Open Shizuku and tap **Pairing** in its wireless-debugging section.
3. Return to **Wireless debugging** settings and tap **Pair device with pairing code**. Keep that dialog open.
4. Pull down notifications, find Shizuku's pairing notification, enter the displayed code, and submit. The code is temporary; do not post it or send it to anyone.
5. After pairing succeeds, return to Shizuku and tap **Start** in the wireless-debugging section.

**Check:** Shizuku must say **Running**. **Paired** alone is not enough. If the code expires, open a new pairing dialog and use the new code. If the notification is missing, enable Shizuku notifications and restart pairing.

The standard Shizuku service usually needs restarting after a phone reboot. Consult its [official setup and device troubleshooting guide](https://shizuku.rikka.app/guide/setup/) if pairing or startup fails.

### Alternative: start Shizuku from a computer

Use this if the phone-only method is unavailable. Older phones may support this startup method even if they no longer meet current Android Auto requirements.

1. Complete step 3. On a trusted computer, download and extract Google's [SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools). Android Studio is not required.
2. Connect the unlocked phone with a data-capable USB cable. Open a terminal in the extracted **platform-tools** folder.
3. Run `./adb devices` (Windows PowerShell: `.\adb.exe devices`). Approve the phone's **Allow USB debugging?** prompt only for your own computer. Run the command again; the phone must say **device**, not **unauthorized**. If no phone appears, check the cable and the manufacturer's USB driver.
4. In Shizuku, open **Start by connecting to a computer**. Copy the startup command **displayed by your installed Shizuku version** and run it in that terminal. In PowerShell, change its leading `adb` to `.\adb.exe` when needed. Do not run an `adb install` command for ScreenRide.
5. Confirm Shizuku says **Running**, then continue to step 5 on the phone.

[Android's USB debugging instructions](https://developer.android.com/tools/adb#Enabling)

## 5. Authorize KingInstaller and reinstall ScreenRide

1. Open KingInstaller and **select ScreenRide's APK again**. It can cache a previously selected file.
2. Enable the **Shizuku** installation method / **Shizuku Trick**. Leave Root off.
3. When Shizuku asks, allow **KingInstaller** to use it. If you previously denied access, open Shizuku's **Authorized applications** list and enable KingInstaller.
4. Tap **Install**. If needed, grant Android's **Install unknown apps → Allow from this source** permission to KingInstaller. Complete the system install/update prompt.
5. Open ScreenRide once. Return to **Android Auto → Customize launcher** and check for **ScreenRide Auto** again.

**Check:** the app is installed **and** listed in Customize launcher. Merely seeing the phone icon does not confirm Android Auto visibility. ScreenRide itself does not request Shizuku access; KingInstaller uses it for installation.

## 6. Connect the car and start mirroring

1. With the vehicle safely parked, connect the phone to Android Auto using its normal USB or wireless connection. Complete ordinary Android Auto first-time setup if this is a new phone.
2. On the phone, open ScreenRide and tap **Start mirroring**.
3. In Android's sharing prompt, select **Entire screen** if offered, then **Cast** or **Start now**. This permission must be granted on **this phone**.
4. Open **ScreenRide Auto** in the car's app list. The phone should show **Live** once capture attaches to the car.
5. End capture using **Stop mirroring** on the phone, **Stop** in the car app, or Android's screen-sharing controls. The selected wallpaper returns.

The car's parked-only **Open phone** action opens setup on the phone; it does not silently approve screen sharing. Choose **Car wallpaper** on the phone to change the idle scene. Leaving the phone app does not end capture.

## What you repeat next time

| Situation | What to do |
| --- | --- |
| Normal use after a successful installation | Open ScreenRide and approve screen sharing for a new capture session. No computer or Shizuku is needed for normal mirroring. |
| Phone reboot | Shizuku usually stops. Restart it only when you need the Shizuku installation route again. |
| ScreenRide update | Use the same successful KingInstaller method. Explicitly reselect the new APK, then install/update. Ordinary file-manager or ADB installation can change the installation record. |
| Another person's phone | Start this guide from step 1. Your settings and authorizations do not transfer. |

Once installation is finished, you can turn debugging off if you no longer need it; doing so can stop Shizuku. Re-enable it and restart Shizuku before an update that uses that method. There is no need to leave a computer connected to the phone.

## Troubleshooting

| Where you are stuck | Next check |
| --- | --- |
| Cannot find an installable download | Use the **Download ScreenRide 1.1.1** link above, or expand **Assets** on its release and choose `.apk`, not a source archive. |
| Android says this source cannot install apps | Follow the prompt to allow the specific browser, file manager, or KingInstaller. These are separate per-app permissions. |
| Wireless debugging is missing or disabled | Check Android version, Wi-Fi, and phone/work-profile restrictions. Use the computer-assisted route if supported. |
| Pairing succeeds but installation says Shizuku is unavailable | Tap **Start** in Shizuku, verify **Running**, and authorize KingInstaller. |
| ScreenRide is absent from Customize launcher | Confirm the main profile, APK selection, and installation completion. Try the device-appropriate method above, then close/reopen Android Auto settings. |
| Shizuku installation fails on Samsung | The current KingInstaller guide recommends Classic on Samsung Android 16/17. Do not assume Shizuku works on every manufacturer. |
| It works in the computer DHU but not the car | Desktop validation differs from vehicle validation; check the actual phone's installation route and launcher list. |
| Android reports an update/signature conflict | Read [Moving from a private test build](#moving-from-a-private-test-build). The public release key differs from old debug-signed test builds. Do not uninstall automatically, because that removes app preferences. |
| Android says the APK is incompatible | This build needs a 64-bit Android system (ARM64 or x86_64) and the Android version above. A 64-bit processor running a 32-bit Android system is not sufficient. |
| The old interface remains after updating | Reselect the new APK in KingInstaller; replacing a file alone may leave its old selection cached. |
| Only certain content is black | Android or the content provider can block screen capture. ScreenRide does not remove those protections. |

**Two similar-looking settings are different:** Android's **Install unknown apps** allows an installer to open APKs; Android Auto's **Unknown sources** is an app-category testing option. Google's guidance says the latter does not apply to Android for Cars App Library apps such as ScreenRide. Turning on Android Auto developer mode, Unknown sources, or a head-unit server is therefore not a substitute for the steps above. The head-unit server is only for desktop testing. [Google's testing guidance](https://developer.android.com/training/cars/testing)

If it still fails, [open an issue](https://github.com/Archrayx/ScreenRide-releases/issues) with the step where you got stuck, the exact error, phone model, Android/Android Auto versions, and installation method. Remove notifications, names, device identifiers, and pairing codes from screenshots or logs.

## Why these extra tools are used

Android Auto can use installation-source records when deciding which apps to display. In our successful Shizuku-assisted installation, Android recorded the system package installer as initiator and Play Store as installer of record. The APK was still the separately supplied ScreenRide APK; this does not mean Google downloaded, reviewed, licensed, or endorsed it. [Android installation-source definitions](https://developer.android.com/reference/android/content/pm/InstallSourceInfo)

Our verified Shizuku test used a OnePlus CPH2749, Android 16, and Android Auto 17.9.664044. Other devices and later updates may behave differently. The 1.1 redesign passed local DHU start/stop, re-entry, wallpaper, and reconnect checks. Public 1.1.1 packages that behavior with release signing, bundled notices, and removed debug metadata. It has not received a fresh real-car or independent audio test after packaging. Read the [disclaimer](../DISCLAIMER.md) for limitations.
