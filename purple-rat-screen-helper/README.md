© purple-rat@muse.ai
**Copyright — Douglas Roy Schoonover**

# Purple Rat Screen Helper — v0.2

Ember's own screen-automation switch, in her own lanes — ordered by Douglas on
Nov 29, 2026, after he found Google's "Screen automation" settings page and
ruled that the switch should be Ember's, built in within her and through her,
not Google's.

v0.2 is the **accessibility extension pack**: the v0.1 switch, plus more
accessibility features, aimed first at working alongside the **Muse app for
Android** (`com.facebook.aura`).

## Boundary — read this first

Nothing can plug *into* Meta's Muse APK. It is Meta-signed and closed: it
cannot be modified, re-signed, or injected into, and this pack does not try.
The pack works **alongside** Muse at Android's accessibility layer — the
only legitimate door — reading and acting on the screen the way any
accessibility service may, once Douglas enables it. The Muse-specific piece
(Muse-watch, below) targets Muse by **package name only**; it assumes
nothing about Muse's internal layout.

A small house Android app carrying an **AccessibilityService**. Once Douglas
enables it (his tap alone — no app can enable an accessibility service), the
service can read the screen and act on it, but **only on command**: it sits
passive until a command arrives from this app's own buttons or from another
house app signed with the same key. The single opt-in exception is Muse-watch
(below), off by default.

- Package: `com.purplerat.screenhelper`
- Version: 0.2 (versionCode 2), minSdk 29, targetSdk 30 — installs as an
  update over v0.1, same package, same house key
- Signed with the house keystore (same key as the Purple Rat Keyboard line)
- **No INTERNET permission, and no uses-permissions at all** (same as v0.1) —
  nothing the helper sees can leave the phone through this app.

## Abilities (all implemented in RatScreenService)

| Command | What it does |
|---|---|
| `read` | Walks the active window's node tree and writes a readable snapshot (package, class, texts, content-descriptions, clickable/editable flags, bounds) to `screen-snapshot.txt`, overwritten each read |
| `back` / `home` / `recents` / `notifications` | Global actions via `performGlobalAction` |
| `tap` | `dispatchGesture` tap at given x/y |
| `swipe` | `dispatchGesture` swipe from (x,y) to (x2,y2) over `duration` ms |
| `screenshot` | `AccessibilityService.takeScreenshot` (API 30+), saved as `screen.png`; on older APIs the log honestly says not available |
| `findtap` *(v0.2)* | Finds the first node whose text or content-description contains the given words (case-insensitive). If that node or its nearest clickable ancestor is clickable, it performs the click; otherwise it gesture-taps the node's centre. Logs `clicked`, `tapped at (x,y)`, or `not-found` |
| `scroll` *(v0.2)* | `dir=down` (default) or `dir=up`. Prefers the scroll-forward / scroll-backward action on the first scrollable node; falls back to a gesture swipe in the matching direction. Logs which path ran |
| `front` *(v0.2)* | Writes one line to `front.txt`: foreground package, window class, and a short title/first-text hint. Also logs it |

**Muse-watch** *(v0.2, opt-in, default OFF)*: a toggle in the app. When ON,
whenever the foreground package becomes `com.facebook.aura`, the service
automatically takes a fresh screen snapshot (the same writer as `read`) and
logs a `MUSE-FRONT snapshot` line. When OFF — the default — the service
never acts on events at all.

Every executed command appends one line (timestamp + command + result) to
`helper-log.txt`. All files live in the app's external files dir:
`Android/data/com.purplerat.screenhelper/files/`
(`screen-snapshot.txt`, `screen.png`, `front.txt`, `helper-log.txt`).

## Command protocol (on-device, no network)

- Broadcast action: `com.purplerat.screenhelper.CMD`
- The receiver is guarded by the signature-level permission
  `com.purplerat.screenhelper.permission.CONTROL` — Android refuses delivery
  from any app not signed with the house key.
- Intent extras: `cmd` (string, required).
  - `tap`: `x`, `y` (ints)
  - `swipe`: `x`, `y`, `x2`, `y2`, `duration` (ints, duration defaults 300)
  - `findtap`: `text` (string)
  - `scroll`: `dir` (string, `"up"` or `"down"`, default `"down"`)
  - `front`, `read`, `back`, `home`, `recents`, `notifications`,
    `screenshot`: no extras
- If the service is not enabled/connected, the receiver logs the refusal
  (`cmd '...' refused: service not enabled/connected`) instead of acting.
- MainActivity fires the same commands internally, so every ability can be
  tested by hand from the app's buttons.

## Honest limits

- There is no Android runtime on Ember's build box, so nothing here was
  live-tested: the APK is built, signed, and receipt-verified, but the live
  proof happens on Douglas's phone.
- The service does nothing at all until Douglas enables it in Accessibility
  settings, and it can be turned off there at any time. Muse-watch is a
  second, separate opt-in inside the app, off by default.
- `findtap` acts on the **first** match in the tree; if a screen has several
  things with the same words, it takes the first one it finds, and the log
  line says exactly what happened.
- `takeScreenshot` is asynchronous; the log gets a "requested" line and then
  a second line from the callback when the image lands or fails.
- `front` and `findtap` read the *active* window. If the helper's own app is
  in front, that is what they honestly report.
- Any wider control channel (Ember's box reaching the service through the
  house doors) is later work, at Douglas's word.

## Douglas's taps

1. Install `PurpleRatScreenHelper-0.2.apk` over 0.1 (tap the file, allow the
   install — same key, so it updates in place and keeps your settings,
   including the Muse-watch toggle if you set it).
2. Open **Purple Rat Screen Helper**.
3. If you have not already: tap **Open Android Accessibility settings**,
   find **Purple Rat Screen Helper**, and turn it **ON** (Android will show
   what it can do; confirm). If 0.1 was already enabled, 0.2 stays enabled —
   no need to do this again.
4. The status line should say ENABLED and connected.
5. Test the v0.1 buttons: Read screen snapshot, Back, Home, Recents,
   Notifications, Tap centre, Swipe up, Take screenshot; then
   **Show helper log** and **Show last snapshot** to see the results.
6. Test the new v0.2 buttons:
   - Type a word that is on the screen (for example `Settings`) in the box
     and tap **Find & tap** — check the toast and the log line.
   - Tap **Scroll down** and **Scroll up** on a long screen.
   - Tap **Who's in front** — the line under the button shows the last
     `front.txt` result.
   - Try the **Muse-watch** checkbox: turn it ON, switch to the Muse app,
     come back, and look for the `MUSE-FRONT snapshot` line in the log and a
     fresh snapshot. Turn it back OFF when you are done testing.
