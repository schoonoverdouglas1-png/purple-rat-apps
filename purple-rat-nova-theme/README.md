# Purple Rat Theme for Nova

An icon pack for **Nova Launcher** in the two-tone Purple Rat style: deep-purple
rounded squares (purple gradient with a subtle diagonal white stripe — her
back-stripe), clean white glyphs. Built in the house hand-rolled pipeline
(`build-apk.sh`, no Gradle), signed with the project's own debug keystore
(`src/theme-debug.keystore`).

- **Package:** `com.purplerat.novatheme`
- **Version:** versionCode 1 / versionName 1.0 · minSdk 24 · targetSdk 30
- **Permissions:** NONE (INTERNET count: 0, verified)
- **APK:** `dist/PurpleRatThemeForNova-1.0.apk` (verify receipt beside it)
- **Wallpaper:** `dist/PurpleRat-Wallpaper.png` (1440×3200, also inside the pack as the `wallpaper` drawable)

## How to apply it in Nova

1. Install the APK (tap the file, allow the install).
2. Open **Nova Settings → Look & feel → Icon style → Icon theme → Purple Rat Theme for Nova**.
3. To assign any single icon by hand: long-press an icon → **Edit** → tap the
   icon → pick this pack → choose the icon. **Every icon in this pack remains
   manually assignable in Nova regardless of the auto-match mappings below.**

The pack also declares the ADW / GO Launcher / Apex theme actions, so other
launchers that read standard icon packs can find it too. It appears in the app
drawer as "Purple Rat Theme for Nova" with an info screen carrying these same
instructions.

## Icons (19 + wallpaper)

All icons are 192×192 PNGs generated with Python PIL — drawn glyphs, white on
the purple base: `whatsapp` (bubble + handset), `messenger` (bubble + bolt),
`facebook` (letterform f), `phone` (handset), `camera`, `chrome_beta` (browser
globe), `edge_canary` (letterform e), `firefox` (globe + sweeping tail),
`firefox_netscape` (the same globe with a capital **N** — a nod to Netscape
Navigator, Firefox's ancestor; manual-assign bonus, not auto-mapped),
`google` (letterform G), `gmail`, `maps` (pin), `youtube`, `claude_ember`
(Ember the rat — silhouette: body, ear, snout, long tail; also the pack's own
app icon), `settings` (gear), `play_store`, `photos`, `clock`,
`messages_sms` (bubble + dots), and the `wallpaper` drawable.

## Appfilter mappings — provenance

`appfilter.xml` ships in **res/xml** (Nova's standard location). A copy also
sits in `src/assets/` (see Deviations).

**VERIFIED** = the component string was read off Douglas's own Pixel 7 Pro
data. **DOCUMENTED** = the widely published stable string used by open icon
packs; not yet proven on his device. A wrong string fails *silently* in Nova —
the app simply keeps its stock icon — which is why every icon above is also
manually assignable.

| Drawable | Component | Provenance |
|---|---|---|
| claude_ember | com.facebook.aura/com.facebook.aura.main.AuraMainActivity | **VERIFIED** — aapt badging of base.apk inside `~/workspace/apk-study/Muse_16.0.0.11.159_3_0viy.apks` (the real Muse app extracted from his phone); package + label "Muse" corroborated by AppManager `meta_v5.am.json` in the Drive mirror |
| claude_ember | org.chromium.webapk.abd739038035a19d3_v2/org.chromium.webapk.shell_apk.h2o.H2OOpaqueMainActivity | **VERIFIED** — aapt badging of `AppManager/apks/Muse_1.apk` in the Drive mirror (his Muse WebAPK) |
| whatsapp | com.whatsapp/com.whatsapp.Main | DOCUMENTED |
| messenger | com.facebook.orca/com.facebook.orca.auth.StartScreenActivity | DOCUMENTED |
| facebook | com.facebook.katana/com.facebook.katana.LoginActivity | DOCUMENTED |
| phone | com.google.android.dialer/com.google.android.dialer.main.impl.MainActivity | DOCUMENTED |
| phone | com.google.android.dialer/com.google.android.dialer.extensions.GoogleDialtactsActivity | DOCUMENTED (legacy Google Dialer) |
| phone | com.android.dialer/com.android.dialer.DialtactsActivity | DOCUMENTED (AOSP) |
| phone | com.samsung.android.dialer/com.samsung.android.dialer.DialtactsActivity | DOCUMENTED (Samsung) |
| camera | com.google.android.GoogleCamera/com.android.camera.CameraLauncher | DOCUMENTED |
| camera | com.android.camera2/com.android.camera.CameraActivity | DOCUMENTED (AOSP) |
| camera | com.sec.android.app.camera/com.sec.android.app.camera.Camera | DOCUMENTED (Samsung) |
| chrome_beta | com.chrome.beta/com.google.android.apps.chrome.Main | DOCUMENTED |
| edge_canary | com.microsoft.emmx.canary/com.microsoft.emmx.SplashActivity | DOCUMENTED |
| edge_canary | com.microsoft.emmx/com.microsoft.emmx.SplashActivity | DOCUMENTED (Edge stable) |
| firefox | org.mozilla.firefox/org.mozilla.firefox.App | DOCUMENTED |
| google | com.google.android.googlequicksearchbox/com.google.android.googlequicksearchbox.SearchActivity | DOCUMENTED |
| gmail | com.google.android.gm/com.google.android.gm.ConversationListActivityGmail | DOCUMENTED |
| maps | com.google.android.apps.maps/com.google.android.maps.MapsActivity | DOCUMENTED |
| youtube | com.google.android.youtube/com.google.android.youtube.app.honeycomb.Shell$HomeActivity | DOCUMENTED |
| settings | com.android.settings/com.android.settings.Settings | DOCUMENTED |
| play_store | com.android.vending/com.android.vending.AssetBrowserActivity | DOCUMENTED |
| photos | com.google.android.apps.photos/com.google.android.apps.photos.home.HomeActivity | DOCUMENTED |
| clock | com.google.android.deskclock/com.android.deskclock.DeskClock | DOCUMENTED |
| messages_sms | com.google.android.apps.messaging/com.google.android.apps.messaging.ui.ConversationListActivity | DOCUMENTED |

**Totals:** 25 mappings — 2 VERIFIED, 23 DOCUMENTED.

## Pipeline deviations

1. **assets/appfilter.xml did not package.** The unified `build-apk.sh` aapt
   step does not pick up a `src/assets/` directory, so the APK carries
   appfilter in res/xml only. That is the location Nova itself reads, so the
   pack is fully functional; the assets copy remains in `src/assets/` for any
   future pipeline that supports it.
2. The info activity resolves its icon via `getIdentifier` instead of the
   generated `R` class (the pipeline's javac step does not compile aapt's
   generated R.java from the /tmp build dir).
3. One extra theme action beyond the brief: `org.adw.launcher.THEME`
   (singular) is declared beside the brief's `org.adw.launcher.THEMES`, since
   both spellings circulate among ADW-compatible launchers.

**Copyright — Douglas Roy Schoonover**
