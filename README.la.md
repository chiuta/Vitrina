# Vitrina

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.3.3 · **Ultimo renovatum:** 2026-11-22

**Status:** stabilis. **Sine rete:** minime — contentum a Meta (facebook.com) oneratur cum “Ostende” premis; interfacies, generatio codicis per iframe/duorum ictuum et historia sine interreti operantur.

Linguae interfaciei: **Romanice, Anglice, Gallice, Italice, Hispanice, Lusitanice (PT), Germanice, Hungarice**

Paginas, nuntia et vidiographa publica Facebook in uno solo fasciculo HTML ostendit, per moduli officiales Meta (Social Plugins), sine ratione, octo linguis.

**Applicatio viva:** https://chiuta.github.io/Vitrina/

![Imago tabulae](screenshot.en.png)

## Quid sit

URL Facebook iam publicum inseris, et applicatio `<iframe>` construit ad `plugins/page.php`, `plugins/post.php` vel `plugins/video.php` in `www.facebook.com` spectantem. Interfacies: Romanice, Anglice, Gallice, Italice, Hispanice, Lusitanice, Germanice, Hungarice. Est inceptum privatum, non officiale, a Meta alienum.

## Facultates

- Species automatice agnoscitur (pagina / nuntium / vidiographum, etiam reels), vel manu eligitur.
- Electio latitudinis (Compacta 340, Normalis 500, Lata 620) et altitudinis (500, 700, 900); latitudo ad tabulas angustas accommodatur, et Page Plugin ad 500 limitatur.
- Validatio URL: solum `facebook.com`, `fb.watch`, `fb.com` (cum praefixis `www.`/`m.`/`web.`), `http(s)`, sine nomine usoris/signo arcano in URL; dominia ut `facebook.com.evil.tld` vel `facebook.com@evil.tld` reiciuntur (experimento automatico comprobatum).
- Nuntius expressus pro Coetibus, Eventis et Marketplace (nullus est modulus officialis pro eorum tempore).
- Historia octo ultimarum visionum, in sola memoria tabulae servata; titulus cum specie, fonte et tempore, et nexus “aperi in facebook.com” (`rel="noopener noreferrer"`).
- Mutatio linguae elementum insertum non iterum onerat.
- **Nomina cum @:** `@pagename` accipitur ut compendium pro `https://www.facebook.com/pagename`.
- Post URL invalidum vel vacuum, vitrina vacuatur, ut titulus (species/fons) a visione priore non iam maneat.
- **Codicem iframe exscribe:** post ostensionem, bulla codicem `<iframe>`, ad inserendum in locum tuum paratum, in tabulam exscriptorum ponit (etiam sine rete operatur).
- **Nexus Vitrinae:** “exscribe nexum Vitrinae” nexum cum `#u=…` (URL, species, latitudo, altitudo) gignit. Cum aperitur, nexus tantum campos **praeimplet**; nihil a Meta oneratur donec “Ostende” premis. Pars post `#` ad nullum servitorem mittitur.
- **Insertio indulgens:** si totum textum inseris (e.g. nuntium communicationis), primum URL facebook.com / fb.watch / fb.com extrahitur; parametri vestigandi (`fbclid`, `mibextid`, `utm_*`, etc.) a URL ante ostensionem removentur.
- **Insertio duorum ictuum (2.0.0):** “codex duorum ictuum” vicarium (monitum de secreto + bulla) gignit, qui Meta non contingit donec visitator loci tui consentit; tum demum iframe creatur. “Proba vicarium” eum ante publicationem praevidet, et “exscribe totam historiam” codices cuiusque elementi historiae exscribit.
- **Ictus ad onerandum (2.1.0, facultativum):** nota “Roga antequam Meta contingas (ictus ad onerandum)”. Pressio “Ostende” tum solum vicarium cum URL et monito ostendit de eo quod Meta acciperet (tuam inscriptionem IP, data navigatri, URL quod aperuisti); **nulla petitio ad facebook.com it** donec “Onera a Meta” premis. Praedefinite deactivatum est (pressio “Ostende” iam actio expressa erat); ab 2.2.0, si notas, electio in hoc navigatro memoratur (`localStorage`, clavis `vitrina_c2l`; si repositio impeditur, sessioni tantum valet). Non idem est ac *codex* duorum ictuum pro loco tuo, qui idem pro visitatoribus tuis facit.

## Quomodo utaris

1. URL paginae, nuntii vel vidiographi Facebook publici exscribe.
2. In campum “Facebook URL” insere et “Ostende” preme.
3. Si vis, speciem, latitudinem et altitudinem ante ostensionem elige.
4. Ut URL iterum videas, in eo sub “Visa in hac sessione” clica.
5. “vacua vitrinam” ostensionem delet.
6. Si vitrina vacua manet, impedimentum publicitatis vel Meta ostendere recusare potest (exempli gratia authenticationem postulando); nexu “aperi in facebook.com” utere.

## Secretum et rete

**Sine ratione ≠ sine vestigatione.**

- Repositio: crustula, `sessionStorage` et IndexedDB non adhibentur; historia in sola memoria tabulae vivit. Unum quod in `localStorage` scribitur, et solum si notas, est electio “ictus ad onerandum” (clavis `vitrina_c2l`).
- Hospes contactus, solum cum “Ostende” premis: `www.facebook.com` (iframe moduli). Meta inscriptionem tuam IP, data navigatri tui et URL visum accipit, et crustula in iframe ponere potest, secundum suas normas. Referrer missus ad originem limitatur (`strict-origin-when-cross-origin`).
- Pagina normam CSP (`meta http-equiv`) habet, quae frames tantum ad `facebook.com` permittit; scriptum eius proprium per hash SHA-256 auctoratur (sine `'unsafe-inline'` in `script-src`); nulla scripta vel res externa habet. Onus verum moduli Meta ex ambitu evolutionis (sine aditu ad rete) probari non potuit.
- Nulla analytica; applicatio data nusquam alio mittit. Nullas permissiones navigatri petit.

## Limites et monita

- Moduli iframe numquam tessera a te postulaverunt; seorsum, Meta die 15 Iunii 2026 aditum sine tessera ad API oEmbed nuntiavit (Vitrina eis non utitur) — secundum diarium programmatorum Meta tempore scripturae; documentationem officialem inspice.
- Meta Platform Terms valent; modulis ad ostendendum tantum utere.
- Facebook authenticationem postulare vel quaedam contenta ostendere recusare potest; quod vides a Meta pendet, non ab applicatione.
- Nuntia e Coetibus/Eventis publicis notantur “non officialiter a Meta confirmata”.
- Elementa inserta per `sandbox` non segregantur (probari non potuit quomodo moduli Meta in sandbox operentur).

## Localiter / sine rete currere

`index.html` deporta et in navigatro aperi. Sine interreti interfacies oneratur, sed elementa inserta non ostenduntur.

## Licentia

MIT — vide fasciculum LICENSE (README antea licentiam non declaratam esse dicebat, quamvis fasciculus in repositorio exstet).

## Auctor

Alexio — Alexandru-Ionuț Chiuță, contactus: alexio@trom.tf

## Summarium

Vitrina (“Armarium vitreum”) est pagina in uno fasciculo, quae paginas, nuntia et vidiographa publica Facebook per iframe officiales Social Plugins Meta ostendit, sine ratione necessaria, octo linguis. URL validatur (solum facebook.com / fb.watch / fb.com, sine documentis aditus). Nihil servatur, nulla analytica, sed Meta contentum directe onerat, itaque inscriptionem tuam IP et URL quod spectas videt: sine ratione non idem est ac sine vestigatione. Licentia: MIT, vide LICENSE.

## Fontes die 11.10.2026 comprobati

- Nuntius Meta diei 15 Iunii 2026 de aditu sine tessera ad API oEmbed: https://developers.facebook.com/blog/post/2026/06/15/tokenless-access-to-meta-oembed-apis/ (exsistentia nuntii confirmata; Vitrina oEmbed non utitur).

## Historia / Index mutationum

### 2.1.0 — 2026-10-27
- Modus facultativus “ictus ad onerandum”, lineae status/sine rete, `CHANGELOG.md`. Antea: v2.0.0.

### 1.2.5 — 2026-10-23
- Textus insertus continens e.g. `https://evilfacebook.com/foo` iam `facebook.com/foo` non onerat (URL nunc tantum sumitur cum `facebook.com`/`fb.watch`/`fb.com` totum nomen hospitis est).
- In tabulis tactilibus (`pointer: coarse`) selector linguae, bullae et tituli historiae scopum tactus 44 px habent.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: scopi tactus et magnitudo textus minima

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 cum 600 000 iterationibus, tutela contra clickjacking.

### 1.2.1 — 2026-10-22
- Detectio defectus insertionis: si quadrum Meta intra 12 secunda onus non nuntiat, nuntius apparet (impedimentum, pagina non publica vel nullum responsum) cum nexu directo ad facebook.com.
- Mobile: nullus textus infra 12 px et scopi tactus saltem 24 px (WCAG 2.5.8).

- 1.1.0 — 2026-10-14: Exemplar subsidiarium et notatio datorum (fff-kit).

- 1.0.0 — 2026-10-12: versio et dies ultimae renovationis in applicatione ostenduntur
- **11 Octobris 2026** (circuitus 7) — `script-src` per hash pro `'unsafe-inline'`; `@pagename` acceptum; post URL invalidum/vacuum vitrina vacuatur (nullus titulus vetus); vicarius renovatus septem linguis; probatum (0 errores, axe 0 violationes in 1280×800 et 360×740).
- **11 Octobris 2026** — bullae “exscribe codicem iframe” et “exscribe nexum Vitrinae” (praeimpletio per `#u=`, sine onere automatico), extractio URL e textu inserto et remotio parametrorum vestigandi; textus septem linguis; probatum (0 errores JS, axe-core 0 violationes in 1280×800 et 360×740).
- **11 Octobris 2026** — contentum paginae nunc in signo `<main>` (header / main / footer) involvitur, ita ut axe-core 0 violationes det in 1280×800 et 360×740; README cum fasciculo LICENSE exstante concordatum; comprobatum ostensionem elementi inserti iframe construere et nullos errores JS apparere. Applicatio numerum versionis non habebat.
