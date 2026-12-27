# Manong Diver for Windows (sounds: elevenlabs.io)

Download, extract, play. Manong Diver is a free 3D ocean diving game: you start on a small boat, check your gear, jump in, and meet 178 real animals on the way down to 10,935 m.

![The boat you start on](docs/boat.jpg)

## Download

### [Download the game for Windows](../../releases/latest/download/Manong-Diver-Windows-1.63.0.zip) (zip, 258 MB)

You can also get it from the [Releases page](../../releases/latest): click **Manong-Diver-Windows-1.63.0.zip** under "Assets".

Don't use the green **Code** button here. It gives you this page, not the game.

## How to play

1. Download the zip with the link above.
2. Right-click the zip and choose **Extract All**. Don't start the game from inside the zip.
3. Open the new folder **Manong Diver** and double-click **Manong Diver.exe**.

There is nothing to install, and the game needs no internet. Keep all the files of the folder together.

**If Windows shows "Windows protected your PC":** the app isn't signed, because a signature costs money every year. If you downloaded it from this page, click **More info**, then **Run anyway**.

## What you need

- Windows 10 or 11, 64-bit
- About 1 GB of free space
- A mouse and keyboard

The first start takes longer than the next ones, because your graphics card gets the game ready. On a slower computer the game lowers its own picture quality, and you can also choose it in Settings (O).

## Controls

| Key | What it does |
| --- | --- |
| W A S D | Move |
| Mouse | Look |
| Space, C | Up, down |
| Shift | Fast |
| E | Check gear, jump in, use |
| F | Flashlight |
| V | First or third person |
| L, M | Logbook, map |
| B | Back to the boat |
| 1 to 5 | Your items |
| H | Show or hide the list of keys |
| O | Settings, where you can also pick your own keys |

## About the game

| | |
| --- | --- |
| ![A green sea turtle over the seagrass](docs/turtle.jpg) | ![The bow of the Titanic](docs/titanic.jpg) |

- 178 real animals, each at its real depth, with a photo and facts in your logbook
- Scuba, heavy suits and submarines, each with its own depth limit
- The wrecks of the Titanic and USS Johnston, and the dives of Ahmed Gabr, the Trieste and the Deepsea Challenger
- Unsinkable Sam, a ship's cat you can rescue and bring on board
- Two divers, and gear and submarines to choose in Customize

![The Customize screen](docs/customize.jpg)

## Safe to play

- The app opens only its own game files, and it has no access to the internet.
- It needs no account and no administrator rights.
- Your settings and progress stay on your computer, in `%APPDATA%\Manong Diver`.
- To check your download, open PowerShell in its folder and run `Get-FileHash .\Manong-Diver-Windows-1.63.0.zip`. It must say:

      52EACC09CFD69673EA549102732F504488B69CF859239551F172546BBEE2D875

To remove the game, delete its folder and `%APPDATA%\Manong Diver`.

## It doesn't start?

Extract the whole zip first, and start the game from the extracted folder. If it still doesn't start, the file `log.txt` in `%APPDATA%\Manong Diver` says why.

## Source code and license

The game is open source under the [MIT license](LICENSE). The code, and a version that runs in the browser on Windows, Mac and Linux, is in [manong-diver-zip-open-source](../../../manong-diver-zip-open-source). The photos, sounds and the diver's moves have their own terms: see `CREDITS.txt` in the zip. The sounds and voices were made with [ElevenLabs](https://elevenlabs.io).
