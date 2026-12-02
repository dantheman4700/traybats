# LGSTray G703 battery monitor

A Windows tray app that shows the battery level of a Logitech G703 Lightspeed mouse.

<!-- TODO(owner): add photo/screenshot/GIF -->

## What it does and why

The app reads the battery state of a G703 Lightspeed over the HID++ 2.0 protocol and shows it in the Windows notification area. The tray tooltip shows the percentage. A left-click opens a small window with the percentage, voltage and power status. It exists to show the battery of one mouse in the tray. It is a G703-only derivative of andyvorld's LGSTrayBattery.

## Features

- Tray icon. The tooltip shows the device name, battery percentage and the time of the last update.
- Left-click the tray icon to open a window with battery percentage, voltage and power status.
- Right-click menu with Show and Exit.
- Battery status refreshed every 5 seconds.
- Reads the battery from HID++ 2.0 feature 0x1000, 0x1001 or 0x1004, whichever the device reports.

## Hardware

Parts:

- Logitech G703 Lightspeed mouse. The code matches USB vendor ID `0x046D` and product ID `0xC539`.
- A Windows PC.

No wiring. The app talks to the device through the HID interface.

## How it works

- At startup, `LGSTrayUI/App.xaml.cs` loads `appsettings.toml` from the app folder and starts the tray view model in `NotifyIconViewModel.cs`.
- A background task lists HID devices with vendor ID `0x046D`, keeps the ones with product ID `0xC539`, and opens the first one with hidapi. This search runs once. The 5-second timer starts only if a device was found.
- Each timer tick asks every found device for its battery status and updates the tooltip and the window.
- The device's HID++ feature table decides which battery feature is used. `LGSTrayHID/Features/` has one class per feature: `Battery1000.cs`, `Battery1001.cs` and `Battery1004.cs`.
- hidapi is called from .NET through P/Invoke (`LibraryImport("hidapi")` in `LGSTrayHID/HidApi/`). The DLL is copied next to the exe at build time.

Projects in `LGSTrayBattery.sln`: `LGSTrayUI` (WPF tray app, builds `LGSTray.exe`), `LGSTrayHID` (HID++ and hidapi), `LGSTrayCore` and `LGSTrayPrimitives`.

## Setup

Requirements:

- Windows.
- .NET 9 SDK. The projects target `net9.0-windows` and `net9.0`.
- Visual Studio 2022 with the .NET desktop development workload, or the `dotnet` CLI. The solution file was saved by Visual Studio 17.0.

Build and run from a Command Prompt:

```bat
git clone https://github.com/dantheman4700/traybats.git
cd traybats
dotnet build LGSTrayBattery.sln -c Release
LGSTrayUI\bin\Release\net9.0-windows\LGSTray.exe
```

In Visual Studio 2022, open `LGSTrayBattery.sln`, set `LGSTrayUI` as the startup project, and run it.

Not built or run in this environment. The steps follow the project files. TODO(owner): confirm them on a clean Windows install.

## Configuration

`LGSTrayUI/appsettings.toml` is copied next to the exe and read at startup. The file has these keys:

- `[UI]`: `enableRichToolTips`, `numericDisplay`.
- `[UserSettings]`: `selectedDevices`.
- `[HTTPServer]`, `[GHub]` and `[Native]`: enable flags, address, port and polling values.

In this tree, no key changes behavior. The code that reads `UI:numericDisplay` and `UserSettings:selectedDevices` is in `UserSettingsWrapper.cs`, and nothing calls those properties. The other sections have no reader.

The device IDs (`0x046D` and `0xC539`) are constants in `LGSTrayUI/NotifyIconViewModel.cs`. Changing them needs a code change.

## Status and known limitations

- The device is searched for once, at startup. If the mouse connects later, restart the app. The hotplug callback in `LGSTrayHID/HidApi/HidApiHotPlug.cs` is defined but never called.
- Only product ID `0xC539` is matched. Other devices are not listed.
- The tray icon is the app's own exe icon. The battery level appears in the tooltip and the window, not on the icon. Battery and indicator images are in `LGSTrayUI/Resources/`, but no code loads them.
- `UserSettingsWrapper` has a Start-with-Windows registry setter, but nothing in the UI calls it.
- Not built or run in this environment. TODO(owner): state the Windows version and hardware the project was tested on.
- TODO(owner): confirm whether `0xC539` is the G703 itself or its USB receiver.
- TODO(owner): decide whether to publish a release. The old readme said to download one, with no link.

## Credits

- [andyvorld/LGSTrayBattery](https://github.com/andyvorld/LGSTrayBattery), GPL-3.0. This project is derived from it.
- [hidapi](https://github.com/libusb/hidapi). `LGSTrayHID/libhidapi/hidapi.dll` is a custom build of hidapi 0.14.0 with hotplug support. Upstream offers three licenses: GPL-3.0, BSD, and the original HIDAPI license. TODO(owner): add the license texts next to the DLL.
- NuGet packages: Tomlyn, CommunityToolkit.Mvvm, Hardcodet.NotifyIcon.Wpf and Microsoft.Extensions.Hosting.

Changes from upstream:

- Matches only the G703 Lightspeed (vendor `0x046D`, product `0xC539`).
- Configuration moved to TOML (`appsettings.toml`, read with Tomlyn).
- Battery reading split into one class per HID++ battery feature, replacing `BatteryFeature.cs`.
- Removed: the GitHub workflow and publish script, the Assets folder, the NativeMethods files, `HidApiWinApi.cs`, `Program.cs`, and a duplicate `hidapi.dll`.

## License

GPL-3.0. See [LICENSE](LICENSE). The file is the upstream GNU GPL v3 text. This project is derived from andyvorld/LGSTrayBattery, which is GPL-3.0, so this project keeps that license.
