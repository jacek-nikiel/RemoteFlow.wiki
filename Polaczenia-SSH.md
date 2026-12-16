🇬🇧 [English version](SSH-Connections)

# Połączenia SSH

## Metody logowania

<img src="https://raw.githubusercontent.com/jacek-nikiel/RemoteFlow/main/docs/screenshots/connection-ssh.png" alt="Okno połączenia – logowanie kluczem" width="560">

W oknie połączenia → **Uwierzytelnianie & Klucze** → **Metoda logowania SSH**:

| Metoda | Co podajesz |
|---|---|
| **Hasło** | Hasło zapisane w sejfie (puste – program zapyta przy połączeniu). Działa też z serwerami, które dopuszczają tylko *keyboard-interactive*: hasło jest odpowiedzią na jedno pytanie serwera o hasło (nie na kody jednorazowe). |
| **Klucz prywatny** | Plik klucza lub wklejona treść + opcjonalne hasło klucza (passphrase) |
| **Certyfikat** | Klucz prywatny + certyfikat SSH CA (`…-cert.pub`), każdy jako plik lub wklejony |
| **Agent SSH** | Nic – klucze z `ssh-agent`, Pageant lub agenta KeePassXC / 1Password |

Używana jest **tylko wybrana metoda** – program nie próbuje po kolei innych (serwery z limitem prób nie zablokują konta).

### Klucze bezpieczeństwa (FIDO2 / YubiKey)

Klucze typu `sk-ssh-ed25519` / `sk-ecdsa-sha2-nistp256` (YubiKey, SoloKey, Titan…) działają na dwa sposoby.

**Bezpośrednio z pliku klucza** – metoda logowania **Klucz prywatny** z plikiem utworzonym przez `ssh-keygen -t ed25519-sk` (plik zawiera tylko uchwyt klucza, podpisuje klucz bezpieczeństwa):

- **Windows 10 (1903+) / 11:** przez systemowe WebAuthn – okno *Zabezpieczenia Windows* pyta o PIN i dotknięcie. Nie są potrzebne uprawnienia administratora ani agent.
- **Linux:** przez USB (CTAP2; także starsze klucze tylko U2F). Terminal pokazuje *Dotknij klucza bezpieczeństwa*; gdy klucz wymaga weryfikacji (`ssh-keygen -O verify-required` albo klucz ustawiony, by zawsze pytał), RemoteFlow pyta w okienku o **PIN** – trafia on prosto do klucza i nie jest zapisywany. Przy błędnym PIN-ie widać liczbę pozostałych prób. Program potrzebuje dostępu do `/dev/hidraw*`: aktualne dystrybucje z systemd dają go zalogowanemu użytkownikowi; w innym razie zainstaluj reguły udev z `libfido2`.
- Kilka podłączonych kluczy: ten, który zawiera klucz SSH, jest znajdowany bez dotykania. Okno PIN-u podaje nazwę klucza.
- Kilka kart logujących się jednym kluczem jest obsługiwanych po kolei; limit czasu logowania zatrzymuje się, gdy RemoteFlow czeka na dotknięcie lub PIN. Okno SFTP i RDP przez serwer pośredniczący pokazują *Dotknij klucza bezpieczeństwa* jako komunikat.
- Klucze z czytnikiem linii papilarnych: gdy odcisk zawiedzie, RemoteFlow pyta o PIN. Klucze CTAP 2.1 (protokół PIN 2) też działają.
- Hasło na samym pliku klucza działa jak przy innych kluczach.

**Przez agenta OpenSSH** – wybierz metodę logowania **Agent SSH**:

- **Windows 10/11:** uruchom usługę *OpenSSH Authentication Agent*, potem dodaj klucz `ssh-add` (`ssh-keygen -t ed25519-sk` tworzy klucz; klucz rezydentny: `ssh-add -K`). O dotknięcie / PIN pyta sam Windows.
- **Linux:** `ssh-agent` i `ssh-add ~/.ssh/id_ed25519_sk`; RemoteFlow musi mieć ustawione `SSH_AUTH_SOCK` (w zwykłej sesji pulpitu jest).
- Przy łączeniu terminal pokazuje *Dotknij klucza bezpieczeństwa*. Brak dotknięcia w czasie albo zły PIN dają czytelny błąd.
- Pageant nie obsługuje kluczy bezpieczeństwa – dla nich użyj agenta OpenSSH (pozostałe klucze mogą zostać w Pageant).

### Klucze prywatne

- Obsługiwane: **OpenSSH** (`-----BEGIN OPENSSH PRIVATE KEY-----`, domyślny format `ssh-keygen`) – Ed25519, ECDSA, RSA, także chronione hasłem – na Windows i Linuksie; oraz klasyczny PEM (RSA).
- **Klucze PuTTY `.ppk` działają bezpośrednio** (format 2 i 3, RSA, Ed25519, ECDSA, także zaszyfrowane – używane jest hasło klucza). Klucz jest konwertowany do OpenSSH w pamięci przy każdym połączeniu; plik nie jest zmieniany. *Zapisz jako OpenSSH…* pod kluczem zapisuje skonwertowaną kopię (z tym samym hasłem).
- **Plik czy wklejona treść?**
  - *Wskaż plik z dysku* – zapisywana jest tylko ścieżka, plik jest czytany przy każdym połączeniu.
  - *Wklej treść klucza* / *Załaduj z pliku…* – treść trafia do zaszyfrowanego sejfu (działa też na innym komputerze z tym samym sejfem).
- Passphrase: **Zapisz zaszyfrowane w sejfie** albo **Monit przy połączeniu** (pytanie przy każdym połączeniu, nic nie jest zapisywane).

### Certyfikaty SSH CA

Certyfikat (np. `id_ed25519-cert.pub`) możesz wskazać jako plik albo wkleić. Wariant z plikiem jest wygodny przy **krótkoterminowych certyfikatach** (Vault, step-ca, Teleport): odnowiony plik jest używany automatycznie.

Kolejność, gdy dane są w kilku miejscach: plik w połączeniu → treść w połączeniu → plik w profilu poświadczeń → treść w profilu.

## Serwer pośredniczący (jump host, ProxyJump)

Pole *Serwer pośredniczący (jump host)* w zakładce *Ogólne*: połączenie idzie przez inne **zapisane połączenie SSH** (bastion), jak `ssh -J`. Bastion loguje się swoimi danymi (hasło, klucz, agent) i otwiera kanał do celu; klucz hosta celu jest sprawdzany jak zwykle. Pod polem widać drogę, np. *ten komputer → bastion → db01*. Pole ma wyszukiwarkę (nazwa, adres, użytkownik, folder, tagi); strzałki i Enter wybierają, Esc zamyka listę.

- Serwer pośredniczący może mieć własny serwer pośredniczący (łańcuch); połączenie nie może być własnym serwerem pośredniczącym, a pętla jest odrzucana przy zapisie.
- Terminal, okno SFTP i tunele SSH połączenia idą przez serwer pośredniczący – mogą go używać także połączenia RDP (zob. [Połączenia RDP](Polaczenia-RDP#przez-serwer-pośredniczący-ssh)).
- Błędy mówią, na którym etapie coś się nie udało (*Serwer pośredniczący „bastion”: …*). Bastion musi pozwalać na przekierowanie TCP (`AllowTcpForwarding yes`, domyślnie w OpenSSH).
- Po usunięciu połączenia używanego jako serwer pośredniczący połączenia, które go używały, łączą się bezpośrednio.

## Weryfikacja serwera (TOFU)

Przy pierwszym połączeniu klucz hosta jest zapamiętywany w sejfie (TOFU – *trust on first use*). Jeśli później się zmieni, **połączenie jest przerywane przed wysłaniem hasła**. Gdy zmiana jest zamierzona (reinstalacja serwera), usuń wpis w *Ustawienia → Zaufane hosty → Zapomnij ten serwer*.

## Terminal

- xterm.js z pełną paletą 16 kolorów – `mc`, `htop`, `vim` wyglądają poprawnie.
- **Kopiowanie:** zaznaczenie + **Ctrl+C** (bez zaznaczenia Ctrl+C wysyła przerwanie do programu), **Ctrl+Shift+C** zawsze kopiuje; **Ctrl+V** wkleja; środkowy przycisk myszy wkleja zaznaczenie; prawy przycisk – menu (kopiuj, wklej, wyczyść ekran); po wybraniu *Ustawienia → Motyw kolorystyczny → Prawy przycisk myszy w terminalu SSH → Kopiuj / wklej* prawy przycisk kopiuje zaznaczenie, a bez zaznaczenia wkleja (jak w PuTTY), menu otwiera wtedy Ctrl/Alt + prawy przycisk. Gdy program obsługuje mysz (mc, vim, tmux), kliknięcie trafia do niego – z Shift kopiuje lub wkleja.
- **Bufor historii** – domyślnie 10 000 linii, zmiana w *Ustawienia → Terminal SSH* (100–200 000). Po rozłączeniu nadal możesz przewijać, aby zobaczyć co się działo.
- **Połącz ponownie:** **F5** / **Ctrl+R** albo przycisk na zakładce.
- **Przeciągnij pliki lub katalogi** na terminal (albo skopiuj je w menedżerze plików i naciśnij **Ctrl+V** w terminalu) – zostaną wysłane przez SFTP do **bieżącego katalogu powłoki** (do katalogu domowego, jeśli nie da się go odczytać). Wysyłane jest wszystko, także `.git`, `node_modules` czy `target`. Postęp widać na przycisku **Pliki (SFTP)**, przerwać można w oknie SFTP.
- Przycisk **Pliki (SFTP)** otwiera [menedżer plików](Menedzer-plikow-SFTP), przycisk **Tunele (N)** pokazuje aktywne [przekierowania portów](Tunele-SSH).

## Algorytmy

Na Windows SSH działa na libssh2 z WinCNG, na Linuksie z OpenSSL. Jeśli serwer i program nie mają wspólnego algorytmu, komunikat błędu wymienia, czego brakuje (wymiana kluczy, klucz hosta, szyfr, MAC) – zobacz [Rozwiązywanie problemów](Rozwiazywanie-problemow#błąd-negocjacji-ssh-handshake-unable-to-exchange-encryption-keys).
