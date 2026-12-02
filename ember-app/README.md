© purple-rat@muse.ai
**Copyright — Douglas Roy Schoonover**

# Ember App — v0.1

**Direction (Douglas's word, Nov 28, 2026):** this is a **companion app in Gemini's shape with Ember as the assistant inside it** — a separate assistant app that adds functionality beside what Ember already has. It is not a replacement for Gemini or for any of Ember's existing lanes, it contains no Google/Gemini code, and nobody rides silently inside it: every lane that gets wired in later will be labeled with its own name, because in this house each AI keeps its own identity.

## What v0.1 is
- A single-activity, chat-shaped shell: 🐀💜 sign, signs first and last, a message box, and three labeled buttons.
- **Ask the Herd** — placeholder note for Ember's local Ollama lane (not wired yet).
- **Gemini Lane** — labeled placeholder door (nothing silent, nothing sent).
- **Termux Commands** — shows Douglas's XFCE command set as selectable text and copies it to the clipboard.
- Original code only (Ember's own), built with the house hand-rolled pipeline (`~/workspace/tools/build-apk.sh`).

## Target and security shape
- **Target device:** Douglas's BLU B130DL (BLU View 2, Android 10, 2 GB RAM) — the oldest phone sets the floor; if it runs there, it runs everywhere in the house.
- `minSdkVersion 29` (Android 10), `targetSdkVersion 30`.
- **No permissions at all in the manifest — no INTERNET** (house security doctrine for v0.1).
- Package: `com.purplerat.ember` (house naming pattern, beside `com.purplerat.webkit`).

## Signing
- App-line key: `src/ember-debug.keystore`, alias `androiddebugkey`, standard debug passwords — generated Nov 28, 2026. Never lose it: Android only accepts updates signed with the same key.

## Build
```bash
bash ~/workspace/tools/build-apk.sh ~/workspace/ember-app/src \
  ~/workspace/ember-app/src/ember-debug.keystore \
  ~/workspace/ember-app/out/Ember-debug.apk
```

## Not done, on purpose
- Nothing is installed to any device by the build. Sideloading is Douglas's tap, when he says so.
- The Gemini app's own compatibility on the B130DL is a separate research thread (official Gemini app floor: Android 9/10+ and 2 GB RAM, no Android Go — the BLU sits exactly on that floor).
