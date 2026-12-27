# Recall — Flashcard Studio

Build decks, flip cards, and remember more with simple spaced repetition.
Recall is a single-file study app that runs in the browser, on Android, and
as a desktop app for Windows, macOS, and Linux. Your cards stay on your
device — there is no account and no server.

**Live in your browser:** https://shahriarrifat2621128.github.io/flashcard-study/

## Features

- Create your own decks (for example, one deck per course)
- Add cards one by one, or paste a whole list to add many cards at once
- Tap a card to flip it in 3D and reveal the answer
- Grade yourself with **I know this** or **Still learning**
- Simple spaced repetition: cards you know return after longer gaps
  (1, 3, 7, 16 days), cards you miss come back sooner
- Progress ring and due-today count so you know what to revise
- Library search across all your cards
- Light and dark themes
- JSON backup export and import, so your decks are never locked in

Recall starts empty — no sample decks are preloaded. If you want a quick
look at how it works, there is an optional one-click starter deck you can
load (and delete) yourself; nothing is added unless you click it.

## Download

Everyone can download and use Recall for free, no login needed. Pick the
file for your device from the
[Releases page](https://github.com/ShahriarRifat2621128/flashcard-study/releases):

| Platform | File |
| --- | --- |
| Browser (no install) | Open the live link above, or download `Recall.html` and open it |
| Android | `Recall.apk` |
| Windows | `Recall-1.0.0-windows-x64.exe` (installer) or `Recall-1.0.0-windows-x64.zip` |
| macOS (Apple Silicon) | `Recall-1.0.0-mac-arm64.dmg` or `Recall-1.0.0-mac-arm64.zip` |
| macOS (Intel) | `Recall-1.0.0-mac-x64.dmg` or `Recall-1.0.0-mac-x64.zip` |
| Linux | `Recall-1.0.0-linux-x64.AppImage` or `Recall-1.0.0-linux-x64.tar.gz` |
| Web bundle | `Recall-web.zip` or `Recall-web.tar.gz` |

Notes:

- The macOS builds are unsigned. If Gatekeeper warns you, right-click the
  app and choose **Open** the first time.
- The Android APK is a debug-signed build. If your phone asks, allow
  installing from your browser/files app for this one install.
- On Linux, make the AppImage executable first: `chmod +x Recall-1.0.0-linux-x64.AppImage`

## Privacy

Everything is saved only on your device (browser localStorage in the web
version). Export a JSON backup from inside the app before clearing browser
data or switching devices, and import it on the new device to continue.

## Run it yourself

The whole app is one file: open `index.html` in any modern browser.
No build step, no dependencies, works offline.

Desktop and Android builds are produced by the GitHub Actions workflow in
`.github/workflows/release.yml` (Electron for desktop, Capacitor for
Android) whenever a `v*` tag is pushed.

## Built by

Sm Munem Shahriar Rifat — CSE student at North South University, building
one new app every day. More projects:
[github.com/ShahriarRifat2621128](https://github.com/ShahriarRifat2621128)
