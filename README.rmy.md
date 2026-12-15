# Vitrina

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.3.3 · **Ultimo nevipe:** 2026-11-22

**Statuso:** stabilo. **Offline:** na — o conținuto si lino katar Meta (facebook.com) kana dines pe „Display“; o interfața, o kodo iframe/„duj klikuri“ thaj i istoria kamen bi internetosko.

Chiba e interfațake: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Sikavel publike Facebook-eskere pagine, posturi thaj videouri ande jekh HTML file, avri katar e oficiale moduluri la Meta (Social Plugins), bi kontosko, pe 8 chiba.

**Aplikația dzivo:** https://chiuta.github.io/Vitrina/

![Screenshot](screenshot.en.png)

## So si

Thos jekh Facebook URL savo si ja publiko, thaj i aplikația ker jekh `<iframe>` savo sikavel pe `plugins/page.php`, `plugins/post.php` vaj `plugins/video.php` pe `www.facebook.com`. Interfața: rumunikones, anglikones, frankikones, italikones, spaniolikones, portugalikones, nemcikones, ungrikones. Si jekh personalo, neoficialo proekto, bi legatura la Meta.

## Funkții

- Automatiko sikavipe e tiposke (pagina / post / video, e reels-ença), vaj alosardo ando vas.
- Alosaripe e phandimaske (Compact 340, Standard 500, Wide 620) thaj e untimaske (500, 700, 900); o phandimo pașol pe tikne ekrane, thaj o Page Plugin si limitimo ko 500.
- Verificipe e URL-eskoro: numai `facebook.com`, `fb.watch`, `fb.com` (e prefixurença `www.`/`m.`/`web.`), `http(s)`, bi anav/parola ando URL; e domeniuri sar `facebook.com.evil.tld` vaj `facebook.com@evil.tld` na len (verificime anda jekh automatiko test).
- Mesaj sigurno vaš e Grupuri, Evenimente thaj Marketplace (nai oficialo modulo vaš lengo timeline).
- Istoria e ultime 8 dikhipnastar, rakhli numai ando memoria e tabuleskiri; jekh etiketa e tipoça, e sursa thaj e timpoça, thaj jekh link „putar pe facebook.com“ (`rel="noopener noreferrer"`).
- O ginavipe e chibako na ladzharel i avri o ambedlo conținuto.
- **Nava e @-ença:** `@pagename` lel pes sar scurtătura vaš `https://www.facebook.com/pagename`.
- Palo jekh URL na kuntsa vaj bușno, i vitrina korarel pes, aso i etiketa (tipo/sursa) na ačhel buti katar o anglune sikavipe.
- **Kopiimos kodo iframe:** palo sikavipe, jekh buton čhivel ando clipboard o kodo `<iframe>`, gata te čhivel pe tiro site (kerel buti vi bi rețeaoski).
- **Link Vitrina:** „kopiimos e link Vitrina“ kerel jekh link e `#u=…`-ça (URL, tipo, phandimo, untimo). Kana putrel pes, o link numai **bharel anglal** e kampuri; ni jekh ladzharel pes katar Meta dži kana na dines pe „Display“. O kotor palo `#` nane bičhado ni jekhe serverosko.
- **Lašo lipimos:** te lipis jekh sasto teksto (sar jekh mesaj vaš o rodipe), o anglo URL facebook.com / fb.watch / fb.com ikalel pes; e parametrura vaš o kheldipe (`fbclid`, `mibextid`, `utm_*` thaj aver) ikalen pes katar o URL angle o sikavipe.
- **Embed e duje klikurença (2.0.0):** „kodo e duje klikurença“ kerel jekh locțiitor (informacija vaš privatnipe + buton) savo na kontaktil i Meta dži kana o dikhno ko site tiro na del pes miro; numai atunči kerel pes o iframe. „Probuin o locțiitor“ sikavel les anglal sar te publikuis, thaj „kopiimos sasti istoria“ kopiil e kodura vaš sa e elementura e istoriake.
- **Klik vaš o ladzharipe (2.1.0, opționo):** markin „Puch angle te kontaktil i Meta (click to load)“. Atunči „Display“ sikavel numai jekh locțiitor e URL-ça thaj jekh informacija so ka lel i Meta (tiri IP adresa, e datura e browseroskere, o URL savo putrdan); **ni jekh cerere na džal ko facebook.com** dži kana na dines pe „Load from Meta“. Si astarde pe default (o dino pe „Display“ sas dej jekh jasno čeripe); katar i 2.2.0, te markis les, o alosaripe achel gindime ando kava browseri (`localStorage`, cheia `vitrina_c2l`; te si blokimo o depozito, kerel buti numai vaš i sesiuna). Nane o isto sar o *kodo* e duje klikurença vaš tiro site, savo kerel o isto vaš tire dikhne.

## Sar te kerel pes buti

1. Kopiin o URL jekha publika Facebook-eskiri pagina, post vaj video.
2. Čhiv les ando kampo „Facebook URL“ thaj din pe „Display“.
3. Opțional, alos o tipo, o phandimo thaj o untimo angle o sikavipe.
4. Te dikhes pale jekh URL, dine pe leste telal „Viewed in this session“.
5. „empty the display case“ korarel i vitrina.
6. Te i vitrina ačhel bușni, jekh blokatori reklamengo vaj i Meta šaj na del te sikavel (sar, rodindoj autentificipe); xasnuin o link „putar pe facebook.com“.

## Privatnipe thaj rețea

**Bi kontosko ≠ bi dikhipnaskoro.**

- Depozito: cookie, `sessionStorage` thaj IndexedDB na xasnuin pes; i istoria dzivel numai ando memoria e tabuleskiri. O jekhe so ramol pes ando `localStorage`, thaj numai te markis les, si o alosaripe „click to load“ (cheia `vitrina_c2l`).
- O host so kontaktil pes, numai kana dines pe „Display“: `www.facebook.com` (o iframe e moduloskoro). I Meta lel tiri IP adresa, e datura e tire browseroskere thaj o URL savo dikhel pes, thaj šaj ičhol cookie ando iframe, pala peskere politici. O Referrer so bičhavel pes si limitimo ko origine (`strict-origin-when-cross-origin`).
- I pagina si la jekh politika CSP (`meta http-equiv`) savi sikavel frame numai katar `facebook.com`; piro skripto si autorizimo e hash SHA-256 (bi `'unsafe-inline'` ando `script-src`); nane avrutne skripturi vaj resursi. O chiro ladzharipe e Meta moduluri na šaj sas te probuil pes katar o mediu vaš o dezvoltipe (bi accesso ki rețea).
- Bi analitika; i aplikația ni kaj aver na bičhavel datura. Na rodel khanči permisiuni vaš o browseri.

## Limite thaj avisuri

- E moduluri iframe khonik na rodine katar tu jekh token; avri, i Meta phenda ko 15 iunie 2026 accesso bi token ki API-ja oEmbed (i Vitrina na xasnuil len) — pala o blogo e dezvoltatorengo la Meta ko timpo e ramosarimaske; verifikuin i oficiala dokumentația.
- Si valabile e Meta Platform Terms; xasnuin e moduluri numai vaš o sikavipe.
- O Facebook šaj rodel autentificipe vaj te na del te sikavel varesavo conținuto; so dikhes, rodel katar i Meta, na katar i aplikația.
- E posturi katar e publike Grupuri/Evenimente si markime „na oficialo konfirmime katar i Meta“.
- E embeduri nane izolime e `sandbox`-eha (na šaj sas te probuil pes sar kerel buti o moduluri e Metake ande jekh sandbox).

## Te nakhavel pes lokalo / offline

Ladzhar `index.html` thaj putar les ando browseri. Bi internetosko ladzharel pes i interfața, ali e embeduri na sikavnen pes.

## Licența

MIT — dikh o file LICENSE (o README anglal phenelas hoj i licența nane declarime, ma o file si ando repozitorio).

## Autoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Rezumato

Vitrina („Vitrina“) si jekh pagina ande jekh file savi sikavel publike Facebook-eskere pagine, posturi thaj videouri pal e oficiale iframe Social Plugins la Meta, bi kontosko, pe 8 chiba. O URL verifikuil pes (numai facebook.com / fb.watch / fb.com, bi credențiali). Khanči na rakhel pes, bi analitika, ali i Meta ladzharel o conținuto direkto, aso dikhel tiri IP adresa thaj o URL so dikhes: bi kontosko nane o isto sar bi dikhipnaskoro. Licența: MIT, dikh LICENSE.

## Surse verificime ko 11.10.2026

- O anunțo la Meta katar o 15 iunie 2026 vaš accesso bi token ki API-ja oEmbed: https://developers.facebook.com/blog/post/2026/06/15/tokenless-access-to-meta-oembed-apis/ (o ekzistipe e anunțoskoro si konfirmime; i Vitrina na xasnuil oEmbed).

## Istoria / Jurnalo e ašundimaskoro

### 2.1.0 — 2026-10-27
- Modo opționo „click to load“, rindurja statuso/offline, `CHANGELOG.md`. Angleder: v2.0.0.

### 1.2.5 — 2026-10-23
- Jekh lipimo teksto so si ando leste, sar `https://evilfacebook.com/foo`, na ladzharel pale `facebook.com/foo` (o URL lel pes numai kana `facebook.com`/`fb.watch`/`fb.com` si sasto anav e host-oskoro).
- Pe ekrane tactile (`pointer: coarse`) o alosaripe e chibako, e butonura thaj e etikete e istoriake si le jekh ținta tactilo e 44 px.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: ținte tactile thaj minimo thanes e tekstoske

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 iterații, apărare kontra clickjacking.

### 1.2.1 — 2026-10-22
- Dikhipe e embedoskoro so na ladzharel: te o frame Meta na phenel hoj ladzharda pes ande 12 sekunde, ikljol jekh mesaj (blokatori, pagina na publika vaj bi răspunso) e direkto link ko facebook.com.
- Mobilo: ni jekh teksto telal 12 px thaj ținte tactile minimo 24 px (WCAG 2.5.8).

- 1.1.0 — 2026-10-14: Rezerva thaj etiketisaripe e daturengo (fff-kit).

- 1.0.0 — 2026-10-12: i versiya thaj i data e ultime nevipaskiri sikavnen pes ande aplikația
- **11 oktobrie 2026** (runda 7) — `script-src` pe hash ando than e `'unsafe-inline'`; lel pes `@pagename`; palo URL na kuntsa/bușno i vitrina korarel pes (bi purani etiketa); o locțiitor nevo-kerdo pe 7 chiba; probuimo (0 greșele, axe 0 violații ko 1280×800 thaj 360×740).
- **11 oktobrie 2026** — e butonura „kopiimos kodo iframe“ thaj „kopiimos link Vitrina“ (anglal-bharipe prin `#u=`, bi automatiko ladzharipe), ikalipe e URL-eskoro katar o lipimo teksto thaj ikalipe e parametrurengo vaš o kheldipe; teksturi pe 7 chiba; probuimo (0 greșele JS, axe-core 0 violații ko 1280×800 thaj 360×740).
- **11 oktobrie 2026** — o conținuto e paginako si akana ingrdino ande jekh punto `<main>` (header / main / footer), aso axe-core del 0 violații ko 1280×800 thaj 360×740; README alinime e file LICENSE so ekzistil; verifikuime hoj o sikavipe jekhe embedoskoro kerel o iframe thaj hoj na ikljon greșele JS. I aplikația na sas la numero versiyako.
