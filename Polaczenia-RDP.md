🇬🇧 [English version](RDP-Connections)

# Połączenia RDP

## Klienty RDP

| Klient | System | Kiedy |
|---|---|---|
| **Wbudowany** (IronRDP, WebAssembly) | Windows, Linux | Domyślny. Sesja w zakładce, rozdzielczość dopasowana do okna. |
| **FreeRDP w oknie aplikacji** | Linux | *Ustawienia → Klient RDP (Linux)*. Natywny klient (wiele wątków, H.264) rysuje sesję w zakładce – szybszy przy wideo i przewijaniu. Wymaga `xfreerdp3` i X11 (na Waylandzie program uruchamia się przez XWayland). Zmiana działa po ponownym uruchomieniu. |
| **Zewnętrzne okno** | Windows: `mstsc`, Linux: FreeRDP | Przycisk w sesji; FreeRDP z `/gfx` i `/network:auto`. Plik `.rdp` dla mstsc można też pobrać. |

## Logowanie i domena

W zakładce *Uwierzytelnianie & Klucze*:
- konto domenowe: `użytkownik` + pole **Domena Windows**, albo `DOMENA\użytkownik`, albo UPN `użytkownik@domena.local`,
- konto lokalne serwera: `.\konto`.

To samo działa we wbudowanym kliencie, FreeRDP i mstsc. Przy błędzie logowania program pokazuje konkretną przyczynę (złe hasło, konto zablokowane/wyłączone, wygasłe hasło, brak uprawnień do Pulpitu zdalnego itp.).

## Ustawienia RDP połączenia

- **Rozdzielczość** (szerokość/wysokość w pikselach),
- **Przesyłanie dźwięku** z pulpitu zdalnego,
- **Synchronizacja schowka** – wyłączenie dotyczy wszystkich klientów (wbudowanego, FreeRDP, mstsc),
- **Folder wymiany plików** (zakładka *Ogólne*) – lokalny folder na pliki wymieniane z sesją; puste = folder domyślny.

## Schowek i pliki

- Tekst w obie strony.
- **Windows:** pliki skopiowane w sesji można wkleić w Eksploratorze (i odwrotnie).
- **Linux:** pliki są wymieniane przez folder wymiany (w sesji FreeRDP widoczny jako dysk `\\tsclient\RemoteFlow`). Panel **Pliki i Schowek** pozwala wysłać pliki/katalogi do Windows, pobrać skopiowane w Windows i otworzyć folder wymiany.
- **Dyski lokalne i katalog domowy nigdy nie są udostępniane serwerowi.**

## Narzędzia w sesji

- **Sekwencje klawiszy:** Ctrl+Alt+Del, Ctrl+Shift+Esc, Win, Win+R, Win+L, Alt+Tab, Alt+F4 i inne; „Wpisz tekst” wysyła tekst jako naciśnięcia klawiszy (gdy schowek nie działa, np. na ekranie logowania).
- **Kopiuj hasło sesji** do schowka lokalnego i zdalnego.
- **Pełny ekran**, **Dopasuj do okna**, **100% (1:1)**.
- **Statystyki wydajności** – przepustowość, aktualizacje ekranu, czas rysowania, obciążenie.

## Certyfikaty

Certyfikat serwera jest zapamiętywany przy pierwszym połączeniu (wspólnie dla klienta wbudowanego i FreeRDP). Gdy się zmieni, program pokazuje stary i nowy odcisk SHA-256 – potwierdź zmianę u administratora przed akceptacją. Starsze serwery (np. Windows Server 2012) obsługiwane są przez automatyczne przejście na systemowy stos TLS (Schannel / OpenSSL).
