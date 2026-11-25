🇵🇱 [Wersja polska](Aktualizacje)

# Updates

RemoteFlow checks the [Releases page](https://github.com/jacek-nikiel/RemoteFlow/releases/latest) **8 seconds after start and once a day**. When a new version is available, a notice with the release notes appears in the bottom-right corner:

- **Install and restart** – downloads, verifies the signature, installs and starts the new version,
- **Later** – reminds you at the next check,
- **Skip this version** – no more reminders for this version (a manual check shows it again).

Installing closes the program and **all active connections** – the notice warns about it.

*Settings → Updates*: switch off automatic checks, and the **Check now** button.

## How it works for each installation type

| Installation | Update |
|---|---|
| Windows – `.exe` installer (NSIS) | In place, the installer runs in passive mode |
| Windows – `.msi` | In place |
| Linux – AppImage | The `.AppImage` file is replaced |
| Linux – `.deb` / `.rpm` | Installed with `pkexec` (administrator password prompt) |
| Linux – Arch package (pacman, also AUR) | Not installed by the program: the notice shows **Download the new version** (Releases page); install it with `sudo pacman -U ./remoteflow-X.Y.Z-1-x86_64.pkg.tar.zst`, an AUR package with your AUR helper |
| **Portable copy** (bare executable or the `remoteflow.portable` marker) | Downloads the signed **portable build** (not an installer), replaces its own file in the same folder and restarts. On Windows the previous file stays briefly as `remoteflow.exe.old` and is removed at the next start. The vault and settings stay. |

The program folder must be writable. If it is not (or the release has no portable build for your system), the notice shows **Download the new version**, which opens the Releases page.

Older portable copies: **1.13.3** only links to the Releases page (download the `…-portable` file and replace the current one); in **1.13.2** do not use "Install" – it would install a separate copy of the program.

## Update security

- Only packages from this repository's GitHub Releases are downloaded (`latest.json`).
- Every package is **signed** (minisign). The program installs only packages signed with the project key whose public part is in [`tauri.conf.json`](https://github.com/jacek-nikiel/RemoteFlow/blob/main/src-tauri/tauri.conf.json) (`plugins.updater.pubkey`). A modified or substituted package is rejected.
- Releases are built by GitHub Actions from the tagged source code – the build log is public.

## Problems

- **"Could not fetch a valid release JSON from the remote"** – no network / GitHub blocked by a firewall, or the latest release is not published yet. Try later or download the version manually.
- **Linux `.deb`/`.rpm`: no password prompt appears** – install a polkit agent for your desktop, or update the package manually (`sudo apt install ./file.deb`).
