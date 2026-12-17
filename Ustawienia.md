🇬🇧 [English version](Settings)

# Ustawienia

Ikona koła zębatego w nagłówku. Zmiany wyglądu działają od razu; pozostałe zapisujesz przyciskiem **Zapisz ustawienia**.

<img src="https://raw.githubusercontent.com/jacek-nikiel/RemoteFlow/main/docs/screenshots/settings.png" alt="Okno ustawień" width="420">

| Sekcja | Opcje |
|---|---|
| **Język interfejsu** | Polski / English – działa od razu, także na ekranie logowania |
| **Motyw kolorystyczny** | Jasny / ciemny; **Ciemny terminal SSH w jasnym motywie**; Linux: **Renderowanie okna** (*Zgodne* przy pustym lub migającym oknie) |
| **Klient RDP (Linux)** | Wbudowany albo **FreeRDP w oknie** – zobacz [Połączenia RDP](Polaczenia-RDP) |
| **Terminal SSH** | **Bufor historii** – liczba linii (domyślnie 10 000, zakres 100–200 000); **Prawy przycisk myszy w terminalu SSH** – menu albo kopiuj / wklej jak w PuTTY |
| **Potwierdzenia** | Pytaj przed zamknięciem połączenia; pytaj przed zamknięciem programu; **Przywróć poprzednie sesje** po odblokowaniu (domyślnie wyłączone – zob. [Zakładki](Zakladki-i-podzial-ekranu#przywracanie-poprzednich-sesji)) |
| **Aktualizacje** | Sprawdzaj automatycznie; **Sprawdź teraz**; zainstalowana wersja – zobacz [Aktualizacje](Aktualizacje) |
| **Master Password** | Zmiana hasła głównego (sejf jest szyfrowany od nowa) |
| **Szybka blokada kodem PIN** | Ustawienie / zmiana PIN-u (4–12 cyfr) |
| **Reguły automatycznej blokady** | Czas bezczynności; blokada po zablokowaniu systemu |
| **Kopie zapasowe sejfu** | Częstotliwość, liczba kopii, folder, utworzenie kopii teraz, przywracanie |
| **Zaufane hosty** | Zapamiętane klucze SSH i certyfikaty RDP – wyszukiwarka (host, port, SSH / RDP, odcisk), **Zapomnij ten serwer** |

Sekcja informacyjna pokazuje położenie pliku sejfu oraz użyte algorytmy (Argon2id, AES-256-GCM).

## Ustawienia poza sejfem

Bez szyfrowania zapisywane są tylko dane niepoufne: opcje renderowania okna (`display.json` obok sejfu) oraz preferencje interfejsu (język, motyw, szerokość panelu, rozwinięte grupy, automatyczne sprawdzanie aktualizacji) w pamięci wbudowanej przeglądarki.
