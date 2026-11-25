🇬🇧 [English version](Updates)

# Aktualizacje

RemoteFlow sprawdza [stronę wydań](https://github.com/jacek-nikiel/RemoteFlow/releases/latest) **8 sekund po uruchomieniu i raz dziennie**. Gdy jest nowa wersja, w prawym dolnym rogu pojawia się okienko z listą zmian i przyciskami:

- **Zainstaluj i uruchom ponownie** – pobiera, weryfikuje podpis, instaluje i uruchamia nową wersję,
- **Później** – przypomni przy następnym sprawdzeniu,
- **Pomiń tę wersję** – nie przypomina o tej wersji (ręczne sprawdzenie pokaże ją ponownie).

Instalacja zamyka program i **wszystkie aktywne połączenia** – okienko o tym ostrzega.

*Ustawienia → Aktualizacje*: wyłączenie automatycznego sprawdzania i przycisk **Sprawdź teraz**.

## Jak to działa w zależności od instalacji

| Instalacja | Aktualizacja |
|---|---|
| Windows – instalator `.exe` (NSIS) | Na miejscu, instalator działa w trybie pasywnym |
| Windows – `.msi` | Na miejscu |
| Linux – AppImage | Plik `.AppImage` jest podmieniany |
| Linux – `.deb` / `.rpm` | Instalacja przez `pkexec` (pytanie o hasło administratora) |
| Linux – paczka Arch (pacman, także AUR) | Program jej nie instaluje: okienko pokazuje **Pobierz nową wersję** (strona wydań); zainstaluj ją poleceniem `sudo pacman -U ./remoteflow-X.Y.Z-1-x86_64.pkg.tar.zst`, paczkę z AUR – swoim pomocnikiem AUR |
| **Kopia przenośna** (sam plik programu albo znacznik `remoteflow.portable`) | Pobiera podpisaną **wersję przenośną** (nie instalator), zastępuje nią swój plik w tym samym folderze i uruchamia się ponownie. Na Windows poprzedni plik zostaje chwilowo jako `remoteflow.exe.old` i jest usuwany przy następnym uruchomieniu. Sejf i ustawienia zostają. |

Folder programu musi być zapisywalny. Jeśli nie jest (albo wydanie nie ma wersji przenośnej dla Twojego systemu), okienko pokazuje przycisk **Pobierz nową wersję**, który otwiera stronę wydań.

Starsze kopie przenośne: **1.13.3** pokazuje tylko link do strony wydań (pobierz plik `…-portable` i zastąp nim obecny); w **1.13.2** nie używaj „Zainstaluj” – zainstalowałaby osobną kopię programu.

## Bezpieczeństwo aktualizacji

- Pobierane są wyłącznie paczki z GitHub Releases tego repozytorium (`latest.json`).
- Każda paczka jest **podpisana** (minisign). Program instaluje tylko paczki podpisane kluczem projektu, którego część publiczna jest w [`tauri.conf.json`](https://github.com/jacek-nikiel/RemoteFlow/blob/main/src-tauri/tauri.conf.json) (`plugins.updater.pubkey`). Zmieniona lub podmieniona paczka jest odrzucana.
- Wydania budują GitHub Actions z kodu oznaczonego tagiem – log budowania jest publiczny.

## Problemy

- **„Could not fetch a valid release JSON from the remote”** – brak sieci / blokada GitHuba przez firewall albo najnowsze wydanie nie jest jeszcze opublikowane. Spróbuj później lub pobierz wersję ręcznie.
- **Linux `.deb`/`.rpm`: brak okna z pytaniem o hasło** – zainstaluj agenta polkit dla swojego pulpitu albo zaktualizuj pakiet ręcznie (`sudo apt install ./plik.deb`).
