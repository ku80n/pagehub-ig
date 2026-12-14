# Tydzień 14-20 grudnia 2026

Zrobione automatycznie (zadanie poniedziałkowe, bez nadzoru). Raport tygodnia (`state/raport/2026-12-14.md`) wygenerował się poprawnie.

## Wnioski z raportu
- 15 obserwujących (+0), 0 leadów. Zeszły tydzień wyszedł w całości: 3 karuzele i 3 rolki (kłódka, formularz, czytelność). `state/publish_failures.json` pusty.
- Token Meta nadal bez `instagram_manage_insights`: brak zasięgu, zapisów i udostępnień (SETUP.md 2.3). Polubienia 0-1 na post, więc nie ma podstaw do zmiany proporcji filarów.
- Jedyna zmiana z obserwacji: ostatnie 6 karuzel miało schemat "4 rzeczy / 4 powody". W tym tygodniu k2 to test w 2 krokach, a k1 ma kontekst sezonowy (święta), żeby nie było powtórki tej samej formy.

## Plan

| # | termin | filar | temat i kąt | okładka (hookscore) | cel | CTA |
| --- | --- | --- | --- | --- | --- | --- |
| k1 | wtorek 15.12, 14:00 | Edukacja i problemy klientów | Nieaktualna strona przed świętami: godziny z datami, cennik sprzed podwyżki, stara promocja, rok w stopce | Nieaktualna strona? Tracisz klienta w święta (81,4) | zapisy | PANEL w komentarzu albo formularz |
| k2 | czwartek 17.12, 14:00 | Demonstracje i proces | Co robot Google dostaje ze strony: test Ctrl+U i Ctrl+F, kolejka do przetworzenia, Angular SSR | Google nie widzi Twojej oferty? Sprawdź to (84,4) | zapisy | ROBOT w komentarzu albo formularz |
| k3 | sobota 19.12, 10:00 | Oferta i sprzedaż | Firma tylko na Facebooku: 4 rzeczy, których nie da sam profil, i od czego zacząć (Landing Page od 800 zł, Strona Firmowa od 1500 zł) | Firma tylko na Facebooku? Tracisz 4 rzeczy (100) | zapytania | WYCENA w komentarzu albo formularz |

Rolki (dzień później o tej samej godzinie: śr 16.12 14:00, pt 18.12 14:00, nd 20.12 10:00):
- k1: karuzela tłumaczy skutki starych informacji, rolka daje tylko cztery poprawki (godziny z datami, ceny w panelu, usunięta promocja, bieżący rok).
- k2: karuzela prowadzi przez test krok po kroku, rolka pokazuje tylko pary problem - rozwiązanie po stronie PageHub (SSR, zgłoszenie do Google Search Console).
- k3: karuzela ma ceny i porównanie, rolka jest bez cen, tylko cztery braki profilu i ich rozwiązanie na stronie.

## Decyzje
- `add_repo` nie było dostępne jako narzędzie, ale repo było już sklonowane z originem ku80n/pagehub-ig. Praca na `main`.
- `ideas.md`: brak nowych pomysłów (jedyny był już użyty), tematy własne.
- Oferta w tym tygodniu, bo poprzednia wyszła 5.12 (co drugi tydzień). Kąt "Facebook czy strona" jest nowy: 14.11 było porównanie pakietów, 5.12 pytania do wykonawcy. Facebook to platforma, nie konkurent, nic o nim nie oceniamy poza tym, że o zasięgu i wyglądzie profilu decyduje serwis.
- Case study Envision Studio znów odłożone: `facts.md` ma o tej stronie jedno zdanie. Warto dopisać tam, co ta strona ma (sekcje, formularz, panel), wtedy wejdzie w kolejny tydzień.
- k1: daty 24 i 31 grudnia oraz 6 stycznia w podpisach to przykłady dni świątecznych z kalendarza, nie dane o firmach.
- k1: "panel Decap CMS" i "zmieniasz w nim teksty i zdjęcia" z `facts.md`. Nie piszemy, że panel aktualizuje rok w stopce.
- k2: o PageHub tylko `facts.md`: Angular SSR (strona widoczna dla Google od razu) i Google Search Console. O kolejce mówimy "według Google" ze źródłem. Nie piszemy nic o kreatorach z nazwy.
- k3: słowo "fanpage" zamienione na "profil na Facebooku" (nie ma go w słowniku i nie jest nazwą własną). Odpowiedź rolki "PODSTAWOWE SEO W PAKIECIE" zamieniona na "OFERTA OPISANA DLA GOOGLE" (skrót SEO nie przechodzi pisowni w rolce, a rolka ma być bez skrótów).
- `config/words.txt`: dopisane "Cmd" i "Option" (nazwy klawiszy Maca w instrukcji testu w k2).
- W podpisie FB k1 przez chwilę był dopisek z nazwą kreatora stron, usunięty przed bramkami (konkurencja z nazwy).
- "Missed" w dry-run dla wcześniejszych pozycji tygodnia to efekt symulacji bez zapisu stanu, nie błąd.

## Źródła
- k2: Google, JavaScript SEO basics (trzy fazy: pobranie, renderowanie, indeksowanie; strona "może czekać w kolejce kilka sekund, ale może to trwać dłużej"; "nie wszystkie roboty uruchamiają JavaScript"; renderowanie po stronie serwera "to nadal świetny pomysł"): https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics
- Ceny 800 zł i 1500 zł, domena na rok i na 2 lata, do 5 podstron, podstawowe SEO, projekt od zera, Decap CMS, Angular SSR, Google Search Console: `facts.md`.
- "4 miejsca", "4 rzeczy", "2 kroki" to liczba elementów w samym poście.

## Bramki jakości
- hookscore okładek: k1 81,4, k2 84,4, k3 100.
- caption.py: podpisy IG i opisy rolek READY (wszystkie 6). k2 IG miał 2 wezwania (zapisz + komentarz), usunięte "zapisz" z podpisu.
- detect.py (PASS): k1 IG 80,7, rolka 100, FB 86,3; k2 IG 78,0, rolka 87,0, FB 86,6; k3 IG 95,8, rolka 100, FB 83,9. Poprawiane: k1 (konkret, rytm zdań), k2 rolka i FB (rytm), k3 rolka i FB (rytm).
- humanize.py: podpisy i slajdy bez zmian i bez flag.
- spellcheck: 0 nieznanych słów. pl_check: 0 uwag. Brak długich myślników (sprawdzone też w Pythonie po znakach U+2014 i U+2013).
- Grafiki wyrenderowane bez ostrzeżeń. Obejrzane okładki k1, k2, k3 i slajdy k1/04, k2/03, k2/08, k3/05, k3/08: czytelne, bez ucięć i zlepionych słów.
- Rolki: obejrzane klatki z każdym pytaniem, każdą odpowiedzią i końcem z przyciskiem (`--still 8.4`, bo `--still 99` zawija się w pętli i trafia w środek zmiany tekstu). Wszystko w dwóch liniach, przyciski PANEL, ROBOT, WYCENA.
- Dry-run: karuzele gotowe 15.12 14:00, 17.12 14:00, 19.12 10:00; rolki 16.12 14:05, 18.12 14:05, 20.12 10:05.
- Pytania i odpowiedzi rolek przeczytane na głos, brzmią naturalnie i są jasne bez karuzeli.

## Lista kontrolna z audytu
| punkt | k1 | k2 | k3 |
| --- | --- | --- | --- |
| każde twierdzenie zgodne z `facts.md` | tak | tak (kolejka Google ze źródłem) | tak |
| brak fikcyjnych klientów, opinii i wyników | tak | tak | tak |
| tekst czytelny na telefonie | tak | tak | tak |
| CTA i link poprawne | tak | tak | tak |
| coś innego niż ostatnie publikacje | tak | tak (nowa forma: test) | tak |
| rolka nie jest mechanicznym powtórzeniem karuzeli | tak | tak | tak |
| treść nie sugeruje człowieka za profilem | tak | tak | tak |
