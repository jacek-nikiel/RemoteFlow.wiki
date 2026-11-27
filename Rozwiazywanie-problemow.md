🇬🇧 [English version](Troubleshooting)

# Rozwiązywanie problemów

Nie ma tu Twojego problemu? Załóż [zgłoszenie](https://github.com/jacek-nikiel/RemoteFlow/issues) z wersją programu (obok logo), systemem i dokładną treścią błędu. **Nie wklejaj haseł ani kluczy prywatnych.**

## Instalacja i uruchamianie

### Windows: „System Windows ochronił ten komputer”
SmartScreen ostrzega przed programami bez płatnego certyfikatu podpisu kodu. Kliknij **Więcej informacji → Uruchom mimo to**. Pobieraj program tylko ze strony [Releases](https://github.com/jacek-nikiel/RemoteFlow/releases/latest).

### Windows: program się nie uruchamia
Zainstaluj [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (wersja *Evergreen*).

### Linux: puste lub migające okno, `DRM_IOCTL_MODE_CREATE_DUMB failed`, `Failed to create GBM buffer`
*Ustawienia → Motyw kolorystyczny → Renderowanie okna (Linux)* → **Zgodne**. Jeśli nie da się otworzyć ustawień, uruchom raz:
```bash
REMOTEFLOW_SAFE_RENDERING=1 ./remoteflow
```

### Linux: AppImage – `libfuse.so.2: cannot open shared object file`
Zainstaluj `libfuse2` (Ubuntu 22.04), `libfuse2t64` (Ubuntu 24.04+) lub `fuse2` (Arch). Alternatywa: `./remoteflow_*.AppImage --appimage-extract-and-run`.

### Linux: brakujące biblioteki
`ldd ./remoteflow | grep "not found"` – listy pakietów w [docs/LINUX.pl.md](https://github.com/jacek-nikiel/RemoteFlow/blob/main/docs/LINUX.pl.md).

### Linux: nie działa wybór pliku (klucz, certyfikat, folder)
Zainstaluj `zenity` lub `kdialog`.

### Linux: hasło nie trafia do schowka
Zainstaluj `wl-clipboard` (Wayland) lub `xclip` (X11). Program przekazuje tekst pomocnikowi przez stdin, więc hasło nie jest widoczne na liście procesów.

## SSH

### Błąd negocjacji SSH (Handshake): Unable to exchange encryption keys
Serwer i RemoteFlow nie mają wspólnego algorytmu. Program sprawdza listy serwera i w komunikacie wymienia kategorię (wymiana kluczy, klucz hosta, szyfr, MAC) z algorytmami po obu stronach. Rozwiązanie po stronie serwera – dopisz w `/etc/ssh/sshd_config` algorytm obsługiwany przez RemoteFlow, np.:
```
KexAlgorithms +curve25519-sha256,diffie-hellman-group14-sha256
```
i zrestartuj `sshd`. Najczęściej dotyczy serwerów ograniczonych wyłącznie do algorytmów post-kwantowych (`mlkem768x25519-sha256`, `sntrup761x25519-sha512`) albo bardzo starych urządzeń sieciowych.

Jeśli komunikat nie wymienia algorytmów, przyczyna jest inna (np. serwer zamknął połączenie, IPS/firewall).

### Klucz prywatny – komunikaty
| Komunikat | Co zrobić |
|---|---|
| *Klucz prywatny jest chroniony hasłem – podaj hasło klucza* | Wpisz passphrase w połączeniu albo zostaw puste i podaj przy połączeniu |
| *Nieprawidłowe hasło klucza prywatnego* | Sprawdź passphrase (wielkość liter, układ klawiatury) |
| *Nieprawidłowe hasło klucza PuTTY (.ppk) albo uszkodzony plik* | Sprawdź hasło klucza; albo otwórz klucz w PuTTYgen i zapisz go ponownie |
| *Serwer pośredniczący (jump host) „…”: …* | Sam serwer pośredniczący nie połączył się lub nie zalogował – połącz się z nim bezpośrednio, aby zobaczyć przyczynę |
| *Nie można odczytać klucza prywatnego OpenSSH* | Klucz wklejony niekompletnie – skopiuj całość razem z liniami `-----BEGIN…` i `-----END…` |
| Serwer odrzuca klucz | Sprawdź, czy klucz publiczny jest w `~/.ssh/authorized_keys` na serwerze i czy nazwa użytkownika jest poprawna |

### Klucz serwera się zmienił – połączenie przerwane
To ochrona przed podszyciem się pod serwer. Jeśli zmiana jest zamierzona (reinstalacja, nowy klucz), sprawdź nowy odcisk u administratora, usuń stary wpis w *Ustawienia → Zaufane hosty → Zapomnij ten serwer* i połącz się ponownie.

### Agent SSH nie ma kluczy
Windows: uruchom usługę *OpenSSH Authentication Agent* i dodaj klucz (`ssh-add`) albo uruchom Pageant. Linux: sprawdź `ssh-add -l` i zmienną `SSH_AUTH_SOCK` w sesji, z której uruchamiasz program.

### Port lokalny jest zajęty (os error 10048 / 98)
Komunikat mówi, czy port zajmuje tunel w innej zakładce RemoteFlow (zamknij ją albo zmień port), czy inny program. Znajdź go:
```bash
# Windows
netstat -ano | findstr :15432
# Linux
ss -ltnp | grep :15432
```
Po zamknięciu zakładki port jest zwalniany od razu.

## RDP

### Błąd logowania (CredSSP / NLA)
Program podaje przyczynę zgłoszoną przez serwer. Najczęściej:
- konto domenowe bez domeny – podaj ją w polu *Domena Windows*, jako `DOMENA\użytkownik` albo `użytkownik@domena.local`,
- konto lokalne – użyj `.\użytkownik`,
- konto bez prawa do Pulpitu zdalnego (grupa „Użytkownicy pulpitu zdalnego”),
- hasło wygasło lub musi zostać zmienione – zmień je przez `mstsc` lub na innym komputerze.

### Przekroczono limit czasu (15 s)
Sprawdź, czy host i port 3389 są osiągalne. Dla porównania użyj przycisku **FreeRDP** / **mstsc** w oknie błędu.

### Certyfikat serwera się zmienił
Porównaj odcisk SHA-256 z administratorem i dopiero wtedy zaakceptuj. Odrzucenie zostawia stary certyfikat.

### Wolny obraz przy wideo / przewijaniu (Linux)
Włącz *Ustawienia → Klient RDP (Linux) → FreeRDP w oknie* (wymaga `xfreerdp3`).

## Sejf

### Zapomniałem Master Password
Odzyskanie nie jest możliwe. Jeśli pamiętasz stare hasło, przywróć kopię zapasową z folderu `backups`; w przeciwnym razie *Zresetuj sejf* na ekranie logowania (usuwa dane).

### Błąd integralności sejfu
Plik został zmieniony poza programem albo uszkodzony (np. przerwana synchronizacja chmury). Przywróć ostatnią kopię zapasową (*Ustawienia → Kopie zapasowe sejfu*) albo skopiuj plik z folderu `backups` w miejsce `vault.json` (zachowaj uszkodzony plik).

## Aktualizacje
Zobacz [Aktualizacje → Problemy](Aktualizacje#problemy).
