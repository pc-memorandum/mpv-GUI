# mpv-GUI

mpv-GUI is a multimedia player that works as a frontend for mpv.

Its standout feature is Scene Search, which allows you to browse through a video by extracting and displaying frames at intervals ranging from 15 seconds to 5 minutes.

### Main Window
![Main Window](main.webp)

### Scene Search
![Scene Search](scene-search.webp)

### Settings
![Settings](settings.webp)

## System Requirements

Designed for Windows 10 and Windows 11.

In most environments, no additional runtime installation is required. However, depending on your system, you may need to install the Visual C++ Redistributable (x64).

[Download Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist?view=msvc-170)

## Installation and Uninstallation

Extract the archive to any folder and run `mpv-GUI.exe` to launch the application.

The application only writes to the Windows Registry when configuring file associations (Default Apps). Otherwise, it does not use the Registry.

To uninstall, simply delete the application folder.

## Download

Download the latest version from the [Releases](../../releases/latest) page.

## License

mpv-GUI is licensed under the GNU General Public License v3.0 (GPL-3.0).

This project uses mpv. Third-party components retain their respective licenses.

### Third-Party Components

- mpv: https://github.com/mpv-player/mpv
- mpv Windows build: https://github.com/shinchiro/mpv-winbuild-cmake

mpv is licensed under GPL-2.0-or-later.
