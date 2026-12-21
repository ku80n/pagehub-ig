# Tydzień 21-27 grudnia 2026

Zrobione automatycznie (zadanie poniedziałkowe, bez nadzoru). Raport tygodnia (`state/raport/2026-12-21.md`) uruchomiony przez workflow `instagram.yml` (mode=report) i wygenerowany poprawnie.

## Wnioski z raportu
- 15 obserwujących (+0), 0 leadów. Zeszły tydzień wyszedł w całości: 3 karuzele i 3 rolki, wszystkie z 0 polubień i 0 komentarzy. `state/publish_failures.json` pusty.
- Token Meta nadal bez `instagram_manage_insights` (brak zasięgu, zapisów, udostępnień). Przy takich liczbach nie ma podstaw do zmiany proporcji filarów.
- Zmiana z obserwacji: dalej odchodzimy od schematu "4 rzeczy" na okładkach (k1 i k2 bez liczby na okładce). Nowe tematy, których jeszcze nie było: zdjęcia na stronie, Google Search Console, przygotowanie do zamówienia strony.

## Plan

| # | termin | filar | temat i kąt | okładka (hookscore) | cel | CTA |
| --- | --- | --- | --- | --- | --- | --- |
| k1 | wtorek 22.12, 14:00 | Edukacja i problemy klientów | Zdjęcia, przez które strona traci klienta: bank zdjęć zamiast Twojej pracy, ciężki plik z telefonu, ciemny kadr, zdjęcie ucięte na telefonie | Te zdjęcia odstraszają Twoich klientów (77,8) | zapisy | zapisz; KADR w komentarzu albo formularz |
| k2 | czwartek 24.12, 14:00 | Demonstracje i proces | Google Search Console w praktyce: słowa, po których klienci szukają, wyświetlenia i kliknięcia, podstrony, telefon czy komputer | Wiesz, po czym klienci Cię szukają? (77,8) | zapisy | zapisz na styczeń; WYNIKI w komentarzu albo formularz |
| k3 | sobota 26.12, 10:00 | Demonstracje i proces (etap przed realizacją) | Zanim zamówisz stronę: cel strony, usługi z ceną od, dane kontaktowe, strony, które się podobają | Zanim zamówisz stronę, przygotuj 4 rzeczy (81,4) | zapytania | START w komentarzu albo formularz |

Rolki (dzień później o tej samej godzinie: śr 23.12 14:00, pt 25.12 14:00, nd 27.12 10:00):
- k1: karuzela tłumaczy skutki złych zdjęć, rolka daje tylko cztery poprawki (Twoja praca, pliki zmniejszone, światło dzienne, kadr pod każdy ekran).
- k2: karuzela pokazuje zakładki narzędzia i co z nich wyczytać, rolka to tylko cztery pytania właściciela i to, co na nie odpowiada.
- k3: karuzela tłumaczy, po co każda rzecz i jak ją przygotować, rolka to tylko cztery pytania z krótką odpowiedzią.

## Decyzje
- `add_repo` nie było dostępne jako narzędzie, ale repo było już sklonowane z originem ku80n/pagehub-ig. Praca na `main`.
- Tydzień świąteczny: terminy zostały domyślne (wt 22.12, czw 24.12, sob 26.12), bo instrukcja dopuszcza tylko je. Tematy dobrane tak, żeby nie wymagały reakcji od razu: k2 (Wigilia) i k3 (drugi dzień świąt) mają charakter "zapisz na styczeń / zaplanuj na spokojnie". Rolka k2 wychodzi 25.12, rolka k3 27.12; świąteczne zasięgi mogą być niższe, ale żadna treść nie jest pilna ani sezonowo nieaktualna po świętach.
- Filary: 1 x Edukacja, 2 x Demonstracje i proces. Oferta była w zeszłym tygodniu (co drugi tydzień), Case study Envision Studio nadal odłożone (w `facts.md` jest o tej stronie jedno zdanie), Lokalność była 19.11 i na siłę wcisnęłaby nazwy miast. k3 jest o etapie przed realizacją (proces), a nie ofertą, choć w podpisie FB i odpowiedzi na komentarz są ceny "od".
- `ideas.md`: brak nowych pomysłów (jedyny już użyty), tematy własne.
- k1: rady o zdjęciach (światło dzienne, kilka ujęć, zmniejszenie pliku, kadr pod telefon) to ogólne rady, nie fakty o PageHub. O PageHub tylko: responsywność (telefon, tablet, komputer) i optymalizacja szybkości ładowania (`facts.md`). Przykłady "warsztat", "pół auta albo pół fryzury" to przykłady branż, nie klienci.
- k2: o PageHub tylko "podpinamy Google Search Console do stron, które robimy" (`facts.md`: domeny i DNS razem z Google Search Console). Nie obiecujemy dostępu klienta do narzędzia ani wyników. Funkcje narzędzia (zapytania, strony, wyświetlenia, kliknięcia, urządzenia) według pomocy Google (źródła niżej).
- k3: "cenę ustalamy po rozmowie" i "piszemy od zera, bez szablonów" z `facts.md`. Lista do przygotowania to rada, nie wymaganie PageHub. Ceny tylko "od" (800 zł, 1500 zł).
- Słowa-klucze: KADR, WYNIKI, START (nowe, rzadkie w zwykłych komentarzach, bez polskich znaków, żeby `leads.py` złapał je także wpisane bez ogonków).
- Rolki: "LISTA Z CENĄ OD." zmienione na "USŁUGI Z CENAMI." (brzmiało ucięte), "LISTA PODSTRON." na "WIDAĆ, GDZIE TRAFIAJĄ." (konkretniej), "JAKI WYGLĄD?" na "JAKI MA BYĆ WYGLĄD?", "JAK MAJĄ CIĘ ZNALEŹĆ?" na "JAK SIĘ SKONTAKTOWAĆ?" (myliło się z Google). Puenty: TAK DZIAŁA DOBRE ZDJĘCIE, TO WSZYSTKO POKAŻE GOOGLE, TAK ZACZYNA SIĘ TWOJA STRONA (bez "OGARNIEMY TO").
- k3 slajd 2: "Konkret na start rozmowy" zamienione na "Przyjdź z konkretami" (pl_check: kalka "na start").
- "Missed" w dry-run dla wcześniejszych pozycji tygodnia to efekt symulacji bez zapisu stanu, nie błąd.

## Źródła
- k2: Google, Search Console Help, "How are you performing on Google?" (zakładka Queries: "see what search queries showed your site"; Pages: "which are your best performing pages"; kliknięcia i wyświetlenia; kraj i urządzenie): https://support.google.com/webmasters/answer/10268906
- k2: Google, "What are impressions, position, and clicks?": https://support.google.com/webmasters/answer/7042828
- Ceny 800 zł i 1500 zł, do 5 podstron, projekt od zera, responsywność, optymalizacja szybkości, Google Search Console: `facts.md`.
- "4 błędy", "4 rzeczy", "4 pytania" to liczba elementów w samym poście. Żadnych innych liczb.

## Bramki jakości
- hookscore okładek: k1 77,8, k2 77,8, k3 81,4 (odrzucone warianty poniżej 50: "Zdjęcia, które odstraszają klientów" 42, "Nowa strona w styczniu? Przygotuj to" 39,2).
- caption.py: podpisy IG i opisy rolek READY (wszystkie 6).
- detect.py (PASS): k1 IG 86,7, rolka 74,1, FB 79,4; k2 IG 100, rolka 90,0, FB 76,3; k3 IG 77,1, rolka 90,3, FB 81,4. Poprawiane: k1 IG, rolka, FB i k3 IG, rolka (konkret: numeracja, PageHub, ceny z `facts.md`), k1 IG i k3 FB (rytm zdań), k3 rolka (zwrot do Ciebie).
- humanize.py: 12 tekstów (podpisy i slajdy), 0 zmian i 0 flag.
- spellcheck: 0 nieznanych słów. pl_check: 0 uwag. Brak długich myślników (sprawdzone w Pythonie po znakach U+2014 i U+2013; `grep -P` daje fałszywe trafienia na bajtach liter Ó i Ć).
- Grafiki wyrenderowane bez ostrzeżeń. Obejrzane okładki k1, k2, k3 i slajdy k1/04, k1/06, k2/03, k2/07, k3/06, k3/07: czytelne, bez ucięć i zlepionych słów.
- Rolki: obejrzane klatki z każdym pytaniem, każdą odpowiedzią i końcem z przyciskiem (`--still 8.4`). Wszystko w dwóch liniach, przyciski KADR, WYNIKI, START.
- Dry-run: karuzele gotowe 22.12 14:00, 24.12 14:00, 26.12 10:00; rolki 23.12 14:05, 25.12 14:05, 27.12 10:05.
- Pytania i odpowiedzi rolek przeczytane na głos, jasne bez karuzeli.

## Lista kontrolna z audytu
| punkt | k1 | k2 | k3 |
| --- | --- | --- | --- |
| każde twierdzenie zgodne z `facts.md` | tak | tak (funkcje narzędzia ze źródłem Google) | tak |
| brak fikcyjnych klientów, opinii i wyników | tak | tak | tak |
| tekst czytelny na telefonie | tak | tak | tak |
| CTA i link poprawne | tak | tak | tak |
| coś innego niż ostatnie publikacje | tak (nowy temat) | tak (nowy temat) | tak (nowy temat) |
| rolka nie jest mechanicznym powtórzeniem karuzeli | tak | tak | tak |
| treść nie sugeruje człowieka za profilem | tak | tak | tak |
