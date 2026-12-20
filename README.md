<div align="center">

<img src="docs/catchup-welcome.gif" width="360" alt="CatchUp: the tomato mascot says welcome in seven languages">

# CatchUp <img src="docs/catchup-glasses.png" height="38" alt="">

**A pop-up dictionary for games that sends your words straight to Anki.**
Point at a word, press **Alt+Q**, read the translation, and one click turns it into an **Anki** card that syncs to your phone automatically.

[![Latest release](https://img.shields.io/github/v/release/Lskate/CatchUp?color=e0442c)](https://github.com/Lskate/CatchUp/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Lskate/CatchUp/total?color=2ea44f)](https://github.com/Lskate/CatchUp/releases)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4?logo=windows)
![Free](https://img.shields.io/badge/price-free-brightgreen)

### [⬇ Download CatchUp](https://github.com/Lskate/CatchUp/releases/latest) · [Website](https://catchup-app.github.io/) · [Docs](https://catchup-app.github.io/docs/) · [Discord](https://discord.gg/srXpB7dmvR)

**English** · [Русский](README.ru.md)

<img src="docs/demo-ghost-of-tsushima.gif" width="800" alt="CatchUp freeze frame and word lookup in Ghost of Tsushima">

</div>

---

Tired of adding every new word to **Anki** by hand? One click saves the word with the sentence and a screenshot to "My words" and sends it to Anki as a card with audio. Sync with AnkiWeb runs automatically, so the card reaches your phone too.

Learning a language by playing games in it? Reading a visual novel, watching a show with subtitles, going through docs? Stop copying words into a browser tab. **Point at the word right in the game and press Alt+Q.** CatchUp reads the text on screen, finds the word in its dictionaries and shows the translation on top of the game. With a free Gemini key it also explains what the word means **in that exact sentence**.

## Why CatchUp

| | |
|---|---|
| <img src="docs/anki.png" height="18" alt=""> **Anki in one click** | Words, example sentences, screenshots and audio become Anki cards and sync to your phone through AnkiWeb automatically. No more typing cards by hand. |
| 🎮 **Made for games** | Sees DirectX/Vulkan games in borderless windowed mode. Nothing is injected into the game and its memory is never read: it only takes a picture of the window, like screen recording does. |
| ⏸ **Freeze frame** | Cursor hidden, subtitle about to vanish? **Alt+Shift+R** freezes the frame on top of the game and pauses it. Point at a word, read, press Esc and keep playing. |
| 🔤 **Reads game fonts** | PaddleOCR handles outlines, glow, pixel and stylised fonts. |
| 📚 **Offline dictionaries** | Wiktionary and other free dictionaries. Base forms are found automatically: *went → go*, *ging → gehen*, *книгой → книга*. |
| 🤖 **Translation in context** | Gemini explains the word in this sentence and translates phrases and idioms (*kick the bucket*). Optional, bring your own free key. |
| 🧩 **Phrases** | Hold Alt and move over several words to translate the whole phrase. |
| 🔒 **Your data stays yours** | Everything is stored locally, the key is encrypted by Windows. No accounts, no telemetry. |

## Languages

English · German · French · Spanish · Italian · Portuguese · Polish · Russian · Ukrainian · Japanese · Serbian (beta, Latin and Cyrillic).

AI explanations come in your own language. The interface is in English or Russian.

## Install

1. Download [`CatchUp-<version>-Setup.exe`](https://github.com/Lskate/CatchUp/releases/latest). No admin rights needed.
   Or take the portable `CatchUp-<version>-portable.zip`: unzip anywhere and run `CatchUp.exe`.
2. The setup wizard picks your language, checks the hotkey and optionally connects Gemini and Anki.
3. Point at a word and press **Alt+Q**.

Windows 10 or 11, 64-bit. No .NET or runtimes to install, everything is included.

> **SmartScreen warns about an "unknown publisher"?** The app has no paid code-signing certificate. Click "More info" → "Run anyway". SHA-256 checksums are listed in every release.

## Tips for games

- Use **borderless windowed** mode: in exclusive full-screen the capture can be black.
- Cursor hidden? Use **freeze frame (Alt+Shift+R)**. Pick the pause key (Esc, P, or no pause for online games) in Settings → Hotkey.
- Game in a different language than the one you study? Give it its own language in "Game profiles".
- Closing the window doesn't quit CatchUp: it waits in the tray by the clock.

## Feedback

Questions, a bug, or want another language? Ask in our [Discord](https://discord.gg/srXpB7dmvR) or open an [issue](https://github.com/Lskate/CatchUp/issues/new/choose), and attach a screenshot of the text that wasn't recognised.

If CatchUp helps you, give the repository a ⭐ so other learners can find it.

## Third-party components

PaddleOCR (recognition models), ONNX Runtime, Windows App SDK, Wiktionary dictionaries (via [kaikki.org](https://kaikki.org) / wiktextract), JMdict and more. Licences and sources are in `THIRD-PARTY-NOTICES.txt` inside the app and in the About window.

<div align="center">

© 2026 Lskate · CatchUp is free

</div>
