# Vitrina

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.3.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná. **Offline:** nie — obsah sa načítava z Meta (facebook.com), keď stlačíte „Display“; rozhranie, generovanie kódu iframe/„dva kliky“ a história fungujú bez internetu.

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Zobrazuje verejné stránky, príspevky a videá z Facebooku v jedinom súbore HTML prostredníctvom oficiálnych modulov spoločnosti Meta (Social Plugins), bez účtu, v 8 jazykoch.

**Živá aplikácia:** https://chiuta.github.io/Vitrina/

![Screenshot](screenshot.en.png)

## Čo to je

Vložíte adresu URL z Facebooku, ktorá je už verejná, a aplikácia zostaví `<iframe>` smerujúci na `plugins/page.php`, `plugins/post.php` alebo `plugins/video.php` na `www.facebook.com`. Rozhranie: rumunčina, angličtina, francúzština, taliančina, španielčina, portugalčina, nemčina, maďarčina. Je to osobný, neoficiálny projekt, bez vzťahu k spoločnosti Meta.

## Funkcie

- Automatické rozpoznanie typu (stránka / príspevok / video vrátane reels) alebo ručný výber.
- Výber šírky (Compact 340, Standard 500, Wide 620) a výšky (500, 700, 900); šírka sa prispôsobí úzkym obrazovkám a Page Plugin je obmedzený na 500.
- Overenie URL: iba `facebook.com`, `fb.watch`, `fb.com` (s predponami `www.`/`m.`/`web.`), `http(s)`, bez používateľského mena/hesla v URL; domény ako `facebook.com.evil.tld` alebo `facebook.com@evil.tld` sa odmietnu (overené automatizovaným testom).
- Výslovná správa pre Skupiny, Udalosti a Marketplace (pre ich časovú os neexistuje oficiálny modul).
- História posledných 8 zobrazení, uchovávaná iba v pamäti karty; štítok s typom, zdrojom a časom, plus odkaz „otvoriť na facebook.com“ (`rel="noopener noreferrer"`).
- Zmena jazyka znova nenačíta vložený obsah.
- **Mená s @:** `@pagename` sa akceptuje ako skratka pre `https://www.facebook.com/pagename`.
- Po neplatnej alebo prázdnej URL sa výklad vyprázdni, takže štítok (typ/zdroj) už nezostane z predchádzajúceho zobrazenia.
- **Kopírovať kód iframe:** po zobrazení tlačidlo vloží do schránky kód `<iframe>`, pripravený na vloženie na vašu vlastnú stránku (funguje aj bez siete).
- **Odkaz Vitrina:** „kopírovať odkaz Vitrina“ vytvorí odkaz s `#u=…` (URL, typ, šírka, výška). Po otvorení odkaz iba **predvyplní** polia; z Meta sa nenačíta nič, kým nestlačíte „Display“. Časť za `#` sa nikdy neposiela na žiadny server.
- **Tolerantné vkladanie:** ak vložíte celý text (napr. správu so zdieľaním), extrahuje sa prvá URL facebook.com / fb.watch / fb.com; sledovacie parametre (`fbclid`, `mibextid`, `utm_*` atď.) sa pred zobrazením z URL odstránia.
- **Vloženie na dva kliky (2.0.0):** „kód na dva kliky“ vygeneruje zástupný prvok (upozornenie na ochranu súkromia + tlačidlo), ktorý nekontaktuje Meta, kým návštevník vašej stránky nesúhlasí; až potom sa vytvorí iframe. „Vyskúšať zástupný prvok“ ho zobrazí vopred pred zverejnením a „kopírovať celú históriu“ skopíruje kódy všetkých položiek histórie.
- **Kliknutím načítať (2.1.0, voliteľné):** zaškrtnite „Opýtať sa pred kontaktovaním Meta (click to load)“. Stlačenie „Display“ potom zobrazí iba zástupný prvok s URL a upozornením, čo by Meta dostala (vašu IP adresu, údaje o prehliadači, URL, ktorú ste otvorili); **na facebook.com nejde žiadna požiadavka**, kým nestlačíte „Load from Meta“. Predvolene je vypnuté (stlačenie „Display“ už bolo výslovným úkonom); od 2.2.0, ak ho zaškrtnete, voľba sa zapamätá v tomto prehliadači (`localStorage`, kľúč `vitrina_c2l`; ak je úložisko zablokované, platí iba pre reláciu). Nie je to to isté ako *kód* na dva kliky pre vašu vlastnú stránku, ktorý robí rovnocennú vec pre vašich návštevníkov.

## Ako používať

1. Skopírujte URL verejnej stránky, príspevku alebo videa z Facebooku.
2. Vložte ju do poľa „Facebook URL“ a stlačte „Display“.
3. Voliteľne pred zobrazením vyberte typ, šírku a výšku.
4. Ak chcete URL zobraziť znova, kliknite naň v časti „Viewed in this session“.
5. „empty the display case“ vyprázdni výklad.
6. Ak výklad zostane prázdny, bloker reklám alebo Meta môžu zobrazenie odmietnuť (napríklad požadovaním overenia); použite odkaz „otvoriť na facebook.com“.

## Súkromie a sieť

**Žiadny účet ≠ žiadne sledovanie.**

- Úložisko: cookies, `sessionStorage` a IndexedDB sa nepoužívajú; história žije iba v pamäti karty. Jediné, čo sa zapisuje do `localStorage`, a to iba ak to zaškrtnete, je voľba „click to load“ (kľúč `vitrina_c2l`).
- Kontaktovaný hostiteľ, iba keď stlačíte „Display“: `www.facebook.com` (iframe modulu). Meta dostane vašu IP adresu, údaje o vašom prehliadači a zobrazovanú URL a môže v iframe nastaviť cookies podľa svojich zásad. Odosielaný Referrer je obmedzený na pôvod (`strict-origin-when-cross-origin`).
- Stránka má politiku CSP (`meta http-equiv`), ktorá povoľuje rámce iba z `facebook.com`; jej vlastný skript je autorizovaný hašom SHA-256 (bez `'unsafe-inline'` v `script-src`); nemá externé skripty ani zdroje. Skutočné načítanie modulov Meta sa nepodarilo otestovať z vývojového prostredia (bez prístupu k sieti).
- Žiadna analytika; aplikácia nikam inam neposiela údaje. Nežiada o žiadne povolenia prehliadača.

## Obmedzenia a upozornenia

- Moduly iframe od vás nikdy nevyžadovali token; samostatne, Meta 15. júna 2026 oznámila prístup k API oEmbed bez tokenu (Vitrina ich nepoužíva) — podľa vývojárskeho blogu Meta v čase písania; skontrolujte oficiálnu dokumentáciu.
- Platia Podmienky platformy Meta (Meta Platform Terms); moduly používajte iba na zobrazenie.
- Facebook môže vyžadovať overenie alebo odmietnuť zobrazenie niektorého obsahu; to, čo vidíte, závisí od Meta, nie od aplikácie.
- Príspevky z verejných Skupín/Udalostí sú označené „oficiálne nepotvrdené spoločnosťou Meta“.
- Vloženia nie sú izolované pomocou `sandbox` (nebolo možné otestovať, ako moduly Meta fungujú v izolovanom prostredí).

## Spustenie lokálne / offline

Stiahnite si `index.html` a otvorte ho v prehliadači. Bez internetu sa rozhranie načíta, ale vloženia sa nezobrazia.

## Licencia

MIT — pozrite súbor LICENSE (README predtým uvádzalo, že licencia nie je deklarovaná, hoci súbor v repozitári existuje).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Zhrnutie

Vitrina („Výklad“) je stránka v jedinom súbore, ktorá zobrazuje verejné stránky, príspevky a videá z Facebooku prostredníctvom oficiálnych iframe Social Plugins od Meta, bez účtu, v 8 jazykoch. URL sa overuje (iba facebook.com / fb.watch / fb.com, bez prihlasovacích údajov). Nič sa neukladá, žiadna analytika, ale Meta načítava obsah priamo, takže vidí vašu IP adresu a URL, ktorú si pozeráte: žiadny účet nie je to isté ako žiadne sledovanie. Licencia: MIT, pozrite LICENSE.

## Zdroje overené 11.10.2026

- Oznámenie Meta z 15. júna 2026 o prístupe k API oEmbed bez tokenu: https://developers.facebook.com/blog/post/2026/06/15/tokenless-access-to-meta-oembed-apis/ (existencia oznámenia potvrdená; Vitrina oEmbed nepoužíva).

## História / zoznam zmien

### 2.1.0 — 2026-10-27
- Voliteľný režim „click to load“, riadky stavu/offline, `CHANGELOG.md`. Predtým: v2.0.0.

### 1.2.5 — 2026-10-23
- Vložený text obsahujúci napríklad `https://evilfacebook.com/foo` už nenačíta `facebook.com/foo` (URL sa berie iba vtedy, keď je `facebook.com`/`fb.watch`/`fb.com` celým názvom hostiteľa).
- Na dotykových obrazovkách (`pointer: coarse`) majú výber jazyka, tlačidlá a štítky histórie dotykový cieľ 44 px.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: dotykové ciele a minimálna veľkosť textu

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu.

### 1.2.1 — 2026-10-22
- Zistenie zlyhania vloženia: ak rámec Meta do 12 sekúnd nenahlási načítanie, zobrazí sa správa (bloker, neverejná stránka alebo žiadna odpoveď) s priamym odkazom na facebook.com.
- Mobil: žiadny text pod 12 px a dotykové ciele aspoň 24 px (WCAG 2.5.8).

- 1.1.0 — 2026-10-14: záloha a označovanie údajov (fff-kit).

- 1.0.0 — 2026-10-12: verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii
- **11. októbra 2026** (7. kolo) — `script-src` na hašu namiesto `'unsafe-inline'`; akceptuje sa `@pagename`; po neplatnej/prázdnej URL sa výklad vyprázdni (žiadny zastaraný štítok); zástupný text aktualizovaný v 7 jazykoch; otestované (0 chýb, axe 0 porušení pri 1280×800 a 360×740).
- **11. októbra 2026** — tlačidlá „kopírovať kód iframe“ a „kopírovať odkaz Vitrina“ (predvyplnenie cez `#u=`, bez automatického načítania), extrakcia URL z vloženého textu a odstránenie sledovacích parametrov; texty v 7 jazykoch; otestované (0 chýb JS, axe-core 0 porušení pri 1280×800 a 360×740).
- **11. októbra 2026** — obsah stránky je teraz zabalený do orientačného bodu `<main>` (header / main / footer), takže axe-core dáva 0 porušení pri 1280×800 a 360×740; README zosúladené s existujúcim súborom LICENSE; overené, že zobrazenie vloženia zostaví iframe a že sa neobjavujú chyby JS. Aplikácia nemala číslo verzie.
