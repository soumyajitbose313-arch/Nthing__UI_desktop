# NThing Laptop

A Nothing OS inspired desktop for Windows, built with [Rainmeter](https://www.rainmeter.net/). It brings a three-part dock, widgets, quick controls, menus, and selectable wallpapers to a laptop desktop.

This is an **unofficial reconstruction**. It is not Nothing OS, a Windows shell replacement, or the original NThing UI Pro release.

## Screenshots

**Desktop and dock** — A geometric clock, live widgets, and the three-part launcher dock over the red wallpaper.

![NThing Laptop desktop with clock, widgets, and dock](screenshots/desktop-red.png)

**Menus and quick controls** — The app menu, power panel, connectivity controls, media controls, and brightness and sound sliders.

![NThing Laptop menus and quick controls](screenshots/menus-and-controls.png)

**Settings** — A central panel for choosing widgets, menus, wallpapers, and appearance options.

![NThing Laptop settings panel](screenshots/settings.png)

**Wallpaper picker** — Preview and select wallpapers from the built-in collection.

![NThing Laptop wallpaper picker](screenshots/wallpaper-picker.png)

**Glass and orbit theme** — The same widgets and dock over a dark glass wallpaper with red accents.

![NThing Laptop with glass and orbit wallpaper](screenshots/desktop-orbit.png)

**Striped theme** — A bright red wallpaper option that shows how the UI adapts to different backdrops.

![NThing Laptop with red striped wallpaper](screenshots/desktop-stripes.png)

## What is included

- A left dock for utility and power actions, a middle dock for app shortcuts and search, and a right dock for system controls.
- Clock, date, weather, battery, storage, RAM, music, photo, and quote widgets.
- Settings for layout, theme, accent, dock position, widgets, and wallpapers. The four newer space wallpapers appear in **Settings → Wallpapers → New / Glass + Orbit**.
- Short hover lift and click feedback on dock controls, with an optional reduced-motion setting.
- A Kolkata weather preset that can be changed in `@Resources/Preferences.inc`.

## Requirements

- Windows 10 or 11.
- [Rainmeter](https://www.rainmeter.net/) 4.5 or newer.
- An internet connection for live weather. Other widgets can work offline.

Some features use Windows PowerShell, media sessions, or WMI. Their availability depends on the laptop and Windows permissions.

## Install from GitHub

The repository must contain the **complete** `NThing Laptop` skin folder, including `@Resources`, `Setup`, all widget folders, and the three dock folders. A motion or controls *update ZIP* alone is not a full installation.

1. Install and start Rainmeter.
2. Download this repository as a ZIP and extract it.
3. Copy the full `NThing Laptop` folder to your Rainmeter **Skins** directory. The resulting structure should be:

   ```text
   Rainmeter/Skins/
   └── NThing Laptop/
       ├── @Resources/
       ├── Setup/Setup.ini
       ├── Dock/Dock.ini
       ├── DockLeft/DockLeft.ini
       ├── Tray/Tray.ini
       ├── Settings/
       └── ...other widget folders
   ```

   The usual Skins directory is `%USERPROFILE%\Documents\Rainmeter\Skins`. If Documents is backed up to OneDrive, it may be `%USERPROFILE%\OneDrive\Documents\Rainmeter\Skins`. In Rainmeter, use **Manage → Open folder** to find the active location.
4. Right-click the Rainmeter tray icon and select **Refresh all**.
5. Open **Manage** in Rainmeter. Select **NThing Laptop → Setup → Setup.ini**, then click **Load**. Setup places the dock and widgets and closes itself.

If you are updating an existing installation, back up `@Resources/Preferences.inc` first. Copy the updated skin files over the existing folder, then **Refresh all**. Keep the full folder structure intact.

## Use the desktop

| Area | What it does |
| --- | --- |
| Left dock | Opens utility and power controls. |
| Middle dock | Opens configured shortcuts, search, files, and Settings. Hover over an icon to lift it; click for a short press effect. |
| Right dock | Opens quick controls for sound, brightness, and Windows connectivity panels. |
| Settings gear | Opens pages for widgets, menus, wallpapers, and appearance. |

Choose a wallpaper in **Settings → Wallpapers**. The four user-provided space wallpapers are on the **New / Glass + Orbit** page. Settings also offers dark/light appearance, accent choices, dock position, and Studio/Gallery layouts.

For an uninterrupted desktop, turn on Windows taskbar auto-hide: **Windows Settings → Personalization → Taskbar → Taskbar behaviors → Automatically hide the taskbar**. The Rainmeter dock does not replace Windows task switching, window previews, grouping, notification badges, or the full system tray. You can reveal the native taskbar by moving the pointer to its screen edge.

Rainmeter's **Game mode** is useful when running full-screen games.

## Personalize shortcuts and weather

Open `NThing Laptop/@Resources/Preferences.inc` in a text editor. Edit values under `[Variables]`, save the file, then right-click Rainmeter and choose **Refresh all**. For example:

```ini
[Variables]
City=Kolkata
Latitude=22.5726
Longitude=88.3639
Browser=https://www.google.com
ChatApp=https://web.telegram.org
AIApp=https://chatgpt.com
MusicApp=spotify:
Scale=1
ReducedMotion=0
```

`Latitude` and `Longitude` control the weather location; changing `City` alone only changes its label. Use a URL or an installed app's registered URI for shortcuts. Set `ReducedMotion=1` to disable the dock movement. If that line is absent, add it under `[Variables]`.

Other settings, including theme, dock edge, and wallpaper selection, are available in the skin's Settings panel. You can also edit their matching values in `Preferences.inc` and refresh Rainmeter.

## Controls and current limits

- Sound uses Rainmeter's audio support. Brightness uses Windows WMI and may be unavailable on some displays or without the necessary permissions; its displayed value may briefly lag.
- Wi-Fi, Bluetooth, and airplane buttons open the corresponding Windows controls. Their accent color is decorative and should not be read as a live radio status.
- Music title and artwork depend on Windows media-session support. Availability varies by player; this build does **not** use WebNowPlaying.
- The Start menu uses configured shortcuts rather than an automatically populated Windows app list.
- Some system actions still start a hidden PowerShell command and may have a short delay. App shortcuts in the dock are configured to launch directly.
- Multiple monitors, display scaling changes, sleep/resume, and long battery sessions have not been fully validated.

### Troubleshooting

| Problem | Check |
| --- | --- |
| The skin does not appear in Rainmeter | Confirm the folder is directly under the active Skins directory, then **Refresh all**. Avoid an extra nested folder from ZIP extraction. |
| The desktop is empty after installation | Load `NThing Laptop/Setup/Setup.ini` in Rainmeter Manage. |
| Weather is wrong or blank | Check internet access and the `City`, `Latitude`, and `Longitude` values in `Preferences.inc`. |
| A shortcut opens the wrong app | Edit its URL or URI in `Preferences.inc`, save, and refresh. |
| Brightness does not respond | Check whether Windows itself can change the built-in display brightness. External monitors usually need their own controls. |
| The Windows taskbar is still visible | Enable Windows taskbar auto-hide in Windows Settings; Rainmeter cannot apply this setting reliably for every session. |
| Motion feels too busy | Add `ReducedMotion=1` in `Preferences.inc` and refresh. |

## Publishing this project

Place this README at the repository root next to a `Skins/NThing Laptop/` directory, or adjust the install path above if your repository uses a different layout. Publish the **full skin**, not only an update ZIP. Remove generated files from `@Resources/Cache` and any personal paths or account details before committing. Check redistribution rights for bundled fonts, wallpapers, artwork, and other assets before making a public release. No third-party asset license is implied by this README.

## Credits

The visual direction comes from [Nothing](https://nothing.tech/) and the community [NThing UI project](https://github.com/Runixe786/NThing-UI). This laptop edition was independently reconstructed from public references and user-provided assets. It is not affiliated with or endorsed by Nothing.
