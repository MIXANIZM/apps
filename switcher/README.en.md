# Switcher

[Русский](README.md) | **English**

A small program for people who type in Russian and English. Typed `ghbdtn` instead of `привет`? Press Insert: the word is corrected and the keyboard layout is switched.

**[Download Switcher 0.2.0](https://github.com/MIXANIZM/apps/releases/download/switcher-v0.2.0/Switcher-Setup.exe)** (Windows 11, 64-bit, under 1 MB)

The program's own menus and windows are in Russian.

## What it does

* **The last word.** Typed it in the wrong layout? Press Insert and it is converted: `ghbdtn` → `привет`. No need to erase and retype.
* **The word at the cursor.** Put the cursor in any word or right after it and press Insert.
* **Selected text.** Select up to 300 characters and press Insert.
* **Accidental capitals (Smart Caps).** If Shift was held too long, `ПРивет` becomes `Привет` after the space. Words such as `СДЭКом` can be added to the exceptions; the program also remembers a word itself once you undo its correction twice.
* **The icon next to the clock** shows the layout: RU or EN.

Pressing the key again brings the text back. The program is made for two layouts: Russian and English.

![The menu of the icon](images/menu.png)

![The window with Smart Caps exceptions](images/exceptions.png)

## How to install

1. Download the installer from the link above and run it. You need no administrator rights, accounts or keys.
2. Windows may warn about an unknown publisher, because the program has no paid digital signature. Click "More info", then "Run anyway".
3. Click «Установить» (Install), then «Запустить» (Start). An RU or EN icon appears next to the clock. Windows may hide it behind the `^` arrow.
4. If you already use another layout switcher, close it: two such programs get in each other's way.

**About antivirus programs.** To know the last word, the program sees key presses. All layout switchers work this way, but an antivirus may still be suspicious, especially as the program is not signed. The installer was scanned with Windows Defender before the release, and no threats were found.

## Keys

| Key | What it does |
|---|---|
| `Insert` | Converts the selected text, the last word or the word at the cursor to the other layout |
| `Insert` again | Brings it back |
| `Insert` right after Smart Caps | Undoes the correction of capitals |

You can choose another key in the menu of the icon («Клавиша»): Pause, Scroll Lock, Menu or F1–F12. `Shift+Insert` and `Ctrl+Insert` work as usual.

Where it does not work:

* in password fields, which the program leaves alone;
* in windows started as administrator: Windows does not let ordinary programs in;
* if the editor itself, such as Word, has already corrected the word, the program may skip it.

## Updating and removing

* Once a day the program checks for a new version and offers it. It is installed only after you click, and your settings and exceptions are kept. The file is checked before it is installed: a damaged or replaced one is refused.
* You can check yourself («Проверить обновления») or turn the daily check off («Проверять обновления раз в день») in the menu of the icon.
* To remove it: Windows Settings, Apps, Switcher. Your settings and exceptions stay unless you tick the box to delete them.

## What data goes where

* The text you type is not sent anywhere, not saved to disk and not written to the log.
* Only the latest key presses are kept in memory. They are forgotten after a pause, a mouse click or a switch to another window.
* When you press the key, the program reads the text next to the cursor or the selected text to convert it, and forgets it at once.
* Your settings, the list of exceptions and a work log are stored on your computer. The log has only technical entries, none of your words.
* From GitHub the program only downloads the information about a new version and the installer itself.
* Nothing is sent to the author.

## What's new

**0.2.0**

* First public release.
* An installer, removal through Windows Settings, and updates with one click.
* The key can be chosen in the menu of the icon.

© mixanizm
