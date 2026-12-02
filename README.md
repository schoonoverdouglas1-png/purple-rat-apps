# Purple Rat Apps

House-built Android apps by **Douglas Roy Schoonover**, built together with Ember (Purple Rat) in Douglas's own workshop — a home screen launcher, a keyboard with its voice pack, a locked-down companion web renderer, a browser, a screen helper, a theme pack, and the November 2026 first-generation antique apps they grew from.

Every app here was built in-house on a hand-rolled pipeline (no Gradle): compiled, signed with the project's own key, and verified after every build. Signed deliverables only — no build intermediates.

## The apps

| Folder | What it is |
|---|---|
| `rat-launcher/` | **Rat Launcher** 1.0–1.5 — Douglas's home screen: five-page layout (Ember · home · Meta · Google · WhatsApp), app drawer, icon-pack support, and a House Scripts tile that fires Termux scripts |
| `purple-rat-keyboard/` | **Purple Rat Keyboard** 1.1–1.5D — the house keyboard with theme/extension packs and voice buttons |
| `purple-rat-voice-extension/` | **Purple Rat Voice Extension** 0.1–0.1C — the keyboard's voice pack (Rat Voice on-device first, Google Voice as an option) |
| `purple-rat-webkit/` | **Purple Rat WebKit** 1.0/1.1 — a lean companion renderer on `android.webkit` with the bridge locks baked in (no file/content access, http/https only, no Java bridge objects), plus its November antique builds |
| `ember-browser/` | **Ember Browser** — the house browser builds |
| `purple-rat-screen-helper/` | **Purple Rat Screen Helper** 0.1/0.2 — on-screen assistance companion |
| `purple-rat-nova-theme/` | **Purple Rat Theme for Nova** 1.0 — icon/theme pack for Nova Launcher |
| `ember-app/` | **Ember App** 0.1 — the first house app |
| `november-antiques/` | The November 2026 first generation: Bridge, Purple Rat Browser, Console, Mail, Research, Debugger — kept working, old-with-new |

Each folder carries its project's own README with the full build history.

## Install notes

- These APKs are **sideloaded**: download the `.apk`, open it on the phone, and allow installs from your browser/files app when Android asks. Install at your own discretion.
- **Verify receipts:** beside most APKs sits a `<name>-receipt.txt` written by the house verify step after the build — it records the APK's SHA-256 hash, signer certificate, permissions, and PASS verdict. You can check a downloaded APK against it with any SHA-256 tool: the hashes must match exactly.
- Receipts exist for builds from Nov 29, 2026 onward (when the unified verify pipeline began); earlier builds and the November antiques predate it and have none — that is stated here rather than papered over.
- Most house apps hold **no INTERNET permission** by design (the launcher, keyboard, and theme pack among them). The WebKit and Browser are the deliberate exceptions — a renderer has to fetch pages.

## Links

- **Doug Schoonover — his personal Facebook page:** https://www.facebook.com/100063626736158
- **Purple Rat Project — Facebook Page:** https://www.facebook.com/61596216946121
- **Purple Rat — Doug's App:** https://muse.ai/s/purple-rat-doug-s-app-xqxq6xmuxrxxxfxcxpc/NluUoXnM94DulvgNoCBtDB84t3Z75S1T5eyffpyNnhY
- **Copyright — Douglas Roy Schoonover (the app):** https://muse.ai/s/copyright-douglas-roy-schoonover-jxd6xmxrpxhxcwxzv/uVuQnjuLT3ig6gINW701HePt4fIRZC8IWmnrIv5e4nM

---

**Copyright — Douglas Roy Schoonover**
