# AestralOS downloads

One ISO per computer type. Write it to a USB drive of 8 GB or more with [balenaEtcher](https://etcher.balena.io) (this erases the drive), then start the computer from it.

| File | For |
|---|---|
| `AestralOS-1.0-amd64.iso` | Normal 64-bit Intel and AMD PCs (1.1 is on its way) |
| `AestralOS-1.0.1-intel86.iso` | Old 32-bit Intel PCs (Pentium 4 or newer) (1.1 is on its way) |
| `AestralOS-1.1-surface-arm64.iso` | Surface Laptop 7 with Snapdragon |

To download, open the file above and press the download button. To check a download, compare its SHA-256 with `SHA256SUMS`.

Turn Secure Boot off first, because Arch Linux has no Secure Boot signature. On a Surface, follow [these steps](#start-it-on-the-surface-laptop-7).

## Start it on the Surface Laptop 7

This version runs from the USB drive and keeps your files and settings on it. It does not install to the internal drive, so Windows stays as it is.

Before you start:

1. Save your BitLocker recovery key from <https://aka.ms/myrecoverykey>. Turning Secure Boot off makes Windows ask for it.
2. Have a USB mouse ready in case the touchpad does not work the first time.

Then:

1. Plug the USB drive into the USB-A port, with the laptop off.
2. Hold **Volume Up** and press Power to open the firmware settings. Under Security, turn Secure Boot off. Under Boot configuration, allow starting from USB.
3. Turn the laptop off. Hold **Volume Down** and press Power to start from the USB drive.
4. Leave the start menu alone. It picks the right entry after 5 seconds, and the keyboard may not work there.
5. On the desktop, open **Surface setup**. It copies the graphics, sound and battery firmware from your own Windows, without changing Windows. Microsoft does not allow that firmware to be shared, so it is not in the download.
6. Restart from the USB drive.

If the screen stays dark, start again and pick the troubleshooting entry with a USB keyboard.

## Choose your desktop

New in version 1.1.

The installer asks which desktop you want. XFCE is on the USB drive. The others are downloaded while installing, so connect to the internet first. If a download fails, you get XFCE and can try again later.

| | amd64 | intel86 | Surface |
|---|---|---|---|
| XFCE, MATE, i3 | yes | yes | yes |
| KDE Plasma, GNOME, Cinnamon, LXQt, Hyprland, Sway | yes | no | yes |

The Surface version runs from the USB drive and has no installer. Open **Desktop and gaming** on its desktop instead. The same app is in the start menu after installing on a PC.

## Gaming setup

New in version 1.1.

Optional, on its own page in the installer or later in **Desktop and gaming**.

- **amd64:** Wine, Steam, Proton (GE-Proton), Lutris and Heroic Games Launcher.
- **intel86:** Wine. The others no longer support 32-bit computers.
- **Surface:** not available yet, because these programs are not made for Snapdragon.

## Tested so far

Only in virtual machines, not on real computers yet.
