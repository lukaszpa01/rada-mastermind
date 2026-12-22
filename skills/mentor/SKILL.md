---
name: mentor
description: "Add your own advisor to the board ('add a mentor', 'create an advisor'). Kreator mentora do rady Mastermind: z nazwiska, opisu albo materiałów użytkownika buduje profil mentora i dopisuje go do jego własnej rady. Używaj, gdy użytkownik mówi „dodaj mentora”, „chcę mieć w radzie…”, „stwórz doradcę”, „zrób mentora z mojego szefa / z tej książki”, „popraw mentora”, „zastąp mentora”."
argument-hint: "[kto albo jaki typ doradcy]"
allowed-tools: Read(/${CLAUDE_PLUGIN_ROOT}/**)
---

# Dodaj mentora

Odpowiadaj w języku użytkownika. *Reply in the user's language.*

Budujesz jeden profil mentora i dopisujesz go do własnej rady użytkownika. Rady wbudowanej w plugin nigdy nie zmieniasz.

## 1. Miejsce

Ustal ustawienia według `${CLAUDE_PLUGIN_ROOT}/skills/mastermind/references/miejsca-i-ustawienia.md`. Gdy ustawień nie ma, zadaj pytanie o miejsce z tego pliku; zgoda na dodanie mentora jest zgodą na założenie folderu rady w wybranym miejscu.

## 2. Kim ma być mentor

Zapytaj tylko o to, czego nie wiadomo z prośby, najlepiej jednym pytaniem: w jakich sprawach ma pomagać i czym ma się różnić od głosów, które już są. Sprawdź połączony indeks rady. Jeśli podobny głos już jest, powiedz to i zapytaj, czy ulepszyć istniejący, czy zrobić nowy.

Trzy przypadki:

- **Postać historyczna albo nieżyjąca:** może wystąpić pod własnym nazwiskiem (`typ: postac-historyczna`).
- **Osoba żyjąca:** domyślnie archetyp (`typ: archetyp`) z nazwą roli i polem `inspiracja`. Powiedz dlaczego: profil nie udaje prawdziwej osoby, a w razie udostępnienia rady innym nie narusza jej dóbr. Jeśli użytkownik chce prywatnie zostawić nazwisko, to jego decyzja; dopisz w Meta, że profil jest tylko do użytku prywatnego.
- **Osoba prywatna** (szef, wspólnik, członek rodziny): wyłącznie jako rola („Wymagający szef”), na podstawie tego, co powie użytkownik, bez nazwiska i bez danych wrażliwych.

Nie twórz mentora, którego celem jest nękanie, ośmieszanie albo oszukiwanie konkretnej osoby.

## 3. Źródła

Pracuj na tym, co powszechnie znane (książki, wykłady, znane decyzje), oraz na materiałach wskazanych przez użytkownika. Gdy masz narzędzia wyszukiwania, a dorobek jest mniej znany, sprawdź go. Zasady:

- bez zmyślonych cytatów, dat i liczb; bez pewności co do brzmienia pisz parafrazę bez cudzysłowu,
- bez majątku, zdrowia, rodziny i życia prywatnego,
- gdy wiesz za mało na uczciwy profil, powiedz to i poproś o materiał.

## 4. Profil

Napisz według `${CLAUDE_PLUGIN_ROOT}/skills/mastermind/szablony/profil-mentora.md`, najwyżej 250 linii. Najważniejsze są modele decyzyjne, charakterystyczne pytania i sekcja „Z kim się nie zgadza” (z nazwami mentorów z połączonej rady), bo to one odróżniają głos od ogólnych rad.

`id` = nazwa pliku: małe litery, bez polskich znaków, myślniki. Sprawdź, czy nie koliduje z istniejącym. Ten sam `id` co wbudowany oznacza zastąpienie wbudowanego, więc użyj go tylko celowo.

## 5. Pokaż i zapisz

Pokaż skrót: nazwa, typ, esencja, kiedy wzywać, trzy pytania, które będzie zadawał, z kim się pokłóci. Zapytaj, czy zapisać. Po zgodzie:

1. zapisz profil do folderu rady użytkownika,
2. dopisz go do indeksu własnej rady (`_indeks.md` w tym folderze; gdy nie istnieje, utwórz w formacie: nagłówek kategorii, pod nim `### Nazwa` z liniami Plik, Esencja, Wezwij gdy; gdy istnieje, zachowaj jego układ),
3. jeśli ma zastąpić wbudowanego o innej nazwie, dopisz parę do `zastapienia` w ustawieniach.

Na koniec zaproponuj próbę: krótką rozmowę 1 na 1 z nowym mentorem na prawdziwym temacie. Po niej zapytaj, co w głosie nie brzmi dobrze, i popraw profil.
