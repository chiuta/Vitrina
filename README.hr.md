# Vitrina

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.3.3 · **Posljednje ažuriranje:** 22. studenoga 2026.

**Status:** stabilna. **Izvan mreže:** ne — sadržaj se učitava s Mete (facebook.com) kada pritisnete „Display“; sučelje, generiranje koda s iframeom/dva klika i povijest rade bez interneta.

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Prikazuje javne Facebook stranice, objave i videozapise u jednoj HTML datoteci, putem Metinih službenih modula (Social Plugins), bez računa, na 8 jezika.

**Aplikacija uživo:** https://chiuta.github.io/Vitrina/

![Snimka zaslona](screenshot.en.png)

## Što je to

Zalijepite već javan Facebook URL, a aplikacija izgradi `<iframe>` koji pokazuje na `plugins/page.php`, `plugins/post.php` ili `plugins/video.php` na `www.facebook.com`. Sučelje: rumunjski, engleski, francuski, talijanski, španjolski, portugalski, njemački, mađarski. To je osobni, neslužbeni projekt, nepovezan s Metom.

## Značajke

- Automatsko prepoznavanje vrste (stranica / objava / videozapis, uključujući reelove) ili ručni odabir.
- Odabir širine (Compact 340, Standard 500, Wide 620) i visine (500, 700, 900); širina se prilagođava uskim zaslonima, a Page Plugin je ograničen na 500.
- Provjera URL-a: samo `facebook.com`, `fb.watch`, `fb.com` (s prefiksima `www.`/`m.`/`web.`), `http(s)`, bez korisničkog imena/lozinke u URL-u; domene kao `facebook.com.evil.tld` ili `facebook.com@evil.tld` odbijaju se (provjereno automatiziranim testom).
- Izričita poruka za Grupe, Događaje i Marketplace (za njihovu vremensku crtu ne postoji službeni modul).
- Povijest posljednjih 8 prikaza, čuva se samo u memoriji kartice; oznaka s vrstom, izvorom i vremenom, plus poveznica „open on facebook.com“ (`rel="noopener noreferrer"`).
- Promjena jezika ne ponovno učitava ugrađeni sadržaj.
- **@ imena:** `@pagename` prihvaća se kao kratica za `https://www.facebook.com/pagename`.
- Nakon neispravnog ili praznog URL-a vitrina se prazni, pa oznaka (vrsta/izvor) više ne ostaje od prethodnog prikaza.
- **Kopiranje iframe koda:** nakon prikaza gumb stavlja u međuspremnik kod `<iframe>`, spreman za lijepljenje na vašu stranicu (radi i bez mreže).
- **Vitrina poveznica:** „copy the Vitrina link“ stvara poveznicu s `#u=…` (URL, vrsta, širina, visina). Pri otvaranju poveznica samo **unaprijed popunjava** polja; ništa se ne učitava s Mete dok ne pritisnete „Display“. Dio nakon `#` ne šalje se nijednom poslužitelju.
- **Tolerantno lijepljenje:** ako zalijepite cijeli tekst (npr. poruku o dijeljenju), izdvaja se prvi URL s facebook.com / fb.watch / fb.com; parametri praćenja (`fbclid`, `mibextid`, `utm_*` itd.) uklanjaju se iz URL-a prije prikaza.
- **Ugradnja s dva klika (2.0.0):** „two-click code“ generira rezervirano mjesto (obavijest o privatnosti + gumb) koje ne kontaktira Metu dok posjetitelj vaše stranice ne prihvati; tek tada se stvara iframe. „Test the placeholder“ prikazuje ga prije objave, a „copy the whole history“ kopira kodove svake stavke povijesti.
- **Klik za učitavanje (2.1.0, neobavezno):** označite „Ask before contacting Meta (click to load)“. Pritisak na „Display“ tada prikazuje samo rezervirano mjesto s URL-om i obavijest o tome što bi Meta primila (vašu IP adresu, podatke o pregledniku, otvoreni URL); **nijedan zahtjev ne ide na facebook.com** dok ne pritisnete „Load from Meta“. Isključeno je prema zadanim postavkama (pritisak na „Display“ već je bio izričita radnja); od 2.2.0, ako ga označite, izbor se pamti u ovom pregledniku (`localStorage`, ključ `vitrina_c2l`; ako je pohrana blokirana, vrijedi samo za sesiju). Nije isto što i *kod* s dva klika za vašu stranicu, koji isto radi za vaše posjetitelje.

## Kako se koristi

1. Kopirajte URL javne Facebook stranice, objave ili videozapisa.
2. Zalijepite ga u polje „Facebook URL“ i pritisnite „Display“.
3. Po želji prije prikaza odaberite vrstu, širinu i visinu.
4. Za ponovni prikaz URL-a kliknite ga pod „Viewed in this session“.
5. „empty the display case“ briše prikaz.
6. Ako vitrina ostane prazna, blokator oglasa ili Meta mogu odbiti prikaz (na primjer zahtijevanjem prijave); upotrijebite poveznicu „open on facebook.com“.

## Privatnost i mreža

**Bez računa ≠ bez praćenja.**

- Pohrana: kolačići, `sessionStorage` i IndexedDB ne koriste se; povijest živi samo u memoriji kartice. Jedino što se zapisuje u `localStorage`, i to samo ako to označite, jest izbor „click to load“ (ključ `vitrina_c2l`).
- Kontaktirani poslužitelj, samo kada pritisnete „Display“: `www.facebook.com` (iframe modula). Meta prima vašu IP adresu, podatke o pregledniku i URL koji pregledavate te prema svojim pravilima može postaviti kolačiće u iframeu. Poslani Referrer ograničen je na podrijetlo (`strict-origin-when-cross-origin`).
- Stranica ima CSP politiku (`meta http-equiv`) koja dopušta okvire samo prema `facebook.com`; vlastita skripta odobrena je SHA-256 sažetkom (bez `'unsafe-inline'` u `script-src`); nema vanjskih skripti ni resursa. Stvarno učitavanje Metinih modula nije se moglo testirati iz razvojnog okruženja (bez pristupa mreži).
- Bez analitike; aplikacija ne šalje podatke nigdje drugdje. Ne traži dopuštenja preglednika.

## Ograničenja i upozorenja

- Moduli s iframeom nikada od vas nisu tražili token; zasebno, Meta je 15. lipnja 2026. najavila pristup oEmbed API-jima bez tokena (Vitrina ih ne koristi) — prema Metinu blogu za razvojne programere u vrijeme pisanja; provjerite službenu dokumentaciju.
- Primjenjuju se Meta Platform Terms; module koristite samo za prikaz.
- Facebook može zahtijevati prijavu ili odbiti prikaz nekih sadržaja; ono što vidite ovisi o Meti, a ne o aplikaciji.
- Objave iz javnih Grupa/Događaja označene su s „not officially confirmed by Meta“.
- Ugrađeni sadržaji nisu izolirani pomoću `sandbox` (nije bilo moguće testirati kako Metini moduli rade u sandboxu).

## Pokretanje lokalno / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku. Bez interneta se sučelje učitava, ali se ugrađeni sadržaji ne prikazuju.

## Licencija

MIT — pogledajte datoteku LICENSE (README je prije navodio da licencija nije deklarirana, iako datoteka postoji u repozitoriju).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Sažetak

Vitrina („Izlog“) je stranica u jednoj datoteci koja prikazuje javne Facebook stranice, objave i videozapise putem Metinih službenih iframeova Social Plugins, bez potrebe za računom, na 8 jezika. URL se provjerava (samo facebook.com / fb.watch / fb.com, bez vjerodajnica). Ništa se ne pohranjuje, nema analitike, ali Meta učitava sadržaj izravno pa vidi vašu IP adresu i URL koji pregledavate: bez računa nije isto što i bez praćenja. Licencija: MIT, pogledajte LICENSE.

## Izvori provjereni 11.10.2026.

- Metina objava od 15. lipnja 2026. o pristupu oEmbed API-jima bez tokena: https://developers.facebook.com/blog/post/2026/06/15/tokenless-access-to-meta-oembed-apis/ (postojanje objave potvrđeno; Vitrina ne koristi oEmbed).

## Povijest / Popis promjena

### 2.1.0 — 2026-10-27
- Neobavezni način „click to load“, retci statusa/izvan mreže, `CHANGELOG.md`. Prethodno: v2.0.0.

### 1.2.5 — 2026-10-23
- Zalijepljeni tekst koji sadrži npr. `https://evilfacebook.com/foo` više ne učitava `facebook.com/foo` (URL se sada preuzima samo kada je `facebook.com`/`fb.watch`/`fb.com` cjelovito ime poslužitelja).
- Na zaslonima osjetljivima na dodir (`pointer: coarse`) birač jezika, gumbi i oznake povijesti imaju cilj dodira od 44 px.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: ciljevi dodira i minimalna veličina teksta

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 sa 600 000 iteracija, zaštita od clickjackinga.

### 1.2.1 — 2026-10-22
- Otkrivanje neuspjele ugradnje: ako Metin okvir ne javi učitavanje u roku od 12 sekundi, pojavljuje se poruka (blokator, nejavna stranica ili nema odgovora) s izravnom poveznicom na facebook.com.
- Mobilno: bez teksta ispod 12 px i s ciljevima dodira od najmanje 24 px (WCAG 2.5.8).

- 1.1.0 — 2026-10-14: Sigurnosna kopija i označavanje podataka (fff-kit).

- 1.0.0 — 2026-10-12: verzija i datum posljednjeg ažuriranja prikazuju se u aplikaciji
- **11. listopada 2026.** (7. krug) — `script-src` na sažetku umjesto `'unsafe-inline'`; prihvaća se `@pagename`; nakon neispravnog/praznog URL-a vitrina se prazni (bez zastarjele oznake); rezervirano mjesto ažurirano na 7 jezika; testirano (0 grešaka, axe 0 povreda pri 1280×800 i 360×740).
- **11. listopada 2026.** — gumbi „copy iframe code“ i „copy the Vitrina link“ (predpopunjavanje putem `#u=`, bez automatskog učitavanja), izdvajanje URL-a iz zalijepljenog teksta i uklanjanje parametara praćenja; tekstovi na 7 jezika; testirano (0 JS grešaka, axe-core 0 povreda pri 1280×800 i 360×740).
- **11. listopada 2026.** — sadržaj stranice sada je omotan orijentirom `<main>` (header / main / footer), pa axe-core daje 0 povreda pri 1280×800 i 360×740; README usklađen s postojećom datotekom LICENSE; provjereno da prikaz ugrađenog sadržaja gradi iframe i da se ne pojavljuju JS greške. Aplikacija nije imala broj verzije.
