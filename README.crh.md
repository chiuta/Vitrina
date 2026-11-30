# Vitrina

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.3.3 · **Soñki yañartma:** 2026-11-22

**Vaziyet:** sabit. **Oflayn:** yoq — mazmun “Display” tuymesine basqanıñızda Meta'dan (facebook.com) yüklenir; interfeys, iframe/eki basuvlı kod yaratuvı ve tarih internetsiz işleydi.

Interfeys tilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Umumiy Facebook sahifelerini, paylaşımlarnı ve videolarnı bir HTML dosyasında, Meta'nıñ resmiy modulleri (Social Plugins) vastasınen, hesapsız, 8 tilde köstere.

**Canlı ilova:** https://chiuta.github.io/Vitrina/

![Screenshot](screenshot.en.png)

## Bu nedir

Evelden umumiy olğan bir Facebook URL'sini yapıştırasıñız; ilova `www.facebook.com` adresindeki `plugins/page.php`, `plugins/post.php` yaki `plugins/video.php` sahifesine köstergen bir `<iframe>` yasay. Interfeys: romen, ingliz, fransuz, italyan, ispan, portugal, alman, macar tillerinde. Bu şahsiy, resmiy olmağan bir proyekttir; Meta ile bağı yoqtır.

## Imkânlar

- Turni avtomatik añlav (sahife / paylaşım / video, reels de dail) yaki qolnen saylav.
- Eni (Compact 340, Standard 500, Wide 620) ve yükseklik (500, 700, 900) sayluvı; eni dar ekranlarğa uyğunlaşa, Page Plugin ise 500 ile çekleniptir.
- URL tekşerüvi: faqat `facebook.com`, `fb.watch`, `fb.com` (`www.`/`m.`/`web.` ögünden), `http(s)`, URL'de qullanıcı ismi/parol yoq; `facebook.com.evil.tld` yaki `facebook.com@evil.tld` kibi domenler red etile (avtomatik sınavnen tasdıqlandı).
- Gruplar, Vaqialar ve Marketplace içün açıq haber (olarnıñ zaman çizgisi içün resmiy modul yoqtır).
- Soñki 8 körüvniñ tarihi, faqat sekmeniñ hafızasında saqlana; tür, menba ve vaqıtnen bir etiket, ve “facebook.com'da aç” bağı (`rel="noopener noreferrer"`).
- Tilni deñiştirmek ekilgen mazmunnı qaytadan yüklemey.
- **@ ismleri:** `@pagename` `https://www.facebook.com/pagename` içün qısqartma olaraq qabul etile.
- Yañlış yaki boş URL'den soñ vitrina temizlene, boylece etiket (tür/menba) evelki köstermeden qalmay.
- **iframe kodunı köçür:** köstermeden soñ bir tuymece, öz saytıñızğa yapıştırmağa azır `<iframe>` kodunı panoğa qoya (ağsız da işley).
- **Vitrina bağı:** “Vitrina bağını köçür” `#u=…` ile bir bağ yasay (URL, tür, eni, yükseklik). Açılğanda bağ faqat alanlarnı **evelden toldıra**; “Display” tuymesine basmağanıñızğa qadar Meta'dan hiç bir şey yüklenmey. `#` işaretinden soñki qısım hiç bir serverge yollanmay.
- **Toleranslı yapıştırma:** bütün bir metin yapıştırsañız (meselâ, paylaşuv haberi), ilk facebook.com / fb.watch / fb.com URL'si çıqarıla; izlev parametrleri (`fbclid`, `mibextid`, `utm_*` ve ilâh.) köstermeden evel URL'den çıqarıla.
- **Eki basuvlı ekleme (2.0.0):** “eki basuvlı kod”, saytıñıznıñ ziyaretçisi razı olmağanğa qadar Meta ile alâqağa kirmegen bir yer tutqıç (mahremiyet haberi + tuymece) yasay; iframe ancaq ondan soñ yaratıla. “Yer tutqıçnı sına” neşir etmezden evel ön köstermesini bere, “bütün tarihni köçür” ise tarihtaki er unsurnıñ kodunı köçüre.
- **Basıp yükle (2.1.0, ihtiyariy):** “Meta ile alâqağa kirmezden evel sora (click to load)” saylavını işaretleñiz. O vaqıt “Display” faqat URL'ni ve Meta'nıñ neler alğanını añlatqan bir haberni (IP adresiñiz, brauzer malümatları, açqan URL'ñiz) ihtiva etken yer tutqıçnı köstere; “Load from Meta” tuymesine basmağanıñızğa qadar **facebook.com'ğa hiç bir talap barmay**. Kelişim boyunca sönük (“Display” tuymesine basmaq evelden de açıq bir areket edi); 2.2.0'dan berli, işaretlesañız, saylav bu brauzerde ketmey (`localStorage`, `vitrina_c2l` açqıçı; saqlama bloklanğan olsa, faqat seans içün). Öz saytıñız içün olğan eki basuvlı *kod* ile aynı degildir; o, ziyaretçileriñiz içün muadilini yapa.

## Nasıl qullanılır

1. Umumiy bir Facebook sahifesiniñ, paylaşımınıñ yaki videosınıñ URL'sini köçürüñiz.
2. “Facebook URL” alanına yapıştırıñız ve “Display” tuymesine basıñız.
3. Ister olsañız, köstermeden evel türni, eni ve yüksekligini sayłañız.
4. Bir URL'ni yañıdan köstermek içün, “Viewed in this session” altında oña basıñız.
5. “empty the display case” vitrinanı temizley.
6. Vitrina boş qalsa, reklâma bloklayıcı yaki Meta köstermeni red etken ola bilir (meselâ, kimlik tasdıqlavını talap etip); “facebook.com'da aç” bağından faydalanıñız.

## Mahremiyet ve ağ

**Hesap yoq ≠ izlev yoq.**

- Saqlama: çerezler, `sessionStorage` ve IndexedDB qullanılmay; tarih faqat sekmeniñ hafızasında yaşay. `localStorage`'ğa yazılğan birden-bir şey, o da faqat işaretlesañız, “click to load” saylavıdır (`vitrina_c2l` açqıçı).
- Alâqağa kirilgen host, faqat “Display” tuymesine basqanıñızda: `www.facebook.com` (modulniñ iframe'i). Meta, siyasetlerine köre, IP adresiñizni, brauzer malümatlarıñıznı ve körüngen URL'ni ala ve iframe içinde çerezler qoya bile. Yollanğan Referrer menbağa çekleniptir (`strict-origin-when-cross-origin`).
- Sahifede faqat `facebook.com`'ğa çerçivelerge izin bergen bir CSP siyaseti (`meta http-equiv`) bar; öz skripti SHA-256 hash ile vekâletlendirilgen (`script-src` içinde `'unsafe-inline'` yoq); tış skriptler yaki resurslar yoq. Meta modullerinıñ aqiqiy yüklenüvi inkişaf muitinden sınalıp olmadı (ağğa kirim yoq).
- Analitika yoq; ilova malümatnı başqa ere yollamay. Hiç bir brauzer izni sorağmay.

## Çeklemeler ve ihtarlar

- iframe modulleri sizden asla token talap etmedi; ayrıca, Meta 2026 senesi 15 iyunde oEmbed API'lerine tokensiz kirimni ilân etti (Vitrina olarnı qullanmay) — yazğan vaqıtta Meta'nıñ inkişafçılar blogına köre; resmiy hüccetlerni tekşeriñiz.
- Meta Platform Terms ğaybet etile; modullerni faqat köstermek içün qullanıñız.
- Facebook kimlik tasdıqlavını talap etip yaki bazı mazmunnıñ köstermesini red etip bile; körgenleriñiz ilovağa degil, Meta'ğa bağlıdır.
- Umumiy Gruplardan/Vaqialardan paylaşımlar “Meta tarafından resmen tasdıqlanmağan” olaraq işaretlene.
- Eklemeler `sandbox` ile izolâ etilmegen (Meta modulleriniñ sandbox içinde nasıl işlegeni sınalıp olmadı).

## Mahalliy olaraq / oflayn çalıştırma

`index.html` dosyasını yükleñiz ve brauzerde açıñız. Internetsiz interfeys yüklene, amma eklemeler köstermeylerdir.

## Lisenziya

MIT — LICENSE dosyasına baqıñız (README evelden lisenziyanıñ añlatılmağanını aytqan edi, amma dosya repozitoriyde bar).

## Müellif

Alexio — Alexandru-Ionuț Chiuță, alâqa: alexio@trom.tf

## Hulâsa

Vitrina (“Vitrina”) umumiy Facebook sahifelerini, paylaşımlarnı ve videolarnı Meta'nıñ resmiy Social Plugins iframe'leri vastasınen, hesap lâzim olmadan, 8 tilde köstergen bir dosyalı sahifedir. URL tekşerile (faqat facebook.com / fb.watch / fb.com, kimlik malümatı yoq). Hiç bir şey saqlanmay, analitika yoq, amma mazmunnı Meta doğrudan yükley, şunıñ içün IP adresiñizni ve baqqan URL'ñizni kördir: hesapsızlıq izlevsizlik demek degildir. Lisenziya: MIT, LICENSE'a baqıñız.

## 11.10.2026 tarihinde tekşerilgen menbalar

- Meta'nıñ oEmbed API'lerine tokensiz kirim aqqında 2026 senesi 15 iyun tarihli ilânı: https://developers.facebook.com/blog/post/2026/06/15/tokenless-access-to-meta-oembed-apis/ (ilânnıñ bar olğanı tasdıqlandı; Vitrina oEmbed qullanmay).

## Tarih / Deñişiklikler jurnalı

### 2.1.0 — 2026-10-27
- Ihtiyariy “click to load” rejimi, vaziyet/oflayn satırları, `CHANGELOG.md`. Evelki: v2.0.0.

### 1.2.5 — 2026-10-23
- Meselâ `https://evilfacebook.com/foo` ihtiva etken yapıştırılğan metin endi `facebook.com/foo` adresini yüklemey (URL faqat `facebook.com`/`fb.watch`/`fb.com` bütün bir host ismi olğanda alına).
- Sezgi ekranlarında (`pointer: coarse`) til sayluvı, tuymeler ve tarih etiketleri 44 px sezgi maqsadına maliktir.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: sezgi maqsatları ve eñ kiçik metin ölçüsi

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 tekrarlav, clickjacking'ge qarşı qorçalav.

### 1.2.1 — 2026-10-22
- Ekleme muvaffaqiyetsizligini añlav: Meta çerçivesi 12 saniye içinde yüklenüvni bildirmese, doğrudan facebook.com bağı olğan bir haber (bloklayıcı, umumiy olmağan sahife yaki cevap yoq) peyda ola.
- Mobil: 12 px'ten kiçik metin yoq ve sezgi maqsatları eñ az 24 px (WCAG 2.5.8).

- 1.1.0 — 2026-10-14: Yedek ve malümat etiketlemesi (fff-kit).

- 1.0.0 — 2026-10-12: versiya ve soñki yañartma tarihi ilovada kösterile
- **11 oktyabr 2026** (7-nci tur) — `'unsafe-inline'` yerine hash üzerinden `script-src`; `@pagename` qabul etile; yañlış/boş URL'den soñ vitrina temizlene (eskirgen etiket yoq); yer tutqıç 7 tilde yañartıldı; sınaldı (0 hata, 1280×800 ve 360×740'ta axe 0 bozuluv).
- **11 oktyabr 2026** — “iframe kodunı köçür” ve “Vitrina bağını köçür” tuymeleri (`#u=` ile evelden toldıruv, avtomatik yüklenüv yoq), yapıştırılğan metinden URL çıqaruv ve izlev parametrlerini çıqaruv; 7 tilde metinler; sınaldı (0 JS hata, 1280×800 ve 360×740'ta axe-core 0 bozuluv).
- **11 oktyabr 2026** — sahife mazmunı endi bir `<main>` işaret noqtasına sarıldı (header / main / footer), şunıñ içün axe-core 1280×800 ve 360×740'ta 0 bozuluv bere; README mevcut LICENSE dosyasınen tenkleştirildi; bir eklemeniñ köstermesi iframe yasağanı ve JS hataları çıqmağanı tekşerildi. Ilovanıñ versiya nomeri yoq edi.
