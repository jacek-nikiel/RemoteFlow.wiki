🇬🇧 [English version](Security-and-Vault)

# Bezpieczeństwo i sejf

## Sejf

Wszystkie dane – połączenia, hasła, klucze SSH, certyfikaty, tunele, notatki, zaufane hosty – są w jednym pliku `vault.json` ([gdzie?](Instalacja#gdzie-są-moje-dane)).

| Element | Rozwiązanie |
|---|---|
| Wyprowadzenie klucza z Master Password | **Argon2id** (RFC 9106) |
| Szyfrowanie | **AES-256-GCM** |
| Integralność całego pliku | **HMAC-SHA256** – zmiany wprowadzone poza programem są wykrywane |
| Co jest szyfrowane | Także nazwy i adresy połączeń, użytkownicy, grupy, notatki, zaufane tożsamości serwerów (format v3, od wersji 1.6.1) |
| Jawne pozostają | Ustawienia odblokowania, interfejsu i kopii (nagłówek chroniony HMAC) |

Sekrety są odszyfrowywane w backendzie Rust tylko na czas użycia i czyszczone z pamięci (`zeroize`).

**Zmiana Master Password** – *Ustawienia → Master Password*: sejf jest szyfrowany od nowa nowym kluczem.

**Zapomniane hasło** – nie ma tylnych drzwi. Ekran logowania oferuje tylko *Zresetuj sejf*, co usuwa wszystkie dane (pozostają kopie zapasowe, które też wymagają starego hasła).

## Blokada

- **Ręcznie:** kłódka w nagłówku lub **Ctrl+Shift+L** (także w sesji; **Ctrl+L** poza sesją).
- **Automatycznie po bezczynności:** 5 / 15 (domyślnie) / 30 / 60 min albo nigdy.
- **Razem z systemem:** Windows (Win+L, wygaszacz z blokadą), Linux (logind, ScreenSaver D-Bus).
- **PIN (Quick Unlock):** 4–12 cyfr zamiast długiego hasła. Klucz zabezpieczony PIN-em istnieje tylko w pamięci – po ponownym uruchomieniu programu potrzebne jest Master Password. Po 3 błędnych próbach PIN-u wymagane jest Master Password.
- Otwarte sesje działają dalej w czasie blokady; niedokończona edycja połączenia zostaje zachowana.

## Kopie zapasowe

*Ustawienia → Kopie zapasowe sejfu*: częstotliwość (co godzinę … co tydzień), liczba przechowywanych kopii, folder (domyślnie `backups` obok sejfu), **Utwórz kopię teraz** i **Przywróć** wybraną kopię. Kopie są zaszyfrowane tak samo jak sejf.

## Tożsamość serwerów

- **SSH:** klucz hosta zapamiętywany przy pierwszym połączeniu (TOFU); przy zmianie połączenie jest przerywane **przed wysłaniem hasła**.
- **RDP:** certyfikat serwera przypięty w sejfie, wspólny dla wbudowanego klienta i FreeRDP; zmiana wymaga świadomej akceptacji nowego odcisku SHA-256.
- Listę zaufanych serwerów przeglądasz i czyścisz w *Ustawienia → Zaufane hosty*.

## RDP – co jest udostępniane

Dyski lokalne i katalog domowy **nigdy** nie są przekazywane serwerowi. Schowek można wyłączyć dla wybranego połączenia (wszystkie klienty). FreeRDP widzi tylko wydzielony folder wymiany.

## Sieć

Program łączy się tylko z serwerami, które skonfigurujesz, oraz – do sprawdzania aktualizacji – z GitHubem (można wyłączyć w *Ustawienia → Aktualizacje*). Nie ma telemetrii.

## Aktualizacje

Paczki aktualizacji są podpisane kluczem projektu i weryfikowane przed instalacją – zobacz [Aktualizacje](Aktualizacje).

## Zgłaszanie podatności

Prywatnie: zakładka *Security* repozytorium → **Report a vulnerability** ([SECURITY.md](https://github.com/jacek-nikiel/RemoteFlow/blob/main/SECURITY.md)). Nie zakładaj publicznego zgłoszenia.
