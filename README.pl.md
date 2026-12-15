# Vitrina

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.3.3 · **Ostatnia aktualizacja:** 22 listopada 2026

**Status:** stabilna. **Offline:** nie — treść jest ładowana z Mety (facebook.com) po naciśnięciu „Display”; interfejs, generowanie kodu iframe/dwóch kliknięć i historia działają bez internetu.

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Wyświetla publiczne strony, posty i filmy z Facebooka w jednym pliku HTML, za pośrednictwem oficjalnych modułów Mety (Social Plugins), bez konta, w 8 językach.

**Aplikacja online:** https://chiuta.github.io/Vitrina/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

Wklejasz adres URL Facebooka, który jest już publiczny, a aplikacja buduje `<iframe>` wskazujący na `plugins/page.php`, `plugins/post.php` lub `plugins/video.php` w `www.facebook.com`. Interfejs: rumuński, angielski, francuski, włoski, hiszpański, portugalski, niemiecki, węgierski. Jest to osobisty, nieoficjalny projekt, niezwiązany z Metą.

## Funkcje

- Automatyczne wykrywanie typu (strona / post / film, w tym rolki) lub wybór ręczny.
- Wybór szerokości (Compact 340, Standard 500, Wide 620) i wysokości (500, 700, 900); szerokość dostosowuje się do wąskich ekranów, a Page Plugin jest ograniczony do 500.
- Walidacja URL: tylko `facebook.com`, `fb.watch`, `fb.com` (z prefiksami `www.`/`m.`/`web.`), `http(s)`, bez nazwy użytkownika/hasła w URL; domeny takie jak `facebook.com.evil.tld` lub `facebook.com@evil.tld` są odrzucane (zweryfikowano automatycznym testem).
- Wyraźny komunikat dla Grup, Wydarzeń i Marketplace (nie ma oficjalnego modułu dla ich osi czasu).
- Historia ostatnich 8 wyświetleń, przechowywana tylko w pamięci karty; etykieta z typem, źródłem i czasem oraz link „open on facebook.com” (`rel="noopener noreferrer"`).
- Zmiana języka nie przeładowuje osadzonej treści.
- **Nazwy z @:** `@pagename` jest akceptowane jako skrót dla `https://www.facebook.com/pagename`.
- Po nieprawidłowym lub pustym URL witryna jest czyszczona, więc etykieta (typ/źródło) nie pozostaje z poprzedniego wyświetlenia.
- **Kopiowanie kodu iframe:** po wyświetleniu przycisk umieszcza w schowku kod `<iframe>`, gotowy do wklejenia na własną stronę (działa też bez sieci).
- **Link Vitrina:** „copy the Vitrina link” tworzy link z `#u=…` (URL, typ, szerokość, wysokość). Po otwarciu link tylko **wstępnie wypełnia** pola; nic nie jest ładowane z Mety, dopóki nie naciśniesz „Display”. Część po `#` nie jest wysyłana do żadnego serwera.
- **Tolerancyjne wklejanie:** jeśli wkleisz cały tekst (np. wiadomość z udostępnienia), wyodrębniany jest pierwszy URL z facebook.com / fb.watch / fb.com; parametry śledzące (`fbclid`, `mibextid`, `utm_*` itd.) są usuwane z URL przed wyświetleniem.
- **Osadzanie na dwa kliknięcia (2.0.0):** „two-click code” generuje zastępnik (informacja o prywatności + przycisk), który nie łączy się z Metą, dopóki odwiedzający Twoją stronę nie wyrazi zgody; dopiero wtedy tworzony jest iframe. „Test the placeholder” pokazuje go przed publikacją, a „copy the whole history” kopiuje kody wszystkich pozycji historii.
- **Kliknij, aby załadować (2.1.0, opcjonalnie):** zaznacz „Ask before contacting Meta (click to load)”. Naciśnięcie „Display” pokazuje wtedy tylko zastępnik z adresem URL i informacją, co otrzymałaby Meta (Twój adres IP, dane przeglądarki, otwarty URL); **żadne żądanie nie trafia do facebook.com**, dopóki nie naciśniesz „Load from Meta”. Domyślnie jest wyłączone (naciśnięcie „Display” było już wyraźnym działaniem); od 2.2.0, jeśli to zaznaczysz, wybór jest zapamiętywany w tej przeglądarce (`localStorage`, klucz `vitrina_c2l`; jeśli pamięć jest zablokowana, działa tylko w sesji). To nie to samo co *kod* na dwa kliknięcia dla Twojej strony, który robi odpowiednik dla Twoich odwiedzających.

## Jak używać

1. Skopiuj URL publicznej strony, posta lub filmu na Facebooku.
2. Wklej go w pole „Facebook URL” i naciśnij „Display”.
3. Opcjonalnie wybierz typ, szerokość i wysokość przed wyświetleniem.
4. Aby ponownie wyświetlić URL, kliknij go w sekcji „Viewed in this session”.
5. „empty the display case” czyści wyświetlanie.
6. Jeśli witryna pozostaje pusta, bloker reklam lub Meta mogą odmówić wyświetlenia (na przykład wymagając uwierzytelnienia); użyj linku „open on facebook.com”.

## Prywatność i sieć

**Brak konta ≠ brak śledzenia.**

- Przechowywanie: pliki cookie, `sessionStorage` i IndexedDB nie są używane; historia żyje tylko w pamięci karty. Jedyne, co jest zapisywane w `localStorage`, i to tylko jeśli to zaznaczysz, to wybór „click to load” (klucz `vitrina_c2l`).
- Serwer, z którym następuje połączenie, tylko po naciśnięciu „Display”: `www.facebook.com` (iframe modułu). Meta otrzymuje Twój adres IP, dane przeglądarki i oglądany URL oraz zgodnie ze swoimi zasadami może ustawiać pliki cookie w iframe. Wysyłany Referrer jest ograniczony do źródła (`strict-origin-when-cross-origin`).
- Strona ma politykę CSP (`meta http-equiv`), która zezwala na ramki tylko do `facebook.com`; jej własny skrypt jest autoryzowany skrótem SHA-256 (bez `'unsafe-inline'` w `script-src`); nie ma zewnętrznych skryptów ani zasobów. Rzeczywistego ładowania modułów Mety nie dało się przetestować ze środowiska deweloperskiego (brak dostępu do sieci).
- Brak analityki; aplikacja nigdzie indziej nie wysyła danych. Nie prosi o uprawnienia przeglądarki.

## Ograniczenia i ostrzeżenia

- Moduły iframe nigdy nie wymagały od Ciebie tokenu; osobno, Meta ogłosiła 15 czerwca 2026 r. dostęp do API oEmbed bez tokenu (Vitrina ich nie używa) — według bloga deweloperskiego Mety w chwili pisania; sprawdź oficjalną dokumentację.
- Obowiązują Meta Platform Terms; używaj modułów wyłącznie do wyświetlania.
- Facebook może wymagać uwierzytelnienia lub odmówić wyświetlenia niektórych treści; to, co widzisz, zależy od Mety, a nie od aplikacji.
- Posty z publicznych Grup/Wydarzeń są oznaczone „not officially confirmed by Meta”.
- Osadzenia nie są izolowane przy użyciu `sandbox` (nie było możliwe przetestowanie, jak moduły Mety działają w sandboksie).

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce. Bez internetu interfejs się ładuje, ale osadzenia nie są wyświetlane.

## Licencja

MIT — zobacz plik LICENSE (README wcześniej podawało, że licencja nie jest zadeklarowana, chociaż plik istnieje w repozytorium).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Podsumowanie

Vitrina („Witryna”) to strona w jednym pliku, która wyświetla publiczne strony, posty i filmy z Facebooka za pośrednictwem oficjalnych iframe Social Plugins od Mety, bez potrzeby konta, w 8 językach. URL jest walidowany (tylko facebook.com / fb.watch / fb.com, bez poświadczeń). Nic nie jest przechowywane, brak analityki, ale Meta ładuje treść bezpośrednio, więc widzi Twój adres IP i oglądany URL: brak konta to nie to samo co brak śledzenia. Licencja: MIT, zobacz LICENSE.

## Źródła zweryfikowane 11.10.2026

- Ogłoszenie Mety z 15 czerwca 2026 r. o dostępie do API oEmbed bez tokenu: https://developers.facebook.com/blog/post/2026/06/15/tokenless-access-to-meta-oembed-apis/ (istnienie ogłoszenia potwierdzone; Vitrina nie używa oEmbed).

## Historia / Dziennik zmian

### 2.1.0 — 2026-10-27
- Opcjonalny tryb „click to load”, wiersze stanu/offline, `CHANGELOG.md`. Wcześniej: v2.0.0.

### 1.2.5 — 2026-10-23
- Wklejony tekst zawierający np. `https://evilfacebook.com/foo` nie ładuje już `facebook.com/foo` (URL jest teraz brany tylko wtedy, gdy `facebook.com`/`fb.watch`/`fb.com` jest całą nazwą hosta).
- Na ekranach dotykowych (`pointer: coarse`) wybór języka, przyciski i etykiety historii mają obszar dotyku 44 px.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: obszary dotyku i minimalny rozmiar tekstu

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 z 600 000 iteracji, ochrona przed clickjackingiem.

### 1.2.1 — 2026-10-22
- Wykrywanie niepowodzenia osadzenia: jeśli ramka Mety nie zgłosi załadowania w ciągu 12 sekund, pojawia się komunikat (bloker, strona niepubliczna lub brak odpowiedzi) z bezpośrednim linkiem do facebook.com.
- Mobilnie: brak tekstu poniżej 12 px i obszary dotyku co najmniej 24 px (WCAG 2.5.8).

- 1.1.0 — 2026-10-14: Kopia zapasowa i etykietowanie danych (fff-kit).

- 1.0.0 — 2026-10-12: wersja i data ostatniej aktualizacji są wyświetlane w aplikacji
- **11 października 2026** (runda 7) — `script-src` na skrócie zamiast `'unsafe-inline'`; akceptowane `@pagename`; po nieprawidłowym/pustym URL witryna jest czyszczona (brak nieaktualnej etykiety); zastępnik zaktualizowany w 7 językach; przetestowano (0 błędów, axe 0 naruszeń przy 1280×800 i 360×740).
- **11 października 2026** — przyciski „copy iframe code” i „copy the Vitrina link” (wstępne wypełnianie przez `#u=`, bez automatycznego ładowania), wyodrębnianie URL z wklejonego tekstu i usuwanie parametrów śledzących; teksty w 7 językach; przetestowano (0 błędów JS, axe-core 0 naruszeń przy 1280×800 i 360×740).
- **11 października 2026** — zawartość strony jest teraz opakowana w landmark `<main>` (header / main / footer), dzięki czemu axe-core daje 0 naruszeń przy 1280×800 i 360×740; README dostosowano do istniejącego pliku LICENSE; sprawdzono, że wyświetlenie osadzenia buduje iframe i że nie pojawiają się błędy JS. Aplikacja nie miała numeru wersji.
