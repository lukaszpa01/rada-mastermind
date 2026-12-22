---
name: panel
description: "Board dashboard: past sessions and open advice on one private page ('board dashboard', 'show my sessions'). Panel rady Mastermind: jedna strona z ostatnimi sesjami, radami czekającymi na rozliczenie, składem rady, zapisanymi składami i stanem profilu, publikowana jako prywatny artefakt w Claude. Używaj, gdy użytkownik mówi „panel rady”, „dashboard rady”, „dashboard mastermind”, „pokaż moje sesje”, „co mi doradzono”, „które rady są otwarte”, „odśwież panel”."
allowed-tools: Read(/${CLAUDE_PLUGIN_ROOT}/**)
---

# Panel rady

Panel i odpowiedzi w języku użytkownika. *Reply in the user's language.*

Budujesz jedną stronę HTML z plików użytkownika. Panel tylko pokazuje; źródłem są pliki, więc niczego nie edytuje się w panelu.

## 1. Zbierz dane

Ustal ustawienia według `${CLAUDE_PLUGIN_ROOT}/skills/mastermind/references/miejsca-i-ustawienia.md`. Potem odczytaj:

- **Sesje:** nagłówki plików z folderu `sesje` (data, temat, tryb, skład, rady ze statusem, werdykty). Czytaj sam nagłówek, nie całą treść. Starsze pliki bez pełnego nagłówka pokaż z tym, co mają (data, temat, uczestnicy), bez rad.
- **Rada:** połączony indeks, z oznaczeniem profili własnych i zastąpień.
- **Składy:** z ustawień.
- **Profil:** które sekcje są wypełnione i data ostatniej zmiany pliku. Treści profilu nie przenoś do panelu.

Gdy nie ma żadnych sesji, nie buduj pustego panelu. Powiedz, że panel ma sens po pierwszej zapisanej sesji, i zaproponuj temat na start.

## 2. Zbuduj stronę

Kolejność na stronie, od najważniejszego:

1. **Rady do rozliczenia:** otwarte rady z sesji, najstarsze u góry, z datą, mentorem i tematem. To główna część panelu.
2. **Ostatnie sesje:** data, temat, tryb, skład, wynik głosowania (np. „3 za, 1 przeciw, 1 warunkowo”).
3. **Kogo słuchasz:** ile razy wystąpił każdy mentor, i kto z rady nie wystąpił nigdy. Pod spodem jedno zdanie, jakiej perspektywy brakuje, jeśli dane to pokazują.
4. **Rada i zapisane składy:** pogrupowane kategoriami.
5. **Profil:** wypełnione i puste sekcje, data ostatniej zmiany.

Wymagania:

- jeden samodzielny plik HTML, style w środku, bez zewnętrznych skryptów, czcionek i obrazów,
- czytelny na telefonie, jasny i ciemny motyw,
- wyłącznie liczby policzone z plików; gdy czegoś nie ma, sekcja znika zamiast pokazywać zera,
- data odświeżenia widoczna w nagłówku,
- treść z plików wstawiana jako tekst (z zamianą znaków `<`, `>`, `&`), nie jako kod,
- na dole stopka z `${CLAUDE_PLUGIN_ROOT}/skills/mastermind/references/bezpieczenstwo.md`.

## 3. Opublikuj

Panel zawiera prywatne tematy, więc zawsze zostaje prywatny. Nie zmieniaj ustawień udostępniania.

- **Są narzędzia artefaktów w sesji:** przed pierwszą publikacją uprzedź jednym zdaniem, że tematy sesji i rady trafią na prywatną stronę na koncie użytkownika w Claude, i poczekaj na zgodę. Przy pierwszej publikacji utwórz artefakt i zaproponuj wpisanie jego identyfikatora do `panel_artefakt` w ustawieniach. Przy kolejnych aktualizuj ten sam artefakt, nie twórz nowego. Gdy zapisany identyfikator nie działa, powiedz to i utwórz nowy za zgodą.
- **Nie ma narzędzi artefaktów:** zapisz `panel-rady.html` w folderze sesji i podaj ścieżkę. Plik jest nadpisywany przy odświeżeniu.

## 4. Po publikacji

Podaj link albo ścieżkę i jedno spostrzeżenie, które wynika z danych (np. „Cztery rady są otwarte od ponad miesiąca, trzy z nich dotyczą cen”). Zapytaj, którą radę rozliczyć najpierw.
