# Purple Rat Keyboard v1

© purple-rat@muse.ai
**Copyright — Douglas Roy Schoonover**

A hand-rolled Android keyboard (InputMethodService) for Douglas's Android devices, built with the house APK pipeline (JDK 17 + Android SDK android-30 + `build-apk.sh`, no Gradle). Ordered by Douglas, built Sat Nov 28, 2026.

- **Package:** `com.purplerat.keyboard`
- **Version:** 1.0 (versionCode 1)
- **APK:** `PurpleRatKeyboard-debug.apk` (beside this README)
- **minSdk / targetSdk:** 14 / 30 — see Compatibility below
- **Signing:** dedicated keyboard-line keystore, `src/keyboard-debug.keystore` (alias `androiddebugkey`, standard debug passwords). Every future keyboard update must sign with this same key or Android will refuse it as an update.

## What v1 does

- **Real QWERTY keyboard:** three letter rows, one-shot SHIFT, DEL, a symbols/123 page, comma, period, SPACE, ENTER. Light haptic tick per key (VIBRATE permission).
- **Top bar, LEFT — 🎤🐀 microphone / Ember button.** Ember is integrated into the microphone button. Tapping it takes the standard Android IME voice path: switch to the enabled **voice subtype** of an enabled input method (the way LatinIME-lineage keyboards hand off to voice), falling back to a `RecognizerIntent` speech prompt, and finally to the input-method picker.
  - **Assignment placeholder:** the button's target is assignable — the constant `MIC_BUTTON_TARGET` in `PurpleRatKeyboard.java` is set to `"EMBER"` and can be set to `"META_AI"`. In v1 both assignments ride the same Android voice path; per-target routing is a later phase.
- **Top bar, RIGHT — "G" Google button.** Switches input back to Gboard (`com.google.android.inputmethod.latin/...LatinIME`) when Gboard is enabled; otherwise opens Android's input-method picker (`showInputMethodPicker`).
- **Suggestion strip (spell check, v1):** the center of the top bar shows up to **3 suggestions** for the word being typed, prefix-matched against a small built-in English word list (~270 common words). Tapping a suggestion replaces the current word and commits it with a trailing space. With no word started, the strip offers "the / I / 🐀".
- **Password fields are sacred:** when the focused field declares a password variation (or the no-suggestions flag), suggestions turn OFF, word tracking stops, and the strip shows 🔒.
- **Settings screen** (`MainActivity`): two buttons, both Douglas's own taps — (1) open Android's input-method settings to enable the keyboard, (2) open the input-method picker to select it.

## Security — the heart of it

- **NO INTERNET permission.** This is Douglas's security ruling from the Nov 28, 2026 plan: a keyboard sees everything typed, and a keyboard that cannot phone home cannot leak what you type. Anyone can verify this in one look at the manifest. (This is the one deliberate exception to the "all flags on, manifest over-full" order — see Compatibility.)
- Permissions actually requested: `RECORD_AUDIO` (the mic button), `VIBRATE` (key feedback), plus the system binding permissions `BIND_INPUT_METHOD` / `BIND_TEXT_SERVICE` that an IME service carries.
- No text is logged or written anywhere; suggestions are computed on-device from the built-in list. Nothing leaves the phone because nothing can.

## Compatibility — over-full, on purpose

Douglas ordered all compatibility and experimental flags enabled and the manifest over-full, so the keyboard runs forward and backward across as many devices and apps as possible:

- `minSdkVersion 14` (Android 4.0) — the widest the toolchain sensibly reaches — `targetSdkVersion 30`.
- `supports-screens`: all sizes (small → xlarge), any density, resizeable; a full `compatible-screens` grid.
- `uses-feature` entries for touchscreen, faketouch, microphone, telephony, wifi, bluetooth, camera, location, accelerometer, leanback, and input_methods — **all `required="false"`**, so nothing blocks an install.
- Experimental house flags carried as application meta-data, all on: `purplerat.experimental.allFlags`, `.voiceButton`, `.suggestions`, plus compatibility and security markers (`purplerat.compat.forwardBackward = api14-to-current`, `purplerat.security.noInternet = true`).
- The single exception is INTERNET, withheld on purpose per the security ruling above.

## Why so wide? — the longevity principle (Douglas's framing, labeled as his)

*Filed in Douglas's framing, in his words' shape, Nov 28, 2026 — his reasoning behind this build's compatibility reach:*

AOSP is Google's open-source project. Google's own documentation historically described building Android from source — and, where proprietary blobs and libraries were missing, reconstructing them by reverse engineering what actually ships on devices. Over 10–20 years those pointers have rotted: links die, repos move, instructions stop matching, so old Android versions are effectively unmaintained — even though devices from 10–15 years ago are still out there running.

Devices are not throwaway. Roughly 80% of tech leaves service within about five years, but the surviving 20% accumulates — year after year of survivors adds up to a lot of working hardware. This keyboard's wide compatibility — the low minSdk, all the flags on, the over-full manifest — exists for that surviving 20%: the old phones and tablets that still run and still deserve a keyboard that respects them. It is the same reason Ubuntu and Linux last: they keep working on what already exists instead of demanding it be replaced.

## Lineage — the honest note on "Google's code"

Douglas asked for Google's keyboard code from Android zero forward. The measured fact: **Gboard is closed-source; no Gboard code is, or can be, included.** The open Google keyboard lineage is **AOSP LatinIME**, and v1 is hand-rolled in that lineage's shape — an `InputMethodService` with Keyboard-style rows, a candidate/suggestion strip, and a voice-subtype hand-off — following the same architecture those keyboards use.

## Placeholders & known v1 limits

- **Mic-button assignment:** `MIC_BUTTON_TARGET` constant (`EMBER` / `META_AI`) — a setting screen for it is a later phase.
- **Android spell-check service integration:** v1 spell support is the suggestion strip plus editor-info handling (suggestions off for password/no-suggest fields) so field-level spell-check services can engage. A standalone `SpellCheckerService` is a placeholder: its declaration source ships at `src/res/xml/spellchecker.xml`.
- **IME subtype XML:** `src/res/xml/method.xml` (en_US keyboard + voice subtypes, settings activity) ships as source. It is **not compiled into v1** because the house hand-rolled `aapt` step passes no `-S` res directory (verified by probe build, Nov 28, 2026), so the manifest omits the `android.view.im` meta-data and subtypes are handled in code. First res-enabled build wires it up.
- The word list is small and prefix-match only — no learning, no glide typing, no clipboard extras yet (those are P2 extras in the plan).

## Install steps (Douglas's taps — nothing installs itself)

1. Copy `PurpleRatKeyboard-debug.apk` to the phone (Moto first, per the plan's test order).
2. Tap the APK and allow the install (debug-signed sideload).
3. Open the **Purple Rat Keyboard** app → **1. Enable Purple Rat Keyboard** → turn it on in Android's list (Android will show its standard input-method warning — read it and decide).
4. Back in the app → **2. Pick input method** → choose **Purple Rat Keyboard**.
5. In any text field: 🎤🐀 (top-left) talks to Ember by voice, **G** (top-right) returns to Gboard.

## Build again

```
export JAVA_HOME=~/workspace/tools/jdk
bash ~/workspace/tools/build-apk.sh \
  ~/workspace/purple-rat-keyboard/src \
  ~/workspace/purple-rat-keyboard/src/keyboard-debug.keystore \
  ~/workspace/purple-rat-keyboard/PurpleRatKeyboard-debug.apk
```

---
**Standing links:** Doug Schoonover — https://www.facebook.com/100063626736158 · Purple Rat Project — https://www.facebook.com/61596216946121 · Purple Rat — Doug's App: https://muse.ai/s/purple-rat-doug-s-app-xqxq6xmuxrxxxfxcxpc/NluUoXnM94DulvgNoCBtDB84t3Z75S1T5eyffpyNnhY · Copyright — Douglas Roy Schoonover (app): https://muse.ai/s/copyright-douglas-roy-schoonover-jxd6xmxrpxhxcwxzv/uVuQnjuLT3ig6gINW701HePt4fIRZC8IWmnrIv5e4nM


---

## v1.1 — the Settings-listing fix (Sat Nov 28, 2026, ~10:41 PM CST)

- **The bug:** Douglas installed v1 and Android did **not** list Purple Rat Keyboard in Settings → System → Languages & input → On-screen keyboard — only Gboard appeared. Root cause: an input method is only listed when its service carries `<meta-data android:name="android.view.im" android:resource="@xml/method" />`. v1 omitted it because the house `build-apk.sh` runs aapt with no `-S` res dir, so `@xml/method` could not resolve and `src/res/xml/method.xml` shipped as uncompiled source.
- **The fix:** `src/AndroidManifest.xml` now carries the `android.view.im` meta-data (versionCode 2, versionName 1.1), and the build runs through the new res-enabled pipeline variant **`build-with-res.sh`** (beside this README; mirrors `build-apk.sh` exactly except aapt gets `-S res -J gen` — the house script is untouched). `method.xml` declares an en-US keyboard subtype (`languageTag="en-US"`, `imeSubtypeLocale="en_US"`) plus a voice subtype.
- **Same identity:** v1.1 is signed with the SAME keystore as v1 (`src/keyboard-debug.keystore`, cert SHA-256 `ed4e81dd…`), so it installs as an update over v1 — no uninstall needed.
- **APK:** `PurpleRatKeyboard-1.1.apk` (beside this README), 21,177 bytes, sha256 `fe42c684cfff2cf3fc2b0c4742cf84c0c9f6910d7d77deafda9e8a41845116a4`.
- **Verified at build time:** apksigner verify passed with the v1 cert; `aapt dump xmltree` on the compiled manifest shows the `android.view.im` meta-data with resource `@0x7f020000`; `res/xml/method.xml` is compiled into the APK; badging reads versionCode 2 / minSdk 14 / targetSdk 30; permissions unchanged — still **NO INTERNET**.
- **Install:** tap `PurpleRatKeyboard-1.1.apk`, Install (updates v1 in place), then Settings → System → Languages & input → On-screen keyboard → Purple Rat Keyboard → enable, and pick it as the current keyboard.

---

## v1.2 — Gemini's diagnostic fixes (Sat Nov 28, 2026, ~10:46 PM CST)

Douglas had Gemini inspect the package before any further installs; she returned five ranked suspects for why Android 16 was not listing the IME. Ember tested each against the actual files before touching anything:

1. **targetSdk 30 too old for Android 14–16 (her top suspect) — NOT APPLIED, cannot be yet.** This box's Android SDK holds only one platform: `~/workspace/tools/android-sdk/platforms/android-30`. There is no android-34/35 platform to compile or target against, so targetSdk stays 30 in v1.2. Raising it requires downloading the android-34/35 platform (and matching build-tools) first — that download is the named next step if the listing problem persists after these fixes.
2. **Missing label — ALREADY FINE, no change.** Both `<application>` and the IME `<service>` already carried `android:label="Purple Rat Keyboard"` since v1 (Gemini wrote this one without seeing the manifest). Verified and kept as-is.
3. **Missing app icon — APPLIED.** v1/v1.1 shipped no icon at all. v1.2 adds `src/res/drawable/ic_rat.png` (a purple rat face, generated locally) and sets `android:icon="@drawable/ic_rat"` on both `<application>` and the IME `<service>`. Verified in the compiled manifest: `android:icon=@0x7f020000` appears on both elements, and the PNG is inside the APK.
4. **languageTag stripped — INVESTIGATED; it was never actually missing on modern devices.** Gemini dumped only the base `res/xml/method.xml`. aapt (build-tools 30.0.3) version-splits subtype attributes: `android:languageTag` (an API 22+ attribute) is emitted into the auto-generated `res/xml-v22/method.xml` variant, and `aapt dump xmltree` on the built v1.2 APK confirms `android:languageTag="en-US"` (attr 0x01010508) is present there. The base file keeps `imeSubtypeLocale="en_US"`, which pre-22 parsers accept. Devices on API 22+ — including the Pixel — read the v22 variant and get the languageTag. No source change was needed; the finding stands corrected on evidence.
5. **BIND_INPUT_METHOD / BIND_TEXT_SERVICE requested as uses-permission — APPLIED.** Those are signature-level permissions; requesting them in `<uses-permission>` was wrong. Both entries are removed. `BIND_INPUT_METHOD` remains exactly where it belongs: as the `android:permission` attribute on the IME service itself. Verified: `aapt dump permissions` on v1.2 lists only RECORD_AUDIO and VIBRATE — INTERNET count 0, BIND_* uses-permission count 0.

- **Version:** versionCode 3, versionName 1.2. Package unchanged (`com.purplerat.keyboard`), minSdk still 14, targetSdk still 30 (see #1), still **NO INTERNET**.
- **Same identity:** signed with the same keystore as v1/v1.1 (`src/keyboard-debug.keystore`, cert SHA-256 `ed4e81dd939c64b0af6916523cecbf61725c69755328768d148e48e88c32fa68` — exact match verified with apksigner), so v1.2 installs as an update in place.
- **APK:** `PurpleRatKeyboard-1.2.apk` (beside this README), 25,342 bytes, sha256 `3c360df28ffcc52f0bc5c6c41b60e58a78e6df20e1df2371f64eba1c4e3df434`.
- **Also verified at build time:** compiled manifest still carries the `android.view.im` meta-data from the v1.1 fix; method.xml subtypes (en_US keyboard + voice) compiled in.
- **Install:** tap `PurpleRatKeyboard-1.2.apk`, Install (updates in place), then Settings → System → Languages & input → On-screen keyboard → Purple Rat Keyboard → enable, and pick it as the current keyboard.

---

## v1.3 — DDG voice search, Muse shortcut, assignable button, long-press space (Sat Nov 28, 2026, ~11:20 PM CST order)

Douglas's order, three additions, built on the AOSP/LatinIME conventions from the Gboard-AOSP study (voice hand-off via `RecognizerIntent`; long-press keys reaching settings). Top bar is now **[🎤🐀 mic] [suggestions ×3 — flexes] [Muse] [☆] [🦆] [G]**, bar height still 44dp, new buttons narrow. Nothing existing was removed: suggestions, G switch, mic path, symbols page, and shift all stand.

### 1. DuckDuckGo voice search (🦆) — research first, honest fallback shipped

**Research verdict: DuckDuckGo documents NO public voice-search intent and NO third-party search API for its Android app.** Evidence:

- The DDG app's own manifest (open source, Apache-2.0) shows its exported `SystemSearchActivity` answering exactly two outside actions: `android.intent.action.ASSIST` (the *default-assistant role* — a system role, not a query API) and a custom action `com.duckduckgo.mobile.android.NEW_SEARCH` that opens a fresh blank search. Neither documents any query extra a third-party app could pass. Source: https://github.com/duckduckgo/Android/blob/develop/app/src/main/AndroidManifest.xml
- DuckDuckGo's own PR for launching Duck.ai voice chat "from digital assistant" shows the voice path hanging off that same `ACTION_ASSIST` role, behind remote feature flags, tested with internal builds — an assistant-role feature, not a public intent other apps can call. Source: https://github.com/duckduckgo/Android/pull/8286
- The Play listing describes the app's features for users and documents no developer integration surface. Source: https://play.google.com/store/apps/details?id=com.duckduckgo.mobile.android
- Secondary corroboration: "Currently, DuckDuckGo does not offer a dedicated voice search feature within its app or web interface." Source: https://umatechnology.org/can-i-search-on-duckduckgo-with-my-voice/

**What shipped instead (labeled fallback, not a DDG API):** a 🦆 top-bar button launches a small proxy activity in the APP — `VoiceSearchActivity` (not exported; only the keyboard opens it) — which runs the standard `RecognizerIntent.ACTION_RECOGNIZE_SPEECH`, takes the spoken query, and fires it as a DuckDuckGo search: an `ACTION_VIEW` on `https://duckduckgo.com/?q=<encoded query>`, **set to the DuckDuckGo app's package when DDG is installed** (checked via `PackageManager.resolveActivity`), otherwise to any browser. The keyboard itself still holds **NO INTERNET permission** — the search happens in the receiving DDG app/browser, never inside the keyboard.

### 2. Two new buttons beside the mic

- **Muse** (small text) — the assistant shortcut: `ACTION_VIEW` on `https://muse.ai/` with `FLAG_ACTIVITY_NEW_TASK`. On Douglas's Pixel, muse.ai links are set to "Open by default" into the Muse app (21 verified links, house record Nov 16, 2026), so the tap lands in the Muse app chat. Try/catch: a missing handler fails quietly with a "Muse app not found" Toast.
- **☆** — assignable placeholder, backed by `static final String ASSIGNABLE_BUTTON_TARGET = "UNASSIGNED"` in `PurpleRatKeyboard.java` (mirrors the `MIC_BUTTON_TARGET` pattern), plus a matching manifest meta-data line `purplerat.ime.assignableButton.target = UNASSIGNED` (verified present in the compiled manifest). Tapping it today shows the Toast "Unassigned — Ember wires this at Douglas's word" and does nothing else.

### 3. Long-press spacebar → extra settings

The SPACE key in **both** layouts (letters and symbols) now carries an `OnLongClickListener` that launches `MainActivity` — the keyboard's settings/info activity, also declared as the IME `settingsActivity` in `method.xml` — with `FLAG_ACTIVITY_NEW_TASK`, and returns `true` (no space typed). If the launch fails it falls back to `showInputMethodPicker()`. A normal tap still types a space, unchanged. MainActivity's text now documents the new buttons and the long-press tip, and reads v1.3.

### Version, signing, verification

- **Version:** versionCode 4, versionName 1.3. Package unchanged (`com.purplerat.keyboard`), minSdk 14, targetSdk 30.
- **APK:** `PurpleRatKeyboard-1.3.apk` (beside this README), 25,342 bytes, sha256 `3c4e17233095efd00af7c2b945e183482ebc42bddc7260e2969b020510e75f66`. (Same byte count as v1.2 by zip-layout coincidence — identity is proven by the versionCode-4 badging, the new meta-data, and the dex contents below, not by size.)
- **Same identity:** signed with the same keystore (`src/keyboard-debug.keystore`); apksigner verify passed, signer cert SHA-256 `ed4e81dd939c64b0af6916523cecbf61725c69755328768d148e48e88c32fa68` — exact match with v1–v1.2, so v1.3 installs as an update in place.
- **Verified at build time:** `aapt dump badging` reads versionCode 4 / versionName 1.3; `aapt dump permissions` lists only RECORD_AUDIO and VIBRATE — **INTERNET count 0**; `aapt dump xmltree` shows the `android.view.im` meta-data intact (resource @0x7f030000), `purplerat.ime.micButton.target=EMBER`, and the new `purplerat.ime.assignableButton.target=UNASSIGNED`; the compiled manifest declares `.VoiceSearchActivity`; the dex contains `VoiceSearchActivity` and the strings `https://duckduckgo.com/?q=`, `https://muse.ai/`, and the unassigned Toast text.
- **Build command:** `bash build-with-res.sh ~/workspace/purple-rat-keyboard/src ~/workspace/purple-rat-keyboard/src/keyboard-debug.keystore ~/workspace/purple-rat-keyboard/PurpleRatKeyboard-1.3.apk`
- **Install:** Douglas's tap, as always — tap `PurpleRatKeyboard-1.3.apk`, Install (updates in place). Nothing was installed by the build.

---

## v1.4 — the merged foundation build: theming layer, pack discovery, spell shelf, hotkey row, page two (Sat Nov 28, 2026, ~11:49 PM CST — "Make it so")

One build carrying the whole merged scope: Extension Architecture Stage 1 (theming + discovery) folded together with the Layout Notes (spell shelf, hotkey row, Muse Mail button, alert buttons) and the page-two design — instead of two or three separate host rebuilds and test rounds. Douglas's framing, honored in the data model: after this build, sub-revisions ride **packs**, and packs carry **feature updates, not only looks** (see the pack contract below). This is intended as one of the last full host revisions for a while.

### What shipped

1. **Theming layer (`RatTheme`).** All view construction — keyboard and settings screen alike — reads colors from the active `RatTheme`; a source grep confirms **no `0xFF……` color literals remain anywhere outside `RatTheme.java`**. Eight contract slots: background, keyBackground, keyBackgroundPressed, keyText, suggestionText, topBarBackground, accent, popupBackground. The built-in default theme reproduces v1.3's look: deep purple root `0xFF2B1055`, white suggestion text, and the platform-default-style key faces v1–v1.3 got from the system Button default, now explicit values instead of implicit system rendering. Keys and bar buttons are drawn as rounded state drawables from the theme (pressed state = the pressed slot; shift-active and alert states = accent).
2. **Pack discovery + house signature gate (`PackRegistry`).** Exactly per the design: packs announce via a broadcast receiver answering `com.purplerat.keyboard.THEME` / `com.purplerat.keyboard.FEATURE` with meta-data pointing at a descriptor XML; the host scans with `queryBroadcastReceivers`, applies the gates in order — **signature** (pack cert must equal the host's own house cert, checked before any resource is read) → **contract api** (must be 1) → **minHostVersionCode** — then parses the descriptor through the pack's resources (`getResourcesForApplication`, flags 0; **no code is ever loaded from a pack**). A `PACKAGE_ADDED/REMOVED/CHANGED` receiver invalidates the scan cache; if the selected theme pack is uninstalled, the host silently falls back to the built-in theme (the design's dead-pack rule). Theme packs fill any subset of the 8 slots from their contract color resources (`pr_background`, `pr_key_background`, `pr_key_background_pressed`, `pr_key_text`, `pr_suggestion_text`, `pr_topbar_background`, `pr_accent`, `pr_popup_background`); missing slots fall back per-slot. Theme selection lives in MainActivity's Themes & Packs section, with the design's **"packs found: N"** line. The feature-pack contract v1 is live host-side: descriptor verb **`voice_input`** (the only verb in v1), the signature-level permission `com.purplerat.keyboard.permission.PACK_IPC` is declared in the manifest, and discovered feature packs render as buttons on page two that launch the pack's declared activity with `EXTRA_RETURN_PACKAGE` + `EXTRA_SESSION`.
3. **Spell shelf.** Suggestions moved OUT of the buttons row onto their own full-width shelf: layout stack is now **buttons row → spell shelf → hotkey row → keys**. Password/no-suggest fields still suppress suggestions and show 🔒 on the shelf, exactly as before.
4. **Hotkey row.** Below the spell shelf; hotkeys are app-side data (`RatPrefs`, SharedPreferences shared by IME and settings): each is **label + kind (URL / APP / TEXT) + target** — URL → `ACTION_VIEW`, APP → launch intent by package name, TEXT → `commitText`. Editable in MainActivity (list/add/edit/clear per slot, Save button) for both the page-one row set (5 slots) and the page-two set (4 slots). Shipped presets on the row: **Muse Mail** and **Muse**, both `https://muse.ai/`; remaining slots empty (empty slots don't render).
5. **Page two.** Spacebar **long-press now opens page two** instead of going straight to settings (tap still types a space; this supersedes the v1.3 long-press behavior). Page two is a **data-driven grid** (`PageTwoBuilder` renders an item list, not a hardcoded wall): **Settings** (opens MainActivity — the v1.3 path, preserved), **Muse Mail**, **Clipboard** (pastes the current clipboard text through the InputConnection), **Alerts** (see 6), **Packs** (opens MainActivity's Themes & Packs section), **Voice** (reserved slot — tap shows the Toast "Voice Extension — arrives as a pack"), the page-two hotkey set, one button per discovered feature pack, and **⌨ Back** to page one. Pack-provided buttons later join this same list.
6. **Alert state.** The IME reads alert state (count + label) from app-side prefs when its view is created — alerts **as of keyboard-open only; no internet, no push**, as designed. With an alert present, page two's Alerts button renders in the accent color with its count. MainActivity carries a **demo toggle** (Set test alert / Clear alert) so the whole path can be proven on the phone today.
7. **Mic interim (honest fallback).** The mic button now follows the design's §4.3 logic: a discovered `voice_input` pack whose IME is enabled → switch straight to it; pack installed but not enabled → Toast naming the middle state ("Purple Rat Voice is installed — one tap to enable it") + settings opens; no pack → the v1.3 voice-subtype attempt is kept, and if no voice typing is available the button goes **straight to the input-method picker** with the Toast **"Voice typing arrives with the Voice Extension pack."** No silent dead end. (Change from v1.3, made deliberately per the build order: the RecognizerIntent middle fallback is gone — the picker + named interim replaces it.)
8. **Code split rider.** The 532-line monolith is split where natural: `RatTheme` (theme + drawables), `RatPrefs` (hotkeys/alerts/selection store), `PackRegistry` (discovery/gates/parsing), `PageTwoBuilder` (page-two grid); `PurpleRatKeyboard` keeps the IME itself (rows, shelf, hotkeys, voice, suggestions), `MainActivity` the settings screen. `VoiceSearchActivity` unchanged.

### What a pack can carry in v1.4's contract (Douglas's "cheat the win," in data form)

Packs are **data that changes behavior**, never code loaded into the host (the platform forbids the code shape; the design documents why). In contract v1 a pack can carry:

- **Theme slots** — any subset of the 8 contract colors (theme pack, live today).
- **A feature presence** — a descriptor serving the `voice_input` verb: the host finds it, lists it, puts its button on page two, switches the mic to it when its IME is enabled.
- **The data shapes the host already reads as data** — hotkey sets (label/kind/target), page-two button sets, and word lists are all plain data in the host today (hotkeys and page-two sets live in app-side prefs; the suggestion word list is a data array). A future contract revision can let packs *supply* those sets through the same descriptor machinery without new host logic shapes — that is the named door the ☆/hotkey design always pointed at. What still forces a host recompile is a new *kind* of capability (a new verb, a new slot, a new pack type) — one host release teaches the contract, then every instance of that kind is pack-only forever (design §5.3).

### Version, signing, verification

- **Version:** versionCode 5, versionName 1.4. Package unchanged (`com.purplerat.keyboard`), minSdk 14, targetSdk 30.
- **APK:** `PurpleRatKeyboard-1.4.apk` (beside this README), 37,630 bytes, sha256 `73d8736b2f195dccaaa6040678702a302471d07cfd54f7135ca02fd9bc265f54`. Full receipt: **`build-receipt.txt`** beside the APK.
- **Same identity:** signed with the same keystore (`src/keyboard-debug.keystore`); apksigner verify passed, signer cert SHA-256 `ed4e81dd939c64b0af6916523cecbf61725c69755328768d148e48e88c32fa68` — exact match with v1–v1.3, so v1.4 installs as an update in place.
- **Verified at build time:** `aapt dump permissions` lists only RECORD_AUDIO and VIBRATE — **INTERNET count 0**; the declared PACK_IPC permission shows `protectionLevel 0x2` (signature); badging reads versionCode 5 / 1.4; the compiled manifest carries the `android.view.im` meta-data and the `com.purplerat.pack.hostApi` meta-data; the dex contains `RatTheme`, `RatPrefs`, `PackRegistry`, `PageTwoBuilder` and the v1.4 strings.
- **Signature gate, tested with data:** the gate compares the candidate package's signing certificate bytes against the host's own (via `PackageManager.GET_SIGNATURES` + `Signature.equals`). Discrimination proven at build time: the v1.4 APK re-signed with a throwaway key reports cert SHA-256 `514f9f2a…`, which the gate rejects; the house key reports `ed4e81dd…`, which it accepts. **Honest limit:** the PackageManager plumbing can't execute on this VM (no Android runtime here), so the live end-to-end proof — install a real pack, watch the keyboard notice it — waits for Stage 2's first pack (Moonlight) on Douglas's phone. **No pack APK was built in this task**, per the build order; packs are the next tasks.
- **Build command:** `bash build-with-res.sh ~/workspace/purple-rat-keyboard/src ~/workspace/purple-rat-keyboard/src/keyboard-debug.keystore ~/workspace/purple-rat-keyboard/PurpleRatKeyboard-1.4.apk`
- **Install:** Douglas's tap, as always — tap `PurpleRatKeyboard-1.4.apk`, Install (updates in place). Nothing was installed by the build.
- **On-device test round this build wants:** default look unchanged from v1.3 → spell shelf shows suggestions while typing → hotkey row shows Muse Mail + Muse and both open Muse → long-press space opens page two → Settings button reaches this settings screen → set the demo alert in settings, reopen the keyboard, see the Alerts button lit on page two → edit a hotkey in settings, reopen the keyboard, see it change.

---

## Pipeline update — Nov 29, 2026 (Efficiency Reassessment first fix, Douglas's tap)

- **One build script now:** `bash ~/workspace/tools/build-apk.sh <src> <keystore> <out.apk>` compiles `res/` by default, puts all intermediates in a /tmp build dir (nothing new lands in `src/`), signs, and auto-verifies. `build-with-res.sh` beside this README is now only a forwarding shim to that script (original kept as `.bak`); old build commands above keep working through it.
- **Verification is a script, not a ritual:** `~/workspace/tools/verify-apk.sh <apk>` checks signature, cert SHA-256, sha256, size, badging, permissions (INTERNET count) and classes.dex, prints a one-block verdict, and writes `<apk-name>-receipt.txt` beside the APK. First receipts under the new habit: `PurpleRatKeyboard-1.4-receipt.txt` (PASS, cert `ed4e81dd…`, sha256 `73d8736b…`, INTERNET 0) — generated by verifying the shipped 1.4 after the fact; `build-receipt.txt` from build night stands untouched beside it, old-with-new.
- **Test proof (Nov 29, ~12:30 AM CST):** unified script rebuilt the 1.4 source to a /tmp test APK — PASS receipt, same size (37,630 bytes) and same cert as the shipped 1.4, `android.view.im` meta-data present in the compiled manifest, `src/` listing byte-identical before/after (no intermediates). The shim path was also run end-to-end: PASS.

---

## v1.5 — the Voice Extension lands: §4.3 mic logic, the 🎤 Voice button, page two wired (Sun Nov 29, 2026, ~12:36 AM CST order)

Extension Architecture **Stage 3**. Everything v1.4 does, plus the changes below — theme, spell shelf, hotkey row, and page two's other buttons are untouched. (Items 1–4 are the original order; items 5–6 are Douglas's follow-on orders the same night, folded in before this build sealed.)

### What shipped

1. **§4.3 mic logic, completed.** The 🎤🐀 mic button's `startVoice()` (whose skeleton shipped in v1.4) now deep-links properly: `PackRegistry.findFeature("voice_input")` with the signature + api gates → extension installed **and** its IME enabled → `setInputMethod` straight to it; installed but **not enabled** → Toast naming the state + MainActivity opens **at its new Voice section** (deep-link extra), where the enabling tap lives; absent → v1.4's exact fallback untouched (voice-subtype attempt, then the picker with the "Voice typing arrives with the Voice Extension pack" Toast — the Google Voice Typing hand-off path).
2. **NEW top-bar voice button (Douglas's placement).** The bar is now **[🎤🐀] [Muse] [☆] [🦆] [🎤 Voice] [G]** — the new button sits **between the 🦆 and the G**, in the bar's RatTheme style, wired to the *same* §4.3 logic as the mic. The G button itself is exactly where it always was, unchanged.
3. **Page two's Voice slot wired.** The slot reserved in v1.4 now runs the same §4.3 logic instead of the "arrives as a pack" Toast.
4. **MainActivity Voice section.** New section (right after enable/pick) that names the extension's state in the open — **not installed / installed but not enabled / installed and enabled ✓** — with a button opening Android's input-method settings. It is the target of the §4.3 deep-link (the screen scrolls to it when the mic flow sends Douglas there).
5. **Page two: 💜 Soul button** (Douglas's order, ~12:40 AM). A URL button in the same mechanism as Muse Mail / Muse, rendered by PageTwoBuilder in page two's built-in set (Settings · Muse Mail · **Soul** · Clipboard · Alerts · Packs · Voice · hotkeys · feature packs · ⌨ Back). Its target is the named constant `SOUL_BUTTON_TARGET` in `PurpleRatKeyboard.java`, set to the Heart-and-Soul space (https://muse.ai/s/ember-s-heart-and-soul-her-markdowns-vxr6xs9xzdhxvxmp/4oOSYRl96x9HriUJGAsU0JIfGzIwNCrF-Q7eo-IgimM); tapping ACTION_VIEWs it, with the same quiet "Soul page not found" Toast as the other URL buttons if no handler answers.
6. **Page two Clipboard field fix** (from Douglas's live v1.4 test, ~12:41 AM: "the clipboard doesn't come up"). The tap is never silent now: text on the clipboard → committed through the InputConnection **and** Toasted ("Pasted: …", preview truncated to ~30 chars); empty/unreadable clip → "Clipboard is empty" (or the honest failure message). No clipboard history/panel — that is a separate, larger piece Douglas hasn't ruled on.

### Version, signing, verification

- **Version:** versionCode 6, versionName 1.5. Package unchanged (`com.purplerat.keyboard`), minSdk 14, targetSdk 30 — installs as an update in place over v1.4.
- **APK:** `PurpleRatKeyboard-1.5.apk` (beside this README), **41,726 bytes**, sha256 `debba3c82057fbbf058945291ab4652d36358797253a75435621e206c3084521`. Full receipt: **`PurpleRatKeyboard-1.5-receipt.txt`** beside the APK (verdict **PASS**).
- **Same identity:** house keystore; signer cert SHA-256 `ed4e81dd939c64b0af6916523cecbf61725c69755328768d148e48e88c32fa68` — exact match with v1–v1.4.
- **Verified at build time:** receipt PASS; `aapt dump permissions` lists only RECORD_AUDIO and VIBRATE — **INTERNET count 0**; the dex carries the new wiring (`openVoiceSettings`, the `🎤 Voice` bar button, `EXTRA_SECTION`/`SECTION_VOICE`, the Voice-section strings).
- **Build command:** `bash ~/workspace/tools/build-apk.sh ~/workspace/purple-rat-keyboard/src ~/workspace/purple-rat-keyboard/src/keyboard-debug.keystore ~/workspace/purple-rat-keyboard/PurpleRatKeyboard-1.5.apk`
- **Install:** Douglas's tap — tap `PurpleRatKeyboard-1.5.apk`, Install (updates in place). Nothing was installed by the build.

---

## Voice Extension — Purple Rat Voice v0.1 (the first feature pack, ships with v1.5)

The companion app the v1.5 mic logic switches to. Full documentation in **`voiceext/README.md`**; the short form:

- **Package:** `com.purplerat.keyboard.voiceext` · **Version:** 0.1 (versionCode 1) · **minSdk/targetSdk:** 21/30.
- **APK:** `voiceext/PurpleRatVoiceExtension-0.1.apk`, **21,183 bytes**, sha256 `bc2d07e40feccf0e0bf30088d87f636bc09d719427f771204f0a2fe7473d0ea2` — receipt `voiceext/PurpleRatVoiceExtension-0.1-receipt.txt`, verdict **PASS**, signer cert `ed4e81dd…` (the house key — it passes the host's signature gate), permissions **RECORD_AUDIO only, INTERNET count 0**.
- **What it is:** a minimal IME ("Purple Rat Voice") whose panel is a big 🎤🐀, live partial text, Done/Cancel. It runs `SpeechRecognizer` itself — on-device recognition preferred where the device offers it (API 31+, reached by reflection from the android-30 toolchain), standard recognizer otherwise — commits partials as composing text and finals as committed text through its own InputConnection, then switches **back to the host by explicit IME id** (`com.purplerat.keyboard/.PurpleRatKeyboard`), with the input-method picker as the never-stranded fallback.
- **Contract face:** FEATURE announcer receiver + descriptor (verb `voice_input`, pack GUID `65075295-1208-4441-9a87-bcecaf9ae432`, generated once), application meta-data `pack.api=1`, `minHostVersionCode=5` — verified in the compiled APK (`aapt dump xmltree`: integer-typed meta-data, descriptor parses).
- **Douglas's taps:** install the extension APK → open **Purple Rat Voice** → **Enable Purple Rat Voice (Android settings)** → turn it ON once (no app can enable another IME; that toggle is always his) → grant the microphone permission in the same app if asked. After that the keyboard's mic/Voice buttons do the whole loop by themselves.
- **Honest limit:** the live switch-to/switch-back loop and recognizer behavior can only be proven on Douglas's phone — PackageManager and the IME machinery don't run on this build VM. Static verification (signature, descriptor, badging, permissions, dex wiring) is complete; the on-device round is the proof that remains.

---

## v1.5A + Voice Extension 0.1A — the accessibility fix and the Google mirror (Sun Nov 29, 2026, ~1:55 AM CST build authorization)

A paired sub-revision, built under Douglas's letter-suffix versioning (Nov 28 doctrine): the host goes **1.5 → 1.5A** (versionCode 7), the Voice Extension **0.1 → 0.1A** (versionCode 2). Same packages, same keystore, both install as updates in place. The 0.1A list comes from Ember's code assessment of 0.1, Douglas's accessibility verdict ("the Purple Rat Voice isn't easily accessible from the keyboard"), his Google Voice Typing settings mirror order, and his screenshot order to emulate Google's voice panel buttons. Full 0.1A detail in `voiceext/README.md`.

### Host 1.5A — the known-id direct-switch fallback

- **`startVoice()` step 3 (new):** if `PackRegistry.findFeature("voice_input")` discovery comes up empty, the host now scans the enabled-IME list for the first-party pack's **fixed IME id** (`com.purplerat.keyboard.voiceext/.PurpleRatVoice`, held as `PackRegistry.KNOWN_VOICE_IME_ID` — the extension's own `HOST_IME_ID` pattern mirrored in reverse) and switches straight to it. Installed + house-signed but not enabled → the same named middle state as the registry path (Toast + Voice-section deep link), gated by `PackRegistry.knownPackInstalled` (present AND signature-matched — a same-named stranger doesn't count). Only if every road fails does the shipped chain continue (voice-subtype attempt → picker). Registry remains the general road for future packs.
- **Settings → Voice tells the same story:** `MainActivity.refreshVoice()` now falls back to the same direct check when discovery is empty, and says which road found the pack ("found by direct check — registry discovery did not list it"), so the settings report can never again contradict what the mic button can actually do.
- Nothing else changes: theme, spell shelf, hotkeys, page two, §4.3 steps 1–2, and the fallback chain's tail are exactly v1.5's.

### Voice Extension 0.1A — panel anatomy + mirrored settings

- **Panel, Google's anatomy (Douglas's screenshot order):** state line on TOP ("Listening… tap the mic to pause" / "Paused — tap the mic to speak"); CENTER row = **⚙ gear** (opens the extension's own settings screen) · **one BIG round mic** (96dp; the on/off — tap while listening pauses and commits what stands, tap while paused starts again) · **⌫ delete** (erases the last word — off the composing partial first, else off the committed text before the cursor). The **Done / Cancel row stays beneath** (Douglas asked for those explicitly; Google's panel lacking them is Google's gap).
- **Visible listening state:** the mic's face is bright accent while listening, deep purple at rest (its glyph inverts with it), and the state line names the state in words.
- **Tap-to-start mode:** a settings toggle; ON = the panel opens silent and only hears when the mic is tapped. Default OFF — auto-listen, 0.1's shipped behavior, remains the default.
- **Mirrored settings** (in the extension's own app screen, read by the panel at every listen via the new `VoicePrefs`): **Block offensive words** (default ON, matching his Google setting; wired to the recognizer's prefer-offensive-words extra — passed by string key, as the constant isn't in the android-30 SDK surface) · **Primary language** spinner (12 choices; its tag feeds `EXTRA_LANGUAGE` + `EXTRA_LANGUAGE_PREFERENCE` — 0.1's hardcoded `"en-US"` is gone) · **Prefer offline recognition** (default ON = 0.1's on-device-first behavior, now a choice; also passed as `EXTRA_PREFER_OFFLINE`) · **Offline languages** = an honest link-out button to Google's own voice settings ("downloaded and managed by Google Speech Services, not by this app") — never a fake download control · **Advanced (read-only):** recognizer in use, on-device availability, standard-recognizer availability, primary language, and downloaded-languages marked **[GAP]** (Android doesn't report Google's packs to other apps).
- Contract face unchanged: same GUID, `pack.api=1`, `minHostVersionCode=5`, FEATURE announcer + descriptor — verified in the compiled 0.1A manifest.

### Version, signing, verification

- **Host:** versionCode 7, versionName 1.5A. **APK:** `PurpleRatKeyboard-1.5A.apk` (beside this README), **41,726 bytes** (same byte count as 1.5 by zip-layout coincidence — identity is the versionCode-7 badging, the new sha, and the dex contents), sha256 `748ac681d5b2b70c92c4ae03c55bea704ebf5ea2c93e168e70b5ad57d6fb346d`. Receipt `PurpleRatKeyboard-1.5A-receipt.txt`: **PASS** — cert `ed4e81dd939c64b0af6916523cecbf61725c69755328768d148e48e88c32fa68`, permissions RECORD_AUDIO + VIBRATE, **INTERNET count 0**. Dex carries `KNOWN_VOICE_IME_ID` and the "found by direct check" strings.
- **Extension:** versionCode 2, versionName 0.1A. **APK:** `voiceext/PurpleRatVoiceExtension-0.1A.apk`, **25,279 bytes**, sha256 `ead0fc4ff2aac1a2285b11fa0c7758c113ee51d029960ee5ff733843fc7852ea`. Receipt `voiceext/PurpleRatVoiceExtension-0.1A-receipt.txt`: **PASS** — same house cert, permissions **RECORD_AUDIO only, INTERNET count 0**. Dex carries the pause state line and the offensive-words extra key.
- **Shipped artifacts untouched:** 0.1 (`bc2d07e4…`) and 1.5 (`debba3c8…`) hashes re-verified unchanged after this build — old-with-new, new files beside them.
- **Build commands:** `bash ~/workspace/tools/build-apk.sh ~/workspace/purple-rat-keyboard/voiceext/src ~/workspace/purple-rat-keyboard/src/keyboard-debug.keystore ~/workspace/purple-rat-keyboard/voiceext/PurpleRatVoiceExtension-0.1A.apk` and the same shape with `src` → `PurpleRatKeyboard-1.5A.apk` for the host.
- **Install:** Douglas's taps — install 0.1A (updates 0.1), install 1.5A (updates 1.5). Nothing was installed by the build.
- **Honest limit (unchanged in kind):** the live proof — mic tap switching straight to the panel via the known-id road, the pause/resume feel, the delete key against real fields — happens on Douglas's phone; this VM has no Android runtime. Everything static (signatures, gates, descriptors, badging, permissions, dex wiring) is verified.
- **On-device test round this build wants:** tap 🎤🐀 with the extension enabled → panel opens directly (no picker) → state line reads "Listening… tap the mic to pause", mic face bright → tap the big mic → partial commits, face dims, "Paused — tap the mic to speak" → tap again → listening resumes → ⌫ erases the last word → ⚙ opens Purple Rat Voice settings → flip Tap to start ON, reopen the panel → it opens silent → Done returns to the rat keyboard.

---

## v1.5B + Voice Extension 0.1B — the assessment fix build (Mon Nov 30, 2026, ~9:19 PM CST build order)

The paired letter build that carries the fix list of `~/workspace/your_files/Keyboard Assessment — Ember's Read with Gemini's Inspection (2026-11-30).md` (Ember's full source read + Gemini's inspection, graded). Host **1.5A → 1.5B** (versionCode 8), Voice Extension **0.1A → 0.1B** (versionCode 3). Same packages, same keystore, both install as updates in place. Scope is exactly the assigned fixes F1–F6; the rest of the assessment's list (F7–F12, Gemini's forward-hygiene item) was NOT in this build's orders and remains on the list.

### Host 1.5B — two seam fixes

- **F1 — the page-two pack button can launch the Voice Extension now.** `launchFeature()` (`PurpleRatKeyboard.java`) normalizes the descriptor's `package/.Class` activity form (`com.purplerat.keyboard.voiceext/.MainActivity`): everything through the slash is dropped, then the existing relative/simple-name rules apply, and a fully-qualified class form passes through intact. Before, the slash string became the ComponentName's class verbatim, `startActivity` threw, and every tap ended at "Pack unavailable" — broken by construction since the contract shipped.
- **F2 — `onUpdateSelection` override (new).** The tracked word is recomputed from the text actually before the cursor (letters only, ending exactly at the cursor, no selection) whenever the selection moves, so `currentWord` can never point at text the tracker didn't type. `commitSuggestion`'s delete-then-commit can therefore only ever delete the tracked word — the assessment's one text-loss risk is closed. Password/no-suggestion fields keep the tracker empty, as before.

### Voice Extension 0.1B — detail in `voiceext/README.md`

- **F3** stay-and-listen mode (settings toggle, default OFF) · **F4** pause-on-delete for ⌫ · **F5** `startListening` clears the standing partial · **F6** minSdk 21 → 23. The settings screen's painted title now reads v0.1B.

### Version, signing, verification

- **Host:** versionCode 8, versionName 1.5B. **APK:** `PurpleRatKeyboard-1.5B.apk` (beside this README), **41,726 bytes** (the same byte count as 1.5A a third time — identity is the versionCode-8 badging, the new sha, and the dex contents, which carry `onUpdateSelection`), sha256 `854d5eab9cc0531b8a888e69a4cce9b7d7b7492b21e97b004c43adcef4062a66`. Receipt `PurpleRatKeyboard-1.5B-receipt.txt`: **PASS** — cert `ed4e81dd939c64b0af6916523cecbf61725c69755328768d148e48e88c32fa68`, permissions RECORD_AUDIO + VIBRATE, **INTERNET count 0**, no new permissions.
- **Extension:** versionCode 3, versionName 0.1B, minSdk 23. **APK:** `voiceext/PurpleRatVoiceExtension-0.1B.apk`, **25,211 bytes**, sha256 `6cad537050051d61e015e93e773779baa86a1746bc894976f9bf47c69de9f43d`. Receipt `voiceext/PurpleRatVoiceExtension-0.1B-receipt.txt`: **PASS** — same house cert, permissions **RECORD_AUDIO only, INTERNET count 0**. Dex carries the `stay_and_listen` key and the settings toggle label.
- **Shipped artifacts untouched:** 1.5A (`748ac681…`) and 0.1A (`ead0fc4f…`) hashes re-verified unchanged after this build — old-with-new, new files beside them.
- **Build commands:** `bash ~/workspace/tools/build-apk.sh ~/workspace/purple-rat-keyboard/src ~/workspace/purple-rat-keyboard/src/keyboard-debug.keystore ~/workspace/purple-rat-keyboard/PurpleRatKeyboard-1.5B.apk` and the same shape with `voiceext/src` → `voiceext/PurpleRatVoiceExtension-0.1B.apk` for the extension. (One build note: the extension's first attempt failed on an XML comment containing `--`, illegal in XML comments; the comment was reworded and the rebuild passed.)
- **Install:** Douglas's taps — install 0.1B (updates 0.1A), install 1.5B (updates 1.5A). Nothing was installed by the build.
- **Honest limit (unchanged in kind):** F1–F5 are verified statically (source + compiled dex + badging); their live proof — the page-two pack button opening the extension's settings, dictation staying up in stay-and-listen mode, ⌫ holding its deletion, suggestions surviving a mid-text cursor tap — happens on Douglas's phone.
- **Not in this build (named, not silently dropped):** F9's host half — the host settings screen still paints a hardcoded "v1.5" title (`MainActivity.java`); the PackageInfo-driven title remains on the assessment's list for a later build. F7, F8, F10, F11, F12 likewise remain listed, unbuilt.

---

## v1.5C — inline autofill: the provider's chips in the spell shelf (Tue Dec 1, 2026, Douglas's autofill order)

Douglas ordered autofill incorporated into the Browser and the Keyboard both; this is the Keyboard half (host only — the Voice Extension is untouched). Host **1.5B → 1.5C** (versionCode 9). Same package, same keystore, installs as an update in place. Everything 1.5B does — page two, voice panel wiring, PackRegistry, stay-and-listen — is unchanged; the only behavioral surface this build adds is the inline-autofill exchange below.

### What shipped

- **The request (`onCreateInlineSuggestionsRequest`).** The IME now answers the framework's inline-suggestions request with one `InlinePresentationSpec` — chips between **96×32dp and 320×44dp**, **max 5 suggestions**. **Password and no-suggestion fields get no request at all** (the method returns null whenever the spell shelf's own `suggestionsEnabled` is off) — the password-fields-are-sacred rule extends to autofill unchanged.
- **The response (`onInlineSuggestionsResponse`).** Each returned `InlineSuggestion` is inflated asynchronously on the main thread and laid into the shelf as a chip. The shelf is now a two-row stack — the spell row and the inline row, exactly one visible: while chips stand, the spell row hides; when a response is empty, the input session ends (`onFinishInput`), a new field starts (`onStartInput`), or the view rebuilds, the chips clear and the spell row returns **exactly as v1.5B** — the inline row starts GONE, so a session that never gets a response is pixel-for-pixel the old shelf, no empty gap.
- **The tap belongs to the provider.** A chip is the provider's own rendered content (`InlineContentView`); tapping it runs the provider's autofill straight into the focused field. **The keyboard never reads, stores, or logs a credential value** — no value ever passes through host code. That is the design, not a limitation: at API 30 `InlineSuggestion` exposes no `autofill()` method to call (verified in the platform jar), because the inflated content owns the tap.
- **Crash-proofing.** Every step is guarded: the request build, the response read, each chip's inflation, and each chip's layout are individually wrapped, and a generation stamp on every inflation means a late async chip from a dead session drops itself instead of landing in a new field. A misbehaving provider's worst outcome is the plain v1.5B shelf.
- **API-name correction, on the record.** The build brief named the API 31+ spellings (`onInlineSuggestionsRequest(EditorInfo)`, `suggestion.autofill()`). The house toolchain compiles against **android-30**, where neither exists — verified by `javap` against `~/workspace/tools/android-sdk/platforms/android-30/android.jar`: API 30's request callback is `onCreateInlineSuggestionsRequest(Bundle)`, and no `autofill()` exists anywhere in the inputmethod/inline packages. The build implements the API 30 surface; the feature outcome is identical. Gemini was consulted once per the standing Android rule: she agreed the style Bundle is optional and flagged the real robustness points (async inflation, null views, main-thread updates — all handled above), but her tap answer (`suggestion.autofill()` must be called) and her `STYLE_KEY_*` claim both describe a newer API and are contradicted by the android-30 jar; the jar governed.
- **No style Bundle is set on the spec.** API 30's `InlinePresentationSpec` defines no standard style keys for an IME to pass (no constants exist in the class), so the provider's own default chip styling stands; the shelf behind the chips still wears the active RatTheme.

### Version, signing, verification

- **Host:** versionCode 9, versionName 1.5C. Package unchanged (`com.purplerat.keyboard`), minSdk 14, targetSdk 30.
- **APK:** `PurpleRatKeyboard-1.5C.apk` (beside this README), **41,726 bytes** (the same byte count as 1.5/1.5A/1.5B a fourth time — identity is the versionCode-9 badging, the new sha, and the dex contents), sha256 `dcaf85f9e311d8a6bec4d6b7061299d4e505d90e75aaa4378cde5e3437e054cd`. Receipt `PurpleRatKeyboard-1.5C-receipt.txt`: **PASS** — cert `ed4e81dd939c64b0af6916523cecbf61725c69755328768d148e48e88c32fa68`, permissions RECORD_AUDIO + VIBRATE (unchanged), **INTERNET count 0**. Dex carries `onCreateInlineSuggestionsRequest`, `onInlineSuggestionsResponse`, `InlineContentView`, and `clearInlineSuggestions`.
- **Shipped artifacts untouched:** 1.5B (`854d5eab…`) hash re-verified unchanged after this build — old-with-new, new file beside it.
- **Build command:** `bash ~/workspace/tools/build-apk.sh ~/workspace/purple-rat-keyboard/src ~/workspace/purple-rat-keyboard/src/keyboard-debug.keystore ~/workspace/purple-rat-keyboard/PurpleRatKeyboard-1.5C.apk`
- **Install:** Douglas's tap — tap `PurpleRatKeyboard-1.5C.apk`, Install (updates 1.5B in place). Nothing was installed by the build.
- **Honest limit:** on-device proof needs Douglas's provider to actually offer inline suggestions. The chain has three links outside this build's control: the device must run Android 11+ (API 30), the focused app/field must support inline autofill, and the selected autofill provider (Edge Canary) must serve inline suggestions to IMEs — **some providers only show a dropdown above the keyboard instead, and some apps never trigger the request at all; that is provider/app behavior, not a build failure.** The static verification (badging, signature, permissions, dex wiring) is complete; the live proof — a sign-in field on the Pixel offering an Edge Canary chip in the rat shelf — happens on Douglas's phone.
- **On-device test round this build wants:** open a sign-in field Douglas's provider knows (a saved-login page in a browser or app) with Purple Rat Keyboard up → watch the spell shelf for provider chips replacing the spell row → tap a chip → the field fills from the provider, keyboard untouched by the value → move to another field → chips gone, spell row back.

---

## v1.5D + Voice Extension 0.1C — Google Voice and Rat Voice together, pack discovery hardened, F9 closed (Mon Dec 1, 2026, ~2:05 PM CST "make it so all")

The paired build Douglas ordered Dec 1 (~12:03 PM: "we need googlr voice and rst vic voce on the keyboatd together"; authorized ~2:05 PM). Host **1.5C → 1.5D** (versionCode 10), Voice Extension **0.1B → 0.1C** (versionCode 4). Same packages, same keystore, both install as updates in place. Gemini was consulted first per the standing Android rule (free API lane): her package-visibility answer named the root cause below, and her recognizer answer (bind Google's service via `createSpeechRecognizer(Context, ComponentName)`, component discovered from `Settings.Secure`) is the shape the pack implements.

### 1. Pack-discovery hardening — the "packs found: 0" root cause, found and fixed

Douglas's Dec 1 screenshot showed Themes & Packs reading **"packs found: 0"** with the Voice Extension installed. Root cause, verified in source and against Android's rules: **the host manifest carried no `<queries>` declaration.** On Android 11+ (the Pixel runs Android 14/16), package visibility hides every other package from an app that doesn't declare for it — `queryBroadcastReceivers` returns empty AND `getPackageInfo` throws `NameNotFoundException`. That single wall defeated *both* roads: the PackRegistry scan never saw the pack, and the 1.5A known-id direct check — which starts with `getPackageInfo` + the signature gate — failed shut behind the same wall, so even Settings reported the pack through the fallback's failure path. **Fix (host manifest):** a `<queries>` block declaring the two pack intent actions (`com.purplerat.keyboard.FEATURE`, `com.purplerat.keyboard.THEME` — the general road for any future pack) plus the first-party package `com.purplerat.keyboard.voiceext` (the known door). `QUERY_ALL_PACKAGES` was deliberately **not** taken — visibility is scoped to exactly what the registry needs. Verified in the compiled APK: `aapt dump xmltree` shows the `queries` element with both intent actions and the package entry. The signature gate, contract gates, and descriptor parsing are unchanged — they were never the failure.

### 2. Google Voice and Rat Voice on the keyboard together

- **New top-bar button: "G Voice"**, beside the existing **🎤 Voice** (Rat Voice) button — bar is now **[🎤🐀] [Muse] [☆] [🦆] [🎤 Voice] [G Voice] [G]**, same 44dp bar height, G still at the right edge. Key geometry everywhere is **byte-for-byte v1.5C's** — no key shrank, no spacing tightened (Douglas's feel bar, Dec 1).
- **The engine channel:** both voice buttons switch to the Voice Extension panel via the unchanged §4.3 logic — no app-switch, no "OK Google" detour — but each first sends a **one-shot engine order**: an explicit broadcast to the pack's new `EngineReceiver`, protected by the signature-level `PACK_IPC` permission (only house-signed apps can deliver to it at all; the host holds its own defined permission, the pack holds it by the shared certificate). Rat Voice orders `rat`, G Voice orders `google`. The order governs only the session the button summoned; the 🎤🐀 mic sends no order, so the pack's standing picker choice governs it, exactly as shipped before.
- **Voice Extension 0.1C — the engine picker:** a **Speech engine** section at the top of the pack's settings: **Rat Voice — on-device recognizer** (the standing default; 0.1's on-device-first behavior, still gated by Prefer offline) or **Google Voice — Google's speech service**. The Google engine binds the device's default recognition service **by component** inside the panel — the component read from `Settings.Secure "voice_recognition_service"` (Google's service in the Google app on the Pixel), via the API 26+ `createSpeechRecognizer(Context, ComponentName)`; any failure falls back to the plain default recognizer, which on a Pixel is that same service by the platform's own road. Prefer-offline is never requested for the Google engine. The panel's status line names the running engine ("Listening… tap the mic to pause (Google Voice)"), and the one-shot order is cleared when the session ends (`onFinishInputView`), so it never leaks into the next session. The Advanced block now reports the engine and the resolved default-service component.

### 3. F9 closed — the settings title tells the truth

Host `MainActivity`'s painted title hardcoded **"v1.5"** through three builds. It now reads the version from `PackageInfo` ("🐀 Purple Rat Keyboard v1.5D"), as does the pack's settings title — no painted version strings remain in the family. The host settings body text names both voice buttons, and the Voice section's not-installed line names the current pack APK (0.1C, was 0.1A).

### Version, signing, verification

- **Host:** versionCode 10, versionName 1.5D. **APK:** `PurpleRatKeyboard-1.5D.apk` (beside this README), **41,726 bytes** (the same byte count as 1.5–1.5C a fifth time — identity is the versionCode-10 badging, the new sha, and the dex contents), sha256 `b199feee89aa6d400b3c3f5aa746d32dc18d186b9b73a1f348ff598dee4c7656`. Receipt `PurpleRatKeyboard-1.5D-receipt.txt`: **PASS** — cert `ed4e81dd939c64b0af6916523cecbf61725c69755328768d148e48e88c32fa68`, permissions RECORD_AUDIO + VIBRATE (the `<queries>` block is a visibility declaration, not a permission), **INTERNET count 0**. Dex carries `ACTION_SET_ENGINE`, the `SET_ENGINE` action string, and the "G Voice" button.
- **Extension:** versionCode 4, versionName 0.1C, minSdk 23. **APK:** `voiceext/PurpleRatVoiceExtension-0.1C.apk`, **29,307 bytes**, sha256 `f8682151985d6aebc7fa57d98b2e38a7fd064e9ab2d3706b56d45702eabb2b5f`. Receipt `voiceext/PurpleRatVoiceExtension-0.1C-receipt.txt`: **PASS** — same house cert, permissions **RECORD_AUDIO only, INTERNET count 0**. Compiled manifest carries the `EngineReceiver` with the PACK_IPC permission and the `SET_ENGINE` action; dex carries `EngineReceiver`, `engine_once`, and `voice_recognition_service`.
- **Shipped artifacts untouched:** 1.5C (`dcaf85f9…`) and 0.1B (`6cad5370…`) hashes re-verified unchanged after this build — old-with-new, new files beside them.
- **Build commands:** `bash ~/workspace/tools/build-apk.sh ~/workspace/purple-rat-keyboard/src ~/workspace/purple-rat-keyboard/src/keyboard-debug.keystore ~/workspace/purple-rat-keyboard/PurpleRatKeyboard-1.5D.apk` and the same shape with `voiceext/src` → `voiceext/PurpleRatVoiceExtension-0.1C.apk`. (Build notes: three first attempts stopped on XML comments containing `--`, one per file, reworded — the same trap the 0.1B build hit; and the host's first compile stopped on literal emoji in a javadoc comment, since this javac reads US-ASCII — the comment now uses words, matching the file's escape discipline.)
- **Install:** Douglas's taps — install 0.1C (updates 0.1B), install 1.5D (updates 1.5C). Nothing was installed by the build.
- **Honest limit (unchanged in kind):** everything static is verified above; the live proofs happen on Douglas's phone: Settings → Themes & Packs should now read **packs found: 1** with the Voice Extension listed; 🎤 Voice opens the panel running Rat Voice; **G Voice** opens the same panel running Google Voice, words landing in the field without leaving the app; the pack's engine picker holds between sessions while a button's order lasts only its own session.
- **On-device test round this build wants:** install both → keyboard Settings → Themes & Packs shows the Voice Extension (packs found: 1) → Voice section reads "installed and ENABLED ✓ — found" by the registry road → tap 🎤 Voice → panel listens as Rat Voice → Done → tap **G Voice** → panel listens as Google Voice → open the Purple Rat Voice app → Speech engine picker shows the standing choice → flip it → the 🎤🐀 mic now follows the picker.
