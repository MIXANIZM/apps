# Screenshots © mixanizm

[Русский](README.md) · English

A Windows program that takes screenshots and opens them right away in a simple editor. Add an arrow or a note, outline something, paint over what others should not see, and paste the picture into a chat or an email.

The program's own menus and buttons are in Russian.

**[Download the installer](https://github.com/MIXANIZM/apps/releases/download/screenshots-v0.11.0/Screenshots-Setup.exe)** (version 0.11.0, less than 1 MB)

![Editor with arrows, frames, text and covering](images/editor.png)

![Selecting a part of the screen](images/area.png)

## How to install

1. Download and run the installer, then press “Yes”. No administrator rights or accounts are needed.
2. The program starts by itself and its icon appears near the clock. Later you can open it from the Start menu.

It needs 64-bit Windows 10 or 11.

**Windows may warn about an “unknown publisher”.** The program has no paid digital signature. Click “More info”, then “Run anyway”. The installer's SHA-256 is in [latest.json](latest.json).

## How to use

1. Press PrintScreen and select a part of the screen with the mouse.
2. The screenshot is already on the clipboard: you can paste it with Ctrl+V.
3. Add your marks in the editor, then press “Копировать” (Copy) or “Сохранить” (Save).

| Keys | Action |
|---|---|
| PrintScreen or Ctrl+Shift+2 | Capture an area |
| Ctrl+Shift+3 | Capture the whole screen |
| Ctrl+Shift+4 | Capture the active window |
| Ctrl+C, Ctrl+S | Copy, save (in the editor) |
| Ctrl+Z, Ctrl+Y | Undo, redo (in the editor) |

You can change the capture keys in the settings (“Настройки”), choose the folder for saved pictures and make the program start with Windows there. The usual folder is “Screenshots mixanizm” in your Pictures.

- **Hiding private data.** Use the “Закрыть” (Cover) tool: it paints over the place with a solid colour, and the finished picture holds no data under it. The mosaic only blurs, so do not use it for passwords.
- **Recent screenshots.** The last five are in the menu of the icon near the clock. They are kept in memory only and disappear when you exit the program.

![Settings](images/settings.png)

## Updates

Once a day the program checks for a new version. If there is one, it asks whether to update. After “Yes” it downloads the installer, verifies its checksum and installs it. Your settings are kept. You can turn the daily check off in the settings; the “Проверить” (Check) button next to it looks for an update right away.

## How to remove

Open Windows Settings → Apps → Installed apps, find Screenshots © mixanizm and choose Uninstall. The settings are removed too, your saved pictures stay.

## What data it sends

Your screenshots are never sent anywhere. No accounts or keys are needed. The program goes online only for updates: it reads a file with the version number on GitHub and, if you agree, downloads the installer from there. GitHub then sees your IP address and the program's version number.

## What is new

**0.11.0**: the “Проверить” (Check) button in the settings looks for a new version right away.

**0.10.0**: you can choose the folder for saved pictures in the settings.

**0.9.0**: the first public version, with an installer, removal through Windows Settings and updates.
