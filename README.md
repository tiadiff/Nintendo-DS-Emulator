# DSZ: Nintendo DS emulator for Windows with the melonDS core

[![Latest release](https://img.shields.io/github/v/release/tiadiff/Nintendo-DS-Emulator?label=download&color=2ea44f)](https://github.com/tiadiff/Nintendo-DS-Emulator/releases/latest)
![Windows 10 and 11](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6)
![.NET 10](https://img.shields.io/badge/.NET-10-512BD4)
[![GPL v3 license](https://img.shields.io/badge/license-GPL%20v3-blue)](LICENSE)

DSZ plays Nintendo DS games in a window shaped like the console. The emulation is done by [melonDS](https://github.com/libretro/melonDS), used as a libretro core. Everything around it is a small native program in C# and Windows Forms: no web framework, no menus to study.

<img src="docs/images/nintendo-ds-emulator-windows.png" width="560" alt="DSZ, a Nintendo DS emulator for Windows: the two screens inside the shell of the console, with the buttons to open a game and speed it up">

[Get started](#get-started) · [Controls](#controls) · [Good to know](#good-to-know) · [How it works](#how-it-works)

## Features

- **Both screens, with touch.** The mouse is the stylus on the lower screen.
- **Xbox controller,** recognized as soon as it is connected.
- **Fast-forward** at 2x, 3x, 4x or without a limit.
- **Remembers the last game** and opens it at the next start.
- **Save files next to the game,** as standard `.sav` files.
- **Starts without the BIOS of the console,** thanks to the free one in melonDS.
- **Volume, brightness of the shell and frame rate counter.**

## Get started

1. Install the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0) for x64, if you do not have it.
2. Download `DSZ-1.0.1-win-x64.zip` from the [latest release](https://github.com/tiadiff/Nintendo-DS-Emulator/releases/latest) and extract it to a folder.
3. Start `dsz.exe`, click *SELECT ROM* on the shell and choose a `.nds` file. DSZ is not signed: if Windows asks, choose *More info* and then *Run anyway*.

No games are included. Use copies of the games you own, or homebrew.

The BIOS files of the console are not included either, because melonDS has free replacements. They do less than the originals: if a game does not start or shows wrong graphics, copy `bios7.bin`, `bios9.bin` and `firmware.bin`, taken from your own console, into the folder of `dsz.exe`. DSZ then opens the start menu of the console, and you start the game from there.

### Build from source

With the [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0):

```powershell
git clone https://github.com/tiadiff/Nintendo-DS-Emulator.git
cd Nintendo-DS-Emulator
dotnet build dsz.slnx -c Release
```

The program is `dsz\bin\Release\net10.0-windows\dsz.exe`.

## Controls

| Nintendo DS | Xbox controller |
| :--- | :--- |
| A, B | B, A |
| X, Y | Y, X |
| L, R | LB, RB |
| Start, Select | Menu (Start), View (Back) |
| D-pad | D-pad |
| Touch screen | Left mouse button on the lower screen |

The buttons are in the same position as on the console, so the letters are swapped. On the shell, the gear opens the settings, the double arrow turns fast-forward on and off, the slider sets the volume and *CLOSE* quits. Drag the shell to move the window.

## Good to know

- **The buttons need a controller.** The keyboard is not supported yet.
- There are no save states: use the save function of the game.
- Game Boy and Game Boy Advance games do not run. See [GBZ](https://github.com/tiadiff/GameBoy-Emulator) and [VB-GBA](https://github.com/tiadiff/GBA-Emulator-HelpWanted).

## How it works

DSZ is a libretro host. It loads `melonds_libretro.dll` through P/Invoke and answers its callbacks:

- **Video:** each frame of 256 × 384 pixels in XRGB8888 is copied to a bitmap and split between the two screens.
- **Sound:** the samples go to WASAPI through NAudio. The length of the audio buffer also sets the pace of the emulation.
- **Input:** XInput for the buttons, the position of the mouse for the touch screen.
- **Files:** system files are read from the folder of the program, saves from the folder of the game.

The code is in [`dsz`](dsz): `Form1.cs` has the window and the emulation loop, `LibretroWrapper.cs` the interface with the core.

## Contributing

Keyboard support, configurable buttons and save states are good places to start. See [CONTRIBUTING.md](CONTRIBUTING.md), and [SECURITY.md](SECURITY.md) for security problems.

## License

[GNU GPL v3](LICENSE), like the melonDS core. Nintendo DS is a trademark of Nintendo. This project is not affiliated with Nintendo or with the authors of melonDS.
