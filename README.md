<p align="center">
  <img src="C:\Users\levin\Downloads\OnBoardAPK\hero-keyboard.jpg" alt="OnBoard Flow minimal isometric keyboard illustration" width="100%" />
</p>

<h1 align="center">OnBoard Flow</h1>

<p align="center">
  A fast, distraction-free Android keyboard that doubles as a wireless keyboard &amp; trackpad for your Windows PC.
</p>

---

## Why I built this

I wanted a keyboard that feels quick under your thumbs, stays out of your way until you actually need extra tools, and doesn't make you fight autocorrect or dig through menus just to move a cursor or send a quick line to your laptop.

So **OnBoard Flow** keeps the everyday typing experience dead simple — clean flat keys, zero visual clutter, and gestures that do what you expect — while tucking clipboard history, emoji search, Paste-to-Type, and Windows remote typing right where your thumb already is.

---

## Phone to PC, without the fuss

<p align="center">
  <img src="C:\Users\levin\Downloads\OnBoardAPK\remote-sync.jpg" alt="Typing and syncing smoothly from Android phone to Windows laptop" width="100%" />
</p>

Connect your Android phone to the **OnBoard Flow Windows receiver** over the same Wi-Fi network, mobile hotspot, USB tethering, or Bluetooth:

- **Instant 4-digit PIN pairing** — match the PIN shown on your PC and you're linked right away.
- **Live low-latency typing** — keystrokes, Enter, Backspace, and word deletions stream over a persistent socket (`TCP_NODELAY`) directly into Windows via `SendInput`.
- **Laptop-only Mouse Cursor & Trackpad** — moves the Windows pointer with one finger, scrolls smoothly up/down with two fingers, and offers Left/Right Click. Stays disabled when you're just using your phone standalone.
- **Trusted devices only** — saves paired devices locally, rate-limits wrong PIN attempts, and keeps the session open until you manually turn it off.

---

## Everyday tools tucked right into the keyboard

<p align="center">
  <img src="C:\Users\levin\Downloads\OnBoardAPK\clipboard-tools.jpg" alt="Smart clipboard, Paste-to-Type, quick adjustments, and emoji picker" width="100%" />
</p>

- **Collapsible top-stacked toolbar** — starts completely hidden (`^`) every time you open the keyboard so you get maximum screen space. Tap `^` to reveal the icon-only **Clipboard**, labeled **Paste-to-Type**, and icon-only **Settings (`•••`)** bar right above the suggestion strip; tap `v` to tuck it back away.
- **Compact grid Clipboard (2-hour history)** — shows copied text snippets and recent photos/screenshots in a clean scrollable grid with instant thumbnail sync and a one-tap back button.
- **Paste-to-Type** — paste longer text once and let the keyboard type it out character by character at your chosen speed and delay.
- **Instant Emoji Picker & Search** — preloads on a background thread so opening the panel feels instant. Includes smooth horizontal paging between categories, append-only **Recently Used** emojis that never jump around, single-tap emoji backspace, and an inline **Search emojis** bar indexing **400** CLDR names & shortcuts.
- **Smart suggestions & personal dictionary** — ships with English + Manglish chat dictionaries, auto-learns words you type 3+ times, adds an auto-space when you tap a suggestion, and gives you a one-time Backspace undo if autocorrect changes something you didn't want.

---

## Built for speed and accuracy

- **Five flat, borderless classic themes** (no outlines, no elevation, clean blank spacebar):
  - **Obsidian Black** *(default)*
  - **Heritage Forest Green**
  - **Midnight Navy**
  - **Burgundy Wine**
  - **Warm Espresso**
- **Nine switchable keyboard fonts** — Roboto, Bebas Neue, Ubuntu, Lora, Archivo Black, Ga Maamli, Barlow Condensed, Lobster Two, and Kenia (applies only to the keyboard, never your companion app UI).
- **Zero-drop fast typing** — commits every tap immediately on the UI thread with atomic batched word replacements (`beginBatchEdit` / `endBatchEdit`), pre-cached haptics/sound, and invisible edge hit-target boosts so rapid two-thumb typing never drops a word.
- **Natural gestures**:
  - **Hold Spacebar** → slide smoothly inside the active text box to move the cursor (never pops up the system keyboard switcher).
  - **Swipe right-to-left (±40°)** → deletes **exactly one word** per stroke while keeping the trailing space clean.
  - **Swipe left-to-right (±40°)** → brings the last deleted word right back.
- **Auto-space after `.`** (with smart guards so decimals like `3.14`, emails, and URLs stay untouched) and **first-letter auto-capitalize** on empty text fields.
- **Dedicated numeric keypad** — automatically switches to a flat `0–9` keypad on `TYPE_CLASS_NUMBER` fields (like payment/amount boxes) with suggestions and word-swipe turned off.
- **Split landscape layout** — separates automatically into left and right thumb clusters with a touch-pass-through center gap when you rotate your phone.

---

## Project layout

```text
onboard/
├── android/                  # Native Android IME & companion shell
│   └── app/src/main/
│       ├── assets/           # Dictionaries, emojis.json, emoji_keywords.json
│       ├── java/com/onboardflow/keyboard/
│       │   ├── OnBoardFlowImeService.java
│       │   ├── RemoteTypingService.java
│       │   ├── DictionaryRegistry.java
│       │   ├── LearnedWordsDbHelper.java
│       │   └── LinkFlowBridgeClient.java
│       └── res/xml/          # Strict scoped FileProvider paths & IME metadata
├── electron/                 # Windows desktop receiver & Win32 input bridge
│   ├── main.cjs
│   ├── preload.cjs
│   └── OnBoardInputBridge.cs
├── src/                      # Companion app UI (React + TypeScript)
└── docs/images/              # README line-art illustrations
```

---

## Getting started

### Android (APK)

```bash
cd android
./gradlew :app:testDebugUnitTest :app:assembleDebug :app:assembleRelease
```

- Debug APK output: `android/app/build/outputs/apk/debug/app-debug.apk`
- Release APK output: `android/app/build/outputs/apk/release/app-release-unsigned.apk`

After installing, open **OnBoard Flow** → tap **Enable Keyboard** → enable **OnBoard Flow** in Android's system keyboard settings, and you're ready to type.

### Windows Receiver (Companion App)

```bash
npm install
npm run build
```

Run the Electron desktop receiver (`electron/main.cjs`), flip the **Connect** switch ON, and pair from your Android phone using the 4-digit PIN (TCP `47821` / UDP discovery `47822`).

---

## Privacy & security

- Typed text is never logged in release builds.
- Local learned words and clipboard previews stay strictly on your device.
- Android `FileProvider` is locked down (`exported="false"`, scoped strictly to `ob_clip_previews/`).
- Remote desktop sessions require explicit PIN pairing with per-session tokens and wrong-PIN lockout protection.

---

## License

Add your preferred license here (e.g. MIT) before publishing publicly.
