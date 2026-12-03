🇬🇧 [English version](Building-from-Source)

# Budowanie ze źródeł i wydania

## Wymagania

- [Node.js](https://nodejs.org/) **20.19+ lub 22.12+**
- [Rust](https://rustup.rs/) stabilny (edycja 2024)
- Windows: Visual Studio C++ Build Tools oraz [Strawberry Perl](https://strawberryperl.com/) (`winget install StrawberryPerl.StrawberryPerl`) – OpenSSL dla biblioteki SSH jest kompilowany ze źródeł; Perl z Git for Windows nie działa
- Linux (Debian/Ubuntu):
  ```bash
  sudo apt install build-essential pkg-config file patchelf libssl-dev libwebkit2gtk-4.1-dev libgtk-3-dev libsoup-3.0-dev libjavascriptcoregtk-4.1-dev librsvg2-dev libayatana-appindicator3-dev libxdo-dev
  ```

## Budowanie

```bash
git clone https://github.com/jacek-nikiel/RemoteFlow.git
cd RemoteFlow
npm ci
npm run tauri dev      # tryb deweloperski
npm run tauri build    # wersja produkcyjna + instalatory
```

Wynik:
- Windows: `src-tauri/target/release/remoteflow.exe`, instalatory w `src-tauri/target/release/bundle/nsis` i `bundle/msi`
- Linux: `src-tauri/target/release/remoteflow`, pakiety w `src-tauri/target/release/bundle/` (`.deb`, `.rpm`, `.AppImage`)

Na Windows są też skróty `run-windows.bat` (tryb deweloperski) i `build-windows.bat`.

> Po `git pull` uruchom `npm ci`, jeśli zmieniły się zależności (np. błąd *Failed to resolve import "@tauri-apps/plugin-…"*).

Własna kompilacja nie zawiera paczek aktualizacji – podpisywane są tylko wydania z GitHub Actions. Taka kopia sprawdza aktualizacje tak samo, ale instaluje tylko paczki podpisane kluczem projektu.

### Linux w Dockerze (także z Windows)
```bash
docker build -f docker/Dockerfile.linux --target export --output type=local,dest=dist-linux .
```
albo `build-linux-docker.bat`. Pakiety trafią do `dist-linux/`.

## Testy

```bash
node scripts/check-i18n.mjs    # każdy tekst interfejsu ma tłumaczenie angielskie
npm run build                  # kontrola TypeScript + produkcyjny build interfejsu
cd src-tauri
cargo test --lib               # testy jednostkowe
cargo test --lib -- --ignored  # testy integracyjne (lokalne serwery SSH/RDP)
```

## Struktura projektu

| Ścieżka | Zawartość |
|---|---|
| `src/` | Interfejs React 19 + TypeScript (komponenty, i18n w `src/i18n/en.json`) |
| `src-tauri/src/session/` | SSH, SFTP, tunele, RDP (proxy, FreeRDP), schowek |
| `src-tauri/src/vault/` | Sejf: szyfrowanie, zapis, kopie, zaufane hosty, import mRemoteNG |
| `src-tauri/src/auth/` | Odblokowanie, PIN, blokada, komendy sejfu |
| `.github/workflows/release.yml` | Budowanie i publikacja wydań |

## Zasady wkładu

- Każda zmiana podnosi wersję (PATCH – poprawki, MINOR – funkcje) w `package.json`, `src-tauri/tauri.conf.json` i `src-tauri/Cargo.toml` (test `version_tests` pilnuje zgodności) i ma wpis w `CHANGELOG.md` (angielski) i `CHANGELOG.pl.md` (polski).
- Teksty interfejsu piszemy po polsku w `t('…')` i dodajemy tłumaczenie do `src/i18n/en.json`.
- Opis funkcji aktualizujemy w `README.md` i `README.pl.md`.

## Wydanie (opiekun projektu)

Jednorazowo:
1. `npx tauri signer generate -w ~/.tauri/remoteflow.key` – **klucza prywatnego nigdy nie dodawaj do repozytorium**, zrób kopię zapasową.
2. Treść `remoteflow.key.pub` → `src-tauri/tauri.conf.json` → `plugins.updater.pubkey`.
3. GitHub → *Settings → Secrets and variables → Actions*: `TAURI_SIGNING_PRIVATE_KEY` (treść `remoteflow.key`) i `TAURI_SIGNING_PRIVATE_KEY_PASSWORD`.

Każde wydanie:
```bash
git tag v1.2.3          # = wersja w package.json; CHANGELOG.md (EN) i CHANGELOG.pl.md (PL) muszą mieć sekcję „## 1.2.3 – …”
git push origin v1.2.3
```
GitHub Actions uruchamia testy, buduje Windows i Linux, podpisuje paczki i tworzy **szkic** wydania z opisem z obu plików CHANGELOG (okienko aktualizacji pokazuje część w języku interfejsu). Sprawdź go i kliknij **Publish release** (bez zaznaczania *pre-release* – aktualizator szuka `releases/latest`).

Strony wiki są w folderze `wiki/` (poza głównym repozytorium); `publish-wiki.bat ["opis"]` kopiuje je do repozytorium wiki (`RemoteFlow.wiki.git`, klonowanego obok projektu jako `remoteflow-wiki`) i wypycha.

Utrata klucza prywatnego = zainstalowane kopie nie zweryfikują nowych aktualizacji (użytkownicy musieliby zainstalować nową wersję ręcznie).
