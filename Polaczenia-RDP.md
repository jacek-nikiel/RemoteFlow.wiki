🇬🇧 [English version](RDP-Connections)

# Połączenia RDP

## Klienty RDP

| Klient | System | Kiedy |
|---|---|---|
| **Wbudowany** (IronRDP, WebAssembly) | Windows, Linux | Domyślny. Sesja w zakładce, rozdzielczość dopasowana do okna. |
| **FreeRDP w oknie aplikacji** | Linux | *Ustawienia → Klient RDP (Linux)*. Natywny klient (wiele wątków, H.264) rysuje sesję w zakładce – szybszy przy wideo i przewijaniu. Wymaga `xfreerdp3` i X11 (na Waylandzie program uruchamia się przez XWayland). Zmiana działa po ponownym uruchomieniu. |
| **Zewnętrzne okno** | Windows: `mstsc`, Linux: FreeRDP | Przycisk w sesji; FreeRDP z `/gfx` i `/network:auto`. Plik `.rdp` dla mstsc można też zapisać (**Zapisz .rdp…**, w wybranym miejscu). |

## Logowanie i domena

W zakładce *Uwierzytelnianie & Klucze*:
- konto domenowe: `użytkownik` + pole **Domena Windows**, albo `DOMENA\użytkownik`, albo UPN `użytkownik@domena.local`,
- konto lokalne serwera: `.\konto`.

To samo działa we wbudowanym kliencie, FreeRDP i mstsc. Przy błędzie logowania program pokazuje konkretną przyczynę (złe hasło, konto zablokowane/wyłączone, wygasłe hasło, brak uprawnień do Pulpitu zdalnego itp.).

## Ustawienia RDP połączenia

- **Rozdzielczość** – **Dopasuj do okna (Auto)**: pulpit ma rozmiar zakładki (na ekranach o dużej gęstości w pełnej rozdzielczości ekranu); **Stała rozdzielczość**: pulpit ma podaną szerokość × wysokość, a obraz jest skalowany do okna (wbudowany klient, FreeRDP w oknie aplikacji, mstsc). Inną rozdzielczość można wybrać w trakcie sesji w pasku sesji,
- **Przesyłanie dźwięku** z pulpitu zdalnego,
- **Synchronizacja schowka** – wyłączenie dotyczy wszystkich klientów (wbudowanego, FreeRDP, mstsc),
- **Folder wymiany plików** (zakładka *Ogólne*) – lokalny folder na pliki wymieniane z sesją; puste = folder domyślny.

## Schowek i pliki

- Tekst w obie strony.
- **Windows:** pliki skopiowane w sesji można wkleić w Eksploratorze (i odwrotnie).
- **Linux:** pliki są wymieniane przez folder wymiany (w sesji FreeRDP widoczny jako dysk `\\tsclient\RemoteFlow`). Panel **Pliki i Schowek** pozwala wysłać pliki/katalogi do Windows, pobrać skopiowane w Windows i otworzyć folder wymiany.
- Pliki skopiowane na komputerze trafiają do schowka sesji (klient wbudowany) dopiero po połączeniu, w tle – nie opóźniają nawiązania połączenia. Przy większych plikach postęp widać na pasku narzędzi.
- **Dyski lokalne i katalog domowy nigdy nie są udostępniane serwerowi.**

## Narzędzia w sesji

- **Sekwencje klawiszy:** Ctrl+Alt+Del, Ctrl+Shift+Esc, Win, Win+R, Win+L, Alt+Tab, Alt+F4 i inne; „Wpisz tekst” wysyła tekst jako naciśnięcia klawiszy (gdy schowek nie działa, np. na ekranie logowania).
- **Kopiuj hasło sesji** do schowka lokalnego i zdalnego.
- **Pełny ekran**; przy stałej rozdzielczości także **Dopasuj** (cały pulpit przeskalowany do okna, w górę lub w dół) albo **100% (1:1)** (jeden piksel zdalny na jeden piksel ekranu, z paskami przewijania, gdy jest większy). W trybie *Auto* pulpit ma zawsze rozmiar okna, więc przełącznika nie ma.

**Skalowanie ekranu (4K, 150–200%):** w trybie rozdzielczości *Dopasuj do okna (Auto)* pulpit zdalny ma pełną rozdzielczość ekranu, a serwer dostaje Twój współczynnik skalowania – tekst ma zwykłą wielkość, ale jest ostry, jak w kliencie Microsoft. Przy słabym łączu wybierz z listy stałą, niższą rozdzielczość. Stałe rozdzielczości z listy bez zmian. Starsze serwery bez Display Control (przed Windows 8.1 / Server 2012 R2) dostają pełną rozdzielczość, ale bez skalowania – tekst jest wtedy mniejszy.
- **Statystyki wydajności** – przepustowość, aktualizacje ekranu, czas rysowania, obciążenie.

## Przez serwer pośredniczący (SSH)

Pole *Serwer pośredniczący (jump host)* w zakładce *Ogólne* działa też dla RDP: pulpit zdalny idzie przez zapisane połączenie SSH (bastion) – np. do serwera Windows dostępnego tylko z sieci wewnętrznej.

- Wbudowany klient łączy się bezpośrednio przez kanał SSH bastionu (żaden port lokalny nie jest otwierany).
- FreeRDP i mstsc łączą się z lokalnym portem na 127.0.0.1, który prowadzi przez bastion; jest zamykany po zakończeniu sesji.
- Certyfikat serwera jest dalej sprawdzany dla prawdziwego adresu serwera. Bastion musi pozwalać na przekierowanie TCP (`AllowTcpForwarding yes`).

## Przez bramę RD (Remote Desktop Gateway)

Dla serwerów dostępnych tylko przez bramę usług pulpitu zdalnego: **Edytuj połączenie → Ustawienia RDP → Połącz przez bramę RD**.

- **Adres bramy** – nazwa hosta lub adres IP, opcjonalnie z portem (domyślnie 443), np. `brama.firma.pl` albo `brama.firma.pl:8443`. Adres serwera docelowego zostaje w zakładce **Ogólne**.
- **Te same poświadczenia co do serwera RDP** albo **osobne poświadczenia bramy** (użytkownik, opcjonalnie domena, hasło – zapisywane zaszyfrowane w sejfie).
- Sesja otwiera się w kliencie systemowym, bo wbudowany klient nie obsługuje bram RD:
  - **Windows:** `mstsc` – o poświadczenia bramy pyta sam (przy „tych samych” podajesz je raz),
  - **Linux:** FreeRDP 2 lub 3 w osobnym oknie albo w oknie aplikacji (Ustawienia → Klient RDP); hasła trafiają do FreeRDP przez potok, nie w wierszu poleceń.
- Odznaczenie opcji wraca do połączenia bezpośredniego (ustawienia bramy zostają zapamiętane).
- Serwer pośredniczący SSH nie jest używany razem z bramą. Certyfikaty bramy i serwera sprawdza wtedy klient systemowy (FreeRDP zapamiętuje je przy pierwszym połączeniu).

## Certyfikaty

Certyfikat serwera jest zapamiętywany przy pierwszym połączeniu (wspólnie dla klienta wbudowanego i FreeRDP). Gdy się zmieni, program pokazuje stary i nowy odcisk SHA-256 – potwierdź zmianę u administratora przed akceptacją. Starsze serwery (np. Windows Server 2012) obsługiwane są przez automatyczne przejście na systemowy stos TLS (Schannel / OpenSSL).
