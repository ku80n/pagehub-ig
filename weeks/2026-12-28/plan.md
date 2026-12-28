# Tydzień 28 grudnia 2026 - 3 stycznia 2027

Zrobione automatycznie (zadanie poniedziałkowe, bez nadzoru). Raport tygodnia (`state/raport/2026-12-28.md`) uruchomiony przez workflow `instagram.yml` (mode=report), przebieg zakończony sukcesem.

## Uwaga: od 25.12 publikacja nie działa (Netlify 403)
- Od 25.12 13:02 UTC każdy przebieg publikacji kończy się błędem HTTP 403 przy `POST /sites/<id>/deploys` w `netlify_deploy` (`tools/publish.py`). Odczyt strony (`GET /sites/<id>`) przechodzi, więc token działa, ale Netlify odmawia nowego wdrożenia. Ten sam objaw był 21.11-7.12.
- Skutek: przepadły rolka do k2 z 21.12 (25.12), karuzela k3 z 21.12 (26.12) i jej rolka (27.12), wszystkie ze statusem `missed`. `state/publish_failures.json` jest pusty, bo skrypt wywraca się przed zapisem błędu.
- Bez naprawy po stronie Netlify (limit konta lub kredytów, uprawnienia tokenu, blokada projektu albo nowy `NETLIFY_AUTH_TOKEN`) ten tydzień też nie wyjdzie. Jakub dostał powiadomienie.
- Dalej aktualne z 23.11: `tools/common.py` (linia 59) wywraca się przy odczycie błędu Netlify w formie tekstu, więc w logu nie widać treści błędu. Kodu nie zmieniałem.

## Wnioski z raportu
- 14 obserwujących (-1), 0 leadów. Polubienia 1 na post, bez komentarzy. Token Meta nadal bez `instagram_manage_insights`, więc brak zasięgu, zapisów i udostępnień. Przy takich liczbach nie zmieniam proporcji filarów.
- Najwięcej wartości według raportu: karuzela o Google Search Console (24.12). Przy tych liczbach to sygnał, nie wniosek. Tematy związane z Google zostają w obiegu (k1).

## Plan

| # | termin | filar | temat i kąt | okładka (hookscore) | cel | CTA |
| --- | --- | --- | --- | --- | --- | --- |
| k1 | wtorek 29.12, 14:00 | Edukacja i problemy klientów | Wynik firmy w Google: tytuł Strona główna, przypadkowy opis, brak ikony, ten sam tytuł na każdej podstronie | Strona główna w Google? Tracisz klienta (80,8) | zapisy | zapisz; GOOGLE w komentarzu albo formularz |
| k2 | czwartek 31.12, 14:00 | Edukacja i problemy klientów | Wyskakujące okna na telefonie: promocja na wejściu, baner cookies na pół ekranu, czat na przycisku, newsletter od razu | Te okienka przeganiają Twoich klientów (77,8) | udostępnienia | wyślij komuś; OKNO w komentarzu albo formularz |
| k3 | sobota 2.01, 10:00 | Demonstracje i proces (etap przed realizacją) | Zanim zamówisz stronę: cel, usługi z ceną od, dane kontaktowe, strony, które się podobają (karuzela z 26.12, która nie wyszła) | Zanim zamówisz stronę, przygotuj 4 rzeczy (81,4) | zapytania | START w komentarzu albo formularz |

Rolki (dzień później o tej samej godzinie: śr 30.12 14:00, pt 1.01 14:00, nd 3.01 10:00):
- k1: karuzela tłumaczy, co klient widzi w Google i dlaczego to psuje wybór; rolka pokazuje tylko cztery poprawki wyniku.
- k2: karuzela tłumaczy, czym każde okno przeszkadza; rolka daje tylko cztery zamienniki (pasek, mały baner, widoczny przycisk, zapis na dole).
- k3: jak 21.12: karuzela tłumaczy, po co każda rzecz, rolka to cztery pytania z krótką odpowiedzią.

## Decyzje
- `add_repo` nie było dostępne jako narzędzie, ale repo było już sklonowane z originem ku80n/pagehub-ig. Praca na `main`.
- Terminy domyślne mimo Sylwestra (31.12) i Nowego Roku (rolka k2 1.01): instrukcja dopuszcza tylko te godziny. Treści nie są pilne, k2 w podpisie FB nawiązuje do ostatniego dnia roku.
- k3 to karuzela z 21.12, która nie wyszła 26.12 (Netlify 403), więc nikt jej nie widział. Zmienione tylko `when`, `publish_at` i pierwszy akapit podpisu FB (było o świętach, jest o nowym roku). Nowy klucz `2026-12-28/k3`, stary wpis zostaje `missed`, bez ryzyka podwójnej publikacji. Okładka z "plan na styczeń" pasuje do 2.01.
- Rolka do k2 z 21.12 (Search Console, 25.12) przepadła i nie jest planowana ponownie: karuzela wyszła, a tydzień ma już 3 rolki.
- Filary: 2 x Edukacja, 1 x Demonstracje i proces. Oferta (ostatnio 19.12) przesunięta o tydzień: nowy kąt ofertowy ("ukryte koszty strony") zbyt mocno pokrywał się z karuzelą z 28.11 i 5.12 (utrzymanie, domena, hosting, wsparcie). k3 i tak ma CTA na zapytanie i ceny "od" w podpisie FB i w odpowiedzi na komentarz. Case study Envision Studio nadal odłożone (jedno zdanie w `facts.md`), Lokalność wcisnęłaby nazwy miast na siłę.
- `ideas.md`: brak nowych pomysłów (jedyny już użyty), tematy własne.
- k1: o PageHub tylko "podstawowe SEO" z obu pakietów (`facts.md`); to, że tytuły i opisy ustawiamy przy budowie strony, traktuję jako część podstawowego SEO. Jeśli w PageHub wygląda to inaczej, warto poprawić przed wtorkiem. Sposób działania wyników Google według dokumentacji Google (źródła niżej).
- k2: rady o oknach to ogólne rady ze wskazówek Google, nie obietnice PageHub. O PageHub tylko: projekt od zera i responsywność (`facts.md`). Bez porad prawnych o cookies (piszemy tylko o wielkości banera).
- Słowa-klucze: GOOGLE, OKNO, START (rzadkie w zwykłych komentarzach, bez polskich znaków, bo `leads.py` porównuje dokładnie).
- Puenty rolek: TAK WYGLĄDA DOBRY WYNIK, TAK DZIAŁA DOBRA STRONA, TAK ZACZYNA SIĘ TWOJA STRONA (bez "OGARNIEMY TO").
- Odrzucone okładki: "Twoja firma w Google wygląda tak?" 47, "Wyskakujące okno? Klient zamyka stronę" 39,2, "Okno zasłania stronę? Klient wychodzi" 27,6.

## Źródła
- k1: Google Search Central, "Influencing your title links in search results" (tytuł z elementu title i innych źródeł, opisowe tytuły, unikać ogólnych w stylu "Home", unikać powtarzalnych tytułów): https://developers.google.com/search/docs/appearance/title-link
- k1: Google Search Central, "Control your snippets in search results" (opis w wynikach tworzony z treści strony, meta description): https://developers.google.com/search/docs/appearance/snippet
- k1: Google Search Central, "Define a favicon to show in search results": https://developers.google.com/search/docs/appearance/favicon-in-search
- k2: Google Search Central, "Avoid intrusive interstitials and dialogs" (małe banery zamiast okien zasłaniających całą stronę, także przy newsletterze): https://developers.google.com/search/docs/appearance/avoid-intrusive-interstitials
- Ceny 800 zł i 1500 zł, podstawowe SEO, projekt od zera, responsywność: `facts.md`.
- "4 rzeczy", "4 błędy", "4 okna" to liczba elementów w samym poście. Żadnych innych liczb.

## Bramki jakości
- hookscore okładek: k1 80,8, k2 77,8, k3 81,4.
- caption.py: podpisy IG i opisy rolek READY (wszystkie 6).
- detect.py: wszystkie 9 podpisów PASS (min. każdej miary 55+). Poprawiane: k1 IG i rolka (konkret: liczby, ceny z `facts.md`), k1 FB, k2 FB, k3 FB (rytm zdań), k2 IG (zwrot do Ciebie).
- humanize.py: 12 tekstów (podpisy i slajdy), 0 zmian i 0 flag.
- spellcheck: 0 nieznanych słów (poprawione "drobnie"). pl_check: 0 uwag. Brak długich myślników (sprawdzone w Pythonie po znakach U+2014 i U+2013).
- Grafiki wyrenderowane bez ostrzeżeń. Obejrzane okładki k1, k2, k3 i slajdy k1/03, k1/07, k1/08, k2/04, k2/07, k2/08, k3/06: czytelne, bez ucięć i zlepionych słów.
- Rolki: obejrzane klatki z każdym pytaniem, każdą odpowiedzią i końcem z przyciskiem. Wszystko w dwóch liniach, przyciski GOOGLE, OKNO, START.
- Dry-run: karuzele gotowe 29.12 14:00, 31.12 14:00, 2.01 10:00; rolki 30.12 14:05, 1.01 14:05, 3.01 10:05. Dry-run nie sprawdza Netlify, więc nie wykrywa błędu 403.
- Pytania i odpowiedzi rolek przeczytane na głos, jasne bez karuzeli.

## Lista kontrolna z audytu
| punkt | k1 | k2 | k3 |
| --- | --- | --- | --- |
| każde twierdzenie zgodne z `facts.md` | tak (działanie Google ze źródłem) | tak (wskazówki Google ze źródłem) | tak |
| brak fikcyjnych klientów, opinii i wyników | tak | tak | tak |
| tekst czytelny na telefonie | tak | tak | tak |
| CTA i link poprawne | tak | tak | tak |
| coś innego niż ostatnie publikacje | tak (nowy temat) | tak (nowy temat) | tak (nikt jej nie widział) |
| rolka nie jest mechanicznym powtórzeniem karuzeli | tak | tak | tak |
| treść nie sugeruje człowieka za profilem | tak | tak | tak |
