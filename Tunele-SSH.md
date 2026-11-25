🇬🇧 [English version](SSH-Tunnels)

# Tunele SSH (przekierowanie portów)

Tunele definiujesz w oknie połączenia SSH, w zakładce **Tunele SSH**. Uruchamiają się razem z sesją i są zamykane razem z jej zakładką. Liczbę aktywnych tuneli widać na przycisku **Tunele (N)** w terminalu i w stopce drzewa połączeń.

**Kliknij przycisk Tunele (N)**, aby otworzyć listę tuneli zakładki tuż pod przyciskiem. Przy każdym tunelu widać, gdzie nasłuchuje i dokąd prowadzi, czy działa (**Aktywny**; **Błąd** z przyczyną – np. zajęty port lokalny albo port zdalny, na który serwer nie pozwolił; tunel zdalny **Czeka na połączenie z serwerem**) oraz ile połączeń przechodzi przez niego w tej chwili. Adres tunelu lokalnego lub SOCKS5 skopiujesz jednym kliknięciem, a tunel lokalny otworzysz w przeglądarce (`http://127.0.0.1:port/`, `https` dla portów celu 443 i 8443). Wiersz u góry mówi, czy działa połączenie SSH, które przenosi tunele. Lista odświeża się co sekundę; zamyka ją Esc albo kliknięcie obok.

<img src="https://raw.githubusercontent.com/jacek-nikiel/RemoteFlow/main/docs/screenshots/tunnels.png" alt="Tunele SSH w oknie połączenia" width="640">

| Typ | Odpowiednik OpenSSH | Do czego |
|---|---|---|
| **Local** | `ssh -L port:cel:port_celu` | Port na tym komputerze (127.0.0.1) prowadzi do usługi widzianej z serwera – np. baza danych w sieci wewnętrznej |
| **Remote** | `ssh -R port:cel:port_celu` | Port na serwerze SSH prowadzi do usługi widzianej z tego komputera – np. pokazanie lokalnej aplikacji na serwerze |
| **Dynamic SOCKS5** | `ssh -D port` | Lokalny serwer proxy SOCKS5 dla przeglądarki lub narzędzi – ruch wychodzi „z serwera” |

## Przykłady

**Baza PostgreSQL dostępna tylko z serwera**
- Typ: Local, port lokalny `15432`, cel (z serwera) `db.internal:5432`.
- Klient bazy łączy się z `127.0.0.1:15432`.

**Przeglądanie stron wewnętrznych przez serwer**
- Typ: Dynamic SOCKS5, port lokalny `1080`.
- W przeglądarce ustaw proxy SOCKS5 `127.0.0.1:1080`.

**Udostępnienie lokalnego serwera deweloperskiego na serwerze**
- Typ: Remote, port na serwerze `8080`, cel na tym komputerze `127.0.0.1:3000`.

## Zasady

- Porty lokalne nasłuchują tylko na `127.0.0.1` – nie są dostępne z sieci.
- Jeśli cel jest pusty, używane jest `127.0.0.1` (z perspektywy serwera albo tego komputera, zależnie od typu).
- Port lokalny może być użyty tylko przez jeden tunel naraz. Gdy jest zajęty, komunikat mówi, **która zakładka** go używa albo że zajmuje go **inny program** (wraz z poleceniem, którym go znajdziesz). Zobacz [Rozwiązywanie problemów](Rozwiazywanie-problemow#port-lokalny-jest-zajęty-os-error-10048--98).
- Na Linuksie porty poniżej 1024 wymagają uprawnień administratora – wybieraj porty od 1024 wzwyż.
- Port zdalny (Remote) poniżej 1024 lub dostępny spoza serwera wymaga odpowiednich ustawień `sshd` (np. `GatewayPorts`).
