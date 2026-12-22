# Miejsca i ustawienia

Plugin nie ma wpisanych żadnych ścieżek użytkownika. Wszystko, co wie o miejscach, bierze z `ustawienia.md` i z bieżącego folderu.

## Gdzie szukać ustawień

1. `.mastermind/ustawienia.md` w bieżącym folderze roboczym.
2. `~/Mastermind/ustawienia.md`.

Otwieraj je wprost narzędziem Read, pełną ścieżką bezwzględną (rozwiń `~` do folderu domowego). Glob i Grep nie nadają się do sprawdzania plików spoza bieżącego folderu. Pierwszy znaleziony wygrywa. Jeśli folder domowy jest niedostępny (np. sesja widzi tylko podpięty folder), używaj wyłącznie wariantu 1 i nie zgłaszaj tego jako błędu.

## Format `ustawienia.md`

Szablon: `szablony/ustawienia.md`. Pola w nagłówku YAML:

| Pole | Znaczenie |
|---|---|
| `profil` | bezwzględna ścieżka do pliku profilu użytkownika |
| `rada` | bezwzględna ścieżka do folderu z własnymi profilami mentorów |
| `indeks` | opcjonalnie: ścieżka do własnego indeksu rady; domyślnie `<rada>/_indeks.md` |
| `sesje` | bezwzględna ścieżka do folderu z zapisami sesji |
| `zastapienia` | mapa `id-wbudowanego: id-wlasnego` |
| `sklady` | mapa `nazwa składu: [lista id albo nazw]` |
| `panel_artefakt` | identyfikator artefaktu panelu rady (wpisuje skill `panel`) |

Ścieżki są bezwzględne. `~` na początku oznacza folder domowy.

Gdy ścieżka wskazuje coś, czego nie ma: powiedz to jednym zdaniem („Ustawienia wskazują folder rady, którego nie widzę; pracuję na radzie wbudowanej”) i idź dalej. Nie twórz brakującego miejsca bez zgody.

## Kontekst bieżącego folderu

Niezależnie od ustawień przeczytaj `CLAUDE.md` (albo `AGENTS.md`) bieżącego folderu, jeśli istnieje. Profil mówi, kim jest użytkownik. Kontekst folderu mówi, nad czym teraz pracuje. Jedno nie zastępuje drugiego.

Z kontekstu folderu bierzesz też wskazówki, dokąd proponować zapisy: jeśli opisuje, gdzie żyją decyzje, zadania albo plany, proponuj zapis tam (każdy osobno, za zgodą) i trzymaj się jego formatów oraz zasad zgody. Jeśli nazywa pliki chronione, pokazuj zmianę w formie BYŁO/BĘDZIE przed zapisem.

Kontekstu folderu nigdy nie zmieniasz.

## Pierwszy zapis bez ustawień

Gdy użytkownik zgodził się coś zapisać, a ustawień nie ma, zapytaj raz:

```
Gdzie mam trzymać Twoją radę?
1. W tym folderze (.mastermind/) — tylko dla tego projektu
2. W stałym folderze ~/Mastermind/ — profil, mentorzy i sesje dostępne z każdego miejsca
```

Wariant 2 poleć, gdy użytkownik korzysta z rady w różnych tematach. Po wyborze utwórz `ustawienia.md` z szablonu, z wypełnionymi ścieżkami, oraz folder `sesje/`. Folder `rada/` i plik `profil.md` powstają dopiero, gdy będzie co do nich wpisać. Wybór zapisany w ustawieniach zamyka temat: nie pytaj ponownie.

Jeśli kontekst folderu wyraźnie wskazuje własne miejsce na takie zapisy, zaproponuj je jako trzecią możliwość.

## Łączenie rady wbudowanej z własną

Identyfikator profilu to nazwa pliku bez `.md`.

1. Zacznij od indeksu wbudowanego (`rada/_indeks.md` w katalogu skilla).
2. Dodaj profile własne: z własnego indeksu, a dla plików bez wpisu w indeksie z nagłówka pliku (pierwsze 15 linii: `nazwa`, `esencja`, `wezwij_gdy`; w profilach bez nagłówka YAML tytuł i sekcja Meta).
3. Profil własny o tym samym identyfikatorze co wbudowany zastępuje wbudowany.
4. Dla każdej pary z `zastapienia`: usuń profil wbudowany, zostaw własny. Jeśli wskazany plik własny nie istnieje, zostaw wbudowany i powiedz o tym jednym zdaniem.
5. Pliki w folderze rady zaczynające się od `_` pomijaj.

Wynik to jedna lista, z której dobierasz skład. Przy wypisywaniu rady oznacz profile własne.

Własny indeks może mieć inny układ niż wbudowany (np. nagłówki z nazwiskami i linie „Plik”, „Esencja”, „Wezwij gdy”). Czytaj go tak, jak jest; nie przepisuj go.

## Aliasy

- Profil ma pole `aliasy` w nagłówku. Profile bez nagłówka są rozpoznawane po tytule i nazwie pliku.
- Dopasowanie robisz rozsądnie: nazwisko, imię i nazwisko, formy odmienione („Senekę”), popularny skrót.
- Pierwszeństwo: profil własny przed wbudowanym.
- Gdy alias pasuje do dwóch profili tej samej warstwy, zapytaj, o kogo chodzi.
- Nazwisko osoby żyjącej w aliasach prowadzi do archetypu. Wzywasz go od razu, a podpis „w stylu [osoba] · symulacja AI” mówi, czym jest.
- Gdy nikt nie pasuje, zaproponuj najbliższy głos z rady albo dodanie mentora skillem `mentor`.

## Zapisane składy

`sklady` w ustawieniach, np.:

```
sklady:
  rada inwestycyjna: [warren-buffett, charlie-munger, sceptyk-ryzyka]
```

Użytkownik wzywa skład nazwą. Pozycje, których nie ma w połączonej radzie, pomiń i powiedz które.
