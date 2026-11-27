🇬🇧 [English version](Connections-and-Groups)

# Połączenia, grupy i poświadczenia

## Drzewo połączeń

![Drzewo połączeń i dwie sesje SSH](https://raw.githubusercontent.com/jacek-nikiel/RemoteFlow/main/docs/screenshots/main.png)

Panel **Struktura Połączeń** po lewej (pokaż/ukryj: **Ctrl+Shift+B**, szerokość zmieniasz przeciągając krawędź).

- **Foldery (grupy)** mogą być zagnieżdżone i mieć kolory. Przycisk **Nowy Folder** tworzy grupę. Folderu nie da się przenieść do jego własnego podfolderu. Usunięcie folderu przenosi jego podfoldery poziom wyżej, a połączenia trafiają do „Połączeń bez folderu”.
- **Przeciąganie** przenosi połączenia i grupy; upuszczenie na pasek „poziom główny” wyjmuje je z grupy.
- **Wyszukiwanie** filtruje po nazwie, hoście, adresie IP i tagach.
- Stan rozwinięcia grup i sortowanie A–Z wybranych grup są zapamiętywane.

### Menu połączenia (prawy przycisk)

| Pozycja | Działanie |
|---|---|
| Połącz | Otwiera sesję (albo przełącza na już otwartą) |
| Otwórz w nowej karcie | Kolejna, niezależna sesja tego samego połączenia |
| Kopiuj login / Kopiuj hasło do schowka | Bez otwierania sesji; hasło znika ze schowka po 30 s |
| Edytuj konfigurację | Okno edycji połączenia |
| Klonuj połączenie | Kopia z danymi logowania i tunelami – po potwierdzeniu |
| Usuń połączenie | Po potwierdzeniu |

### Menu grupy

Połącz ze wszystkimi hostami grupy, dodaj połączenie lub podgrupę, sortuj po nazwie (A–Z), edytuj, usuń, rozwiń/zwiń wszystkie grupy.

## Paleta poleceń i szybkie połączenie

**Ctrl+K** (w sesji **Ctrl+Shift+K**, bo tam Ctrl+K należy do powłoki) albo przycisk **Szukaj** w nagłówku otwiera paletę poleceń – zawiera tylko połączenia:

- **Wyszukiwanie połączeń** – wpisz fragment nazwy, hosta, użytkownika, tagu albo folderu; litery mogą być rozrzucone (`wp1` znajdzie *web-prod-01*, `prod db` – bazy w folderze *Production*). **Enter** łączy albo przechodzi do karty, gdy połączenie jest już otwarte (zielona kropka); **Shift+Enter** otwiera kolejną kartę.
- **Szybkie połączenie** – wpisz adres: `ssh root@10.0.0.15:2222`, `ssh -p 2222 deploy@web1`, `rdp admin@srv01`, `użytkownik@host` albo `[fe80::1]:22` (bez `ssh`/`rdp` używane jest SSH). Enter pyta o użytkownika, sposób logowania (hasło albo agent SSH) i hasło, po czym łączy **bez zapisywania czegokolwiek w sejfie**. Hasło zostaje tylko w pamięci – do zamknięcia ostatniej karty tego połączenia albo zablokowania sejfu hasłem głównym. Klucze hostów i certyfikaty RDP są sprawdzane jak przy zapisanych połączeniach. **Zapisz połączenie w sejfie…** w menu karty otwiera formularz połączenia wypełniony adresem.

## Poświadczenia współdzielone (profile)

Przycisk **Poświadczenia** w nagłówku otwiera menedżer zapisanych poświadczeń – loginów, haseł, kluczy SSH (wklejonych lub jako ścieżka do pliku, z zapisanym hasłem albo pytaniem przy łączeniu), certyfikatów SSH CA i agenta SSH – te same opcje co w formularzu połączenia – używanych przez wiele połączeń.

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
| **OpenSSH / PuTTY / WinSCP** | `~/.ssh/config` (Host, HostName, User, Port, IdentityFile, ProxyJump i `ProxyCommand ssh -W`, Local/Remote/DynamicForward, Include; ustawienia z `Host *`), sesje PuTTY (rejestr Windows, `~/.putty/sessions` albo plik .reg – klucze, tunele) i witryny WinSCP (rejestr, WinSCP.ini albo plik .reg – foldery, zapisane hasła, tunel SSH jako serwer pośredniczący). *Wczytaj …* używa domyślnego miejsca, *Wskaż …* – pliku. Lista z polami wyboru: połączenia już obecne w sejfie są oznaczone i niezaznaczone. Serwery pośredniczące są dodawane razem z połączeniami, które ich używają (istniejące są używane ponownie). Hasła WinSCP są odczytywane w backendzie i szyfrowane kluczem sejfu; przy haśle głównym WinSCP nie da się ich odczytać. |
| **mRemoteNG** (`confCons.xml`) | Foldery, połączenia RDP/SSH, porty, opisy i hasła (AES-GCM, starszy AES-CBC, pliki w pełni zaszyfrowane). Hasła są odszyfrowywane tylko w backendzie Rust i od razu szyfrowane kluczem sejfu. |
| **`.rfvault`** | Zaszyfrowany eksport RemoteFlow (hasło min. 8 znaków). Cała baza albo wybrane grupy z podgrupami i używanymi profilami poświadczeń; połączenia bez grupy można dołączyć osobno. |
| **JSON** | Jawny plik tekstowy do skryptów lub audytu – wymaga wyraźnego potwierdzenia, bo zawiera hasła otwartym tekstem. |

Plik eksportu zapisujesz w wybranym miejscu w systemowym oknie **Zapisz jako**; komunikat podaje jego pełną ścieżkę (na Unix plik jest dostępny tylko dla Ciebie).

Przy imporcie można **połączyć z istniejącą bazą (Merge)** zamiast ją zastępować.
