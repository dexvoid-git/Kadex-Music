<p align="center">
  <img src="Assets/Kadex_banner.png" alt="Kadex Music banner" width="100%">
</p><h1 align="center">Kadex Music</h1><p align="center">
  <strong>Your Expressive Local Player.</strong>
</p><p align="center">
  A modern Android music player combining local playback, online music integration, intelligent library management, and extensive personalization.
</p><p align="center">
  Built with <strong>Kotlin</strong>, <strong>Jetpack Compose</strong>, and <strong>Material 3 Expressive</strong>.
</p><p align="center">
  <img src="https://img.shields.io/badge/Kotlin-2.x-7F52FF?logo=kotlin&logoColor=white">
  <img src="https://img.shields.io/badge/Jetpack%20Compose-UI-4285F4?logo=jetpackcompose&logoColor=white">
  <img src="https://img.shields.io/badge/Material%203-Expressive-6750A4">
  <img src="https://img.shields.io/badge/Android-Native-3DDC84?logo=android&logoColor=white">
  <img src="https://img.shields.io/badge/Status-Alpha%20Development-orange">
</p><p align="center">
  <a href="#about">About</a> •
  <a href="#features">Features</a> •
  <a href="#online-integration">Online Integration</a> •
  <a href="#privacy">Privacy</a> •
  <a href="#performance--architecture">Performance</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#technology">Technology</a> •
  <a href="#acknowledgements">Acknowledgements</a> •
  <a href="#development">Development</a>
</p>---

## About

Kadex Music is an expressive Android music player designed to bring local music and online music services together in one application.

Originally developed as a local music player, Kadex has evolved into a more comprehensive music experience, combining offline playback, online streaming, library management, playlists, synchronized lyrics, music videos, listening statistics, and extensive interface customization.

The project focuses on providing a cohesive experience between local and online music while maintaining performance, flexibility, and a distinctive visual identity.

One player. Two music experiences.

---

## Features

🎵 Music Library

- Local music discovery and organization.
- Online music library integration.
- Dedicated Artists, Albums, and Songs browsing.
- Album artwork support.
- Progressive content loading.
- Separate online and offline library management.
- Dedicated Library and Search screens in Kadex UI.
- Playlist browsing with exclusive layouts.
- Search suggestions and local search history.

🎧 Music Player

- Local and online music playback.
- Play / Pause and track navigation.
- Queue management.
- Background playback.
- System media controls.
- Crossfade effects.
- Playback speed control.
- Sleep Timer.
- Smooth playback transitions.
- Internal equalizer.
- Dynamic player appearance based on album artwork.
- Customizable thumbnail shapes.
- Animated thumbnail transformations.
- Integrated music video playback.
- Fullscreen video support.
- Multiple artist support.

☁️ Online Integration

- YouTube Music account integration.
- Online music streaming.
- Guest online mode without Google account sign-in.
- Account-based music data access.
- Online playlists and liked songs.
- Artist and album discovery.
- Online search and music recommendations.
- Music video availability.
- Online and offline playback management.

📂 Playlists

- Local playlist creation and management.
- Online playlist integration.
- Guest online playlists.
- YouTube Music account playlists.
- Local playlist import and export.
- Custom playlist cover images.
- Add and remove tracks.
- Playlist playback.
- Automatically generated playlists.
- Local favorites and online liked songs management.

📝 Lyrics

- Online lyrics providers.
- Local ".lrc" support.
- Offline lyrics loading.
- TTML and Apple-style syllable support.
- Progressive word-by-word animations when syllable data is available.
- Simulated syllable animations when only line timing is available.
- Full and Low visual modes.
- Lyrics personalization.
- Aurora theme with animated constellation background.
- Subtle blur and visual effects.
- Lyrics provider selection.
- Current-line translation.

🎬 Music Videos

- Music video playback within Kadex.
- Video availability based on the currently playing track.
- Official or relevant alternative videos when available.
- Integrated video playback controls.
- Fullscreen playback.
- Animated thumbnail transformation.
- On-demand video initialization to reduce unnecessary resource consumption.

🔎 Online Search

Dedicated search categories:

- Artists: More accurate artist results.
- Music: Music tracks only.
- Videos: Music videos only.

Additional functionality:

- Combined music and video search results.
- Matching video discovery for the currently playing track.
- Automatic fallback to the music thumbnail when no suitable video is found.
- Local search history.
- Up to 20 recent searches.
- Search suggestions.
- Dedicated Search interface in Kadex UI.

🏠 Home & Feed Customization

- Personalized Home experience.
- Favorite artist selection without requiring account sign-in.
- Feed recommendations based on selected artists.
- Hero Banner carousel.
- Organized Videos, Albums, Playlists, and Artists sections.
- Customizable Home layout.
- Customizable floating navigation bar.

👤 Account Center

Kadex combines local and online music management into a unified experience.

Supported profiles:

- Google Account: Online account-based music data.
- Guest Account: Online functionality without Google account sign-in.
- Local / Offline: Local music management without an online account.

Additional features:

- Account Center.
- Listening history.
- Favorite tracks.
- Automatically generated playlists.
- Profile-specific music data.
- Dedicated account interface.
- Encrypted stored accounts.
- Optional account remembering.
- One-tap account restoration during startup.

Stored account information is encrypted and remains exclusively on the user's device.

📊 Listening Statistics

Kadex includes a local listening statistics system that tracks activity independently for each profile.

Available statistics:

- Total songs played.
- Consecutive usage days (Listening Streak).
- Accumulated listening time.
- Daily listening activity throughout the week.
- Most played song.
- Most played artist.

Statistics are maintained separately for Google, Guest, and Local profiles.

⚙️ Technical Information

Kadex displays technical information about the installed application and the device's supported architectures.

Information includes:

- Installed package variant.
- Running architecture.
- Processor identification.
- CPU core count.
- Supported device ABIs.
- Architectures bundled in the installed package.
- Recommended APK variant.

Supported package variants include ARMv8a, ARMv7a, and Universal builds.

This feature helps users understand their current installation and identify a more suitable package when applicable.

---

## Privacy

Your data belongs to you.

Kadex Music does not collect personal user data, operate its own cloud service, or send locally managed personal activity to external Kadex servers.

Information managed by Kadex, including:

- Accounts and profile information.
- Listening statistics and activity.
- Search history.
- Playlists and local preferences.

is stored locally on your device.

Encrypted Account Storage

If you choose to remember an account, its stored information is encrypted and retained exclusively on your device.

No Kadex cloud service is involved in account storage or management.

YouTube Music Integration

When you connect your YouTube Music account, authentication and related online activity are handled through YouTube Music and its official services, according to its own privacy practices.

No Kadex cloud. No centralized user database. No collection of your listening history.

---

## Performance & Architecture

Performance is an important part of Kadex Music's development.

Current optimization approaches include:

- Progressive content loading.
- On-demand initialization of music video playback.
- Cache-based media preloading.
- Separate handling of online and offline content.
- Architecture-specific APK distribution.
- Reduced unnecessary resource consumption.
- Improved download and metadata handling.
- Resource and application size optimization.

APK Sizes

Variant| APK Size
Universal| 7.67 MB
ARMv8a| 7.65 MB
ARMv7a| 7.67 MB

These are approximate compiled APK sizes and may vary slightly between builds.

RAM Consumption

Usage scenario| Observed average
Streaming + Video playback| ~150 MB

This is an observed development measurement, not an official benchmark or guaranteed value across all devices. Actual memory consumption depends on hardware, Android version, playback conditions, and system background processes.

APK Variants

Variant| Architecture
ARMv8a| 64-bit ARM
ARMv7a| 32-bit ARM
Universal| Multiple supported architectures

Architecture-specific packages avoid including unnecessary libraries, while Universal provides broader compatibility.

---

## Online Integration

Kadex Music uses an external YouTube Music integration to provide online music functionality.

This integration enables:

- Account connection.
- Online music browsing.
- Streaming playback.
- Playlist and liked-song synchronization.
- Artist and album discovery.
- Online search.
- Music video availability.

Online functionality depends on the availability and compatibility of the external service.

Note: Kadex Music is an independent project and is not affiliated with, endorsed by, or officially associated with YouTube, YouTube Music, or Google.

---

## Screenshots

<p align="center">
  <img src="screenshots/home.png" alt="Kadex Home" width="45%">
  <img src="screenshots/library.png" alt="Kadex Library" width="45%">
  <img src="screenshots/player.png" alt="Kadex Player" width="45%">
  <img src="screenshots/lyrics.png" alt="Kadex Lyrics" width="45%">
  <img src="screenshots/settings.png" alt="Kadex Settings" width="45%">
</p><p align="center">
  <em>Home • Library • Player • Lyrics • Settings</em>
</p>---

## Technology

Technology| Purpose
Kotlin| Main programming language
Jetpack Compose| Declarative UI toolkit
Material 3 Expressive| Design system
AndroidX| Android components
MediaStore| Local music discovery
Android Media APIs| Media playback
NewPipe Extractor| Media extraction and metadata
InnerTube| Online service integration

---

## Design Philosophy

Kadex Music follows four core principles:

- Expressive: A distinctive visual identity built around modern Android design.
- Adaptive: Interface colors and surfaces respond to album artwork and device settings.
- Unified: Local and online music coexist within one listening experience.
- Efficient: Features are designed with resource consumption and performance in mind.

The goal is not simply to create another music player, but to provide a complete and cohesive music experience.

---

## Acknowledgements

Kadex Music builds upon the work of open-source projects, independent developers, and creative inspiration.

Special thanks to:

- Team NewPipe — For their work on NewPipe Extractor and open-source media extraction.
- Soundly by jonysc12 — For their work and contribution to the floating navigation bar design.
- Mochy Music by realidkroo — For inspiring the Kadex Home UI design and contributing to the visual direction of Kadex.

Respect and credit belong to the original authors and contributors.

---

## Development

Kadex Music is developed using a mobile-first Android development workflow.

The project explores native Android development through Kotlin and Jetpack Compose, with its core development process carried out directly from a mobile device.

From interface design to feature implementation, Kadex continues to evolve through experimentation, iteration, and continuous improvements.

<p align="center">
  <strong>Designed on a phone. Built from scratch.</strong>
</p>---

## Project Status

Kadex Music is currently in Beta development.

The project has evolved significantly from its original local-player concept, introducing online integration, account management, redesigned interfaces, advanced lyrics, playlists, listening statistics, and architecture-aware package management.

Development priorities include:

- Refining existing features.
- Fixing known issues.
- Improving application stability.
- Optimizing performance.
- Maintaining consistency across supported profiles and devices.

New features and improvements will continue to be introduced as development progresses.

---

## License

Closed-source software.

Kadex Music is proprietary software.

The source code, assets, designs, and all original content associated with this project are the property of their respective owners.

You may not copy, modify, redistribute, republish, sell, or use any part of this project without explicit written permission.

All rights reserved.

© 2026 Korvex

---

## Developer

<p align="center">
  <strong>Korvex</strong><br>
  <a href="https://github.com/dexvoid-git">GitHub</a> •
  <a href="https://t.me/kadexmusic_git">Telegram</a>
</p><p align="center">
  <em>Creating, experimenting, and building something expressive.</em>
</p><p align="center">
  Made with ❤️ using Kotlin and Jetpack Compose.
</p>
