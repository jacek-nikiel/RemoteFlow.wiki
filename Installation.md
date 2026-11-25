🇵🇱 [Wersja polska](Instalacja)

# Installation

Ready-made builds are on the [Releases](https://github.com/jacek-nikiel/RemoteFlow/releases/latest) page. They are built by GitHub Actions from the tagged source code – the build log of every release is public.

| System | File | Notes |
|---|---|---|
| Windows 10/11 x64 | `remoteflow_X.Y.Z_x64-setup.exe` | NSIS installer (recommended). Updates itself. |
| Windows 10/11 x64 | `remoteflow_X.Y.Z_x64_en-US.msi` | MSI installer (e.g. GPO/Intune deployment). Updates itself. |
| Linux x86_64 | `remoteflow_X.Y.Z_amd64.AppImage` | Single file, no installation. Updates itself. |
| Windows 10/11 x64 | `remoteflow_X.Y.Z_x64-portable.exe` | Portable – just the program file, no installation. Updates itself. |
| Linux x86_64 | `remoteflow_X.Y.Z_amd64-portable` | Portable – just the program file (`chmod +x`). Updates itself. |
| Debian / Ubuntu | `remoteflow_X.Y.Z_amd64.deb` | Updated with `pkexec` (administrator password). |
| Fedora / openSUSE | `remoteflow-X.Y.Z-1.x86_64.rpm` | Updated with `pkexec`. |
| Arch Linux / CachyOS / Manjaro | `remoteflow-X.Y.Z-1-x86_64.pkg.tar.zst` | Installed and updated with `pacman` (the program announces new versions). From the release after 1.15.1. |

## Windows

1. Download `…-setup.exe` and run it.
2. If **"Windows protected your PC"** (SmartScreen) appears – the program does not have a paid code-signing certificate yet. Click **More info → Run anyway**. Always download the file only from this repository's Releases page.
3. **Microsoft Edge WebView2 Runtime** is required – Windows 10/11 usually has it; the installer adds it if needed.

## Linux

Required libraries: WebKitGTK **4.1** and GTK **3** (details and commands for Ubuntu 22.04/24.04 and CachyOS/Arch: [docs/LINUX.md](https://github.com/jacek-nikiel/RemoteFlow/blob/main/docs/LINUX.md)).

**AppImage**
```bash
chmod +x remoteflow_*.AppImage
./remoteflow_*.AppImage
```
`libfuse.so.2` error → install `libfuse2` (Ubuntu 22.04), `libfuse2t64` (24.04+) or `fuse2` (Arch).

**.deb package**
```bash
sudo apt install ./remoteflow_X.Y.Z_amd64.deb
```

**.rpm package**
```bash
sudo dnf install ./remoteflow-X.Y.Z-1.x86_64.rpm
```

**Arch Linux package (.pkg.tar.zst)**
```bash
sudo pacman -U ./remoteflow-X.Y.Z-1-x86_64.pkg.tar.zst
```
pacman installs the required libraries; RDP (`freerdp`, `xorg-xwayland`), file pickers and clipboard helpers are optional dependencies – see `pacman -Qi remoteflow`.

Recommended extras:

| Feature | Package |
|---|---|
| Reliable password copy to the clipboard | `wl-clipboard` (Wayland) or `xclip` (X11) |
| System file pickers | `zenity` or `kdialog` |
| Native RDP client (FreeRDP) | `freerdp3-x11` (Ubuntu 24.04+), `freerdp` (Arch); on Wayland also `xwayland` |
| SSH agent login | `openssh-client` with a running agent |

Menu entry for an AppImage / bare executable: the `install-linux-desktop.sh` script (see the [README](https://github.com/jacek-nikiel/RemoteFlow/blob/main/README.md#linux-portable-desktop-icon)).

## Portable copy (USB drive)

1. Download the portable build: `remoteflow_X.Y.Z_x64-portable.exe` (Windows) or `remoteflow_X.Y.Z_amd64-portable` (Linux, then `chmod +x`) and save it in a folder of your choice. You can rename the file, e.g. to `remoteflow.exe`.
2. Create an **empty file `remoteflow.portable`** next to it.
3. The vault (`vault.json`) is created in the same folder – you can carry the program together with your data.

Without `remoteflow.portable` the program also runs without installation, but keeps the vault in the user's configuration folder.

A portable copy updates itself: it downloads the new portable build and replaces its own file – see [Updates](Updates).

## Where is my data?

| System | Vault `vault.json` |
|---|---|
| Windows | `%APPDATA%\remoteflow` |
| Linux | `~/.config/remoteflow` |
| Portable mode | next to the program file |

Updating or uninstalling the program does not remove the vault. Backups go to the `backups` folder next to the vault (configurable in [Settings](Settings)).

## Uninstalling

- Windows: *Settings → Apps → RemoteFlow → Uninstall*.
- Linux: `sudo apt remove remoteflow` / `sudo dnf remove remoteflow`, or delete the AppImage file.

To remove your data too, delete the vault folder (table above). **Without the vault and the Master Password the data cannot be recovered.**
