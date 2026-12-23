# TgDrive

[Русский](README.md) | **English**

A personal cloud drive for Windows. Your files are kept encrypted in your own private Telegram channel, and you use them like an ordinary folder on your computer.

**[Download TgDrive 0.9.1](https://github.com/MIXANIZM/apps/releases/download/tgdrive-v0.9.1/TgDrive-Setup.exe)** (Windows 10 and 11, 64-bit, about 14 MB)

The program itself speaks Russian only for now. The button names below are given as you will see them.

## What it does

* **A synced folder.** Choose a folder, and everything in it goes to the cloud and to your other computers by itself.
* **Files that take no space.** A file is visible in the folder but is downloaded only when you open it. For each file you choose: in the cloud, on the computer, or both.
* **A window like Explorer.** Folders, search, thumbnails, uploading and moving by drag and drop. Video and music play at once, without downloading.
* **Earlier versions and a trash.** A changed file is saved as a new version; a deleted one stays in the trash for 30 days.
* **Encryption.** Files and their names are encrypted on your computer. Telegram sees only encrypted attachments.
* **Proxy.** MTProto and SOCKS5, if Telegram is blocked where you are.

![The window](images/window.png)

![Large icons](images/tiles.png)

## Installing

1. Download the setup with the link above and run it. You need neither a GitHub account nor administrator rights. Those are needed only for the signs on files in Explorer, which are optional.
2. Windows may warn about an unknown publisher: the program has no paid digital signature. Click "More info", then "Run anyway".
3. Click «Установить» (Install), then «Открыть TgDrive» (Open).
4. Click «Создать новый ключ» (Create a new key). Your files are encrypted with this key.
5. Sign in to Telegram. You need an `api_id` and an `api_hash`, a free number and password for programs. Get them at [my.telegram.org](https://my.telegram.org): sign in with your phone number, open API development tools and create an application with any name.
6. Click «Создать канал» (Create a channel). The drive is ready.

**Save the recovery key right away**: «Настройки» (Settings), «Показать ключ восстановления» (Show the recovery key). Keep it somewhere other than this computer. Without it the files cannot be opened on another computer or after Windows is reinstalled, and nobody can help, not even the author.

## A second computer

Install the program, click «У меня уже есть ключ» (I already have a key) and paste the recovery key. After signing in to Telegram enter the channel address: it is shown in the settings on the first computer.

## Keys

| Keys | What they do |
|---|---|
| `Enter` | Open a file or folder |
| `F2` | Rename |
| `Delete` | Move to the trash |
| `Ctrl+A` | Select all |
| `Ctrl+X`, `Ctrl+V` | Move to another folder |
| `Ctrl+Shift+N` | New folder |
| `Backspace` or `Alt+←` | Back |
| `Alt+→`, `Alt+↑` | Forward, one folder up |
| `F5` | Refresh |
| `Esc` | Clear the selection |

Everything else is in the right-click menu.

## Updating and removing

* Once a day the program looks for a new version and offers it. It is installed only after you click. The key, the sign-in and the settings are kept, and interrupted transfers continue. To check yourself or to switch this off: «Настройки» (Settings), «Новые версии» (New versions).
* To remove it: Windows Settings, Apps, "TgDrive © mixanizm". The files in Telegram, the key and the sign-in stay, so after installing again everything opens as before.

## What data goes where

* Encrypted files and their names go to your private Telegram channel, under your account.
* The drive key, the Telegram sign-in, `api_id` and `api_hash` are kept on your computer, encrypted by Windows.
* From GitHub the program only downloads information about the new version and the setup itself.
* Nothing is sent to the author.

## Good to know

* This is not an official Telegram program. The files are kept on Telegram's servers under its rules: if the account or the channel is blocked, they are out of reach. **Do not keep the only copy of important files here.**
* Do not delete or edit messages in the drive's channel by hand.

## What's new

**0.9.1**

* Folders can also be dragged from the side panel: onto another folder, into the list or onto «Мой диск» (My drive).

**0.9.0**

* Files and folders can be dragged onto a folder in the list or in the side panel. Without the mouse: «Вырезать» (Cut) and «Вставить» (Paste) in the menu, `Ctrl+X` and `Ctrl+V`.
* Thumbnails of pictures in the cloud appear without opening the file. For this the program downloads pictures of up to 10 MB when they are visible in the list. To switch it off: «Настройки» (Settings), «Миниатюры» (Thumbnails).

**0.8.0**

* The first public version.
* The program finds new versions itself and installs them after you click.
* A new name: TgDrive © mixanizm. The setup replaces an earlier version. The key, the sign-in, the settings and the folder are kept.

© mixanizm
