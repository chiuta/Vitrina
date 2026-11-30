# Vitrina

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.3.3 · **Përditësimi i fundit:** 22 nëntor 2026

**Gjendja:** e qëndrueshme. **Pa internet:** jo — përmbajtja ngarkohet nga Meta (facebook.com) kur shtypni “Display”; ndërfaqja, gjenerimi i kodit iframe/dy klikimesh dhe historiku funksionojnë pa internet.

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Shfaq faqe, postime dhe video publike të Facebook-ut në një skedar të vetëm HTML, përmes moduleve zyrtare të Metës (Social Plugins), pa llogari, në 8 gjuhë.

**Aplikacioni drejtpërdrejt:** https://chiuta.github.io/Vitrina/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

Ngjitni një URL të Facebook-ut që është tashmë publike dhe aplikacioni ndërton një `<iframe>` që drejton te `plugins/page.php`, `plugins/post.php` ose `plugins/video.php` në `www.facebook.com`. Ndërfaqja: rumanisht, anglisht, frëngjisht, italisht, spanjisht, portugalisht, gjermanisht, hungarisht. Është një projekt personal, jozyrtar, që nuk ka lidhje me Metën.

## Veçoritë

- Zbulim automatik i llojit (faqe / postim / video, përfshirë reels) ose zgjedhje manuale.
- Zgjedhje e gjerësisë (Compact 340, Standard 500, Wide 620) dhe e lartësisë (500, 700, 900); gjerësia përshtatet me ekranet e ngushta, ndërsa Page Plugin kufizohet në 500.
- Vlerësim i URL-së: vetëm `facebook.com`, `fb.watch`, `fb.com` (me parashtesat `www.`/`m.`/`web.`), `http(s)`, pa emër përdoruesi/fjalëkalim në URL; domene si `facebook.com.evil.tld` ose `facebook.com@evil.tld` refuzohen (verifikuar me një test të automatizuar).
- Mesazh i qartë për Grupet, Ngjarjet dhe Marketplace (nuk ka modul zyrtar për rrjedhën e tyre kohore).
- Historik i 8 shfaqjeve të fundit, i ruajtur vetëm në kujtesën e skedës; një etiketë me llojin, burimin dhe kohën, plus një lidhje “open on facebook.com” (`rel="noopener noreferrer"`).
- Ndryshimi i gjuhës nuk e ringarkon përmbajtjen e ngulitur.
- **Emra me @:** `@pagename` pranohet si shkurtore për `https://www.facebook.com/pagename`.
- Pas një URL-je të pavlefshme ose bosh, vitrina pastrohet, kështu që etiketa (lloji/burimi) nuk mbetet më nga shfaqja e mëparshme.
- **Kopjimi i kodit iframe:** pas shfaqjes, një buton vendos në kujtesën e fragmenteve kodin `<iframe>`, gati për t’u ngjitur në faqen tuaj (funksionon edhe pa rrjet).
- **Lidhja Vitrina:** “copy the Vitrina link” krijon një lidhje me `#u=…` (URL, lloji, gjerësia, lartësia). Kur hapet, lidhja vetëm **plotëson paraprakisht** fushat; asgjë nuk ngarkohet nga Meta derisa të shtypni “Display”. Pjesa pas `#` nuk dërgohet te asnjë server.
- **Ngjitje tolerante:** nëse ngjitni një tekst të tërë (p.sh. një mesazh ndarjeje), nxirret URL-ja e parë facebook.com / fb.watch / fb.com; parametrat e gjurmimit (`fbclid`, `mibextid`, `utm_*`, etj.) hiqen nga URL-ja para shfaqjes.
- **Ngulitje me dy klikime (2.0.0):** “two-click code” gjeneron një zëvendësues (njoftim privatësie + buton) që nuk kontakton Metën derisa vizitori i faqes suaj të pranojë; vetëm atëherë krijohet iframe. “Test the placeholder” e paraqet paraprakisht para publikimit, dhe “copy the whole history” kopjon kodet e çdo elementi të historikut.
- **Klikoni për të ngarkuar (2.1.0, opsionale):** shënoni “Ask before contacting Meta (click to load)”. Shtypja e “Display” shfaq atëherë vetëm një zëvendësues me URL-në dhe një njoftim për atë që do të merrte Meta (adresën tuaj IP, të dhënat e shfletuesit, URL-në që hapët); **asnjë kërkesë nuk shkon te facebook.com** derisa të shtypni “Load from Meta”. Është i çaktivizuar si parazgjedhje (shtypja e “Display” ishte tashmë një veprim i qartë); që nga 2.2.0, nëse e shënoni, zgjedhja mbahet mend në këtë shfletues (`localStorage`, çelësi `vitrina_c2l`; nëse ruajtja është e bllokuar, funksionon vetëm për seancën). Nuk është e njëjta gjë me *kodin* me dy klikime për faqen tuaj, i cili bën ekuivalentin për vizitorët tuaj.

## Si përdoret

1. Kopjoni URL-në e një faqeje, postimi ose videoje publike të Facebook-ut.
2. Ngjitni në fushën “Facebook URL” dhe shtypni “Display”.
3. Opsionalisht, zgjidhni llojin, gjerësinë dhe lartësinë para shfaqjes.
4. Për ta parë përsëri një URL, klikoni mbi të nën “Viewed in this session”.
5. “empty the display case” pastron shfaqjen.
6. Nëse vitrina mbetet bosh, një bllokues reklamash ose Meta mund të refuzojë shfaqjen (për shembull duke kërkuar autentikim); përdorni lidhjen “open on facebook.com”.

## Privatësia dhe rrjeti

**Pa llogari ≠ pa gjurmim.**

- Ruajtja: nuk përdoren cookies, `sessionStorage` dhe IndexedDB; historiku jeton vetëm në kujtesën e skedës. E vetmja gjë që shkruhet në `localStorage`, dhe vetëm nëse e shënoni, është zgjedhja “click to load” (çelësi `vitrina_c2l`).
- Hosti i kontaktuar, vetëm kur shtypni “Display”: `www.facebook.com` (iframe i modulit). Meta merr adresën tuaj IP, të dhënat e shfletuesit tuaj dhe URL-në që shikohet, dhe mund të vendosë cookies në iframe, sipas politikave të saj. Referrer-i i dërguar kufizohet te origjina (`strict-origin-when-cross-origin`).
- Faqja ka një politikë CSP (`meta http-equiv`) që lejon kornizat vetëm drejt `facebook.com`; skripti i saj është autorizuar me një hash SHA-256 (pa `'unsafe-inline'` te `script-src`); nuk ka skripte ose burime të jashtme. Ngarkimi real i moduleve të Metës nuk mund të testohej nga mjedisi i zhvillimit (pa qasje në rrjet).
- Pa analitikë; aplikacioni nuk dërgon të dhëna askund tjetër. Nuk kërkon leje nga shfletuesi.

## Kufizimet dhe paralajmërimet

- Modulet iframe nuk kanë kërkuar kurrë një token nga ju; veçmas, Meta njoftoi më 15 qershor 2026 qasje pa token te API-të oEmbed (Vitrina nuk i përdor) — sipas blogut të zhvilluesve të Metës në kohën e shkrimit; kontrolloni dokumentacionin zyrtar.
- Zbatohen Meta Platform Terms; përdorni modulet vetëm për shfaqje.
- Facebook-u mund të kërkojë autentikim ose të refuzojë shfaqjen e disa përmbajtjeve; ajo që shihni varet nga Meta, jo nga aplikacioni.
- Postimet nga Grupet/Ngjarjet publike shënohen “not officially confirmed by Meta”.
- Ngulitjet nuk izolohen me `sandbox` (nuk ishte e mundur të testohej si funksionojnë modulet e Metës në një sandbox).

## Ekzekutimi lokal / pa internet

Shkarkoni `index.html` dhe hapeni në një shfletues. Pa internet ndërfaqja ngarkohet, por ngulitjet nuk shfaqen.

## Licenca

MIT — shihni skedarin LICENSE (README më parë thoshte se licenca nuk ishte deklaruar, megjithëse skedari ekziston në depo).

## Autori

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Përmbledhje

Vitrina (“Vitrinë”) është një faqe me një skedar të vetëm që shfaq faqe, postime dhe video publike të Facebook-ut përmes iframe-ve zyrtare Social Plugins të Metës, pa nevojë për llogari, në 8 gjuhë. URL-ja vlerësohet (vetëm facebook.com / fb.watch / fb.com, pa kredenciale). Asgjë nuk ruhet, pa analitikë, por Meta e ngarkon përmbajtjen drejtpërdrejt, ndaj sheh IP-në tuaj dhe URL-në që shikoni: pa llogari nuk do të thotë pa gjurmim. Licenca: MIT, shihni LICENSE.

## Burimet e verifikuara më 11.10.2026

- Njoftimi i Metës i 15 qershorit 2026 mbi qasjen pa token te API-të oEmbed: https://developers.facebook.com/blog/post/2026/06/15/tokenless-access-to-meta-oembed-apis/ (ekzistenca e njoftimit u konfirmua; Vitrina nuk përdor oEmbed).

## Historiku / Regjistri i ndryshimeve

### 2.1.0 — 2026-10-27
- Mënyra opsionale “click to load”, rreshta gjendjeje/pa internet, `CHANGELOG.md`. Më parë: v2.0.0.

### 1.2.5 — 2026-10-23
- Një tekst i ngjitur që përmban p.sh. `https://evilfacebook.com/foo` nuk ngarkon më `facebook.com/foo` (URL-ja merret tani vetëm kur `facebook.com`/`fb.watch`/`fb.com` është emër i plotë hosti).
- Në ekranet me prekje (`pointer: coarse`) zgjedhësi i gjuhës, butonat dhe etiketat e historikut kanë një objektiv prekjeje 44 px.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: objektiva prekjeje dhe madhësia minimale e tekstit

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 me 600 000 përsëritje, mbrojtje kundër clickjacking.

### 1.2.1 — 2026-10-22
- Zbulimi i dështimit të ngulitjes: nëse korniza e Metës nuk raporton ngarkim brenda 12 sekondave, shfaqet një mesazh (bllokues, faqe jopublike ose pa përgjigje) me një lidhje direkte te facebook.com.
- Celular: pa tekst nën 12 px dhe objektiva prekjeje të paktën 24 px (WCAG 2.5.8).

- 1.1.0 — 2026-10-14: Kopje rezervë dhe etiketim i të dhënave (fff-kit).

- 1.0.0 — 2026-10-12: versioni dhe data e përditësimit të fundit shfaqen në aplikacion
- **11 tetor 2026** (raundi 7) — `script-src` me hash në vend të `'unsafe-inline'`; pranohet `@pagename`; pas një URL-je të pavlefshme/bosh vitrina pastrohet (pa etiketë të vjetruar); zëvendësuesi u përditësua në 7 gjuhë; testuar (0 gabime, axe 0 shkelje në 1280×800 dhe 360×740).
- **11 tetor 2026** — butonat “copy iframe code” dhe “copy the Vitrina link” (plotësim paraprak përmes `#u=`, pa ngarkim automatik), nxjerrja e URL-së nga teksti i ngjitur dhe heqja e parametrave të gjurmimit; tekste në 7 gjuhë; testuar (0 gabime JS, axe-core 0 shkelje në 1280×800 dhe 360×740).
- **11 tetor 2026** — përmbajtja e faqes tani është e mbështjellë në një landmark `<main>` (header / main / footer), kështu që axe-core jep 0 shkelje në 1280×800 dhe 360×740; README u përshtat me skedarin ekzistues LICENSE; u verifikua që shfaqja e një ngulitjeje ndërton iframe dhe që nuk shfaqen gabime JS. Aplikacioni nuk kishte numër versioni.
