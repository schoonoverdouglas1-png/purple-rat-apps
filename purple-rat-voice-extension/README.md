# Purple Rat Voice Extension v0.1

© purple-rat@muse.ai
**Copyright — Douglas Roy Schoonover**

Stage 3 of the Purple Rat Keyboard's Extension Architecture: the first **feature pack**, serving contract verb **`voice_input`**. Ordered by Douglas Nov 28, 2026 (design §4), built Sun Nov 29, 2026, ~12:36 AM CST order, alongside host keyboard v1.5.

- **Package:** `com.purplerat.keyboard.voiceext`
- **Version:** 0.1 (versionCode 1)
- **APK:** `PurpleRatVoiceExtension-0.1.apk` (beside this README), **21,183 bytes**, sha256 `bc2d07e40feccf0e0bf30088d87f636bc09d719427f771204f0a2fe7473d0ea2` — full receipt in `PurpleRatVoiceExtension-0.1-receipt.txt` beside it (verdict PASS).
- **minSdk / targetSdk:** 21 / 30
- **Signing:** the house keystore (`../src/keyboard-debug.keystore`, alias `androiddebugkey`, cert SHA-256 `ed4e81dd939c64b0af6916523cecbf61725c69755328768d148e48e88c32fa68`) — the same key as the host, which is what lets it pass the host's signature gate.
- **Permissions:** `RECORD_AUDIO` only. **NO INTERNET** — the receipt's INTERNET count is 0.

## What it is

A minimal companion input method, **"Purple Rat Voice."** Its input view is a listening panel: a big 🎤🐀 affordance, a status line, the live partial text, and **Done** / **Cancel** buttons.

Why an IME at all (design §4.1): Android gives an `InputConnection` only to the *active* input method, so the only way an extension's words land in the field *as typing* is for the extension to be the active IME while speaking — the same shape Google Voice Typing uses.

## How it works

1. **It runs the recognizer itself.** `PurpleRatVoice` (an `InputMethodService`) drives `android.speech.SpeechRecognizer`. It prefers **on-device recognition** (`createOnDeviceSpeechRecognizer`, API 31+) when the device offers it, and falls back to the standard recognizer otherwise. (The house toolchain compiles against android-30, so the API-31 entry points are reached by reflection, guarded by an SDK check — on older devices the standard recognizer is used.)
2. **Text flow:** partial results are set as *composing text* in the field (and mirrored on the panel), so words appear as Douglas talks; the final result is committed, replacing the composing text.
3. **Switch-back:** on **Done**, on a finished utterance, or on a silence timeout / no-match (any partial heard is committed first), the panel switches **back to the Purple Rat Keyboard** via `InputMethodManager.setInputMethod(token, "com.purplerat.keyboard/.PurpleRatKeyboard")` — the host's explicit IME id, never `switchToNextInputMethod`. **Cancel** discards uncommitted composing text and switches back too. If the host is somehow not in the enabled-IME list, the fallback is `showInputMethodPicker()` — Douglas is never stranded on a listening panel.
4. **Errors are named, not silent:** no recognizer on the device, recognizer busy, and missing microphone permission each leave a plain status line on the panel (the permission case points at this pack's own app, which has a grant button).

## How the host finds it (the pack contract)

Exactly per design §1.1/§1.2/§3, the same face every pack presents:

- A `BroadcastReceiver` (`.FeatureAnnouncer`, exported, no permission — it only *announces*) answering intent action **`com.purplerat.keyboard.FEATURE`**, with meta-data `com.purplerat.keyboard.feature` → `@xml/purplerat_feature`.
- The **descriptor** (`res/xml/purplerat_feature.xml`): `<feature id="65075295-1208-4441-9a87-bcecaf9ae432" name="@string/feature_name" desc="@string/feature_desc" verb="voice_input" activity="com.purplerat.keyboard.voiceext/.MainActivity" minHostVersionCode="5" />`. The GUID was generated once for this pack and is never reused.
- **Application meta-data:** `com.purplerat.pack.api = 1` (integer), `com.purplerat.pack.minHostVersionCode = 5` (integer — so it also lists under host v1.4's registry display; the host that *consumes* it is v1.5, versionCode 6), `com.purplerat.pack.id` = the same GUID.
- The host applies its gates in order — signature (must equal the house cert, checked before any resource is read) → contract api → min-host — then parses the descriptor through this pack's resources. **No code from this pack is ever loaded by the host**; the pack's own service does its own work in its own process.

Verified statically at build time (this VM has no Android runtime): `aapt dump xmltree` on the built APK shows the two integer meta-data values compiled as type `0x10` (so the host's `getInt` gates read them), the receiver + FEATURE action + descriptor resource reference present, and the descriptor itself parsing with the right id / verb / activity / minHost.

## The enable step (Douglas's tap — the honest part)

**No app can enable another input method.** That toggle is always the user's, in Android's own settings. So:

1. Install host **PurpleRatKeyboard-1.5.apk** (updates v1.4 in place) and **PurpleRatVoiceExtension-0.1.apk** (new install).
2. Open the **Purple Rat Voice** app → **Enable Purple Rat Voice (Android settings)** → turn ON **Purple Rat Voice** in Android's list. (The host keyboard's settings screen has the same door in its new Voice section.)
3. In the same app, tap **Grant microphone permission** if the state line says it isn't granted yet.
4. Done — forever. From then on: tap 🎤🐀 (or the 🎤 Voice button beside G, or page two's Voice button) on the rat keyboard → listening panel → speak → Done/pause → rat keyboard back.

## Honest limits

- **The live loop is unproven until it runs on Douglas's phone.** PackageManager, the IME switch, and the recognizer cannot execute on this build VM; everything above the static layer (descriptor parse, signature, badging, permissions) is verified, and the switch-to/switch-back loop + recognizer behavior get their proof in the first on-device test round.
- **Recognition quality and network behavior belong to the device's recognizer**, not this APK: where the system recognizer itself uses a network service, that is the recognizer's property. This APK holds no INTERNET permission and cannot phone home; on devices offering on-device recognition, it prefers it.
- `minHostVersionCode = 5` means host v1.4 will *list* this pack (and its page-two feature button will launch this pack's info activity), but only v1.5's mic logic switches to the voice IME — by design (§3.3/§4.3 landed in v1.5).

## Build again

```
export JAVA_HOME=~/workspace/tools/jdk
bash ~/workspace/tools/build-apk.sh \
  ~/workspace/purple-rat-keyboard/voiceext/src \
  ~/workspace/purple-rat-keyboard/src/keyboard-debug.keystore \
  ~/workspace/purple-rat-keyboard/voiceext/PurpleRatVoiceExtension-0.1.apk
```

---
**Copyright — Douglas Roy Schoonover**

---

## v0.1A — Google-anatomy panel, tap-to-stop, tap-to-start, mirrored settings (Sun Nov 29, 2026)

Sub-revision under Douglas's letter-suffix versioning, authorized ~1:55 AM CST alongside host **v1.5A** (whose known-id direct-switch fallback is the other half of the accessibility fix). Same package, same keystore, same contract face (GUID, `pack.api=1`, `minHostVersionCode=5`) — installs as an update in place over 0.1.

- **Version:** 0.1A (versionCode 2) · **APK:** `PurpleRatVoiceExtension-0.1A.apk` (beside this README), **25,279 bytes**, sha256 `ead0fc4ff2aac1a2285b11fa0c7758c113ee51d029960ee5ff733843fc7852ea` — receipt `PurpleRatVoiceExtension-0.1A-receipt.txt`, verdict **PASS**, signer cert `ed4e81dd…`, permissions **RECORD_AUDIO only, INTERNET count 0**.

### What changed

1. **The panel is Google's anatomy now** (Douglas's screenshot order: "emulate these buttons somehow"): a plain **state line on top**; a center row with a **⚙ settings gear** at the left (opens this app's settings screen), **one big round mic (96dp) in the center as the on/off**, and a **⌫ delete-last-word key** at the right (composing partial first, then committed text before the cursor, via the InputConnection). The **Done / Cancel row stays beneath** — Douglas asked for those explicitly; Google's panel lacking them is Google's gap, not ours.
2. **Tap-to-stop with a visible listening state:** tapping the big mic while listening stops the recognizer and **commits what stands**, leaving the panel up and paused ("Paused — tap the mic to speak"); the mic's face is bright accent while listening and deep purple at rest, and the state line names the state in words ("Listening… tap the mic to pause").
3. **Tap-to-start mode:** a settings toggle — ON, the panel opens silent and hears only when the mic is tapped. Default OFF: auto-listen (0.1's behavior) stays the default.
4. **The mirrored settings** (this app's screen; the panel reads them via the new `VoicePrefs` at every listen): **Block offensive words** (default ON, as in his Google screenshot) wired to the recognizer's prefer-offensive-words extra (passed by its string key — the constant is not in the android-30 SDK surface this house compiles against); **Primary language** spinner (12 choices) replacing 0.1's hardcoded `EXTRA_LANGUAGE="en-US"`, feeding `EXTRA_LANGUAGE` + `EXTRA_LANGUAGE_PREFERENCE`; **Prefer offline recognition** (default ON = 0.1's on-device-first behavior) gating the on-device recognizer choice and passed as `EXTRA_PREFER_OFFLINE`; **Manage offline languages** as an honest link-out to Google's own voice settings — Speech Services owns the downloads, and this screen says so in the open, with a read-only **Advanced** block (recognizer in use, on-device availability, primary language, downloaded languages marked [GAP] — not readable from another app).

### Build again

```
export JAVA_HOME=~/workspace/tools/jdk
bash ~/workspace/tools/build-apk.sh \
  ~/workspace/purple-rat-keyboard/voiceext/src \
  ~/workspace/purple-rat-keyboard/src/keyboard-debug.keystore \
  ~/workspace/purple-rat-keyboard/voiceext/PurpleRatVoiceExtension-0.1A.apk
```

**Honest limit, same as 0.1:** the live loop (pause/resume feel, delete against real fields, the gear's hop to settings) is proven on Douglas's phone, not on this VM; everything static is verified above.

---

## v0.1B — stay-and-listen, pause-on-delete, partial hygiene, honest minSdk (Mon Nov 30, 2026)

Sub-revision under Douglas's letter-suffix versioning, built alongside host **v1.5B** under his ~9:19 PM CST "Build away and upgrades pkgs" order. It carries this package's four fixes from the Nov 30, 2026 keyboard assessment (`~/workspace/your_files/Keyboard Assessment — Ember's Read with Gemini's Inspection (2026-11-30).md`). Same package, same keystore, same contract face (GUID, `pack.api=1`, `minHostVersionCode=5`) — installs as an update in place over 0.1A.

- **Version:** 0.1B (versionCode 3) · **minSdk/targetSdk:** 23/30 · **APK:** `PurpleRatVoiceExtension-0.1B.apk` (beside this README), **25,211 bytes**, sha256 `6cad537050051d61e015e93e773779baa86a1746bc894976f9bf47c69de9f43d` — receipt `PurpleRatVoiceExtension-0.1B-receipt.txt`, verdict **PASS**, signer cert `ed4e81dd…`, permissions **RECORD_AUDIO only, INTERNET count 0**, no new permissions.

### What changed

1. **Stay and listen (F3):** a new settings toggle (default OFF — the shipped one-utterance-then-home behavior stays the default, old-with-new). ON: `onResults` commits the phrase and immediately starts listening for the next one instead of switching back; the standing partial is cleared between phrases, and **Done remains the exit** (Cancel and the silence/no-match error paths also still go home). Wired through `VoicePrefs` (`stay_and_listen`) and a toggle in this app's settings screen, beside Tap to start.
2. **Pause-on-delete (F4):** tapping ⌫ while the recognizer is live now pauses the session first (`stopRecognizer` + the "Paused — tap the mic to speak" state), then makes the edit — before, the next partial result overwrote the deletion with the recognizer's full hypothesis, deleted word included. The assessment's chosen shape; the key now holds its deletion mid-listen by making the listen stop.
3. **Partial hygiene (F5):** `startListening` clears `lastPartial` and the partial view at session start. Closes the narrow double-commit edge: a partial left standing by a panel-staying error could previously be committed a second time by a later pause.
4. **Honest minSdk (F6):** manifest minSdk 21 → 23. The settings screen calls `checkSelfPermission` / `requestPermissions` (API 23+) unguarded; the declared floor now matches what the code requires. No effect on Douglas's phones (both far newer); it honors the old-device doctrine by not promising 21–22 devices a screen that would throw.
5. **Painted title:** the settings screen now reads "Purple Rat Voice v0.1B" (it read v0.1A in the 0.1A build — correct then, updated now).

### Build again

```bash
export JAVA_HOME=~/workspace/tools/jdk
bash ~/workspace/tools/build-apk.sh \
  ~/workspace/purple-rat-keyboard/voiceext/src \
  ~/workspace/purple-rat-keyboard/src/keyboard-debug.keystore \
  ~/workspace/purple-rat-keyboard/voiceext/PurpleRatVoiceExtension-0.1B.apk
```

**Honest limit, same as always:** stay-and-listen's feel, the held deletion, and the phrase-to-phrase rhythm are proven on Douglas's phone, not on this VM; everything static is verified above.

---

## v0.1C — the engine picker: Rat Voice and Google Voice in one panel (Mon Dec 1, 2026)

Built alongside host **v1.5D** under Douglas's Dec 1 orders ("we need googlr voice and rst vic voce on the keyboatd together" → "make it so all", ~2:05 PM CST). Same package, same keystore, same contract face (GUID, `pack.api=1`, `minHostVersionCode=5`) — installs as an update in place over 0.1B. Full paired record in the host README's v1.5D section.

- **Version:** 0.1C (versionCode 4) · **minSdk/targetSdk:** 23/30 · **APK:** `PurpleRatVoiceExtension-0.1C.apk` (beside this README), **29,307 bytes**, sha256 `f8682151985d6aebc7fa57d98b2e38a7fd064e9ab2d3706b56d45702eabb2b5f` — receipt `PurpleRatVoiceExtension-0.1C-receipt.txt`, verdict **PASS**, signer cert `ed4e81dd…`, permissions **RECORD_AUDIO only, INTERNET count 0**, no new permissions.

### What changed

1. **The engine picker (this app's settings, new "Speech engine" section):** **Rat Voice — on-device recognizer** (default; the on-device-first behavior since 0.1, still gated by Prefer offline) or **Google Voice — Google's speech service**. The choice is the panel's standing engine (`VoicePrefs.KEY_ENGINE`).
2. **Google's engine, inside the panel:** for the Google engine the panel binds the device's default recognition service **by component** — read from `Settings.Secure "voice_recognition_service"` (on the Pixel: Google's service in the Google app) — via the API 26+ `SpeechRecognizer.createSpeechRecognizer(Context, ComponentName)`. Fallbacks, in order: the plain default recognizer (the same Google service by the platform's own road on a Pixel). No app-switch, no "OK Google" detour: words land through this panel's own InputConnection, Done still goes home. Prefer-offline is never requested for the Google engine. Gemini's consult (standing Android rule) confirmed the component-binding shape and the Settings.Secure discovery; her internal class-name guess for Google's service was NOT hardcoded — the component is read from the device, so it stays right when Google moves its own furniture.
3. **The engine channel (`EngineReceiver`, new):** the host keyboard's 🎤 Voice / G Voice buttons order an engine for the session they summon, via an explicit broadcast the host sends before switching. The receiver is exported but protected by the host's signature-level `PACK_IPC` permission — only house-signed apps can deliver to it. The order is stored as a **one-shot** (`KEY_ENGINE_ONCE`): the panel applies it at session start, names the running engine on its status line, and clears it when the session ends. The 🎤🐀 mic sends no order, so the picker governs it.
4. **Painted title, same F9 fix as the host:** the settings title reads the version from `PackageInfo` — no hardcoded version strings remain in the family.
5. **Advanced block:** now reports the standing engine, the recognizer shape it implies, and the resolved default recognition service component (or names the gap when Settings.Secure leaves it unset).

### Build again

```bash
export JAVA_HOME=~/workspace/tools/jdk
bash ~/workspace/tools/build-apk.sh \
  ~/workspace/purple-rat-keyboard/voiceext/src \
  ~/workspace/purple-rat-keyboard/src/keyboard-debug.keystore \
  ~/workspace/purple-rat-keyboard/voiceext/PurpleRatVoiceExtension-0.1C.apk
```

**Honest limit, same as always:** the Google binding's live behavior — whether the Pixel's default service accepts the component bind from this panel, and how its results feel against the on-device engine — is proven on Douglas's phone, not on this VM; everything static (manifest receiver + permission, dex wiring, badging, signature) is verified above.
