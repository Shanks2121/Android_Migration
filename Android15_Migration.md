# Analysis for updating targetSdk to 35 (Android 15)

## Breaking Changes

### 1. Data sync foreground service timeout behavior

The system permits an app's dataSync services to run for a total of 6 hours in a 24-hour period, after which the system calls the running service's `Service.onTimeout(int, int)` method (introduced in Android 15). At this time, the service has a few seconds to call `Service.stopSelf()`. When `Service.onTimeout()` is called, the service is no longer considered a foreground service. If the service does not call `Service.stopSelf()`, the system throws an internal exception.

```java
Fatal Exception: android.app.RemoteServiceException: "A foreground service of 
type dataSync did not stop within its timeout: [component name]"
```

**✅ Action Required:**

**Reason:** No usage found of dataSync Service in any module.

> ⚠️ A new mediaProcessing Foreground Service type is introduced in Android 15. The above mentioned limitations are applicable to this type too. But, no action is required for this as our apps don't use this type as it is newly introduced in Android 15.

### 2. Restrictions on BOOT_COMPLETED broadcast receivers launching foreground services

There are new restrictions on BOOT_COMPLETED broadcast receivers launching foreground services. BOOT_COMPLETED receivers are not allowed to launch the following types of foreground services:

- dataSync
- camera
- mediaPlayback
- phoneCall
- mediaProjection
- microphone (this restriction has been in place for microphone since Android 14)

If a BOOT_COMPLETED receiver tries to launch any of those types of foreground services, the system throws `ForegroundServiceStartNotAllowedException`.

**✅ Action Required:**

No usage found for BOOT_COMPLETED in any module.

### 3. Restrictions on starting foreground services while an app holds the SYSTEM_ALERT_WINDOW permission

If the app declares the SYSTEM_ALERT_WINDOW permission and launches foreground services from the background, it may be affected by this change. A `ForegroundServiceStartNotAllowedException` can be thrown if the app attempts to start a foreground service from the background.

** **✅ Action Required:**

 [Possible solutions mentioned here](https://developer.android.com/about/versions/15/behavior-changes-15#system-alert-window).

### 4. Changes to when apps can modify the global state of Do Not Disturb mode

Apps that target Android 15 (API level 35) and higher can no longer change the global state or policy of Do Not Disturb (DND) on a device (either by modifying user settings, or turning off DND mode).

**✅ Action Required:**

As described [here](https://developer.android.com/about/versions/15/behavior-changes-15#dnd-changes), i.e `ACCESS_NOTIFICATION_POLICY` is not requested anywhere in the app, so Lokal app currently does not have any code which manipulates DND.

## OpenJDK API changes (Breaking)

### 5. Changes to string formatting APIs

Validation of argument index, flags, width, and precision are now more strict when using the following `String.format()` and `Formatter.format()` APIs:

- `String.format(String, Object[])`
- `String.format(Locale, String, Object[])`
- `Formatter.format(String, Object[])`
- `Formatter.format(Locale, String, Object[])`

**NOTE:** `String.format()` functions now work on 1-based indexing.

**FIX:** can be fixed by using an argument index of 1 (`%1` in the format string).
`%0` if found anywhere in code being used as string placeholder.

**✅ Action Required:**

### 6. Changes to component type of Arrays.asList(...).toArray()

Calling `.toArray()` on any `Arrays.asList(..any type items..)` will throw `ClassCastException` from Android 15.

**✅ Action Required:**

Did not find any code where `Arrays.asList(...)` is being used in combination with `.toArray()`.

For future cases, Android Studio will show an error if `Arrays.asList(...).toArray()` is used in code once sdk is set to 35 and code is synced and recompiled.

### 7. Changes to language code handling

[Reference](https://developer.android.com/about/versions/15/behavior-changes-15#openjdk-api-changes)

When using the Locale API, language codes for Hebrew, Yiddish, and Indonesian are no longer converted to their obsolete forms (Hebrew: `iw`, Yiddish: `ji`, and Indonesian: `in`). When specifying the language code for one of these locales, use the codes from ISO 639-1 instead (Hebrew: `he`, Yiddish: `yi`, and Indonesian: `id`).

Hebrew: `iw`, Yiddish: `ji`, and Indonesian: `in` will now map to Hebrew: `he`, Yiddish: `yi`, and Indonesian: `id` respectively from Android 15.

**✅ Action Required:**

No usage found for `Locale(in)`. `Locale(id)` is being used, which is correct.

### 8. Changes to random int sequences

`Random.ints()` methods now return a different sequence of numbers than the `Random.nextInt()` methods do.

**✅ Action Required:**

**Reason:** `Random.nextInt()` will still give random numbers. So, code will be running without any issues.

### 9. Collision with MutableList.removeFirst() and MutableList.removeLast() extension functions in kotlin-stdlib

Mentioned at the [6th point here](https://developer.android.com/about/versions/15/behavior-changes-15#openjdk-api-changes).

**Simplified Explanation of the problem:**

**A. New in Android 15 (API 35):**

- Java's List interface gained new methods:
    - `removeFirst()`
    - `removeLast()`

**B. Existing in Kotlin:**

- Kotlin already had extension functions with the same names:
    - `MutableList.removeFirst()`
    - `MutableList.removeLast()`

**C. The Conflict:**

- When compiling with `compileSdk 35`, Kotlin sees the new platform methods.
- But when running on older devices (API ≤ 34), these methods don't exist.
- Result: `NoSuchMethodError` at runtime.

**⚠️ Action Required:**

Usage of these functions needs to be replaced with:

- `removeAt(0)`, `removeAt(lastIndex)`. Or,
- `removeLastOrNull()`, `removeFirstOrNull()`
- My suggestion is to use the `removeAt()` approach, as `removeLastOrNull()` & `removeFirstOrNull()` are also extension functions from kotlin-stdlib and it is possible that what happened with `removeFirst()` & `removeLast()`, may happen with these two also in future.
- But in cases where remove item or return null behavior is required, dev should use the extensions.

## Behavior Changes

### 10. Changes to package stopped state, FLAG_STOPPED

`FLAG_STOPPED` is used to determine if the app was Force Stopped by the user or system.

Until now, the app which was forced stopped could be restarted through various automated means such as scheduled tasks or system events. But now, from Android 15, they can only be restarted through user interaction only, launching the app directly or through deeplinks, sharesheet events.

The point to note here is that now pending intents will also be cancelled if the app is forced stopped.

**✅ New alternative to FLAG_STOPPED is `ApplicationStartInfo.wasForceStopped()`**

**✅ Action Required:**


### 11. Support for 16 KB page sizes

Historically, Android has only supported 4 KB memory page sizes, which has optimized system memory performance for the average amount of total memory that Android devices have typically had. Beginning with Android 15, AOSP supports devices that are configured to use a page size of 16 KB (16 KB devices). If your app uses any NDK libraries, either directly or indirectly through an SDK, then you will need to rebuild your app for it to work on these 16 KB devices.

**✅ Action Required:**

: Need to check this.

### 12. Private Space Related change

Private space is a new feature in Android 15 that lets users create a separate space on their device where they can keep sensitive apps away from prying eyes, under an additional layer of authentication. Because apps in the private space have restricted visibility, some types of apps need to take additional steps to be able to see and interact with apps in a user's private space.

**✅ Action Required:**

We don't have any logic related to Private Space and Work Profiles.

### 13. PNG-based emoji font removed

The legacy, PNG-based emoji font file (`NotoColorEmojiLegacy.ttf`) has been removed, leaving just the vector-based file. Beginning with Android 13 (API level 33), the emoji font file used by the system emoji renderer changed from a PNG-based file to a vector based file. The system retained the legacy font file in Android 13 and 14 for compatibility reasons, so that apps with their own font renderers could continue to use the legacy font file until they were able to upgrade.

**✅ Action Required:**

No Usage found for `NotoColorEmojiLegacy.ttf`

### 14. Increased minimum target SDK version from 23 to 24

**✅ Action Required:**


## Security and Privacy

### 15. Restricted TLS versions

Android 15 restricts the usage of TLS versions 1.0 and 1.1. These versions had previously been deprecated in Android, but are now disallowed for apps targeting Android 15.

⚠️ Action Required:**

We are using OkHttp version 4.8.0, which need to be bumped to the highest mutually supported TLS version available on the platform (Android/JVM) i.e 4.12.0.

**Sources:**

- https://github.com/square/okhttp#https (see requirement section)
- https://developer.android.com/privacy-and-security/security-ssl#tls-1.3-enabled-by-default

### 16. OTP Redaction

Android will stop untrusted apps that implement a `NotificationListenerService` from reading unredacted content from notifications where an OTP has been detected. Trusted apps such as companion device manager associations are exempt from these restrictions.

**✅ Action Required:**

No usage found for `NotificationListenerService`

### 16. Screenshare Protection

Notification content is hidden during screen sharing sessions to preserve the user's privacy. If the app implements `setPublicVersion()`, Android shows the public version of the notification which serves as a replacement notification in insecure contexts. Otherwise, the notification content is redacted without any further context.

Sensitive content like password input is hidden from remote viewers to prevent revealing the user's sensitive information. Activities from apps that post notifications during screenshare where an OTP has been detected will be hidden. App content is hidden from the remote viewer when launched.

**✅ Action Required:**

Android System takes care of this itself.

Also, if we want to explicitly declare something as sensitive in PN, `setContentSensitivity()` can be used.

### 18. Safer intents

Android 15 introduces new optional security measures to make intents safer and more robust. These changes are aimed at preventing potential vulnerabilities and misuse of intents that can be exploited by malicious apps. There are two main improvements to the security of intents in Android 15:

- **Match target intent-filters:** Intents that target specific components must accurately match the target's intent-filter specifications. If you send an intent to launch another app's activity, the target intent component needs to align with the receiving activity's declared intent-filters.
- **Intents must have actions:** Intents without an action will no longer match any intent-filters. This means that intents used to start activities or services must have a clearly defined action.

**✅ Action Required:**

Every Intent found is using proper actions. So they will work fine.

## Camera and Media

### 19. Restrictions on requesting audio focus

Apps that target Android 15 (API level 35) must be the top app or running a foreground service in order to request audio focus. If an app attempts to request focus when it does not meet one of these requirements, the call returns `AUDIOFOCUS_REQUEST_FAILED`.

**✅ Action Required:**

No code related to audio focus is found in any transport module.

### 20. Direct and offload audio playback invalidates previously open direct or offload audio tracks when resource limits are reached

Before Android 15, if an app requested direct or offload audio playback while another app was playing audio and the resource limits were reached, the app would fail to open a new `AudioTrack`.

Beginning with Android 15, when an app requests direct or offload playback and the resource limits are reached, the system invalidates any currently open `AudioTrack` objects which prevent fulfilling the new track request.

Direct and offload audio tracks are typically opened for playback of compressed audio formats. Common use-cases for playing direct audio include streaming encoded audio over HDMI to a TV. Offload tracks are typically used to play compressed audio on a mobile device with hardware DSP acceleration.

**✅ Action Required:**

No code found related to Direct and offload audio playback in any module.

## User Experience and System UI

### 21. Window inset changes: Edge-to-edge enforcement

Apps are edge-to-edge by default on devices running Android 15 if the app is targeting Android 15 (API level 35)

[Click here for complete demonstration with GIFs on insets and how it can impact the UI](https://developer.android.com/about/versions/15/behavior-changes-15#edge-to-edge).

**⚠️ Action Required:**

Insets handling is required as some views are getting overlapped with status bar.

**Solutions:**

- Views: [https://developer.android.com/develop/ui/views/layout/edge-to-edge](https://developer.android.com/develop/ui/views/layout/edge-to-edge)
- Compose: [https://developer.android.com/develop/ui/compose/system/insets](https://developer.android.com/develop/ui/compose/system/insets)
- Video Guide: [https://www.youtube.com/watch?v=gIUe2OOzohw](https://www.youtube.com/watch?v=gIUe2OOzohw)

### 22. elegantTextHeight attribute defaults to true

For apps targeting Android 15 (API level 35), the `elegantTextHeight` TextView attribute becomes `true` by default, replacing the compact font used by default with some scripts that have large vertical metrics with one that is much more readable. The compact font was introduced to prevent breaking layouts; Android 13 (API level 33) prevents many of these breakages by allowing the text layout to stretch the vertical height utilizing the `fallbackLineSpacing` attribute.

In Android 15, the compact font still remains in the system, so your app can set `elegantTextHeight` to `false` to get the same behavior as before, but it is unlikely to be supported in upcoming releases. So, if your app supports the following scripts: Arabic, Lao, Myanmar, Tamil, Gujarati, Kannada, Malayalam, Odia, Telugu or Thai, test your app by setting `elegantTextHeight` to `true`.

**✅ Action Required:**

### 23. TextView width changes for complex letter shapes

In previous versions of Android, some cursive fonts or languages that have complex shaping might draw the letters in the previous or next character's area. In some cases, such letters were clipped at the beginning or ending position. Starting in Android 15, a TextView allocates width for drawing enough space for such letters and allows apps to request extra paddings to the left to prevent clipping.

Because this change affects how a TextView decides the width, TextView allocates more width by default if the app targets Android 15 (API level 35) or higher. You can enable or disable this behavior by calling the `setUseBoundsForWidth` API on TextView.

Because adding left padding might cause a misalignment for existing layouts, the padding is not added by default even for apps that target Android 15 or higher. However, you can add extra padding to prevent clipping by calling `setShiftDrawingOffsetForStartOverhang`.

**✅ Action Required:**

Our fonts are not cursive.

### 24. Locale-aware default line height for EditText

In previous versions of Android, the text layout stretched the height of the text to meet the line height of the font that matched the current locale. For example, if the content was in Japanese, because the line height of the Japanese font is slightly larger than the one of a Latin font, the height of the text became slightly larger. However, despite these differences in line heights, the EditText element was sized uniformly, regardless of the locale being used.

**✅ Action Required:**

Checked App UI manually, did not see any issues.
