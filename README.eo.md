# Vitrina

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.3.3 · **Laste ĝisdatigita:** 2026-11-22

**Stato:** stabila. **Senrete:** ne — la enhavo estas ŝargata de Meta (facebook.com) kiam vi premas “Montri”; la interfaco, la kreado de kodo per iframe/du-klaka kaj la historio funkcias sen interreto.

Interfacaj lingvoj: **rumana, angla, franca, itala, hispana, portugala (PT), germana, hungara**

Montras publikajn Facebook-paĝojn, afiŝojn kaj filmetojn en unu sola HTML-dosiero, per la oficialaj moduloj de Meta (Social Plugins), sen konto, en 8 lingvoj.

**Aplikaĵo rete:** https://chiuta.github.io/Vitrina/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

Vi algluas Facebook-URL-on jam publikan, kaj la aplikaĵo konstruas `<iframe>` montrantan al `plugins/page.php`, `plugins/post.php` aŭ `plugins/video.php` ĉe `www.facebook.com`. Interfaco: rumana, angla, franca, itala, hispana, portugala, germana, hungara. Ĝi estas persona, neoficiala projekto, sen rilato kun Meta.

## Funkcioj

- Aŭtomata detekto de la tipo (paĝo / afiŝo / filmeto, inkluzive de reels), aŭ mana elekto.
- Elekto de larĝo (Kompakta 340, Norma 500, Larĝa 620) kaj alto (500, 700, 900); la larĝo adaptiĝas al mallarĝaj ekranoj, kaj la Page Plugin estas limigita al 500.
- Validigo de URL: nur `facebook.com`, `fb.watch`, `fb.com` (kun la prefiksoj `www.`/`m.`/`web.`), `http(s)`, sen uzantonomo/pasvorto en la URL; domajnoj kiel `facebook.com.evil.tld` aŭ `facebook.com@evil.tld` estas rifuzataj (kontrolite per aŭtomata testo).
- Eksplicita mesaĝo por Grupoj, Eventoj kaj Marketplace (ne ekzistas oficiala modulo por ilia tempolinio).
- Historio de la lastaj 8 montroj, konservata nur en la memoro de la langeto; etikedo kun la tipo, fonto kaj horo, plus ligilo “malfermi ĉe facebook.com” (`rel="noopener noreferrer"`).
- Ŝanĝo de la lingvo ne reŝargas la enigitan elementon.
- **@-nomoj:** `@pagename` estas akceptata kiel mallongigo de `https://www.facebook.com/pagename`.
- Post nevalida aŭ malplena URL, la vitrino estas malplenigita, tiel ke la etikedo (tipo/fonto) ne plu restas de la antaŭa montro.
- **Kopii iframe-kodon:** post la montro, butono metas en la tondujon la kodon `<iframe>`, pretan por algluo en via propra retejo (ĝi funkcias ankaŭ sen reto).
- **Ligilo de Vitrina:** “kopii la ligilon de Vitrina” produktas ligilon kun `#u=…` (URL, tipo, larĝo, alto). Kiam malfermita, la ligilo nur **antaŭplenigas** la kampojn; nenio estas ŝargata de Meta ĝis vi premas “Montri”. La parto post `#` ne estas sendata al neniu servilo.
- **Toleranta algluo:** se vi algluas tutan tekston (ekz. mesaĝon de kunhavigo), la unua URL de facebook.com / fb.watch / fb.com estas eltirata; spurado-parametroj (`fbclid`, `mibextid`, `utm_*`, ktp.) estas forigitaj el la URL antaŭ la montro.
- **Du-klaka enigo (2.0.0):** “du-klaka kodo” generas anstataŭaĵon (rimarko pri privateco + butono) kiu ne kontaktas Meta ĝis la vizitanto de via retejo akceptas; nur tiam la iframe estas kreata. “Testi la anstataŭaĵon” antaŭvidas ĝin antaŭ la publikigo, kaj “kopii la tutan historion” kopias la kodojn de ĉiu historia ero.
- **Klaku por ŝargi (2.1.0, laŭvola):** markobu “Demandi antaŭ kontakti Meta (klaku por ŝargi)”. Premo de “Montri” tiam montras nur anstataŭaĵon kun la URL kaj rimarkon pri tio, kion Meta ricevus (via IP-adreso, retumilaj datumoj, la URL kiun vi malfermis); **neniu peto iras al facebook.com** ĝis vi premas “Ŝargi de Meta”. Ĝi estas malŝaltita implicite (premo de “Montri” jam estis eksplicita ago); ekde 2.2.0, se vi markas ĝin, la elekto estas memorata en ĉi tiu retumilo (`localStorage`, ŝlosilo `vitrina_c2l`; se la konservado estas blokita, ĝi validas nur por la seanco). Ĝi ne samas kiel la du-klaka *kodo* por via propra retejo, kiu faras la ekvivalenton por viaj vizitantoj.

## Kiel uzi

1. Kopiu la URL-on de publika Facebook-paĝo, afiŝo aŭ filmeto.
2. Algluu ĝin en la kampon “Facebook URL” kaj premu “Montri”.
3. Laŭvole, elektu la tipon, larĝon kaj alton antaŭ la montro.
4. Por revidi URL-on, klaku ĝin sub “Vidita en ĉi tiu seanco”.
5. “malplenigi la vitrinon” forigas la montron.
6. Se la vitrino restas malplena, reklam-blokilo aŭ Meta eble rifuzas montri (ekzemple postulante aŭtentikigon); uzu la ligilon “malfermi ĉe facebook.com”.

## Privateco kaj reto

**Neniu konto ≠ neniu spurado.**

- Konservado: kuketoj, `sessionStorage` kaj IndexedDB ne estas uzataj; la historio vivas nur en la memoro de la langeto. La sola afero skribata en `localStorage`, kaj nur se vi markas ĝin, estas la elekto “klaku por ŝargi” (ŝlosilo `vitrina_c2l`).
- Kontaktata gastiganto, nur kiam vi premas “Montri”: `www.facebook.com` (la iframe de la modulo). Meta ricevas vian IP-adreson, viajn retumilajn datumojn kaj la rigardatan URL-on, kaj povas meti kuketojn en la iframe, laŭ siaj politikoj. La sendata Referrer estas limigita al la origino (`strict-origin-when-cross-origin`).
- La paĝo havas CSP-politikon (`meta http-equiv`) kiu permesas kadrojn nur al `facebook.com`; ĝia propra skripto estas rajtigita per SHA-256-haŝo (sen `'unsafe-inline'` en `script-src`); ĝi havas neniujn eksterajn skriptojn aŭ rimedojn. La efektiva ŝargado de la moduloj de Meta ne povis esti testita el la evolua medio (sen retaliro).
- Neniu analizo; la aplikaĵo sendas datumojn nenien alien. Ĝi petas neniujn retumilajn permesojn.

## Limoj kaj avertoj

- La iframe-moduloj neniam postulis ĵetonon de vi; aparte, Meta anoncis la 15-an de junio 2026 senĵetonan aliron al la oEmbed-API-oj (Vitrina ne uzas ilin) — laŭ la programista blogo de Meta dum la verkado; kontrolu la oficialan dokumentaron.
- La Meta Platform Terms validas; uzu la modulojn nur por montrado.
- Facebook povas postuli aŭtentikigon aŭ rifuzi montri iujn enhavojn; kion vi vidas dependas de Meta, ne de la aplikaĵo.
- Afiŝoj el publikaj Grupoj/Eventoj estas markitaj “ne oficiale konfirmita de Meta”.
- La enigitaj elementoj ne estas izolitaj per `sandbox` (ne eblis testi kiel la moduloj de Meta funkcias en sandbox).

## Funkciigo loke / senrete

Elŝutu `index.html` kaj malfermu ĝin en retumilo. Sen interreto la interfaco ŝargiĝas, sed la enigitaj elementoj ne montriĝas.

## Licenco

MIT — vidu la dosieron LICENSE (la README antaŭe diris, ke la licenco ne estas deklarita, kvankam la dosiero ekzistas en la deponejo).

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță, kontakto: alexio@trom.tf

## Resumo

Vitrina (“Vitrino”) estas unu-dosiera paĝo kiu montras publikajn Facebook-paĝojn, afiŝojn kaj filmetojn per la oficialaj iframe-oj de Social Plugins de Meta, sen bezono de konto, en 8 lingvoj. La URL estas validigata (nur facebook.com / fb.watch / fb.com, sen akreditaĵoj). Nenio estas konservata, neniu analizo, sed Meta ŝargas la enhavon rekte, do ĝi vidas vian IP-adreson kaj la URL-on kiun vi rigardas: neniu konto ne samas kiel neniu spurado. Licenco: MIT, vidu LICENSE.

## Fontoj kontrolitaj la 11.10.2026

- Anonco de Meta de la 15-a de junio 2026 pri senĵetona aliro al la oEmbed-API-oj: https://developers.facebook.com/blog/post/2026/06/15/tokenless-access-to-meta-oembed-apis/ (la ekzisto de la anonco konfirmita; Vitrina ne uzas oEmbed).

## Historio / Ŝanĝprotokolo

### 2.1.0 — 2026-10-27
- Laŭvola reĝimo “klaku por ŝargi”, statusaj/senretaj linioj, `CHANGELOG.md`. Antaŭe: v2.0.0.

### 1.2.5 — 2026-10-23
- Algluita teksto enhavanta ekz. `https://evilfacebook.com/foo` ne plu ŝargas `facebook.com/foo` (la URL nun estas prenata nur kiam `facebook.com`/`fb.watch`/`fb.com` estas plena gastiganta nomo).
- Sur tuŝekranoj (`pointer: coarse`) la lingvoelektilo, butonoj kaj historiaj etikedoj havas tuŝcelon de 44 px.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: tuŝceloj kaj minimuma teksta grandeco

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 kun 600 000 iteracioj, protekto kontraŭ clickjacking.

### 1.2.1 — 2026-10-22
- Detekto de enigada malsukceso: se la kadro de Meta ne raportas ŝargon ene de 12 sekundoj, aperas mesaĝo (blokilo, nepublika paĝo aŭ neniu respondo) kun rekta ligilo al facebook.com.
- Poŝtelefone: neniu teksto sub 12 px kaj tuŝceloj de almenaŭ 24 px (WCAG 2.5.8).

- 1.1.0 — 2026-10-14: Sekurkopio kaj etikedado de datumoj (fff-kit).

- 1.0.0 — 2026-10-12: la versio kaj la dato de la lasta ĝisdatigo estas montrataj en la aplikaĵo
- **11-a de oktobro 2026** (ronda 7) — `script-src` per haŝo anstataŭ `'unsafe-inline'`; `@pagename` akceptita; post nevalida/malplena URL la vitrino estas malplenigita (neniu malfreŝa etikedo); anstataŭaĵo ĝisdatigita en 7 lingvoj; testite (0 eraroj, axe 0 malobservoj ĉe 1280×800 kaj 360×740).
- **11-a de oktobro 2026** — butonoj “kopii iframe-kodon” kaj “kopii la ligilon de Vitrina” (antaŭplenigo per `#u=`, sen aŭtomata ŝargado), eltiro de URL el algluita teksto kaj forigo de spurado-parametroj; tekstoj en 7 lingvoj; testite (0 JS-eraroj, axe-core 0 malobservoj ĉe 1280×800 kaj 360×740).
- **11-a de oktobro 2026** — la paĝa enhavo nun estas envolvita en orientilo `<main>` (header / main / footer), tiel ke axe-core donas 0 malobservojn ĉe 1280×800 kaj 360×740; README alĝustigita al la ekzistanta dosiero LICENSE; kontrolite ke montro de enigita elemento konstruas la iframe kaj ke neniuj JS-eraroj aperas. La aplikaĵo ne havis versi-numeron.
