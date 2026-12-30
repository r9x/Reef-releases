<p align="center">
  <img src="assets/reef-logo.png" width="140" alt="Reef logo">
</p>

<h1 align="center">Reef</h1>

<p align="center">
  <b>Your mic, your apps and your sounds, mixed into one virtual microphone.</b><br>
  Voice changer, strong noise removal, a 10-band EQ, a soundboard and 12 instruments, in one light app for Windows.
</p>

<p align="center">
  <a href="https://github.com/r9x/Reef-releases/releases/latest/download/Reef.exe"><img src="https://img.shields.io/github/v/release/r9x/Reef-releases?label=download&style=for-the-badge&color=14B8A6" alt="Download"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f2329?style=for-the-badge&logo=windows" alt="Windows 10 and 11">
  <img src="https://img.shields.io/github/downloads/r9x/Reef-releases/total?style=for-the-badge&color=1f2329" alt="Downloads">
</p>

<p align="center">
  Reef is a fork of <b><a href="https://github.com/ooyv/loudmix">Loudmix</a></b> by <a href="https://github.com/ooyv">ooyv</a>.
</p>

---

<p align="center">
  <img src="assets/reef-voice-fx.png" width="100%" alt="Reef's voice changer">
</p>

## Download

1. Download **[Reef.exe](https://github.com/r9x/Reef-releases/releases/latest/download/Reef.exe)** and run it. It moves into its own folder and puts a shortcut on your Desktop.
2. Reef shows you how to get **[VB-CABLE](https://vb-audio.com/Cable/)**, the free virtual microphone by VB-Audio. Install it once, then restart your PC.
3. In Discord (or your game), set the input device to **CABLE Output**.

Windows may show "Windows protected your PC" the first time, because the app is new and not signed. Click **More info**, then **Run anyway**.

In Discord's **Voice & Video** settings, turn off **Noise Suppression (Krisp)**, **Echo Cancellation** and **Automatic Gain Control**. Otherwise Discord filters out your music and sounds.

**Reef updates itself.** New versions download and install on their own, and start the next time Reef opens. Your settings are kept.

## Features

### Mixer
- **Play any app into your mic**: a browser, Spotify, a game or anything else.
- Separate volumes for **what your friends hear** and **what you hear**.
- Send a whole sound device, or only one separate browser window.
- **Advanced mode**: pick a speaker for each app, for example Spotify on your speakers and the rest on your headset.

### Mic Studio
- **AI noise removal** that runs on your PC. **Strong** removes keyboard, mouse clicks, fans and room noise; **Light** uses less CPU.
- **10-band EQ** you shape by dragging, with 18 ready-made presets and your own.
- Noise gate, compressor and voice pitch.
- Record 8 seconds and hear what your friends hear.

### Voice FX
- **79 voices**: Auto-tune, Demon, Robot, Monster, Dark lord, Helium, Whisper, Reverse, Goat, Zombie, Dragon, Stadium, Girl, Anime girl, Parrot, Sitcom and more.
- **15 Sound Blaster rooms**: Haunted Cavern, Cathedral, Concert Hall, Bathroom and more, like the effects of the Sound Blaster Live! 24-bit. Use them on your mic or on any app, as strong as you like. No sound card needed.
- **EARRAPE** button, on hold or locked.
- Push-to-talk and push-to-mute.

### Soundboard
- Play sounds to your friends with hotkeys.
- **Trim** each sound and set its volume.
- **Save clip**: save the last 5 to 120 seconds, mute or lower each app or your own voice, cut it, and add it to the Soundboard.

### Instruments
- Play **12 instruments** live to your friends, with the mouse or your keyboard: piano, guitar, oud, qanun, violin, ney, trumpet, saxophone, organ, air horn, drums and darbuka.
- **Learn a melody** on each of them: listen to it, then copy it note by note. The next note turns yellow and waits for you.
- Quarter tones for the oud, qanun, violin and ney.
- The guitar has 10 chords on the number keys. Drag across the strings to strum, or click any fret.

<p align="center">
  <img src="assets/reef-instruments.png" width="100%" alt="Reef's oud with a melody to learn">
</p>

### More
- 27 themes, dark and light.
- English and Arabic.
- Hotkeys, a tray icon, and start with Windows.

<p align="center">
  <img src="assets/reef-mic-studio.png" width="100%" alt="Reef's Mic Studio">
</p>

## System requirements

- Windows 11, or Windows 10 (version 2004 or newer), 64-bit
- VB-CABLE (free)

## Privacy

Your voice is processed on your PC and never uploaded. Reef only goes online to check for updates here. Each update is installed only when its SHA-256 fingerprint matches the one GitHub publishes.

## Credits

**A fork of [Loudmix](https://github.com/ooyv/loudmix) by [ooyv](https://github.com/ooyv).**

| Project | Used for | Licence |
|---|---|---|
| [Loudmix](https://github.com/ooyv/loudmix) | The app Reef is based on | by ooyv |
| [Dear ImGui](https://github.com/ocornut/imgui) | The interface | MIT |
| [DeepFilterNet](https://github.com/Rikorose/DeepFilterNet) | Strong noise removal | MIT / Apache 2.0 |
| [RNNoise](https://github.com/xiph/rnnoise) | Light noise removal, voice detection | BSD-3-Clause |
| [OctopusEAX](https://github.com/ALMASONYH/OctopusEAX) | Sound Blaster rooms | MIT |

The full license texts are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md), and in the app under **Settings > About > Open-source licenses**.

[VB-CABLE](https://vb-audio.com/Cable/) by VB-Audio Software is not part of Reef. It is donationware, all participations are welcome.
