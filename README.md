# Stenkammaren (Stone Chamber)

Realistic 3D chess in a torchlit chamber deep underground, where stone statues grind across the floor and crush each other to rubble. For Windows and Linux, free, works offline, in English and Swedish.

![The chamber](img/board.jpg)

**[Download for Windows](https://github.com/Oakbloom/stenkammaren/releases/latest/download/Stenkammaren-Setup.exe)** (about 130 MB, 64-bit Windows 10 or 11)

**Download for Linux:** [Fedora (.rpm)](https://github.com/Oakbloom/stenkammaren/releases/download/v1.1.1/Stenkammaren-1.1.1.x86_64.rpm) or [other systems (.AppImage)](https://github.com/Oakbloom/stenkammaren/releases/download/v1.1.1/Stenkammaren-1.1.1-x86_64.AppImage) (about 130 MB, 64-bit)

There is also a [simpler 2D version that runs in the browser](https://www.oakbloom.se/#arcade/stenkammaren).

## Install on Windows

1. Download and open `Stenkammaren-Setup.exe`.
2. Windows may warn about an unknown publisher, because the installer is not signed. Choose **More info**, then **Run anyway**.
3. No administrator rights are needed. Remove it like any other app in Windows Settings.

## Install on Linux

- **Fedora:** run `sudo dnf install ./Stenkammaren-1.1.1.x86_64.rpm` in the download folder. The package is not signed, so add `--nogpgcheck` if dnf asks for a signature. Remove it with `sudo dnf remove stenkammaren`.
- **Other systems:** run `chmod +x Stenkammaren-1.1.1-x86_64.AppImage` and open the file. It has only been tested on Fedora so far.

## Graphics

Choose Low, Medium, High or Ultra, or set resolution, frame rate, statues, shadows, reflections, light beams, anti-aliasing, depth of field and rubble one by one. On computers with two graphics chips the installer asks Windows to run this game on the stronger one. The game can lower the graphics by itself if the computer cannot keep up.

![Graphics menu](img/graphics.jpg)

## Play

Against the computer on four levels, or two players on the same screen, with all the rules of chess. Drag to turn the camera, scroll to zoom, **F11** for full screen, **U** undo, **T** hint, **V** flip the board.

![A queen crushes a pawn](img/fight.jpg)

This repository holds the download, not the source code. Made by [Oakbloom](https://www.oakbloom.se) with Claude.
