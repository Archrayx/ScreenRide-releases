<p align="center"><img src="images/icon.png" width="96" alt="ScreenRide icon"></p>

# ScreenRide

Your phone, on your car screen. ScreenRide is an independent Android app with simple mirroring controls and a choice of car wallpapers for the moments between sessions.

**New phone? [Start with the complete setup guide →](docs/INSTALLATION.md)** It covers downloading the required apps, install permissions, Developer options, Shizuku pairing, KingInstaller, and the first car connection. Each phone needs its own setup.

**APK availability:** no public APK release is available yet. If the maintainer already sent you a test APK, follow the guide with that file. Future public downloads will appear under [Releases](https://github.com/Archrayx/ScreenRide-releases/releases). The application source remains private.

> Use ScreenRide only while safely parked and where permitted by law. This version does not automatically stop mirroring when the vehicle moves. Read the [disclaimer](DISCLAIMER.md) before installing.

## What it does

- Mirrors your phone screen to the ScreenRide app on an Android Auto display.
- Keeps Start/Stop controls in sync when you return to the phone app.
- Shows a selected wallpaper when mirroring is off: Midnight, Golden hour, or Alpine.
- Offers an Open phone action on the car screen while parked. Android's screen-sharing confirmation still happens on your phone.

<p align="center"><img src="images/golden-hour.png" width="800" alt="Golden hour: one of ScreenRide's idle car wallpapers"></p>

## Install

Installing only the ScreenRide APK may leave it missing from the car's launcher. The guide starts with **KingInstaller**, then explains **Shizuku** from scratch if the phone needs that method. It also covers the different recommendation for newer Samsung phones.

**[Follow the installation guide →](docs/INSTALLATION.md)**

Use an Android Auto-compatible phone and vehicle. Google's current Android Auto requirement is **Android 11 or newer**. ScreenRide's technical minimum of Android 8.0 does not establish current Android Auto compatibility. Root, Android Studio, and a desktop emulator are not required for the documented phone-only setup. [Android Auto requirements](https://support.google.com/androidauto/answer/6348019?hl=en)

Shizuku is used for the installation procedure, not ScreenRide's normal mirroring. This is not a Google Play download or a Google-approved installation method.

## Use

1. Park safely and connect your phone to Android Auto.
2. Open ScreenRide on your phone and tap **Start mirroring**.
3. In Android's sharing prompt, choose **Entire screen** if you want to mirror the whole phone, then confirm.
4. Open **ScreenRide Auto** on the car display.
5. Tap **Stop mirroring** when finished. Change the idle scene through **Car wallpaper** on the phone.

## What to expect

- Android Auto's own navigation bar and host controls remain visible as the host chooses.
- Protected content or apps that prevent screen capture may appear blank. ScreenRide does not remove those protections.
- Your phone's notifications and other visible information can appear on the car display during whole-screen sharing. Review the [privacy information](PRIVACY.md).
- ScreenRide uses Android Auto's navigation surface for mirroring and does not meet Google's published navigation-app content requirements. It is an unofficial experiment, not a supported Google Play navigation app.
- App visibility can change after Android Auto updates. Use the same installation route for ScreenRide updates and see the guide if the launcher entry disappears.
- Availability, audio behavior, performance, and reconnection behavior are device-dependent. Do not assume a desktop test guarantees behavior in your vehicle.

## Support

If setup fails, [open an issue](https://github.com/Archrayx/ScreenRide-releases/issues) and include the guide step, exact error, ScreenRide version, phone model, Android version, Android Auto version, and installation method. Remove names, notifications, device identifiers, pairing codes, and other private information from anything you share.

Support is best-effort. There is no guaranteed response time or compatibility promise.

<!-- Optional donation/support link is intentionally unset. Add only the owner's verified destination when requested. -->

## About this distribution

ScreenRide is not affiliated with, endorsed by, or sponsored by Google, vehicle manufacturers, Shizuku, or KingInstaller. Android and Android Auto are trademarks of Google LLC.

The original application source remains private; no open-source reuse license has been granted. Third-party components retain their own rights. See [third-party notices](THIRD_PARTY_NOTICES.md) and the [disclaimer](DISCLAIMER.md).
