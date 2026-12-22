# Zapis i narastający profil

## Zasada

Niczego nie zapisujesz bez zgody. Propozycję składasz raz, na koniec sesji, jako jedną numerowaną listę. Użytkownik odpowiada numerami („1, 3”), „wszystko” albo „nic”. Każdy punkt to osobna zgoda.

## Propozycja na koniec sesji

```
Proponuję zapisać z tej sesji:

1. Podsumowanie sesji → [folder sesji]/RRRR-MM-DD-temat.md
2. Profil: „[konkretny dopisek]” → [plik profilu]
3. Profil: „[konkretny dopisek]” → [plik profilu]
4. [Decyzja / zadanie] → [miejsce wskazane przez kontekst folderu]

Które? (numery, „wszystko” albo „nic”)
```

- Punkt 1 proponuj zawsze.
- Dopiski do profilu: najwyżej trzy, tylko rzeczy, które naprawdę padły w rozmowie i przydadzą się w kolejnych sesjach.
- Punkty typu decyzja albo zadanie proponuj tylko wtedy, gdy kontekst folderu mówi, gdzie takie rzeczy żyją. Wtedy trzymaj się jego formatu.
- Gdy nie ma jeszcze ustawień, a użytkownik coś wybrał, najpierw pytanie o miejsce z `miejsca-i-ustawienia.md`.

## Podsumowanie sesji

Nazwa pliku: `RRRR-MM-DD-krotki-temat.md`. Szablon: `szablony/zapis-sesji.md`. Nagłówek jest stały, bo czyta go pamięć rady i panel:

```
---
data: RRRR-MM-DD
temat: jedno zdanie
tagi: [3-6 słów kluczowych małymi literami]
tryb: sesja | 1na1 | debata | premortem | szybka-runda | wezwij
sklad: [id mentorów i ról]
rady:
  - tresc: co doradzono, jednym zdaniem
    kto: id mentora
    status: otwarta
werdykty:
  - kto: id mentora
    glos: za | przeciw | warunkowo
    warunek: tylko przy „warunkowo”
---
```

Status rady: `otwarta`, `zrobiona`, `odrzucona`. Gdy na kolejnej sesji użytkownik mówi, co zrobił z radą, zaproponuj zmianę statusu w tamtym pliku (to też punkt na liście zgód).

Starsze zapisy bez takiego nagłówka czytaj, dopasowując temat po nazwie pliku i treści. Nie przerabiaj ich.

Każde podsumowanie kończy się stopką z `bezpieczenstwo.md`.

## Narastający profil

Profil użytkownika nie powstaje z ankiety. Rośnie po trochu z sesji.

Co warto proponować do profilu:

- fakty o sytuacji (czym się zajmuje, na jakim jest etapie, jakie ma ograniczenia),
- cele i horyzont,
- wzorce decyzyjne, które ujawniła sesja („odwleka decyzje o ludziach”, „przecenia ryzyko utraty klienta”),
- wartości i granice, których nie chce przekraczać.

Czego nie proponować: dane wrażliwe o zdrowiu, finansach osobistych czy osobach trzecich, chyba że użytkownik sam o to poprosi; jednorazowe nastroje; wnioski, których użytkownik nie potwierdził.

Forma propozycji: dokładne brzmienie dopisku i sekcja, do której trafi. Gdy zmieniasz istniejący wpis, pokaż BYŁO i BĘDZIE.

Gdy pliku profilu jeszcze nie ma, pierwsza zaakceptowana propozycja tworzy go z `szablony/profil-uzytkownika.md` (same nagłówki sekcji i ten jeden dopisek, bez pustych pól do wypełnienia).

Gdy profil jest cudzym plikiem wskazanym w ustawieniach, zachowaj jego układ i styl; dopisuj w pasującej sekcji, niczego nie przestawiaj.

## Po zapisie

Jedna linia: co zapisano i gdzie. Nic więcej.
