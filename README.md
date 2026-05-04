# mpv-copyStuff

This script copies to clipboard the:
- Filename (With Extension) or URL Link
- Full Filename Path
- Current Video Time (HH:MM:SS.MS)
- Current Displayed Subtitle Text
- Video Title
- Video Metadata

## Installation

Put the script `copyStuff.lua` in your scripts folder, usually in:
- Windows: `"C:\Users\Username\AppData\Roaming\mpv\scripts"`.
- Linux and MacOS: `"~/.config/mpv/scripts/"`.

To work, the script needs:
- Windows: `Powershell`.
- Linux/X11: `xclip`.
- Linux/Wayland : `xclip` or `wl-clipboard`.
- MacOS: `pbcopy` (not tested).

## Hotkeys

<div align="center">

| What is Copied                       | Hotkey     |
| ------------------------------------ | ---------- |
| **Filename or URL Link**             | **CTRL+f** |
| **Full Filename Path**               | **CTRL+p** |
| **Current Video Time (HH:MM:SS.MS)** | **CTRL+t** |
| **Current Displayed Subtitle Text**  | **CTRL+s** |
| **Video Duration**                   | **CTRL+d** |
| **Video Metadata**                   | **CTRL+m** |
| **Video Title**                      | **CTRL+T** |

</div>

# Screenshots

![ss1](https://readmes-cdn.riyt.dev/mpv-copyStuff/example-01.jpg)
![ss2](https://readmes-cdn.riyt.dev/mpv-copyStuff/example-02.jpg)
![ss3](https://readmes-cdn.riyt.dev/mpv-copyStuff/example-03.jpg)
![ss4](https://readmes-cdn.riyt.dev/mpv-copyStuff/example-04.jpg)
