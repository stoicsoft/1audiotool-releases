<p align="center">
  <a href="https://1audiotool.com"><img src="images/banner.png" alt="1AudioTool: Talk to your work instead of typing at it." width="100%"></a>
</p>

<h1 align="center">1AudioTool</h1>

<p align="center"><strong>Local dictation that learns the words only you say.</strong></p>

<p align="center">
  <a href="https://github.com/stoicsoft/1audiotool-releases/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/stoicsoft/1audiotool-releases?label=latest&color=8A5A2B"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux-8A5A2B">
</p>

<p align="center">
  <a href="https://github.com/stoicsoft/1audiotool-releases/releases/latest"><strong>Download</strong></a>
  &nbsp;·&nbsp;
  <a href="https://1audiotool.com">Website</a>
  &nbsp;·&nbsp;
  <a href="https://1audiotool.com/changelog">Changelog</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/stoicsoft/1audiotool-releases/issues">Report an issue</a>
</p>

---

1AudioTool is a local-first voice app for macOS, Windows and Linux. Dictate into any app with a shortcut, transcribe meetings and audio files, clone your voice for an on-device speech API, and build the background sound of a place. Speech is recognized by whisper.cpp on your own machine, steered by your personal dictionary, your project's identifiers and the corrections you have made, so it gets right the words generic dictation misses.

- **Audio stays on your machine.** Transcription runs locally; audio and transcripts are never uploaded. There is no account and no API key.
- **It learns your words, and shows it.** A personal dictionary, project context packs and correction memory shape every transcript, and Recheck shows whether the model really heard better or a rule rewrote the text.
- **Free tier forever, Pro once.** Dictation is free with no time limit; Pro is a one-time purchase, not a subscription.

## Download

<!-- release:download -->
**Latest: [v0.12.0](https://github.com/stoicsoft/1audiotool-releases/releases/tag/v0.12.0)**, released December 5, 2026.

| Platform | Download | Size |
|---|---|---|
| macOS, Apple silicon | [`1AudioTool_0.12.0_aarch64.dmg`](https://github.com/stoicsoft/1audiotool-releases/releases/download/v0.12.0/1AudioTool_0.12.0_aarch64.dmg) | 21 MB |
| macOS, Intel | [`1AudioTool_0.12.0_x64.dmg`](https://github.com/stoicsoft/1audiotool-releases/releases/download/v0.12.0/1AudioTool_0.12.0_x64.dmg) | 24 MB |
| Windows installer | [`1AudioTool_0.12.0_x64-setup.exe`](https://github.com/stoicsoft/1audiotool-releases/releases/download/v0.12.0/1AudioTool_0.12.0_x64-setup.exe) | 14 MB |
| Linux, AppImage | [`1AudioTool_0.12.0_amd64.AppImage`](https://github.com/stoicsoft/1audiotool-releases/releases/download/v0.12.0/1AudioTool_0.12.0_amd64.AppImage) | 172 MB |
| Linux, Debian and Ubuntu (.deb) | [`1AudioTool_0.12.0_amd64.deb`](https://github.com/stoicsoft/1audiotool-releases/releases/download/v0.12.0/1AudioTool_0.12.0_amd64.deb) | 28 MB |
<!-- /release:download -->

On a Mac, pick the `aarch64` DMG for Apple silicon or the `x64` DMG for Intel; both are signed and notarized. On Windows, use the x64 setup `.exe`. It is not Authenticode-signed, so SmartScreen warns on first run: choose **More info**, then **Run anyway**. On Ubuntu or Debian the `.deb` is the simpler install (`sudo apt install ./1AudioTool_*_amd64.deb`); on other 64-bit distributions use the AppImage, which on Ubuntu 24.04 and later needs the `libfuse2t64` package first. The `.app.tar.gz` files are what the in-app updater downloads. Speech models are downloaded inside the app, not with the installer.

Older versions are on the [Releases](https://github.com/stoicsoft/1audiotool-releases/releases) page.

<!-- release:notes -->
## What's new in 0.12.0

- **Updates download by themselves and install when you quit.** A new version downloads in the background, even with the window hidden in the menu bar or tray, and installs the next time you quit 1AudioTool; closing the window is not quitting. **Restart to update** in the update window installs it at once.
- **Download updates automatically,** in Settings, General, is on by default. A version you skipped is never downloaded, and neither is one a Pro license past its year of updates doesn't cover. A copy that can't update without your password, such as a Mac app run from its disk image or a Linux `.deb` install, waits for **Install and restart**.
- **More frequent checks.** A running app now looks for updates every six hours as well as at launch.
- **Fixed:** connecting your own ElevenLabs key on a Mac. The key is kept in your login keychain and stays connected after a restart.
- **Fixed on Linux:** stopping a correction-analysis agent that ran past its time limit no longer closes your other programs on systems with an older `kill` command, such as Ubuntu 22.04.

Recent releases:

- **0.11.1:** the first Linux builds (`.deb` and AppImage). The MCP entry agents use is now `stoicsoft_1audiotool`, and existing `oneaudiotool` entries move over by themselves. New voice tools let an agent list your voices and speak text in one of them, off until you switch them on.
- **0.10.0:** Sound, a space for building the background sound of a place from layers, with sounds you generate on your side.

[Full release notes](https://github.com/stoicsoft/1audiotool-releases/releases/tag/v0.12.0)
<!-- /release:notes -->

## Features

### Dictation

- **Dictate into any app.** Double-tap Option on a Mac, Control on Windows, or press Ctrl+Alt+Space on Linux. An overlay appears over the app you are in, and the transcript pastes at your cursor or goes to the clipboard. The shortcut keeps working with the window hidden.
- **Output modes.** Verbatim keeps your wording, Clean removes fillers and fixes punctuation, Polish tidies grammar with a local model you import, and Prompt and Message reshape speech into a prompt or a written message. Each app can have its own mode.
- **Local Whisper models.** Download base.en, small or large-v3-turbo inside the app, switch per profile, and mix up to three spoken languages in one profile.
- **Your vocabulary.** A personal dictionary, plus project context packs that learn a repository's file names, symbols and package names so identifiers come out spelled right.
- **Correction memory and Recheck.** Correct a phrase once and the rule is kept for that speaker. Review shows each change and what made it, and Recheck separates real model improvement from rules rewriting text.

### Meetings, files and captions

- **Listen.** Record a meeting, see who said what with speaker separation, teach it your voice, and transcribe again from the recording with a bigger model.
- **Audio and video files.** Drop a WAV, MP3, M4A, FLAC, OGG or AIFF file, or the audio of an MP4, MOV or WebM, and it becomes a clip. Any clip exports SRT or VTT captions.
- **Live translation.** Captions in another language about a second behind your voice, in a large captions window or on a read-only page for phones on the same Wi-Fi. Translation packs download once and then work offline.

### Voices and sound

- **Voice API (Pro).** Train a voice from up to five samples and serve it to other programs through an ElevenLabs-compatible API on this computer. Engines include Pocket TTS, Qwen, Chatterbox and OmniVoice, which speaks more than twenty languages.
- **Sound.** Build the sound of a place from layers on two pads, perform and record a take, and export it as WAV with Pro. Generate your own sounds with Stable Audio 3 on this computer (64-bit Windows) or with your own ElevenLabs key.

### Agents and other apps

- **MCP and a local API.** The `stoicsoft_1audiotool` MCP entry gives your AI agents seventeen Sound tools, plus voice tools you switch on under Voice API. The local API answers on 127.0.0.1 only, and every caller needs a key you made.
- **Other StoicSoft apps.** 1VideoTool and 1MarketingTool can ask to use your local voices (Beta). You approve each one, and it gets its own key.

## Screenshots

<p align="center"><img src="images/screenshots/01-dictate.jpg" alt="The Dictate page with the Paste as modes, a finished transcript and one correction from personal correction memory shown with Kept, Revert and Always use" width="100%"></p>
<p align="center"><sub><b>Dictate.</b> Pick the microphone, language and model, choose how the text is pasted, and see each correction next to the rule that made it.</sub></p>

<table>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/02-local-polish-and-styles.jpg" alt="Settings with Local Polish using an imported GGUF model and Styles by application rows that map apps to an output mode and style" width="380"><br><sub><b>Polish and styles by app.</b> A local model you import tidies grammar, and each application can get its own output mode and style.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/03-speech-models.jpg" alt="Settings, AI models: the list of Whisper speech models from tiny to large-v3 with sizes, Download buttons and the installed models marked" width="380"><br><sub><b>Speech models.</b> Download Whisper models inside the app, see what each one is good for, and switch between them.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/04-review-imported-clips.jpg" alt="The Review page listing three imported audio clips with their transcripts, players and Export, Delete and Learn buttons" width="380"><br><sub><b>Audio files and Review.</b> Dropped audio files become clips you can play, correct, teach from and export as captions.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/05-live-translation.jpg" alt="Settings with live translation on, German as the caption language, caption layout and network captions options, and the translation packs list" width="380"><br><sub><b>Live translation.</b> Choose the caption language and layout, share captions on your Wi-Fi, and download translation packs once.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/06-voice-api-voices.jpg" alt="Voice API, Voices tab: a trained voice named Bilingual narrator with its engine, reference transcript and a Vietnamese recording under Other languages" width="380"><br><sub><b>Voices.</b> A trained voice with its engine, reference recording and a second language recorded for it.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/07-voice-playground.jpg" alt="Voice API, Playground tab: a request in Vietnamese with OmniVoice, the generated audio waveform and the matching curl command" width="380"><br><sub><b>Voice API playground.</b> Try a voice on the local ElevenLabs-compatible API and copy the matching request as curl, Python or JavaScript.</sub></td>
  </tr>
  <tr>
    <td width="50%" valign="top"><img src="images/screenshots/08-sound-perform.jpg" alt="Sound, Perform tab: the place Park, afternoon with two pads, a list of layers and a take being recorded" width="380"><br><sub><b>Sound.</b> Build the sound of a place from layers, move them on two pads and record a take.</sub></td>
    <td width="50%" valign="top"><img src="images/screenshots/09-sound-library.jpg" alt="Sound, Library tab: starter lists by place and a queue of sounds being generated with Stable Audio 3 and ElevenLabs" width="380"><br><sub><b>Sound library.</b> Starter lists by place, with each sound generated on this computer or with your own ElevenLabs key.</sub></td>
  </tr>
</table>

## Updates

1AudioTool updates itself. It reads `latest.json` from the latest release and verifies each update's `.sig` signature before installing, and the update window shows the version, its date and the full release notes first. Since 0.12.0, a new version downloads in the background and installs when you quit. Only published releases are served; drafts are not.

## System requirements

- **macOS:** Apple silicon or Intel. OmniVoice needs Apple silicon and macOS 14 or newer.
- **Windows:** 64-bit (x64).
- **Linux:** 64-bit Intel or AMD. Builds are made on Ubuntu 22.04; the AppImage on Ubuntu 24.04 and later needs `libfuse2t64`.
- **Disk:** speech models are separate downloads: base.en 141 MB, small 466 MB, large-v3-turbo 1.6 GB.
- **macOS permissions:** the microphone, Input Monitoring for the double-tap, and Accessibility to paste at your cursor.

## Pricing

- **Free, forever:** every model including large-v3-turbo, the global shortcut, overlay, auto-copy and insert at cursor, Verbatim and Clean output, 1 speaker profile, 25 dictionary terms, 7 days of transcript history, 100 correction rules and Insights.
- **Pro, one payment:** $29 for one device, $59 for three or $89 for five. Unlimited profiles, dictionary, history and correction rules, Prompt and Message modes, project context packs, Ask memory, Listen digests, phone as microphone, the live overlay transcript, encrypted export and full data backup.

Details on [1audiotool.com/pricing](https://1audiotool.com/pricing).

## Support

- **Bugs and requests:** [GitHub Issues](https://github.com/stoicsoft/1audiotool-releases/issues)
- **Feedback:** [feedback.stoicsoft.com](https://feedback.stoicsoft.com)

---

<p align="center">Made by <a href="https://stoicsoft.com">StoicSoft</a> · This repository hosts installers and the update feed; the source code lives elsewhere.</p>
