# Captain's Log 🖖

> A Star Trek–inspired, fully on-device voice & video journal for Android —
> **designed, built, debugged, and security-reviewed end-to-end through
> conversation with [Claude](https://claude.com/claude-code), with zero
> hand-written code.**

<p align="center">
  <img src="screenshots/home.png" width="260" alt="Home screen — LCARS log list">
  &nbsp;
  <img src="screenshots/entry.png" width="260" alt="Log entry with on-device transcript and audio player">
  &nbsp;
  <img src="screenshots/search.png" width="260" alt="Full-text search with highlighted matches">
</p>

---

## Built entirely with Claude

I did not hand-write or hand-edit a single line of source. Every line of
Dart, every Gradle tweak, and every Android manifest entry was produced by
Claude Code (Anthropic's agentic coding tool), directed by me through plain
natural-language conversation.

- **My role:** product direction, decisions, and testing the app on a real
  phone.
- **Claude's role:** architecture, implementation, running the tests,
  building the APKs, installing to the device over `adb`, reading device
  logs to diagnose bugs, and fixing them.

I'm a Python developer by background — I'd never written Dart or shipped an
Android app before this. The project is a demonstration of how far
disciplined, conversational AI-assisted development can go on a real,
non-trivial application.

## What it does

- 🎙️ **Voice & video log entries** — record audio or video journal entries
  in a LCARS ("Okudagram") interface.
- 🧠 **On-device AI transcription** — [whisper.cpp](https://github.com/ggerganov/whisper.cpp)
  running the Whisper `base.en` model on a background isolate. Video entries
  are transcribed too (audio track extracted automatically).
- 🔍 **Full-text search** — SQLite FTS5 over every transcript, with
  highlighted match snippets.
- 🏷️ **Tags & filtering** — tag entries and filter the log by tag.
- 🖖 **Stardates** — Kelvin-timeline format with a TNG-style calculator.
- 🔊 **LCARS sound effects** — synthesized console chirps on interaction.
- 🔐 **Encrypted at rest** — SQLCipher database protected by a user-held
  **recovery key** (survives device changes and OS keystore resets, so your
  logs are never silently lost), plus a biometric/PIN app lock.
- 💾 **Backup export & import** — one tap builds a portable zip (media +
  Markdown transcripts + JSON manifest); import restores it.

## Privacy model

**Local-only.** No accounts, no cloud, no telemetry. The *only* network
request the app ever makes is a one-time download of the speech-recognition
model on first launch. After that it works entirely offline, forever.

## Tech stack

Flutter · Dart · whisper.cpp (`whisper_ggml`) · SQLCipher (`sqflite_sqlcipher`)
+ FTS5 · `flutter_secure_storage` · `local_auth` · `record` / `just_audio` /
`video_player` · Android (min SDK 26).

## How it was built — the interesting part

This app wasn't generated in one shot. It was built the way a developer
builds: iteratively, tested on real hardware, with bugs found and fixed
along the way — except the developer at the keyboard was Claude.

A few representative moments:

- **Real debugging on real hardware.** When audio entries mysteriously hung
  on "Saving…", Claude reproduced it on-device, pulled the Android `logcat`,
  traced it to a SQLCipher key that could no longer decrypt the database,
  and diagnosed the root cause from the native error logs — not guesswork.
- **A security review before shipping.** A dedicated security-audit agent
  reviewed the backup-import feature and found a real
  [zip-slip](https://security.snyk.io/research/zip-slip-vulnerability) path
  -traversal vulnerability in the archive parser; it was fixed (and the fix
  verified) before the feature went out.
- **Hardening from experience.** After hitting a keystore key-loss bug, the
  encryption design was reworked from a fragile keystore-only key into a
  user-held recovery-key model — so a lost key becomes a recoverable prompt
  instead of permanent data loss.

Every one of those was carried out by Claude: writing the code, building,
installing to the phone, and verifying the result.

## Try it yourself

Grab the latest APK from the [**Releases**](../../releases) page and
sideload it onto an Android phone:

1. On the phone, allow installing from your browser/Files app when prompted.
2. Open the downloaded APK and install.
3. First launch downloads the Whisper model (~142 MB — use Wi-Fi), then it's
   offline forever.

> Sideloaded build for demo purposes. Requires Android 8.0 (API 26) or newer.

## Status

Active work in progress — the source lives in a private repository while the
app is finished. This showcase will track major milestones.
