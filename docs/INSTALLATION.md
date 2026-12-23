# Install ScreenRide

You need **Android 11+, a 64-bit Android system, and working Android Auto**. Use the phone profile you normally connect to your car.

**Use only while parked.** Mirroring does not stop automatically when driving. [Disclaimer](../DISCLAIMER.md)

## 1. Install

1. Download [ScreenRide 1.1.1](https://github.com/Archrayx/ScreenRide-releases/releases/download/v1.1.1/ScreenRide-1.1.1.apk) and [KingInstaller](https://github.com/fcaronte/KingInstaller/releases/latest) on your phone. For KingInstaller, expand **Assets** and choose the `.apk`.
2. Open the KingInstaller download and install it. Enable **Allow from this source** if Android asks.
3. Open KingInstaller, select **ScreenRide's APK**, leave **Shizuku Trick** and **Root Trick** off, and tap **Install**. Allow KingInstaller to install apps if prompted.
4. Open ScreenRide once. In phone Settings, go to **Android Auto → Customize launcher** and enable **ScreenRide Auto**.

<details>
<summary><strong>ScreenRide missing from the launcher? Set up Shizuku.</strong></summary>

1. Install [Shizuku](https://play.google.com/store/apps/details?id=moe.shizuku.privileged.api), open it, allow notifications, and connect to Wi-Fi.
2. In phone Settings, find **Build number** and tap it seven times. Open **Developer options** and enable **USB debugging** and **Wireless debugging**.
3. In Shizuku, tap **Pairing**. Open **Wireless debugging → Pair device with pairing code**. Keep that dialog open.
4. Enter the code through Shizuku's notification. Return to Shizuku, tap **Start**, and confirm it says **Running**.
5. In KingInstaller, reselect ScreenRide's APK, enable **Shizuku Trick**, grant Shizuku access when asked, and tap **Install**. Leave Root off.
6. Open ScreenRide, then check **Android Auto → Customize launcher** again.

Some phones need the regular installer method; check [KingInstaller's compatibility notes](https://github.com/fcaronte/KingInstaller). For pairing help or computer setup, use the [Shizuku guide](https://shizuku.rikka.app/guide/setup/).

</details>

## 2. Start mirroring

1. While parked, connect your phone to Android Auto.
2. On your phone, open ScreenRide → **Start mirroring** → approve **Entire screen** sharing.
3. Open **ScreenRide Auto** on the car display.

Tap **Stop mirroring** on the phone to finish. Choose **Car wallpaper** to change the idle background.

**Updates:** install the new APK through the same KingInstaller method. Shizuku is only needed for installations using that method, not everyday mirroring.

Need help? [Copy the AI setup prompt](AI_SETUP.md) or [open an issue](https://github.com/Archrayx/ScreenRide-releases/issues).
