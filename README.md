# Happy Pony Arena — Official Downloads

This repository holds the official Windows installer for **Happy Pony Arena**.
There is no source code here. Only the installer, so players have one permanent link.

## Latest version

**0.6.3** — see the [Releases](../../releases/latest) page.

## How to install

1. Download `Happy-Pony-Arena-Setup-<version>.exe` from Releases.
2. Run it. Windows may show "unknown publisher" — click **More info → Run anyway**.
   The installer is not code-signed yet.
3. It installs to your user folder and creates a desktop shortcut.
4. The first launch can take up to a minute: the hosted server sleeps when idle, and the client retries while it wakes up. Don't close it during that wait.

## What the app does

Happy Pony Arena is a community ladder for **Pixel Gun 3D official tournaments**.
It reads your own game's local result history, tracks your ELO and rank, and shows
your match archive, badges, and forum.

- It does **not** modify your game.
- It does **not** download or install anything into Pixel Gun 3D.
- It only reads the game's own registry entries that the game already writes.

## Verify your download

Every release ships a `.sha256` file next to the installer. To check on Windows:

```
certutil -hashfile Happy-Pony-Arena-Setup-0.6.3.exe SHA256
```

The output must match the value in the `.sha256` file.

## Older versions

Previous installers stay attached to their own release tags and remain downloadable.
