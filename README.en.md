# Axol5519

[Português](README.md) · English

The notch for Windows. Drag an image, link, file or text to the edge of your screen, and it stays there until you need it.

![An image is dragged to the top of the screen, the notch opens with its options and saves the image](docs/midia/demo.gif)

**[Download for Windows](https://github.com/caiopousa/axol5519/releases/latest/download/Axol5519-instalador.exe)** · [How to use it, in Portuguese](COMO-USAR.md) · [What’s new](CHANGELOG.en.md)

Free, no account, no ads, in English and Portuguese. **New in 0.2.0:** a ref’s image opens over the whole screen, refs can be sorted by date, and the app tells you when a file is already saved.

## What it does

- **Saves refs** in regular Windows folders, and finds them again by word or by color.
- **Takes screenshots** and finishes them on the spot, with a background, arrows and blur.
- **Records your screen** and zooms in on your clicks.
- **Gathers things on a board** and takes them all to a chat at once.
- **Keeps notes and tasks**, and reminds you on time.

![Axol5519 open at the top of the screen, with folders and saved images, an icon for each tool and the song that is playing](docs/midia/tela.png)

## Why it exists

When you collect references for work, they are scattered: an image in the browser, a link in a chat, a file on the desktop. Axol5519 lives at the edge of the screen, always one drag away, and gets out of the way when you don’t need it. What you save are regular files in your Documents folder: if you ever uninstall the app, they stay there.

## Install

You need 64-bit Windows 10 or 11.

1. [Download the installer](https://github.com/caiopousa/axol5519/releases/latest/download/Axol5519-instalador.exe), always the latest version. Only download it from here.
2. Open the file. If you see **Windows protected your PC**, choose **More info**, then **Run anyway**. The warning appears because the installer isn’t signed yet, which takes a paid certificate that identifies who made it.
3. It installs only for you, without an administrator password, and opens right away.

New versions arrive on their own. When one is ready, the notch tells you, and the option to restart and update appears in the `⋯` menu.

The app follows your Windows language. To change it, open `⋯` and **Language**.

## How to use it

1. Drag an image to the top of the screen. The notch opens and saves it.
2. Move the mouse to it to see what you saved, and start typing to search.
3. Hold the notch and drag it to any edge of the screen.

| Shortcut | What it does |
| --- | --- |
| `Ctrl+Alt+N` | Opens the notch |
| `Ctrl+Alt+P` | Takes a screenshot |
| `Ctrl+Alt+G` | Records the screen |
| `Ctrl+Alt+T` | Adds a task |

You can change the shortcuts in the `⋯` menu.

## Privacy

- **No account, no server, no usage tracking.** Whoever made the app receives nothing of what you save.
- **Your refs and notes** live in `Documents\Axol5519`, and your settings in `%APPDATA%\Axol5519`. To erase everything, choose **Uninstall** in the `⋯` menu and delete both folders.
- **Without you asking**, the app only talks to GitHub, to look for and download new versions. Apart from your IP address, which every site sees, nothing in the request identifies you or your computer.
- **When you save a link or an image from the browser**, it fetches the preview from the original site.
- **AI and Raindrop** only receive something if you connect them.
- **The microphone** starts off and only records if you turn it on. **The clipboard** is only read when you paste.

The full list is in the [privacy page, in Portuguese](PRIVACIDADE.md).

## Known limits

- 64-bit Windows only. There is no version for Mac, Linux or phones.
- The installer isn’t signed, hence the Windows warning.
- Tasks only remind you while the app is open. Anything you missed shows up when it comes back.
- A window is recorded by where it was: if it moves, the video doesn’t follow.
- Recordings run at 30 frames per second, up to 4K and up to 1 hour.
- Raindrop is one way: what you change there doesn’t come back here.
- Refs and notes aren’t encrypted. Anyone using your Windows account can open them.

## How it’s made

Axol5519 is built with **Electron**: the interface is a web page, in HTML, CSS and JavaScript, inside a borderless window that sticks to the edge of the screen. It uses no interface framework.

| Part | How it’s made | Why |
| --- | --- | --- |
| Interface and animations | Plain HTML, CSS and JavaScript | Every interaction is tuned by hand, with no library in between |
| Black hole | Drawn by the graphics card | It keeps moving without loading the processor |
| Screenshot | A frozen copy of the screen | You pick the area calmly, and nothing changes underneath |
| Recording | Compressed by the app itself, as a standard MP4 (H.264 and AAC) | It opens anywhere, and trimming loses no quality |
| Text in images and the music playing | Features built into Windows | Nothing leaves your computer |
| Refs and notes | Ordinary files, in ordinary folders | They stay yours without the app: notes are `.md`, and refs are the original files |
| AI and Raindrop keys | Encrypted by Windows | Only your Windows account can open them |
| Updates | Through the Releases on this page | It downloads only what changed between versions |

The price of this choice is size: the installer is over 100 MB because it carries a whole browser inside. The libraries used are in the [credits](CREDITOS.txt).

## Found a problem?

[Tell us what happened](https://github.com/caiopousa/axol5519/issues/new/choose), in English or Portuguese. The page is public, so leave out passwords, keys and personal data.

## Terms and credits

The app is free, and the code is not open. See the [terms of use](LICENSE), what you can do with [the name and logo](MARCA.md), and the [credits](CREDITOS.txt) for libraries and fonts.

Windows, GitHub, Raindrop, Anthropic, OpenAI, OpenRouter and Spotify are trademarks of their owners. Axol5519 is not affiliated with any of them.
