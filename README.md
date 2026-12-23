# AestralOS downloads

One ISO per computer type. Write it to a USB drive of 8 GB or more with [balenaEtcher](https://etcher.balena.io) (this erases the drive), then start the computer from it.

| File | For |
|---|---|
| `AestralOS-1.0-amd64.iso` | Normal 64-bit Intel and AMD PCs (1.1 is on its way) |
| `AestralOS-1.0.1-intel86.iso` | Old 32-bit Intel PCs (Pentium 4 or newer) (1.1 is on its way) |
| `AestralOS-1.1-surface-arm64.iso` | Surface Laptop 7 with Snapdragon |

To download, open the file above and press the download button. To check a download, compare its SHA-256 with `SHA256SUMS`.

Turn Secure Boot off first. On a Surface, save your BitLocker recovery key from <https://aka.ms/myrecoverykey> before you do.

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
