# Tydzień 30 listopada - 6 grudnia 2026

Zrobione automatycznie (zadanie poniedziałkowe, bez nadzoru). Raport tygodnia (`state/raport/2026-11-30.md`) wygenerował się poprawnie.

## UWAGA: publikacja nadal nie działa
- Od 21.11 każdy przebieg publikacji kończy się błędem HTTP 403 przy wgrywaniu plików na Netlify (`netlify_deploy`). Ostatni nieudany przebieg: 29.11, 14:09 UTC.
- Skutek: cały tydzień 23.11 (3 karuzele i 3 rolki) ma w `state/published.json` status `missed`, a raport pokazuje 0 publikacji.
- Najpewniej trzeba odnowić sekret `NETLIFY_AUTH_TOKEN` albo sprawdzić `NETLIFY_SITE_ID`. Jakub dostał dziś powiadomienie. Bez poprawki przed wtorkiem 1.12, 14:00 ten tydzień też przepadnie.
- Token Meta nadal bez `instagram_manage_insights` (zasięg, zapisy i udostępnienia niedostępne, SETUP.md 2.3).

## Wnioski z raportu
- 14 obserwujących (+0), 0 leadów, w tym tygodniu 0 publikacji. Nie ma nowych danych, więc bez zmian w strategii.

## Plan

| # | termin | filar | temat i kąt | okładka (hookscore) | cel | CTA |
| --- | --- | --- | --- | --- | --- | --- |
| k1 | wtorek 1.12, 14:00 | Edukacja i problemy klientów | "Połączenie nie jest prywatne": 4 rzeczy, przez które przeglądarka ostrzega przed stroną firmy | Połączenie nie jest prywatne? Tracisz klienta (87) | zapisy | HTTPS w komentarzu albo formularz |
| k2 | czwartek 3.12, 14:00 | Demonstracje i proces | Czyja jest Twoja domena: 4 rzeczy, zanim strona przestanie działać | Domena nie na Ciebie? Możesz stracić adres (100) | zapisy | DOMENA w komentarzu albo formularz |
| k3 | sobota 5.12, 10:00 | Oferta i sprzedaż | Zanim zamówisz stronę: 4 pytania do wykonawcy i nasze odpowiedzi + ceny "od" | Zanim zapłacisz za stronę, zadaj 4 pytania (81,4) | zapytania | OFERTA w komentarzu albo formularz |

Rolki (dzień później o tej samej godzinie: śr 2.12 14:00, pt 4.12 14:00, nd 6.12 10:00):
- k1: do każdego objawu (brak kłódki, wygasły certyfikat, stary link, zdjęcia) jedno rozwiązanie, bez instrukcji sprawdzania.
- k2: każda nerwowa sytuacja z domeną dostaje jedną odpowiedź, bez OVH, Netlify i pakietów.
- k3: karuzela to pytania do dowolnego wykonawcy; rolka pokazuje tylko nasze odpowiedzi.

## Decyzje
- add_repo nie było dostępne jako narzędzie, ale repo było już sklonowane z originem ku80n/pagehub-ig, więc pracowałem na nim.
- Paczka z 23.11 przeniesiona bez zmian w treści, bo żadna z jej publikacji nie wyszła (status `missed`) i nikt jej nie widział. Zmienione tylko `when` i `publish_at`. Klucze w stanie są nowe (`2026-11-30/kN`), stare wpisy zostają jako `missed`, więc nie ma ryzyka podwójnej publikacji.
- Dlaczego nie nowe tematy: gotowy, sprawdzony materiał jeszcze nie miał szansy na odbiór, a nowe tematy przy niedziałającej publikacji tylko powiększałyby zaległość. `facts.md`, `ideas.md` i skrypty bramek nie zmieniły się od 23.11.
- Karuzela o domenie (k2) jest planowana trzeci raz (21.11, 26.11, 3.12), za każdym razem przez błąd Netlify.
- Uwaga z 23.11 nadal aktualna: k3 mówi "Do naszych stron podpinamy prosty panel" na podstawie `facts.md` (Decap CMS). Jeśli panel nie jest w każdym pakiecie, warto to poprawić przed sobotą.
- Dry-run publish.py nie sprawdza Netlify, więc nie wykrywa błędu 403.

## Źródła (brak liczb spoza facts.md)
- Chrome oznacza strony HTTP jako niezabezpieczone: https://blog.google/products/chrome/milestone-chrome-security-marking-http-not-secure/ oraz https://security.googleblog.com/2018/02/a-secure-web-is-here-to-stay.html
- Netlify: automatyczny certyfikat Let's Encrypt, odnawianie, przekierowanie na https: https://docs.netlify.com/manage/domains/secure-domains-with-https/https-ssl/ oraz https://www.netlify.com/blog/2018/07/02/all-new-sites-on-netlify-are-https-by-default/
- Treści mieszane: https://web.dev/articles/what-is-mixed-content
- Ostrzeżenie przy wygasłym certyfikacie: https://www.ssl.com/guide/troubleshooting-ssl-tls-browser-errors-and-warnings/
- Liczby w postach: 800 zł, 1500 zł, domena na rok i na 2 lata z `facts.md`. "4 rzeczy", "4 pytania" to liczba elementów w samym poście.

## Bramki jakości (uruchomione ponownie 30.11)
- hookscore okładek: k1 87, k2 100, k3 81,4.
- caption.py: podpisy IG i opisy rolek READY (wszystkie 6).
- detect.py (PASS): k1 IG 86,2, rolka 84,9, FB 77,0; k2 IG 88,9, rolka 92,3, FB 77,1; k3 IG 86,9, rolka 93,3, FB 72,6.
- humanize.py: podpisy i slajdy bez zmian i bez flag.
- spellcheck: 0 nieznanych słów. pl_check: 0 uwag. Brak długich myślników.
- Grafiki wyrenderowane od nowa, okładki i slajd k3/05 obejrzane. Klatki rolek (pierwsze pytanie i koniec z przyciskiem `--still 8.4`) obejrzane: czytelne, w dwóch liniach, przyciski HTTPS, DOMENA, OFERTA.
- Dry-run: karuzele gotowe 1.12 14:00, 3.12 14:00, 5.12 10:00; rolki 2.12 14:05, 4.12 14:05, 6.12 10:05.

## Lista kontrolna z audytu
| punkt | k1 | k2 | k3 |
| --- | --- | --- | --- |
| każde twierdzenie zgodne z `facts.md` | tak (Netlify i https ze źródłem) | tak | tak (uwaga o panelu) |
| brak fikcyjnych klientów, opinii i wyników | tak | tak | tak |
| tekst czytelny na telefonie | tak | tak | tak |
| CTA i link poprawne | tak | tak | tak |
| coś innego niż ostatnie publikacje | tak (nie wyszła 24.11) | tak (nie wyszła 21.11 ani 26.11) | tak (nie wyszła 28.11) |
| rolka nie jest mechanicznym powtórzeniem karuzeli | tak | tak | tak |
| treść nie sugeruje człowieka za profilem | tak | tak | tak |
