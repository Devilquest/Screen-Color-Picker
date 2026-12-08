<div align="center">

# Screen Color Picker

**Windows desktop utility that displays the RGB, HSL, and Hex values of the pixel under the mouse pointer.**

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](#changelog)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Platform-Windows-0078d6.svg)
![.NET Framework](https://img.shields.io/badge/.NET%20Framework-4.7.2-512bd4.svg)

</div>

---

## Table of Contents
- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [How it Works](#how-it-works)
- [Getting Started](#getting-started)
- [Architecture & Technologies](#architecture-and-technologies)
- [Credits & Contact](#credits-and-contact)
- [Changelog](#changelog)
- [License](#license)

---

## About the Project

Screen Color Picker is a Windows Forms C# utility that reads the screen pixel beneath the mouse cursor in real time using Win32 GDI calls. It displays a live color swatch alongside `RGB`, `HSL`, and `Hexadecimal` values, and supports locking the captured color globally with `F10`.

---

## Key Features
- **Live Pixel Sampling**: Reads the color of the pixel under the cursor anywhere on screen via `user32.dll` (`GetDC`) and `gdi32.dll` (`GetPixel`).
- **Multi-Format Readout**: Displays the sampled color in `RGB` (0 to 255 per channel), `HSL` (Hue, Saturation %, Lightness %), and `#RRGGBB` Hexadecimal fields alongside a preview swatch.
- **Global Color Lock (`F10`)**: Pressing `F10` pauses cursor sampling via `GetAsyncKeyState` so the mouse can move freely to select or copy the displayed values; pressing `F10` again resumes live sampling.

---

## How it Works

1. **Launch the application**: Run `ScreenColorPicker.exe` and move the cursor over any pixel on screen.
2. **Lock the sampled color**: Press `F10` to freeze the preview swatch and `RGB`, `HSL`, and `Hex` fields.
3. **Resume live sampling**: Press `F10` again to unlock and resume tracking the pixel under the cursor.

---

## Getting Started

### Prerequisites
- **Windows**: Windows OS with [.NET Framework 4.7.2](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net472) or later.
- **Visual Studio / MSBuild**: Required only when building from source.

### Building from Source
1. **Clone the repository**:
   ```bash
   git clone https://github.com/Devilquest/Screen-Color-Picker.git
   ```
2. **Open the solution**:
   Open `ScreenColorPicker.sln` in Visual Studio and build the `Release` configuration to produce `ScreenColorPicker.exe`.

---

## Architecture & Technologies <a id="architecture-and-technologies"></a>

### Tech Stack

| Component | Technology | Purpose |
| :--- | :--- | :--- |
| **Language** | C# | Sampling loop, color conversion, and hotkey handling |
| **UI Framework** | Windows Forms (WinForms) | Desktop window, color preview swatch, and readout fields |
| **Runtime** | .NET Framework 4.7.2 | Windows execution environment |
| **System Interop** | Win32 P/Invoke (`user32.dll`, `gdi32.dll`) | Screen pixel capture (`GetDC`, `GetPixel`) and global `F10` polling (`GetAsyncKeyState`) |

### Project Structure

```text
ScreenColorPicker/
├── ScreenColorPicker.sln              Visual Studio solution file
└── ScreenColorPicker/
    ├── ScreenColorPicker.csproj       MSBuild project configuration
    ├── App.config                     .NET Framework runtime configuration
    ├── favicon.ico                    Application icon
    ├── Program.cs                     Application entry point
    ├── MainForm.cs                    Pixel capture, F10 lock toggle, and color formatting
    ├── MainForm.Designer.cs           WinForms layout definitions
    ├── MainForm.resx                  Form resources
    └── Properties/
        ├── AssemblyInfo.cs            Assembly version and metadata
        ├── Resources.Designer.cs      Generated resource wrapper
        ├── Resources.resx             Embedded resources
        ├── Settings.Designer.cs       Generated settings wrapper
        └── Settings.settings          Application settings definition
```

---

## Credits & Contact <a id="credits-and-contact"></a>

### Authors
- **Devilquest** - *Lead Developer* - [@devilquest](https://github.com/devilquest)

### Related Projects
- **[ChromaSight](https://github.com/Devilquest/ChromaSight)**: Mobile-first web application for real-time camera color identification and palette matching.

---

## Changelog

### [1.0.0]
- **Added**: Initial release.
  - **Real-time pixel sampling**: Live screen pixel capture displaying swatch preview plus `RGB`, `HSL`, and `Hex` values.
  - **Global `F10` color lock**: Toggleable sampling lock for copying captured color values.

---

## License
This project is licensed under the [MIT License](LICENSE).

Copyright &copy; 2021 Devilquest.

---

## Donations
**Donations are always greatly appreciated. Thank you for your support!**

<div align="center">
<a href="https://www.buymeacoffee.com/devilquest" target="_blank"><img src="https://i.imgur.com/RHHFQWs.png" alt="Buy Me A Dinosaur"></a>
</div>
