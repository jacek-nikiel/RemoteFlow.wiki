🇬🇧 [English version](Installation)

# Instalacja

Gotowe wersje są na stronie [Releases](https://github.com/jacek-nikiel/RemoteFlow/releases/latest). Budują je GitHub Actions z kodu oznaczonego tagiem – log budowania każdego wydania jest publiczny.

| System | Plik | Uwagi |
|---|---|---|
| Windows 10/11 x64 | `remoteflow_X.Y.Z_x64-setup.exe` | Instalator NSIS (zalecany). Aktualizuje się sam. |
| Windows 10/11 x64 | `remoteflow_X.Y.Z_x64_en-US.msi` | Instalator MSI (np. wdrożenia GPO/Intune). Aktualizuje się sam. |
| Linux x86_64 | `remoteflow_X.Y.Z_amd64.AppImage` | Jeden plik, bez instalacji. Aktualizuje się sam. |
| Windows 10/11 x64 | `remoteflow_X.Y.Z_x64-portable.exe` | Wersja przenośna – sam plik programu, bez instalacji. Aktualizuje się sama. |
| Linux x86_64 | `remoteflow_X.Y.Z_amd64-portable` | Wersja przenośna – sam plik programu (`chmod +x`). Aktualizuje się sama. |
| Debian / Ubuntu | `remoteflow_X.Y.Z_amd64.deb` | Aktualizacja przez `pkexec` (hasło administratora). |
| Fedora / openSUSE | `remoteflow-X.Y.Z-1.x86_64.rpm` | Aktualizacja przez `pkexec`. |
| Arch Linux / CachyOS / Manjaro | `remoteflow-X.Y.Z-1-x86_64.pkg.tar.zst` | Instalacja i aktualizacja przez `pacman` (program informuje o nowych wersjach). Od wydania po 1.15.1. |

## Windows

1. Pobierz `…-setup.exe` i uruchom.
2. Jeśli pojawi się **„System Windows ochronił ten komputer”** (SmartScreen) – program nie ma jeszcze płatnego certyfikatu podpisu kodu. Kliknij **Więcej informacji → Uruchom mimo to**. Zawsze pobieraj plik wyłącznie ze strony Releases tego repozytorium.
3. Wymagany jest **Microsoft Edge WebView2 Runtime** – w Windows 10/11 zwykle już jest; instalator doinstaluje go w razie potrzeby.

## Linux

Wymagane biblioteki: WebKitGTK **4.1** i GTK **3** (szczegóły i polecenia dla Ubuntu 22.04/24.04 oraz CachyOS/Arch: [docs/LINUX.pl.md](https://github.com/jacek-nikiel/RemoteFlow/blob/main/docs/LINUX.pl.md)).

**AppImage**
```bash
chmod +x remoteflow_*.AppImage
./remoteflow_*.AppImage
```
Błąd `libfuse.so.2` → doinstaluj `libfuse2` (Ubuntu 22.04), `libfuse2t64` (24.04+) lub `fuse2` (Arch).

**Pakiet .deb**
```bash
sudo apt install ./remoteflow_X.Y.Z_amd64.deb
```

**Pakiet .rpm**
```bash
sudo dnf install ./remoteflow-X.Y.Z-1.x86_64.rpm
```

**Paczka Arch Linux (.pkg.tar.zst)**
```bash
sudo pacman -U ./remoteflow-X.Y.Z-1-x86_64.pkg.tar.zst
```
pacman doinstaluje wymagane biblioteki; RDP (`freerdp`, `xorg-xwayland`), okna wyboru plików i obsługa schowka to zależności opcjonalne – zobacz `pacman -Qi remoteflow`.

Zalecane dodatki:

| Funkcja | Pakiet |
|---|---|
| Niezawodne kopiowanie haseł do schowka | `wl-clipboard` (Wayland) lub `xclip` (X11) |
| Systemowe okna wyboru plików | `zenity` lub `kdialog` |
| Natywny klient RDP (FreeRDP) | `freerdp3-x11` (Ubuntu 24.04+), `freerdp` (Arch); na Waylandzie także `xwayland` |
| Logowanie przez agenta SSH | `openssh-client` z uruchomionym agentem |

Skrót w menu dla AppImage / samego pliku programu: skrypt `install-linux-desktop.sh` (opis w [README](https://github.com/jacek-nikiel/RemoteFlow/blob/main/README.pl.md#ikona-i-skrót-dla-wersji-portable-na-linuksie)).

## Wersja przenośna (pendrive)

1. Pobierz wersję przenośną: `remoteflow_X.Y.Z_x64-portable.exe` (Windows) albo `remoteflow_X.Y.Z_amd64-portable` (Linux, potem `chmod +x`) i zapisz w wybranym folderze. Nazwę pliku możesz zmienić, np. na `remoteflow.exe`.
2. Utwórz obok niego **pusty plik `remoteflow.portable`**.
3. Sejf (`vault.json`) powstanie w tym samym folderze – możesz nosić program razem z danymi.

Bez pliku `remoteflow.portable` program też działa bez instalacji, ale sejf trzyma w katalogu konfiguracji użytkownika.

Kopia przenośna aktualizuje się sama: pobiera nową wersję przenośną i zastępuje nią swój plik – zobacz [Aktualizacje](Aktualizacje).

## Gdzie są moje dane?

| System | Sejf `vault.json` |
|---|---|
| Windows | `%APPDATA%\remoteflow` |
| Linux | `~/.config/remoteflow` |
| Tryb przenośny | obok pliku programu |

Aktualizacja ani odinstalowanie programu nie usuwa sejfu. Kopie zapasowe trafiają do folderu `backups` obok sejfu (można to zmienić w [Ustawieniach](Ustawienia)).

## Odinstalowanie

- Windows: *Ustawienia → Aplikacje → RemoteFlow → Odinstaluj*.
- Linux: `sudo apt remove remoteflow` / `sudo dnf remove remoteflow` albo usuń plik AppImage.

Aby usunąć także dane, skasuj folder z sejfem (tabela wyżej). **Bez sejfu i hasła głównego danych nie da się odzyskać.**
