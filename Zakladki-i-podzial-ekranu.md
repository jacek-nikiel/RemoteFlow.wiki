🇬🇧 [English version](Tabs-and-Split-Screen)

# Zakładki i podział ekranu

## Zakładki

Każda sesja ma zakładkę z ikoną stanu (łączenie / połączono / rozłączono).

- **Zmiana kolejności:** przeciągnij zakładkę albo użyj menu zakładki (**Przenieś na początek / na koniec / w lewo / w prawo**). **Połączenie nie jest przerywane** – terminal i sesja RDP działają dalej.
- Przy wielu zakładkach pojawiają się strzałki przewijania i **lista otwartych sesji** z wyszukiwarką (grupa, host, stan) – nawigacja strzałkami i Enter; **×** przy sesji (albo **Delete** na zaznaczonym wierszu) zamyka ją – potwierdzenie pojawia się w samej liście, która zostaje otwarta, więc kolejne połączenia zamkniesz bez ponownego otwierania. **Zamknij wszystkie** na dole listy zamyka wszystkie połączenia (przy wyszukiwaniu: **Zamknij wyszukane**).

### Menu zakładki (prawy przycisk)

| Pozycja | Działanie |
|---|---|
| Połącz ponownie | Nowe połączenie w tej samej zakładce (też **F5** / **Ctrl+R**) |
| Otwórz w nowej karcie | Duplikat sesji |
| Zapisz połączenie w sejfie… | Tylko szybkie połączenia (zob. [Paleta poleceń](Polaczenia-i-grupy#paleta-poleceń-i-szybkie-połączenie)) |
| Kopiuj login / Kopiuj hasło do schowka | |
| Przenieś na początek / koniec / w lewo / w prawo | Bez rozłączania |
| Podziel w prawo / Podziel w dół | Otwiera sesję w nowym panelu |
| Zamknij kartę | |
| Zamknij karty po prawej (N) | |
| Zamknij pozostałe karty | |
| Zamknij wszystkie | |

Pytania przed zamknięciem połączeń i programu można wyłączyć w *Ustawienia → Potwierdzenia*.

### Przywracanie poprzednich sesji

Gdy w *Ustawienia → Potwierdzenia* włączysz *Przywróć poprzednie sesje* (domyślnie wyłączone), po odblokowaniu otwierają się karty otwarte przy zamknięciu programu – w tej samej kolejności, z tym samym układem i panelami. Lista jest w zaszyfrowanym sejfie i aktualizowana na bieżąco, więc przetrwa też awarię albo wyłączenie komputera. Połączenia usunięte w międzyczasie i szybkie połączenia są pomijane; o hasła kluczy i puste hasła program pyta po kolei.

## Podział ekranu

![Siatka 2×2 – cztery sesje naraz](https://raw.githubusercontent.com/jacek-nikiel/RemoteFlow/main/docs/screenshots/split-grid.png)

Przyciski układu nad obszarem roboczym:

| Układ | Panele |
|---|---|
| Pojedyncza karta | 1 |
| Podział poziomy | 2, jeden pod drugim |
| Podział pionowy | 2, obok siebie |
| 3 kolumny | 3 |
| Siatka 2×2 | 4 |

- **Przeciągnij zakładkę na panel**, aby otworzyć w nim tę sesję; na krawędź panelu – aby go podzielić.
- **Przeciągnij pasek tytułu panelu** na inny panel, aby zamienić sesje miejscami.
- W pustym panelu wybierz sesję z listy dostępnych połączeń.
- Granice między panelami można przesuwać; przycisk w pasku panelu rozwija go na cały obszar.
- **Ctrl+Shift+B** chowa drzewo połączeń, dając więcej miejsca na sesje.
