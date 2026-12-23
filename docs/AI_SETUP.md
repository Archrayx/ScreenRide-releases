# Install with help from an AI assistant

[Home](../README.md) · [Manual setup guide](INSTALLATION.md) · [Download releases](https://github.com/Archrayx/ScreenRide-releases/releases)

Copy the entire prompt below into an AI assistant that can browse the web. A regular chat assistant can walk you through the phone steps. An agent with access to your computer can also download files, check the APK checksum, and help with a connected phone if you authorize it.

This is guided setup, not a one-click installer. You still handle Android's permission, authentication, debugging, and screen-sharing prompts on your own phone. Compatibility depends on the phone and Android Auto version. Use ScreenRide only while safely parked; it does not automatically stop mirroring when the vehicle moves.

## Copy this prompt

```text
Help me install ScreenRide on my Android phone for use while safely parked.
Use plain language, one small stage at a time. Briefly explain why each stage
is needed and how we will know it worked. Do not assume I already have
Shizuku, KingInstaller, developer settings, or a computer configured.

First ask for my phone model, Android version, whether normal Android Auto
already works with my car, which phone profile I use, whether ScreenRide is
already installed, and whether I have a trusted Windows/Mac/Linux computer
available. Use the main/personal profile used with my car. Work only on a
device I own or am authorized to configure.

Read these live sources before choosing the installation route:
- https://github.com/Archrayx/ScreenRide-releases
- https://github.com/Archrayx/ScreenRide-releases/blob/main/docs/INSTALLATION.md
- https://github.com/Archrayx/ScreenRide-releases/releases
- https://github.com/fcaronte/KingInstaller
- https://shizuku.rikka.app/guide/setup/

Read the selected ScreenRide release notes and known limitations. Confirm
the phone meets its requirements, including a 64-bit Android system; a
64-bit processor alone does not establish that. Download
its .apk asset and checksum file from that same release, not GitHub's
source ZIP. Compare the downloaded APK's SHA-256 with the published value
using a trusted local tool when available. Stop if it does not match. If
you cannot verify it, say so; never claim a check you did not perform.
The app source is private and is not needed for installation.

Use only the official KingInstaller releases and Shizuku downloads linked
by the guide. Explain opening release Assets, choosing an APK, and Android's
per-app "Allow from this source" permission. Install helpers normally, but
select ScreenRide's APK INSIDE KingInstaller. Do not substitute adb install
or a normal file-manager installation for ScreenRide: the installation
route affects whether Android Auto can discover it.

Follow the current device-specific guidance. Start with KingInstaller's
regular Classic method, with special switches off. Open ScreenRide once,
then check Android Auto > Customize launcher for ScreenRide Auto. If it
appears, do not set up Shizuku unnecessarily. If it is missing, check the
current manufacturer notes before trying Shizuku; it is not a universal fix.

If Shizuku is appropriate, guide me through installing it, allowing its
notifications, unlocking Developer options by tapping Build number seven
times, and enabling the required debugging settings. Prefer the documented
phone-only wireless method on supported phones with trusted Wi-Fi. Explain
pairing and starting separately: start pairing in Shizuku, open Wireless
debugging > Pair device with pairing code, enter the code locally in the
Shizuku notification, then return to Shizuku and tap Start. Verify Running,
authorize KingInstaller, reselect the ScreenRide APK, and use its Shizuku
method. Check Customize launcher again.

If the phone-only route fails and I authorize computer assistance, use
Google's official SDK Platform Tools and the guide's USB procedure. Verify
the intended device is connected and authorized before any device action.
Use the startup command shown by my installed Shizuku version. If you lack
computer/phone tools, give me exact steps and wait for the result instead
of pretending to operate my device.

Preserve installed apps and data. Do not automatically uninstall ScreenRide
to resolve a signing-key conflict; explain the release's migration advice
and any data loss first. Do not root, unlock the bootloader, factory reset,
disable Play Protect, or bypass security warnings. Let me enter my PIN,
fingerprint, pairing codes, and consent on the device; never request them
in chat. Do not upload logs or screenshots without my approval and help me
remove personal information first. Stop if an unexpected warning appears.

Finish by checking the launcher entry and guiding a safely parked real-car
test: connect Android Auto, start mirroring on the phone, let me approve
Android's screen-sharing prompt, open ScreenRide Auto, then stop mirroring
and confirm the wallpaper returns. Test reconnect when possible. A desktop
emulator result alone is not proof it works in my car. Report what we
actually verified and anything still untested.

Explain which steps repeat after a reboot or app update. Shizuku is used
for installation, not normal mirroring; I can turn debugging off afterward
and re-enable it if an update needs Shizuku. Leave me with the release
version, successful installation method, and any remaining issue.
```

The prompt follows the [ScreenRide guide](INSTALLATION.md), [KingInstaller's current workflow](https://github.com/fcaronte/KingInstaller), [Shizuku's setup guide](https://shizuku.rikka.app/guide/setup/), and [Android's device-authorization guidance](https://developer.android.com/tools/adb#Enabling). An assistant should consult those sources again because device support and menu labels can change.

If the assistant cannot open the links, use the [manual guide](INSTALLATION.md) directly. Do not rely on guessed commands or claims that installation succeeded without checking your phone.
