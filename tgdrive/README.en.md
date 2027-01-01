# TgDrive

[Русский](README.md) | **English**

A personal cloud drive for Windows and Android. Your files are kept encrypted in your own private Telegram channel, and you use them like an ordinary folder on your computer.

**[Download TgDrive 0.10.16 for Windows](https://github.com/MIXANIZM/apps/releases/download/tgdrive-v0.10.16/TgDrive-Setup.exe)** (Windows 10 and 11, 64-bit, about 16 MB)

**[Download TgDrive 0.10.13 for Android](https://github.com/MIXANIZM/apps/releases/download/tgdrive-v0.10.13/TgDrive.apk)** (Android 11 or newer, less than 1 MB, a trial version)

**[On an iPhone](#iphone)** it opens as a web page, without the App Store (a trial version)

The program and the app speak Russian only for now. The button names below are given as you will see them.

> **Do not use your main Telegram account: take a second or even a third one.** In theory Telegram may block it, and the drive would be lost. There are no guarantees at all. Do not keep the only copy of important files here.

## What it does

* **A synced folder.** Choose a folder, and everything in it goes to the cloud and to your other computers by itself.
* **Files that take no space.** A file is visible in the folder but is downloaded only when you open it. For each file you choose: in the cloud, on the computer, or both.
* **A window like Explorer.** Folders, search, thumbnails, uploading and moving by drag and drop. Video and music play at once, without downloading.
* **Earlier versions and a trash.** A changed file is saved as a new version; a deleted one stays in the trash for 30 days.
* **Encryption.** Files and their names are encrypted on your computer. Telegram sees only encrypted attachments.
* **Closed folders.** A folder with documents opens only after a fingerprint, a face or a PIN, on all your devices at once.
* **Phone.** The same files in the Android app: viewing, uploading, photos by day, automatic upload of new pictures, files without internet.
* **Proxy in the Windows program.** MTProto and SOCKS5, if Telegram is blocked where you are.

![The window](images/window.png)

![Large icons](images/tiles.png)

## Installing

1. Download the setup with the link above and run it. You need neither a GitHub account nor administrator rights. Those are needed only for the signs on files in Explorer, which are optional.
2. Windows may warn about an unknown publisher: the program has no paid digital signature. Click "More info", then "Run anyway".
3. Click «Установить» (Install), then «Открыть TgDrive» (Open).
4. Click «Создать новый диск» (Create a new drive). The program leads you step by step.
5. It asks for an `api_id` and an `api_hash`, a free number and password for programs. They are given at [my.telegram.org](https://my.telegram.org/apps); the pictures show what to press there.
6. Sign in to Telegram with your number and the code, and click «Создать диск» (Create the drive).
7. Save the recovery key, for example mail it to yourself.

**Without the recovery key or the recovery password** the files cannot be opened on another computer or after Windows is reinstalled, and nobody can help, not even the author. Both are in «Настройки» (Settings), «Другой компьютер» (Another computer).

## A second computer

Install the program and click «У меня уже есть диск» (I already have a drive). There are two ways:

* **With the recovery password**, if you have set one. Sign in to Telegram, and the program finds the drive itself.
* **With the recovery key.** Sign in to the same Telegram account, and the drive is found by itself too.

## Phone

1. Download the Android file with the link above and open it. The phone will ask you to allow installing from the browser: the app is not in Google Play. Play Protect may warn about an unknown developer.
2. Tap «У меня уже есть диск» (I already have a drive) and use the recovery password or the recovery key. The `api_id` and `api_hash` are the same as on the computer. The app finds the drive's channel itself.
3. If there is no drive yet, tap «Создать новый диск» (Create a new drive).

Automatic photo upload, a fingerprint at the start and the rest are switched on in the «Ещё» (More) tab.

## iPhone

There is no app in the App Store. Use the page https://mxdrive.pages.dev and put it on the Home Screen. **This is a trial version: it has not been tested on a real iPhone yet.**

1. Open https://mxdrive.pages.dev in Safari.
2. Tap Share, the square with an arrow pointing up. If you do not see it, tap «⋯» first.
3. Choose “Add to Home Screen”, then “Add”. If it is not there, scroll the list down.
4. Open the new icon «Мои файлы» (My files) and sign in there: a sign-in made in Safari does not carry over.
5. Tap «У меня уже есть диск» (I already have a drive) or «Создать новый диск» (Create a new drive) and follow the steps.

New photos are not uploaded in the background, iOS does not let web pages do that: add them with the “+” button and keep the page open while files are on their way.

The page connects only to Telegram and keeps the sign-in and the drive key in the browser on your device. Check the address: enter your number, code and key only at https://mxdrive.pages.dev.

## Keys

| Keys | What they do |
|---|---|
| `Enter` | Open a file or folder |
| `F2` | Rename |
| `Delete` | Delete: only from this computer or everywhere, the program asks |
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
* On the phone the bell tells you about a new version. Tap «Обновить» (Update), and the phone asks whether to install it. The first time it asks you to allow installing from TgDrive. To check yourself: «Ещё» (More), «Версия приложения» (App version).
* To remove it: Windows Settings, Apps, "TgDrive © mixanizm". The files in Telegram, the key and the sign-in stay, so after installing again everything opens as before.

## What data goes where

* Encrypted files and their names go to your private Telegram channel, under your account.
* The drive key, the Telegram sign-in, `api_id` and `api_hash` are kept on your computer, encrypted by Windows.
* On the phone they are kept in the app's own storage, under a key of Android's secure storage.
* From GitHub the program and the app only download information about the new version and its file.
* Nothing is sent to the author.

## Good to know

* This is not an official Telegram program. The files are kept on Telegram's servers under its rules: if the account or the channel is blocked, they are out of reach. **Do not keep the only copy of important files here.**
* Do not delete or edit messages in the drive's channel by hand.

## What's new

**0.10.16, Windows**

* **Large files from Yandex Disk go on from where they stopped instead of starting over.** After a lost connection, a restart, and even if you stop the transfer and begin it again within three days. Those already begun go first.
* **After a lost connection the transfer goes on within two minutes.** The pause used to grow up to an hour. There is a button to try at once.
* Files deleted in Yandex in the meantime are skipped a whole folder at a time and are not counted as errors.

**0.10.15, Windows**

* **Moving from Yandex Disk without what Picasa leaves behind.** One check box leaves out all `.picasaoriginals`, `.picasa.ini` and `__MACOSX`. It is also there while a transfer is going on, no need to start anew. It is off at first: `.picasaoriginals` holds photos as they were before they were edited.

**0.10.14, Windows**

* **The list of files in Yandex is not counted anew each time.** The program keeps it on the computer, encrypted. After a restart the transfer goes on at once, and a count that was cut short continues.
* When everything in the list is through, the program compares it with Yandex once more and brings what is new.
* When choosing folders you see how old the list is, and can have it read again.

**0.10.13**

* **A large drive opens faster.** The page and the Android app show the last list of files at once and read what is new in the background. The Windows program, too, asks Telegram only for changes.
* **A map of the drive.** The Windows program puts a sealed list of all files into the channel, and a new device reads that one file instead of thousands of messages.
* **Moving from Yandex Disk** (trial) goes in two lanes: the largest files and the smallest at the same time. It shows the volume and roughly how much time is left.

**0.10.12, Windows**

* **Protection against clearing the computer by a slip.** If “cloud only” would take away more than 1 GB or 100 files, the program asks first, and for another 5 minutes it can be undone. You need not wait. The same from the Explorer menu. The settings have a second way: an hour without a question.
* **Clearing can be stopped half way**, the other files stay on the computer.
* **Moving from Yandex Disk** (trial) no longer stops at one file, and shows what it is waiting for. What is moved always stays only in the cloud.

**0.10.11, Windows**

* **Moving from Yandex Disk** (trial): “Создать” → “Перенести из Яндекс Диска…”. The program takes the files from Yandex one by one and puts them into TgDrive without haste. Only one file at a time needs room on the computer, and nothing changes in Yandex. It can be interrupted and goes on later.
* **No more rush for Telegram.** Many files go one by one with pauses. If Telegram asks for a rest, the program waits as long as asked and goes on by itself.
* **The folder on the computer can be changed with one button**, and a very big one no longer stops the program.
* **Service folders of other clouds are not sent.** If another cloud already looks after the chosen folder, the program warns you.

**0.10.10, Windows**

* “Send to” → TgDrive in the Explorer menu: the chosen files and folders are copied to the cloud, into the folder «С компьютера» (“From the computer”), and stay where they are. A file of the same name is not replaced, the new one gets a number.
* TgDrive is also shown when choosing a file in 32-bit programs.

**0.10.9, Windows**

* The Explorer menu shows where a file is kept now: that line says «сейчас так» (“as it is now”).
* The sign on a file changes by itself after a choice in the menu; there is no need to refresh the Explorer window. The sign of a downloaded file appears at once, not when all of them are done.

**0.10.8, Windows**

* Deleting in Explorer no longer deletes the file from the cloud without asking: it goes only from this computer, and a small window near the clock asks whether to delete it everywhere. Without an answer the file stays in the cloud. In the settings you can choose to be asked, to delete everywhere, or to keep files in the cloud.
* Deleting in the program window offers to delete from this computer or everywhere.
* The folder on the computer no longer downloads the whole drive by itself. Files are shown with a cloud sign and are downloaded when you open them or ask for it. The program asks before it downloads the whole drive.
* The transfers window shows the whole list: how many files are done, the percentage of each and of all together.

**0.10.7, Windows**

* The transfers window no longer jumps around: it keeps its place and fits in the program window, and a long list scrolls inside.
* A new drive starts with a folder called “Документы” (Documents). Your other devices find the drive by it even before there are any files.

**0.10.6**

* The recovery key can be mailed to yourself without a mail program: enter your address, and the letter opens on the site of Gmail, Yandex, Mail.ru or Outlook. On a computer the key is already copied, you only paste it. On the phone the letter opens in the mail app with the key in it.
* If the Telegram account already has a drive, the program offers to open it instead of silently creating a second one.
* Signing in with the key in the Windows program no longer needs the channel address.

**0.10.5**

* A clear first start, step by step and with pictures. The Telegram site opens with a button, and `api_id` and `api_hash` can be pasted both at once.
* A drive can be created on the phone too, without a computer.
* A recovery password: on a new device signing in to Telegram and this password are enough. It can be changed.
* The recovery key can be mailed to yourself.
* In the Android app the trash can be emptied, or only the selected files deleted for good.

**0.10.4, Android only**

* The folders for automatic photo upload are chosen in a tree: a checkbox on the left, and a tap on the name opens the folders inside. A ticked folder is taken together with new folders that appear in it.
* The camera stands apart from screenshots, downloads and pictures from messengers. The usual choice, the camera, takes only its own folder.

**0.10.3, Android only**

* A new viewer for photos and videos: the picture follows your finger and the next one slides in from the side. A tap shows a strip of the neighbouring photos; pinch or double-tap to zoom.
* A download queue under the bell and in «Ещё» (More): what is being saved to the phone and what is waiting for Wi-Fi. Start it right away or cancel it.
* Automatic photo upload: choose the phone folders and the cloud folder.

**0.10.2, Android only**

* Files and photos are selected with a long press. Without lifting the finger, move it over the neighbours to select them too. A file's menu opens with the three dots or with «Ещё» (More) at the bottom; it also has «Выбрать всё» (Select all).
* Files that are on the phone are marked with a green dot. Under «Ещё» (More) a small green phone can be chosen instead.

**0.10.1**

* An Android app, a trial version. It updates itself, like the program.
* A folder can be closed with a fingerprint, a face or a PIN on all devices at once: «Закрыть папку» (Close the folder) in its menu. In Explorer these files stay open.
* The address line works as in Explorer: every folder in it can be clicked, and a path can be typed.
* The «Передачи» (Transfers) button at the bottom right: what is being uploaded, how fast, pause and cancel.
* «Свойства» (Properties) in the menu of a file or folder. The hint about a file no longer pops up at once.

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
