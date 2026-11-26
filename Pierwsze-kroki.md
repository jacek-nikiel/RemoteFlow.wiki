🇬🇧 [English version](Getting-Started)

# Pierwsze kroki

## 1. Utwórz sejf

Przy pierwszym uruchomieniu RemoteFlow prosi o **Master Password** (hasło główne, min. 8 znaków). Z niego wyprowadzany jest klucz (Argon2id), którym szyfrowany jest cały sejf (AES-256-GCM): połączenia, hasła, klucze SSH, tunele i notatki.

> **Hasła głównego nie da się odzyskać.** Bez niego dane w sejfie są nie do odczytania. Zapisz je w bezpiecznym miejscu (np. menedżerze haseł).

Język interfejsu (PL/EN) możesz zmienić już na ekranie logowania.

![Ekran logowania](https://raw.githubusercontent.com/jacek-nikiel/RemoteFlow/main/docs/screenshots/login.png)

## 2. Dodaj pierwsze połączenie

1. Kliknij **Nowe Połączenie** nad drzewem połączeń (lub „Dodaj swoje pierwsze połączenie” na ekranie powitalnym).
2. Wybierz protokół: **SSH (Terminal & Tunele)** albo **RDP (Pulpit Zdalny Windows)**.
3. Zakładka **Ogólne**: nazwa wyświetlana, adres hosta, port (22 / 3389), folder (grupa).
4. Zakładka **Uwierzytelnianie & Klucze**: nazwa użytkownika i metoda logowania (hasło, klucz, certyfikat, agent SSH) – szczegóły w [Połączenia SSH](Polaczenia-SSH) i [Połączenia RDP](Polaczenia-RDP).
5. Opcjonalnie: **Tunele SSH**, **Tagi & Notatki**, **Ustawienia RDP**.
6. **Zapisz połączenie**.

## 3. Połącz się

- **Dwuklik** na połączeniu w drzewie albo menu kontekstowe → **Połącz**.
- Przy pierwszym połączeniu SSH program zapamiętuje klucz serwera (TOFU). Przy kolejnych połączeniach go porównuje – jeśli się zmieni, połączenie jest przerywane przed wysłaniem hasła.
- Każda sesja otwiera się w nowej zakładce. Możesz dzielić ekran na 2–4 panele – zobacz [Zakładki i podział ekranu](Zakladki-i-podzial-ekranu).

## 4. Przeniesienie z mRemoteNG

**Import / Eksport** w nagłówku → **Import z mRemoteNG (XML)** → wskaż `confCons.xml`. Foldery, połączenia, porty, opisy i **hasła** są importowane (także z plików zaszyfrowanych hasłem głównym mRemoteNG). Zobacz [Połączenia, grupy i poświadczenia](Polaczenia-i-grupy#import-i-eksport).

## 5. Zabezpiecz codzienną pracę

W [Ustawieniach](Ustawienia) warto:
- ustawić **PIN** do szybkiego odblokowania,
- wybrać czas **automatycznej blokady** i blokadę razem z systemem,
- sprawdzić folder i częstotliwość **kopii zapasowych sejfu**.

Program blokujesz ręcznie przyciskiem kłódki w nagłówku lub **Ctrl+Shift+L**.
