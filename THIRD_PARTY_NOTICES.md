# Third-party notices

ScreenRide uses third-party software. Its original source remains private and has no open-source reuse license; that does not change the rights granted by the licenses of the components below.

This notice package was prepared November 4, 2026 for the current .NET Android development build. It contains an inventory of restored packages and complete license/notice text supplied by those packages and the listed runtime packs. It is not certification of a future production APK or permission to redistribute unrelated downloaded tools.

## Included notice files

- [Full license texts and supplied notices](licenses/THIRD-PARTY-LICENSES.txt)
- [Package versions, declared licenses, and runtime inventory](licenses/DEPENDENCIES.md)

The full text file preserves the supplied license/notice bodies without editing. Identical texts are included once, with every source package that supplied the text identified. These texts license the relevant third-party components, not ScreenRide's original code or artwork.

## Application dependencies

The active project directly references:

| Package | Version | Package-declared license |
| --- | --- | --- |
| Xamarin.AndroidX.Annotation | 1.10.0 | MIT AND Apache-2.0 |
| Xamarin.AndroidX.Car.App.App | 1.7.0.3 | MIT AND Apache-2.0 |
| Xamarin.AndroidX.AppCompat | 1.7.1.3 | MIT AND Apache-2.0 |

Their dependency graph includes AndroidX, Kotlin/KotlinX, Google Guava and annotation libraries, and associated .NET bindings. Microsoft binding notices and upstream third-party notices are preserved in the attached files. The inventory lists all 65 restored package entries, including build tooling; it does not assert that every restored package remains in a trimmed APK.

The application also uses .NET for Android and the Mono/.NET runtime. Their supplied notices include component-specific terms in addition to the runtime's main license. Keep those notices with any binary distribution. Primary projects: [.NET for Android](https://github.com/dotnet/android), [.NET runtime](https://github.com/dotnet/runtime), [AndroidX bindings](https://github.com/xamarin/AndroidX), [AndroidX](https://android.googlesource.com/platform/frameworks/support/), and [Kotlin](https://github.com/JetBrains/kotlin).

Before distributing an APK, compare the final artifact and exact runtime versions against this inventory and retain all applicable license texts, attribution notices, and any required source offers. Dependency, linking, or runtime changes require another review.

## Separately obtained tools

These are not bundled in ScreenRide or in the public-page export:

- [Shizuku](https://github.com/RikkaApps/Shizuku): an external privilege broker used by the documented installation route. Its own distribution and licenses apply.
- [KingInstaller](https://github.com/fcaronte/KingInstaller): an external installer with a [GPL-3.0 license](https://github.com/fcaronte/KingInstaller/blob/master/LICENSE). Linking to its official download does not relicense independently written ScreenRide code. Copying or redistributing its implementation/APK requires separate compliance review.
- Google Android SDK tools, ADB, and Desktop Head Unit: development tools obtained separately from Google. [SDK licensing terms](https://developer.android.com/studio/terms) apply, with separately licensed components governed by their own terms. The full downloaded tool packages are not included here.

Private investigation copies of these tools and reference files are excluded from the publication export.

## Artwork and trademarks

ScreenRide's launcher artwork and its Midnight, Golden hour, and Alpine wallpaper images were generated for this project. They are not copied from the comparison projects linked in the research notes. No open-source reuse license has been selected for this artwork.

Android and Android Auto are trademarks of Google LLC. Other product names belong to their respective owners. Their use identifies compatibility or external tools and does not imply affiliation, sponsorship, or endorsement.
