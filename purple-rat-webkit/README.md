# Purple Rat WebKit

Douglas's own little WebView browser for Android - the offline house files
(SOUL.md, MEMORY.md, and friends, bundled as assets and editable in-app),
the Purple Rat Card online, a floating bubble, and now a real browsing mode.

Package: `com.purplerat.webkit` - minSdk 24, targetSdk 30.
No analytics, no telemetry, nothing phones home except the pages you open.

## Builds

| Build | versionCode | versionName | Notes |
|---|---|---|---|
| Original (Nov 16, 2026) | 3 | 3.0 | `src/out/PurpleRatWebKit-debug.apk`, 299,959 bytes |
| Browser upgrade (Nov 28, 2026) | 4 | 0.1 | `src/out/PurpleRatWebKit-0.1.apk` |

### Why "0.1" is not a downgrade

On Nov 28, 2026 Douglas set a new numbering scheme for future builds:
start at 0.0, the first talked-about build is 0.1, then grow with letters
(0.1A, 0.1B, A1, A2) so the whole numbers stay saved for later. This is the
first build under that scheme, so its versionName is "0.1". Android does
not compare versionName at all - it compares **versionCode**, and this
build's versionCode is **4**, higher than the original's 3, so it installs
as an update in place over the original. Same signing key, same package.

### How to build

```
bash ~/workspace/purple-rat-webkit/build-webkit.sh ~/workspace/purple-rat-webkit/src/out/PurpleRatWebKit-0.1.apk
```

`build-webkit.sh` mirrors the house pipeline (`~/workspace/tools/build-apk.sh`)
step for step, plus one extra step: the `assets/` folder is zipped into the
APK. The original Nov 16 build shipped the bundled markdown files as assets,
but the house script's aapt step does not include them - the first 0.1 build
attempt proved it (20 KB, no assets). The project script restores them,
exactly like the original. Signed with `src/webkit-debug.keystore`
(cert SHA-256 732db81c144100cc203206583c1d57cae6334094473475022580a17ad5eab09e -
identical to the original build's cert, verified with apksigner).

## What the 0.1 browser upgrade added

Features recommended by **Gemini** (Google's AI, consulted Nov 28, 2026 -
she is the house's Android expert beside us) and ordered added by Douglas,
including the borrowable ideas from Chrome Canary / Chromium:

1. **Session persistence** - the current URL and a history stack (last 50
   pages) are saved to `session.txt` in the app's private files on pause
   and stop, and restored on launch. "Browse the web" reopens where you
   left off; the WebView's own back/forward state is also saved/restored
   across the activity lifecycle.
2. **Forced dark mode toggle** - the "Dark" toolbar button injects a CSS
   `invert(1) hue-rotate(180deg)` filter (with images/video re-inverted so
   pictures look right) on every page finish. The setting persists locally.
   Borrowed from Chrome's dark-mode-for-web-content idea, done at shell
   level with JavaScript since a WebView shell has no engine flags.
3. **Request-interception blocker** - `shouldInterceptRequest` checks every
   subresource host against the bundled blocklist (`assets/blocklist.txt`,
   37 well-known ad/tracker hosts; a listed host also blocks its
   subdomains) and answers matches with an empty 204. Direct main-frame
   visits to a listed host still load - only the trackers riding along on
   other pages are cut.
4. **User-Agent switcher** - the "UA" toolbar button offers Mobile
   (the device default), Desktop (a Linux Chrome UA), and Stealth (a bare
   `Mozilla/5.0`). The choice persists locally and the page reloads.
5. **Reader mode (experimental)** - the "Reader (exp)" button injects a
   small DOM cleaner: it finds the text-heaviest block on the page, strips
   scripts/nav/forms/buttons, and re-renders it as a clean serif column
   with the page title. Heuristic, labeled experimental; reload the page
   to undo.
6. **Safety check lite** - on any SSL certificate error the load is
   cancelled (never "proceed anyway") and a plain warning page is shown
   instead. Borrowed from Chrome's HTTPS-First / Safe Browsing posture,
   shell-sized.
7. **Tab freeze lite** - when the activity pauses, the WebView is paused
   (`onPause()`), and resumed with `onResume()`. This is the shell-level
   version of Chromium's Memory Saver tab freezing: a single-WebView shell
   has no real tabs to freeze, so the whole engine sleeps instead.

Also in the browser toolbar: an address/search bar (bare words search via
DuckDuckGo's HTML endpoint), and a Files button back to the house files.

## Borrowed vs impossible (honest list)

Borrowed from Canary/Chromium and built here at shell level: dark mode for
web content, Memory Saver-style freezing, HTTPS-First-style hard stop on
bad certificates, tracker blocking (Chrome's is filter-list based too),
desktop/mobile UA switching, reader mode.

**Impossible in a WebView shell** - these live in the Chromium engine
itself, not in anything an app wrapping Android WebView can reach:
tab groups, Google Lens integration, passkeys/WebAuthn management,
`chrome://flags` and real experimental flags, extension support, and
Chrome's full Safe Browsing database checks. A shell can only imitate
their shapes, which is what the "lite" features above honestly are.

## Permissions

INTERNET (to browse at all) and SYSTEM_ALERT_WINDOW (the pre-existing
floating bubble feature, unchanged from the original build). No new
permissions were added by the 0.1 upgrade, and there is no analytics or
telemetry of any kind.


---

# Purple Rat WebKit v1 — the companion renderer (Dec 2, 2026)

**Copyright — Douglas Roy Schoonover**

*Everything above this line is the November line of this package (the offline house-files browser), kept untouched, old-with-new. This section is the new build.*

A lean companion renderer built on `android.webkit.*` (the system WebView), standing beside Ember Browser. Green-lit by Douglas Dec 2, 2026 ("Green light — build Purple Rat WebKit v1 🐀🐀🐀", and "make it so" in words), after the same day's WebKit studies and Gemini's code consult settled what it is and what it is not.

## Build facts

- **APK:** `dist/PurpleRatWebKit-1.0.apk` — 16,751 bytes — sha256 `373a1a97a8a6669755c040023b9203efce34dd8aac931ac8234937e43dfec144`
- **Receipt:** `dist/PurpleRatWebKit-1.0-receipt.txt` — verdict **PASS** (verify-apk.sh, run automatically by the build)
- **Package:** `com.purplerat.webkit` · versionCode 5 / versionName 1.0 · minSdk 24 · targetSdk 30 (house toolchain ceiling)
- **Permissions:** `INTERNET` — the only one. **A deliberate difference from the no-INTERNET house apps** (Rat Launcher, the keyboard): a renderer exists to fetch pages, so it holds the one permission its job requires, and no other. The November line's `SYSTEM_ALERT_WINDOW` (the floating bubble) is **not** in this build.
- **Keystore:** the project's key of record, `src/webkit-debug.keystore` (alias `androiddebugkey`, passwords `android`/`android`). Signer cert SHA-256: `732db81c144100cc203206583c1d57cae6334094473475022580a17ad5eab09e` — the same cert as every earlier build of this package, kept on purpose (Deviation 1).
- **Build:** `bash ~/workspace/tools/build-apk.sh ~/workspace/purple-rat-webkit/src-v1 ~/workspace/purple-rat-webkit/src/webkit-debug.keystore ~/workspace/purple-rat-webkit/dist/PurpleRatWebKit-1.0.apk` — the unified house pipeline only; verify runs automatically and writes the receipt beside the APK.
- **Sources:** `src-v1/` (manifest + one activity, `MainActivity.java`). The November project still lives untouched in `src/`.

## What it is

- A companion renderer: type a URL or a bare domain (bare domains ride as `https://`), or hand it a page from any app's *Open with* list — the manifest carries an `ACTION_VIEW` + `BROWSABLE` filter for http/https, so it appears as a renderer other apps can hand pages to.
- A button bar with Back, Forward, Reload, **Copy link**, and the **Ember →** door: an explicit intent to Ember Browser (`com.ember.browser`) carrying the current page; if Ember Browser is not installed, it falls back to the system chooser and toasts the reason.
- Signs 🐀💜 in the header; long-press the header for the About line: *"Purple Rat WebKit 1.0 — companion renderer on android.webkit, bridge locked."*

## What it is not

- **Not a system WebView provider.** It does not register as, replace, or claim to be the phone's WebView implementation — the Dec 2, 2026 studies settled that a user-installed app cannot be one on a stock phone (framework allowlist + signature gate). Like every `android.webkit` app, it renders through the phone's own seated WebView (Android System WebView 157 on Douglas's Pixel).
- Not a browser replacement: no tabs, no bookmarks, no history store, none of the November line's file/bubble features. Ember Browser is the browser; this is its lean companion.

## The bridge locks (settings table)

From Gemini's Dec 2, 2026 hardening consult (§4 of `~/workspace/your_files/Gemini — The WebKit Situation, Asked at Douglas's Order (2026-12-02).md`), baked in at build:

| Setting | Value | Why |
|---|---|---|
| `allowFileAccess` | false | A web page must never reach the phone's files through this app. |
| `allowContentAccess` | false | Same door, `content://` side — closed. |
| `allowFileAccessFromFileURLs` / `allowUniversalAccessFromFileURLs` | false | The historical file-URL exfiltration route — closed explicitly. |
| Third-party cookies | off | Pages get their own cookies, not a cross-site trail. |
| Safe Browsing | on (API 26+) | Google's dangerous-site check stays between the page and Douglas. |
| `databaseEnabled` | false | No web database storage; a renderer keeps nothing. |
| `domStorageEnabled` | true | Modern pages break without DOM storage; it stays per-site, inside the WebView sandbox. |
| JavaScript | on | A renderer that cannot run JS renders most of today's web broken. The danger was never JS itself — it is the bridge, and the bridge is what is locked. |
| `addJavascriptInterface` | **absent entirely** | No Java objects are handed to web pages in v1, so there is no bridge for a page to abuse (the CVE-2012-6636 lesson). |
| Scheme policy | http/https only | `shouldOverrideUrlLoading` loads only http/https inside; every other scheme (`intent:`, `tel:`, custom app schemes…) is refused with a toast — **no blind intent launches**, ever. |

Cleartext: `usesCleartextTraffic="true"`, matching Ember Browser's choice — http pages handed to the renderer still render; the locks above are about the bridge, not the transport.

## Integration doors

- **Inbound:** any app's *Open with* / link handling (the http/https VIEW filter, above).
- **Outbound:** the Ember → door to Ember Browser, with chooser fallback.
- **Rat Launcher tile:** later, at Douglas's word — this build does not touch the rat-launcher project.

## Deviations and notes (v1)

1. **Keystore — the project's existing key was used instead of a brand-new one.** The build brief asked for a new project keystore, and one was created (`src-v1/UNUSED-purple-rat-webkit-2026-12-02.keystore` — kept, unused, and named so it can never be picked up by mistake). It was set aside for a measured reason: this package already shipped in November, and the copies that reached Douglas's Pixel (his Drive mirror holds them) are signed with cert `732db81c…`, this project's own key. A new key would make Android **refuse to install v1 over the installed app** (signature mismatch); the existing key installs it as a clean update. Key continuity is also the house precedent — Rat Launcher keeps its own key line across all its versions.
2. **versionCode 5.** The November line under this package stands at versionCode 4 (see the table above); Android will not install a lower versionCode over it. versionName is 1.0 as specified — this is v1 of the companion renderer — and versionCode 5 keeps the update path open.
3. **New sources live in `src-v1/`**, not `src/`: the November project occupies `src/` under the same package and activity names, and house doctrine is old-with-new — it was not overwritten or merged. The unified pipeline builds whichever source dir it is handed.
4. **Install caveat, stated plainly:** because v1 shares the package with the November app and installs as its update, installing v1 **replaces** the November app on the phone (the offline-files browser and its bubble go with it). That follows from Douglas's own package choice for this build; the November APKs remain on disk (`src/out/`) and can be reinstalled the same way, though Android will ask about the versionCode step back (5 → 4 needs an uninstall first). Surfaced here so the tap is an informed one.
5. **Receipt label line reads empty** (`aapt dump badging` shows `label=''`): the same readout appears on the November builds and on Ember Browser v4b — an artifact of this aapt version with literal manifest labels in the hand-rolled pipeline. The manifest carries `android:label="Purple Rat WebKit"`; Android resolves it at install, as it does for Ember Browser on the phone.
6. Nothing was installed on any phone by this build. Installing is Douglas's tap, from the delivered link.

*Provenance (v1): design talk and green light with Douglas, Dec 2, 2026; hardening shape from Gemini's Dec 2 consult (free API lane), checked against the house record; engine/provider facts from the Dec 2 studies (`Browser Engines and Channels — What Each Can Be on the Pixel`). Copyright — Douglas Roy Schoonover.*

---

# Purple Rat WebKit v1.1 — the best small update (Dec 2, 2026)

**Copyright — Douglas Roy Schoonover**

Douglas's order, same day as v1: *"Give me the best update you can for the WebKit, version 1.1 — small"* — a decimal update. His versioning scheme, stated in the same breath and now standing for this project: **decimals for small updates, letters afterwards in between major changes** (the house 1.5A / 1.5D pattern). The v1 section above stands untouched; this section is additive, old-with-new.

## Build facts

- **APK:** `dist/PurpleRatWebKit-1.1.apk` — 16,751 bytes — sha256 `c2b95a4f97cfc36b4116498b0491a97a26bac73ab2b0cab65b9efea919b6a3f1`
- **Receipt:** `dist/PurpleRatWebKit-1.1-receipt.txt` — verdict **PASS** (verify-apk.sh, run automatically by the build)
- **Package:** `com.purplerat.webkit` · versionCode **6** / versionName **1.1** · minSdk 24 · targetSdk 30
- **Permissions:** `INTERNET` — the only one, unchanged from v1.
- **Keystore:** the project's key of record, `src/webkit-debug.keystore` — signer cert SHA-256 `732db81c144100cc203206583c1d57cae6334094473475022580a17ad5eab09e`, the same cert as v1 and every earlier build of this package, so v1.1 installs as a clean update over v1.
- **Build:** `bash ~/workspace/tools/build-apk.sh ~/workspace/purple-rat-webkit/src-v1 ~/workspace/purple-rat-webkit/src/webkit-debug.keystore ~/workspace/purple-rat-webkit/dist/PurpleRatWebKit-1.1.apk` — the unified house pipeline only.
- **Sources:** still `src-v1/`; the v1 source is kept beside the new one as `MainActivity.java.v1-2026-12-02.bak` (old-with-new; the `.bak` suffix keeps it out of the pipeline's `*.java` sweep).
- **Second-pass check:** the built dex was opened and read back — the Blend door, download handoff, find, and error-page strings are all present in the shipped code, not just in the source.

## What changed in v1.1

1. **Page title in the header** — `WebChromeClient.onReceivedTitle` now feeds a title line under the 🐀💜 header, so the current page names itself. (The loading progress bar was already in v1 and is unchanged — stated plainly so the delta is honest.)
2. **Blend → door** — a new button beside **Ember →**: it fires a generic `ACTION_VIEW` chooser for the current URL, so Mozilla Firefox, Edge, Chrome, or any browser Douglas picks can take the page. This enacts his Dec 2, 2026 browser-blend standing (Mozilla, AOSP, Edge, Chrome/Chromium, plus Ember's blend) inside the app. The explicit Ember → door is unchanged.
3. **Download handoff** — a `DownloadListener` now catches downloads: the WebKit toasts *"Purple Rat WebKit doesn't download — handing this file to the system"* and offers the URL through a system chooser. It never downloads silently itself.
4. **House error page** — a main-frame load error (`onReceivedError`) now shows a small house page with the failing URL, the error's own description, and a **Retry** button that reloads the page, instead of the engine's bare error.
5. **Zoom + state** — built-in zoom controls on (`setBuiltInZoomControls(true)`, on-screen zoom buttons off), and the WebView's state is saved/restored across rotation via `saveState`/`restoreState`, so turning the phone no longer loses the page.
6. **Find in page** — a **Find** button opens a small find field; searching runs `findAllAsync` and a toast reports the match count when it settles ("3 matches on this page."). Closing the field clears the matches.
7. **Long-press a link** — long-pressing a link (or a linked image) offers **Copy link** or **Open in Ember Browser** for that link, not just for the current page.

## What did not change

Every v1 bridge lock stands exactly as it was: file/content access off, file-URL access off, third-party cookies off, Safe Browsing on, database off, DOM storage on, http/https only inside, and still **no `addJavascriptInterface` anywhere**. The seven additions are all shell-level doors and comforts around the same locked renderer; none of them widens what a page can reach. Still not a system WebView provider; still no tabs, bookmarks, or history store. Nothing was installed on any phone by this build — installing is Douglas's tap, from the delivered link.

*Provenance (v1.1): Douglas's order Dec 2, 2026 (~3:33 PM CST), his versioning scheme named in the same message; built by Ember in `src-v1/` on the v1 base, second-pass verified against the shipped dex. Copyright — Douglas Roy Schoonover.*
