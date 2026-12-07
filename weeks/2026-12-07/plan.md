# Tydzień 7-13 grudnia 2026

Zrobione automatycznie (zadanie poniedziałkowe, bez nadzoru). Raport tygodnia (`state/raport/2026-12-07.md`) wygenerował się poprawnie.

## Wnioski z raportu
- 15 obserwujących (+1), 0 leadów. Publikacja znów działa: od 3.12 wyszły 2 karuzele i 2 rolki (domena, 4 pytania do wykonawcy). `state/publish_failures.json` pusty.
- Token Meta nadal bez `instagram_manage_insights`, więc brak zasięgu, zapisów i udostępnień (SETUP.md 2.3).
- Z polubień w ostatnich 28 dniach najlepiej wypadły kolory dla branż (karuzela 4, rolka 6). Przy takich liczbach to sygnał, nie wniosek. Dlatego k3 jest o czytelności i ma jeden slajd z paletą, ale nie powtarza tematu palet dla branż.

## Plan

| # | termin | filar | temat i kąt | okładka (hookscore) | cel | CTA |
| --- | --- | --- | --- | --- | --- | --- |
| k1 | wtorek 8.12, 14:00 | Edukacja i problemy klientów | "Połączenie nie jest prywatne": 4 rzeczy, przez które przeglądarka ostrzega przed stroną firmy | Połączenie nie jest prywatne? Tracisz klienta (87) | zapisy | HTTPS w komentarzu albo formularz |
| k2 | czwartek 10.12, 14:00 | Demonstracje i proces | Formularz kontaktowy: 4 rzeczy, przez które klient rezygnuje z wysłania zapytania | Twój formularz odstrasza klientów? Sprawdź 4 rzeczy (84,4) | zapisy | FORMULARZ w komentarzu albo formularz |
| k3 | sobota 12.12, 10:00 | Edukacja i problemy klientów | Czytelność: 4 powody, przez które klient nie przeczyta strony (kontrast, napis na zdjęciu, ściana tekstu, niewidoczny przycisk) | Klient nie przeczyta Twojej strony? 4 powody (84,4) | udostępnienia | KONTRAST w komentarzu albo formularz |

Rolki (dzień później o tej samej godzinie: śr 9.12 14:00, pt 11.12 14:00, nd 13.12 10:00):
- k1: do każdego objawu (brak kłódki, wygasły certyfikat, stary link, zdjęcia) jedno rozwiązanie, bez instrukcji sprawdzania.
- k2: karuzela to lista do sprawdzenia, rolka pokazuje tylko 4 pary problem - rozwiązanie, bez pakietu i ceny.
- k3: karuzela tłumaczy przyczyny i ma przykład palety, rolka daje tylko 4 szybkie poprawki.

## Decyzje
- add_repo nie było dostępne jako narzędzie, ale repo było już sklonowane z originem ku80n/pagehub-ig. Lokalna kopia była w stanie "detached HEAD", przełączyłem na `main`.
- k1 to karuzela o kłódce z tygodnia 30.11, bez zmian w treści (zmienione tylko `when` i `publish_at`). Nie wyszła ani 24.11, ani 1.12 (status `missed`, Netlify 403), więc nikt jej nie widział. Bramki przeszła ponownie.
- Case study Envision Studio odłożone: nie udało się otworzyć envisionstudio.pl (brak zgody na pobranie strony w tym przebiegu), a `facts.md` mówi tylko, że to strona dla trenera z Przemyśla. Za mało, żeby pokazać konkretne funkcje bez zgadywania. Warto dopisać do `facts.md`, co ta strona ma (sekcje, formularz, panel), wtedy case study wejdzie w kolejny tydzień.
- Przez to w tym tygodniu są 2 karuzele z filaru Edukacja. Oferta nie w tym tygodniu, bo wyszła 5.12.
- k2: twierdzenia o formularzu to ogólne zasady użyteczności. O PageHub mówimy tylko to, co jest w `facts.md`: formularz kontaktowy w pakiecie Strona Firmowa od 1500 zł i responsywność.
- k3: slajd z paletą oznaczony jako "przykład" (koncepcja, nie realizacja). Kontrast liczy renderer: tekst 14,8:1, przycisk 5,5:1.
- `ideas.md`: brak nowych pomysłów do oznaczenia.
- "Missed" w dry-run dla wcześniejszych pozycji to efekt symulacji bez zapisu stanu, nie błąd.

## Źródła
- k1: Chrome oznacza strony HTTP jako niezabezpieczone: https://blog.google/products/chrome/milestone-chrome-security-marking-http-not-secure/ oraz https://security.googleblog.com/2018/02/a-secure-web-is-here-to-stay.html
- k1: Netlify, automatyczny certyfikat i https: https://docs.netlify.com/manage/domains/secure-domains-with-https/https-ssl/
- k1: treści mieszane: https://web.dev/articles/what-is-mixed-content
- k3: kontrast co najmniej 4,5 do 1 dla zwykłego tekstu (WCAG 2.1, kryterium 1.4.3): https://www.w3.org/WAI/WCAG21/Understanding/contrast-minimum
- Pozostałe liczby: 1500 zł, 800 zł z `facts.md`. "4 rzeczy", "4 powody", "trzy pola" to liczba elementów w samym poście.

## Bramki jakości
- hookscore okładek: k1 87, k2 84,4, k3 84,4.
- caption.py: podpisy IG i opisy rolek READY (wszystkie 6). Po pierwszej wersji k2 i k3 miały po 2 wezwania do działania, poprawione.
- detect.py (PASS): k1 IG 86,2, rolka 84,9, FB 77,0; k2 IG 91,3, rolka 95,5, FB 75,6; k3 IG 77,1, rolka 95,6, FB 73,1. Opisy rolek k2 i k3 przepisane dwa razy (konkret, głos, rytm zdań).
- humanize.py: podpisy i slajdy bez zmian i bez flag.
- spellcheck: 0 nieznanych słów. pl_check: 0 uwag. Brak długich myślników.
- Grafiki wyrenderowane bez ostrzeżeń. Obejrzane okładki k2 i k3, slajdy k2/05 i k3/07. Klatki rolek (pierwsze pytanie i koniec z przyciskiem, `--still 8.4`) obejrzane: czytelne, w dwóch liniach, przyciski HTTPS, FORMULARZ, KONTRAST.
- Dry-run: karuzele gotowe 8.12 14:00, 10.12 14:00, 12.12 10:00; rolki 9.12 14:05, 11.12 14:05, 13.12 10:05.
- Pytania i odpowiedzi rolek przeczytane na głos, brzmią naturalnie.

## Lista kontrolna z audytu
| punkt | k1 | k2 | k3 |
| --- | --- | --- | --- |
| każde twierdzenie zgodne z `facts.md` | tak (Netlify i https ze źródłem) | tak | tak (WCAG ze źródłem) |
| brak fikcyjnych klientów, opinii i wyników | tak | tak | tak (paleta jako przykład) |
| tekst czytelny na telefonie | tak | tak | tak |
| CTA i link poprawne | tak | tak | tak |
| coś innego niż ostatnie publikacje | tak (nie wyszła 24.11 ani 1.12) | tak | tak |
| rolka nie jest mechanicznym powtórzeniem karuzeli | tak | tak | tak |
| treść nie sugeruje człowieka za profilem | tak | tak | tak |
