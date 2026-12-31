# Shrine Player

**A modern, customizable Windows video player.**

Shrine Player is a desktop video player built with Rust, designed around a clean interface, customizable themes and a dedicated local video library.

Discord server: Coming soon, for now DM shrineplayercreator on Discord
---

## Overview

Shrine Player provides a centralized place to organize and watch your local video files, with a minimal interface and configurable playback experience.

Built with Rust and powered by VLC, Shrine Player focuses on local video playback, customization and a dedicated Windows desktop experience.

## Features

### Video Playback

- Local video playback powered by VLC / libVLC.
- Playback speed control.
- Volume adjustment.
- Video progress and seeking controls.
- Playlist functionality.
- Support for multiple video formats through VLC and its installed codecs.

### Video Library

- Automatic video library directory detection.
- Dedicated `Shrine Player Music` folder.
- Direct-folder video scanning.
- No additional subfolders required.
- Designed specifically for video files.
- Automatically ignores non-video files.

### Appearance & Themes

- Shrine theme.
- Void theme.
- Monochrome theme.
- Light theme.
- Custom JSON theme support.
- Theme customization and management.
- Persistent appearance preferences.

### Window & Display

- Standard player window.
- Mini-player mode.
- Compact playback interface.
- Dedicated window size configurations.
- Custom Windows application icon.

### Settings & Profiles

- General settings.
- Playback settings.
- Appearance and themes.
- Window and display settings.
- Video library settings.
- Audio settings.
- Performance settings.
- Storage and data settings.
- Multiple settings profiles.

---

## System Requirements

| Requirement | Supported configuration |
|---|---|
| Operating System | Windows 10 / Windows 11 |
| Architecture | 64-bit (x64) |
| Processor | x64-compatible processor |
| Memory | Depends on video resolution and playback |
| Video playback | VLC Media Player 64-bit |
| Internet | Not required for local playback |

**Important:** Shrine Player is currently a Windows desktop application. macOS, Linux and ARM64 Windows are not officially supported.

Windows 10 compatibility should be considered subject to testing on the relevant Windows version.

---

## Dependencies

### VLC Media Player

Shrine Player uses VLC's libVLC playback engine.

A compatible 64-bit VLC installation is required.

Download VLC from its official website:

https://www.videolan.org/vlc/

Shrine Player does not include a complete VLC installation.

---

## Installation

1. Open the [Releases page](../../releases).
2. Download the latest Shrine Player Windows installer.
3. Run the downloaded `.exe`.
4. Follow the installation wizard.
5. Ensure VLC Media Player is installed.
6. Launch Shrine Player.

The installer checks for the required VLC installation.

---

## Video Library Setup

Shrine Player uses a dedicated folder inside your Windows Music directory.

### Default directory

```text
C:\Users\<YourUsername>\Music\
└── Shrine Player Music\
    ├── Example Video.mp4
    ├── Another Video.mkv
    └── Third Video.avi
```

### Adding videos

1. Open your Windows Music folder.
2. Open `Shrine Player Music`.
3. Place your video files directly inside.
4. Open Shrine Player and access your library.

**Library rules:**

- Videos only.
- Files must be directly inside the library folder.
- Subfolders are not part of the library scan.
- Non-video files are ignored.

Supported playback formats depend on VLC and the installed codecs.

---

## Themes

Shrine Player includes several built-in appearance options.

| Theme | Description |
|---|---|
| Shrine | Default Shrine Player appearance |
| Void | Dark-themed appearance |
| Monochrome | Minimal monochromatic appearance |
| Light | Light interface appearance |
| Custom | User-configurable appearance |

Custom JSON themes allow users to personalize the application's visual appearance.

---

## Troubleshooting

### Videos will not play

- Check that VLC Media Player is installed.
- Confirm that you're using 64-bit VLC.
- Try another video file.
- Check whether VLC can play the same file independently.

### Videos are missing from the library

- Check that the folder is named `Shrine Player Music`.
- Confirm that the videos are directly inside the folder.
- Make sure the files are supported by your VLC installation.

### Shrine Player does not launch

- Try launching the application again.
- Check Windows security notifications.
- Confirm that the installed application files are present.
- Verify that your Windows installation meets the system requirements.

### Playback problems

- Check the video file.
- Check VLC compatibility.
- Restart Shrine Player.

---

## Updates

Official releases, installer downloads and version information are published through GitHub Releases.

Users should download updates from the official Shrine Player release page.

Each release includes its own version number and corresponding Windows installer.

---

## Privacy

Shrine Player is designed for local video playback.

Your video library is stored on your computer in the designated Windows Music directory.

No online account is required for normal local playback.

*This description concerns the intended local-library design; it is not a claim that every application component has undergone an independent privacy audit.*

---

## Licensing & Ownership

Shrine Player is proprietary software.

Copyright © 2026 Shrine Player. All rights reserved.

- Source code is not publicly available.
- Unauthorized redistribution is prohibited.
- Unauthorized modification is prohibited.
- The application may not be repackaged or sold without permission.

Downloading Shrine Player does not grant ownership of its source code or intellectual property.

---

## Project Information

| Detail | Information |
|---|---|
| Project | Shrine Player |
| Application type | Windows desktop video player |
| Primary language | Rust |
| Interface framework | egui / eframe |
| Playback engine | VLC / libVLC |
| Distribution | Windows installer |
| Source availability | Closed source |
| Release channel | GitHub Releases |

---

**Shrine Player**

*Your videos. Your library. Your experience.*
