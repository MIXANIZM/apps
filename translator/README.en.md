# Translator

[Русский](README.md) | **English**

A small translator for Windows. It sits next to the clock and translates selected text, any part of the screen, and what you write.

**[Download Translator 0.7.0](https://github.com/MIXANIZM/apps/releases/download/translator-v0.7.0/Translator-Setup.exe)** (Windows 10 and 11, 64-bit, about 7 MB)

The program's own menus and windows are in Russian.

## What it does

* **Selected text.** Select text in any program, press the keys, and the translation appears next to it.
* **Part of the screen.** Draw a frame around a picture, a video or a window where text cannot be selected.
* **Replacing.** The selected text is replaced by its translation.
* **Writing in a style.** Business, friendly, polite, short, simple words, like a native speaker, advertising, or your own.

By default Russian is translated into English, and other languages into Russian. You can change this in the settings; there are 54 languages, and you choose which of them are shown and in what order.

![A frame on the screen and its translation](images/region.png)

![The window for writing](images/write.png)

## How to install

1. Download the installer from the link above and run it. You need no administrator rights and no GitHub account.
2. Windows may warn about an unknown publisher, because the program has no paid digital signature. Click "More info", then "Run anyway".
3. Click «Установить» (Install), then «Запустить» (Start). The settings open.
4. Get a free key from [Google AI Studio](https://aistudio.google.com/apikey) (you need a Google account), paste it into the field «Ключ Gemini» and click «Сохранить и проверить» (Save and check).

You can add a [DeepL API Free](https://www.deepl.com/pro-api) key as a spare for when Gemini does not answer. Do not share your keys with anyone.

## Keys

| Keys | What they do |
|---|---|
| `Ctrl+Alt+T` | Translate the selected text |
| `Ctrl+Alt+R` | Replace the selected text with its translation |
| `Ctrl+Alt+S` | Translate a part of the screen. `Esc` cancels |
| `Ctrl+Enter` | Translate in the writing window. Click the icon by the clock to open it |

You can change the keys in the settings.

On Huawei laptops you can use the F10 button that opens PC Manager. One press picks a part of the screen, two quick presses translate the selected text. Both can be switched on and off in the settings.

## Gemini models

The program asks the models in turn. If the first one is silent for about a second or its free limit has run out, it asks the next one and shows the first answer. You can change the order in the settings. To save the free limit, untick «Не ждать медленную» (Do not wait for a slow model) there.

## Browser menu

Works in Chrome, Edge, Opera, Yandex Browser, Brave and Vivaldi. The program puts the extension files in place itself.

1. Open the extensions page of the browser and turn on developer mode.
2. Click "Load unpacked".
3. Choose the folder shown in the program's settings under «Меню в браузере».

## Updating and removing

* Once a day the program looks for a new version and offers it. It is installed only after you click, and your settings and keys are kept. To check yourself, right-click the icon and choose «Проверить обновления».
* To remove it, open Windows Settings, Apps, Translator. Your settings and keys stay unless you tick the box to delete them.

## What data goes where

* The text or the part of the screen you translate is sent to Google Gemini. If a model is slow, the next Gemini model gets the same text too. If Gemini does not answer and you have added a DeepL key, the text goes to DeepL.
* **On the free plan Google may use your texts. Do not translate passwords or secret documents.**
* Pictures of the screen are not saved to disk.
* Keys are kept on your computer, in Windows Credential Manager.
* From GitHub the program only downloads information about new versions and the installer.
* Nothing is sent to the author.

## What is new

**0.7.0**

* Romanian and 36 more languages.
* In the settings you choose which languages are shown and in what order.

**0.6.0**

* Faster translation: the program no longer waits for a slow model.
* A queue of Gemini models in the settings.
* The window shows which model has translated.

**0.5.0**

* A new name: Translator. Settings and keys from earlier versions are carried over.
* If you used the browser extension, load it once again from the new folder.
* An update is checked before it is installed: a damaged or replaced file is refused.

© mixanizm
