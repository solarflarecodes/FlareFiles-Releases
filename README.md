<div align="center">

<img src="docs/icon.png" width="96" alt="FlareFiles icon">

# FlareFiles

**Copy and move files on Windows without losing any.**

[Download](https://github.com/solarflarecodes/FlareFiles-Releases/releases/latest) · [Report a problem](https://github.com/solarflarecodes/FlareFiles-Releases/issues)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/copying-dark.png">
  <img src="docs/copying-light.png" width="660" alt="FlareFiles copying a folder, with the speed, time left and progress">
</picture>

</div>

## What it does

- **Copies and moves** files and folders, and shows the speed and time left.
- **Checks its work.** Moves between drives are always checked. For copies, turn on *Check every file*.
- **Survives a crash.** If a transfer is cut off, open FlareFiles again and continue it with one press.
- **Queues transfers.** Drop more files on a running transfer, choose where they go, and they wait their turn.
- **Asks about existing files.** Keep both, replace or skip.
- **Pauses, stops and tries again** when you say so.
- **Stays light.** One file of about 3 MB, and no processor use while idle.
- **Fits your PC.** Light and dark themes, keyboard control and screen reader support.

## Install

1. Download `FlareFiles.exe` from the [latest release](https://github.com/solarflarecodes/FlareFiles-Releases/releases/latest).
2. Put it in a folder where it can stay, then open it.

There is no installer, and it doesn't need administrator rights.

> [!NOTE]
> FlareFiles has no code-signing certificate yet, so Windows may show "Windows protected your PC". Only download it from this page. To open it, choose **More info**, then **Run anyway**.

**Requires** 64-bit Windows. Tested on Windows 11 only.

## Use

1. Drop files or folders on the window, or use **Add Files** and **Add Folder**.
2. Choose a destination.
3. Pick **Copy** or **Move** at the top, then press the button in the middle.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/ready-dark.png">
  <img src="docs/ready-light.png" width="660" alt="A folder and a destination drive, ready to copy">
</picture>

### Settings

| Setting | What it does |
| --- | --- |
| Theme | Auto follows Windows. Or choose Light or Dark. |
| Show in right-click menu | Adds **Send with FlareFiles**. On Windows 11 it is under **Show more options**. |
| Turn on at startup | Starts FlareFiles in the system tray when you sign in. Closing the window keeps it there. To quit, right-click the tray icon. |

## How your files are protected

- When moving to another drive, an original is deleted only after its copy has been read back, matched and stored on the drive.
- An existing file is replaced only after the new one is complete and checked.
- A file gets its real name only when it is complete, so a crash doesn't leave half a file that looks finished.
- Links to other files or folders are never followed. When copying, they stay where they are and are listed at the end.

No app replaces a backup. Keep one of anything you can't lose.

## Good to know

- FAT32 drives can't hold files of 4 GB or more. FlareFiles tells you before it starts, and won't start until those files are left out.
- Windows file encryption (EFS) isn't carried over to the copy. The affected files are listed at the end.
- Not yet tested with a power cut, USB drives, a second monitor or EFS-encrypted files.

## Remove

1. In Settings, turn off **Show in right-click menu** and **Turn on at startup**.
2. Quit FlareFiles and delete `FlareFiles.exe`.
3. Delete the folder `%LOCALAPPDATA%\FlareFiles`.

## Report a problem

[Open an issue](https://github.com/solarflarecodes/FlareFiles-Releases/issues) with your Windows version, the FlareFiles version from Settings, and what happened. Issues are public, so hide private file names in screenshots.

---

By SolarFlareCodes. © 2026 SolarFlareCodes. All rights reserved.
