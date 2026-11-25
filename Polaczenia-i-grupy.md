🇬🇧 [English version](Connections-and-Groups)

# Połączenia, grupy i poświadczenia

## Drzewo połączeń

![Drzewo połączeń i dwie sesje SSH](https://raw.githubusercontent.com/jacek-nikiel/RemoteFlow/main/docs/screenshots/main.png)

Panel **Struktura Połączeń** po lewej (pokaż/ukryj: **Ctrl+B**, szerokość zmieniasz przeciągając krawędź).

- **Foldery (grupy)** mogą być zagnieżdżone i mieć kolory. Przycisk **Nowy Folder** tworzy grupę.
- **Przeciąganie** przenosi połączenia i grupy; upuszczenie na pasek „poziom główny” wyjmuje je z grupy.
- **Wyszukiwanie** filtruje po nazwie, hoście, adresie IP i tagach.
- Stan rozwinięcia grup i sortowanie A–Z wybranych grup są zapamiętywane.

### Menu połączenia (prawy przycisk)

| Pozycja | Działanie |
|---|---|
| Połącz | Otwiera sesję (albo przełącza na już otwartą) |
| Otwórz w nowej karcie | Kolejna, niezależna sesja tego samego połączenia |
| Kopiuj login / Kopiuj hasło do schowka | Bez otwierania sesji |
| Edytuj konfigurację | Okno edycji połączenia |
| Klonuj połączenie | Kopia z danymi logowania i tunelami – po potwierdzeniu |
| Usuń połączenie | Po potwierdzeniu |

### Menu grupy

Połącz ze wszystkimi hostami grupy, dodaj połączenie lub podgrupę, sortuj po nazwie (A–Z), edytuj, usuń, rozwiń/zwiń wszystkie grupy.

## Poświadczenia współdzielone (profile)

Przycisk **Poświadczenia** w nagłówku otwiera menedżer zapisanych poświadczeń – loginów, haseł, kluczy SSH (z passphrase) i certyfikatów SSH CA używanych przez wiele połączeń.

1. **Dodaj nowe poświadczenie** – nazwa (np. „Root Global”, „Windows Domain Admin”), login, metoda i dane.
2. W połączeniu (zakładka *Uwierzytelnianie & Klucze*) wybierz je w polu **Współdzielone poświadczenia**.
3. Zmiana hasła w profilu działa od razu we wszystkich połączeniach.

Połączenie bez własnego hasła/klucza korzysta z metody swojego profilu. Usunięcie profilu odpina go od połączeń.

## Puste hasło

Jeśli połączenie używa logowania hasłem, a hasło jest puste, program pyta: połączyć bez hasła, czy wpisać hasło (i ewentualnie zapisać je w połączeniu).

## Tagi i notatki

Zakładka **Tagi & Notatki**: tagi rozdzielane przecinkami (np. `web, staging, dmz`) – działają w wyszukiwarce; notatki administracyjne (procedury, kontakty) są szyfrowane razem z sejfem.

## Import i eksport

**Import / Eksport** w nagłówku:

| Format | Opis |
|---|---|
| **mRemoteNG** (`confCons.xml`) | Foldery, połączenia RDP/SSH, porty, opisy i hasła (AES-GCM, starszy AES-CBC, pliki w pełni zaszyfrowane). Hasła są odszyfrowywane tylko w backendzie Rust i od razu szyfrowane kluczem sejfu. |
| **`.rfvault`** | Zaszyfrowany eksport RemoteFlow (hasło min. 8 znaków). Cała baza albo wybrane grupy z podgrupami i używanymi profilami poświadczeń; połączenia bez grupy można dołączyć osobno. |
| **JSON** | Jawny plik tekstowy do skryptów lub audytu – wymaga wyraźnego potwierdzenia, bo zawiera hasła otwartym tekstem. |

Plik eksportu zapisujesz w wybranym miejscu w systemowym oknie **Zapisz jako**; komunikat podaje jego pełną ścieżkę (na Unix plik jest dostępny tylko dla Ciebie).

Przy imporcie można **połączyć z istniejącą bazą (Merge)** zamiast ją zastępować.
