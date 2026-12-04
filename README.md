# jedReverb 27.0

**Level up your audio with powerful, real-time effects and high-quality offline rendering.**

jedReverb is a modern audio processing application for iOS and iPadOS. Built with **SwiftUI** and **AVFoundation**, it allows you to import audio files, apply a suite of creative effects—like **Reverb**, **Pitch Shift**, and **Rate Change**—and then export the final, processed track. Version 27.0 introduces **jedUI 6**, the design language jedReverb now shares with jedToolKit and jedLoft.

## Features at a Glance

* **Real-Time Effects Engine:** Manipulate effects in real-time with a stable, professional-grade audio pipeline.
* **Offline Rendering:** Save your processed audio as a high-quality **M4A** file, or as lossless **WAV** (choose in Settings). The export is sized to the processed audio, so slowed tracks aren't cut short and the reverb tail isn't chopped off.
* **Intuitive Controls:** Fine-tune every effect parameter (Speed, Pitch, Reverb, Bass Boost) using a clean, native **SwiftUI** interface.
* **Reverb Rooms:** Choose the space your audio sits in: Small Room, Medium Room, Large Room, Medium Hall, Large Hall, Cathedral, or Plate. Pick **Off** to bypass the reverb completely.
* **Tape Mode:** Make pitch follow speed like a record or tape. Slow a track down and it drops in pitch, speed it up and it rises. The Pitch slider still works on top of it.
* **Sleep Timer:** Stop playback automatically after 5, 15, 30, 45, 60, or 90 minutes, with a live countdown. It keeps working in the background.
* **Instant Presets:** Quickly apply popular sound styles like **"Slowed + Reverb"** and **"Nightcore"**, or tap **"+ Save Current"** to keep your own. Long-press a custom preset to delete it.
* **Smarter Playback:** Skip back and forward 10 seconds, loop a track, and scrub anywhere in the audio.
* **Lock Screen & Headphone Controls:** Play, pause, skip, and scrub from the Lock Screen, Control Center, and headphone buttons. Playback keeps going in the background and pauses on calls or when headphones are unplugged.
* **Remembers Your Settings:** Speed, pitch, reverb, bass, volume, room, loop, Tape Mode, and export format are restored the next time you open the app. Tap **Reset** to go back to defaults.
* **jedUI 6 Design:** A card-based interface with icon tiles and expanded headings, shared with jedToolKit and jedLoft so all three apps feel like one family.
* **Full Customization:** Personalize your app experience with user-selectable **Themes** (System, Light, Dark) and **Accent Colors**, including Monochrome and Graphite. Switches and controls follow your accent color.
* **Built-in Update Checker:** Check GitHub for new releases from Settings. Turn on **Offline Mode** to block all network access.
* **More by jedPlatforms:** Find jedToolKit, jedLoft, and tonEMU from a dedicated section in Settings.
* **Private by Design:** No accounts, no analytics, no uploads. Your audio never leaves your device.

## Requirements

* **iOS 14 and Later**

## How to Use

1.  **Import:** Tap the **folder icon** at the top to select a music file, voice memo, or any standard audio format from your device's files.
2.  **Tweak:** Adjust the sliders in the **Effects** section and pick a **Room** to hear the changes immediately in real-time. Turn on **Tape Mode** if you want pitch to follow speed. Use the preset pills for a quick start.
3.  **Preview:** Use the main control button to **Play** and **Pause**, the **±10s** buttons to skip, and the **repeat** button to loop. The **Time Scrubber** lets you navigate the audio instantly.
4.  **Set a Sleep Timer (optional):** In the **Playback** section, tap **Sleep Timer** and choose how long to keep playing.
5.  **Save a Preset (optional):** Tap **"+ Save Current"**, name it, and it appears next to the built-in presets.
6.  **Export:** When you are happy with the result, tap the **save icon**. The app performs a background **Offline Render**, then presents a share sheet so you can save the new file to your device or share it. Choose M4A or WAV under **Export Format** in Settings.

## Under the Hood

* **Interface:** A native SwiftUI interface built on jedUI 6, matching the jedToolKit and jedLoft design language.
* **Audio:** Built on Apple's AVFoundation. Audio flows through pitch and speed, bass EQ, and reverb, with exports rendered offline to M4A or WAV. The reverb is bypassed when Room is Off.
* **System Integration:** Lock Screen, Control Center, and headphone-button controls, plus background playback.
* **Settings and Presets:** Your settings and custom presets are saved on your device only.
* **Updates:** The optional update check reads the latest release information from GitHub and is disabled in Offline Mode.

## Privacy

jedReverb has no servers. The only network request the app makes is the optional update check against the official GitHub repository, and **Offline Mode** disables it. Audio files are imported as local copies and are never uploaded.
