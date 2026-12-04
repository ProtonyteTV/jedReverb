# jedReverb 27.0

**Level up your audio with powerful, real-time effects and high-quality offline rendering.**

jedReverb is a modern audio processing application for iOS and iPadOS. Built with **SwiftUI** and **AVFoundation**, it allows you to import audio files, apply a suite of creative effects—like **Reverb**, **Pitch Shift**, and **Rate Change**—and then export the final, processed track.

## Features at a Glance

* **Real-Time Effects Engine:** Manipulate effects in real-time with a stable, professional-grade `AVAudioEngine` pipeline.
* **Offline Rendering:** Save your processed audio as a high-quality M4A file. The export is sized to the processed audio, so slowed tracks aren't cut short and the reverb tail isn't chopped off.
* **Intuitive Controls:** Fine-tune every effect parameter (Speed, Pitch, Reverb, Bass Boost) using a clean, native **SwiftUI** interface.
* **Reverb Rooms:** Choose the space your audio sits in: Small Room, Medium Room, Large Room, Medium Hall, Large Hall, Cathedral, or Plate.
* **Instant Presets:** Quickly apply popular sound styles like **"Slowed + Reverb"** and **"Nightcore"**, or tap **"+ Save Current"** to keep your own. Long-press a custom preset to delete it.
* **Smarter Playback:** Skip back and forward 10 seconds, loop a track, and scrub anywhere in the audio.
* **Lock Screen & Headphone Controls:** Play, pause, skip, and scrub from the Lock Screen, Control Center, and headphone buttons. Playback keeps going in the background and pauses on calls or when headphones are unplugged.
* **Remembers Your Settings:** Speed, pitch, reverb, bass, volume, room, and loop are restored the next time you open the app. Tap **Reset** to go back to defaults.
* **Full Customization:** Personalize your app experience with user-selectable **Themes** (System, Light, Dark) and **Accent Colors**, including Monochrome and Graphite.
* **Built-in Update Checker:** Check GitHub for new releases from Settings. Turn on **Offline Mode** to block all network access.
* **Private by Design:** No accounts, no analytics, no uploads. Your audio never leaves your device.

## Requirements

* **iOS 14 and Later**
* To build from source: enable **Audio, AirPlay, and Picture in Picture** under *Signing & Capabilities → Background Modes* (needed for background playback and Lock Screen controls).

## How to Use

1.  **Import:** Tap the **folder icon** at the top to select a music file, voice memo, or any standard audio format from your device's files.
2.  **Tweak:** Adjust the sliders in the **Effects** section and pick a **Room** to hear the changes immediately in real-time. Use the preset pills for a quick start.
3.  **Preview:** Use the main control button to **Play** and **Pause**, the **±10s** buttons to skip, and the **repeat** button to loop. The **Time Scrubber** lets you navigate the audio instantly.
4.  **Save a Preset (optional):** Tap **"+ Save Current"**, name it, and it appears next to the built-in presets.
5.  **Export:** When you are happy with the result, tap the **save icon**. The app performs a background **Offline Render**, then presents a share sheet so you can save the new M4A file to your device or share it.

## Technical Overview (For Developers/Auditors)

| Component | Technology | Role in Project |
| :--- | :--- | :--- |
| **Interface** | SwiftUI | Declarative UI built from shared components (`JedStyle`) that match the jedToolKit design language. |
| **Audio Core** | AVFoundation | `AudioEngineManager` runs `AVAudioEngine` (time-pitch → EQ → reverb), handles interruptions and route changes, and renders exports offline. |
| **System Integration** | MediaPlayer | `NowPlayingManager` provides Lock Screen, Control Center, and headphone-button controls. |
| **State Management** | Combine, MVVM | `AudioViewModel` and `SettingsViewModel` synchronize UI state with the audio engine and update checker. |
| **Configuration** | Managers (Theme, Color, Network) | Singleton objects handling app-wide persistence for settings via `UserDefaults`. |
| **Presets** | Codable, `UserDefaults` | Custom presets (`EffectPreset`) are stored as JSON on-device. |
| **Updates** | URLSession | `SoftwareUpdateChecker` reads `update.json` from the GitHub repo and is disabled in Offline Mode. |

## Privacy

jedReverb has no servers. The only network request the app makes is the optional update check against the official GitHub repository, and **Offline Mode** disables it. Audio files are imported as local copies and are never uploaded.
