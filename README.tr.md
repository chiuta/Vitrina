# Vitrina

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.3.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı. **Çevrimdışı:** hayır — “Display” düğmesine bastığınızda içerik Meta'dan (facebook.com) yüklenir; arayüz, iframe/iki tıklamalı kod üretimi ve geçmiş internet olmadan çalışır.

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Herkese açık Facebook sayfalarını, gönderilerini ve videolarını tek bir HTML dosyasında, Meta'nın resmî modülleri (Social Plugins) aracılığıyla, hesap olmadan, 8 dilde görüntüler.

**Canlı uygulama:** https://chiuta.github.io/Vitrina/

![Screenshot](screenshot.en.png)

## Nedir

Zaten herkese açık olan bir Facebook URL'sini yapıştırırsınız; uygulama `www.facebook.com` üzerindeki `plugins/page.php`, `plugins/post.php` veya `plugins/video.php` adresine işaret eden bir `<iframe>` oluşturur. Arayüz: Rumence, İngilizce, Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca, Macarca. Kişisel, resmî olmayan bir projedir; Meta ile ilgisi yoktur.

## Özellikler

- Otomatik tür algılama (sayfa / gönderi / video, reels dahil) veya elle seçim.
- Genişlik (Compact 340, Standard 500, Wide 620) ve yükseklik (500, 700, 900) seçimi; genişlik dar ekranlara uyum sağlar, Page Plugin ise 500 ile sınırlıdır.
- URL doğrulaması: yalnızca `facebook.com`, `fb.watch`, `fb.com` (`www.`/`m.`/`web.` önekleriyle), `http(s)`, URL'de kullanıcı adı/parola yok; `facebook.com.evil.tld` veya `facebook.com@evil.tld` gibi alan adları reddedilir (otomatik bir testle doğrulandı).
- Gruplar, Etkinlikler ve Marketplace için açık bir mesaj (zaman akışları için resmî bir modül yoktur).
- Son 8 görüntülemenin geçmişi, yalnızca sekmenin belleğinde tutulur; tür, kaynak ve zamanı içeren bir etiket ve bir “facebook.com'da aç” bağlantısı (`rel="noopener noreferrer"`).
- Dili değiştirmek gömülü içeriği yeniden yüklemez.
- **@ adları:** `@pagename`, `https://www.facebook.com/pagename` için kısaltma olarak kabul edilir.
- Geçersiz veya boş bir URL'den sonra vitrin temizlenir; böylece etiket (tür/kaynak) önceki görüntülemeden artık kalmaz.
- **iframe kodunu kopyala:** görüntülemeden sonra bir düğme, kendi sitenize yapıştırmaya hazır `<iframe>` kodunu panoya koyar (ağ olmadan da çalışır).
- **Vitrina bağlantısı:** “Vitrina bağlantısını kopyala”, `#u=…` içeren bir bağlantı üretir (URL, tür, genişlik, yükseklik). Açıldığında bağlantı yalnızca alanları **önceden doldurur**; “Display” düğmesine basana kadar Meta'dan hiçbir şey yüklenmez. `#` işaretinden sonraki kısım hiçbir sunucuya gönderilmez.
- **Hoşgörülü yapıştırma:** bütün bir metni (ör. bir paylaşım mesajını) yapıştırırsanız, ilk facebook.com / fb.watch / fb.com URL'si ayıklanır; izleme parametreleri (`fbclid`, `mibextid`, `utm_*` vb.) görüntülemeden önce URL'den kaldırılır.
- **İki tıklamalı gömme (2.0.0):** “iki tıklamalı kod”, sitenizin ziyaretçisi kabul edene kadar Meta ile iletişim kurmayan bir yer tutucu (gizlilik bildirimi + düğme) üretir; iframe ancak o zaman oluşturulur. “Yer tutucuyu dene” yayımlamadan önce önizleme sunar, “tüm geçmişi kopyala” ise geçmişteki her öğenin kodunu kopyalar.
- **Tıklayarak yükle (2.1.0, isteğe bağlı):** “Meta ile iletişim kurmadan önce sor (click to load)” seçeneğini işaretleyin. Bu durumda “Display” düğmesi yalnızca URL'yi ve Meta'nın neler alacağına dair bir bildirimi (IP adresiniz, tarayıcı verileriniz, açtığınız URL) içeren bir yer tutucu gösterir; “Load from Meta” düğmesine basana kadar **facebook.com'a hiçbir istek gitmez**. Varsayılan olarak kapalıdır (“Display” düğmesine basmak zaten açık bir eylemdi); 2.2.0'dan beri, işaretlerseniz bu seçim bu tarayıcıda hatırlanır (`localStorage`, `vitrina_c2l` anahtarı; depolama engelliyse yalnızca oturum için geçerlidir). Kendi siteniz için olan iki tıklamalı *kod* ile aynı şey değildir; o, ziyaretçileriniz için eşdeğerini yapar.

## Nasıl kullanılır

1. Herkese açık bir Facebook sayfasının, gönderisinin veya videosunun URL'sini kopyalayın.
2. “Facebook URL” alanına yapıştırın ve “Display” düğmesine basın.
3. İsterseniz görüntülemeden önce türü, genişliği ve yüksekliği seçin.
4. Bir URL'yi yeniden görüntülemek için “Viewed in this session” altında ona tıklayın.
5. “empty the display case” vitrini temizler.
6. Vitrin boş kalırsa, bir reklam engelleyici veya Meta görüntülemeyi reddetmiş olabilir (örneğin kimlik doğrulama isteyerek); “facebook.com'da aç” bağlantısını kullanın.

## Gizlilik ve ağ

**Hesap yok ≠ izleme yok.**

- Depolama: çerezler, `sessionStorage` ve IndexedDB kullanılmaz; geçmiş yalnızca sekmenin belleğinde yaşar. `localStorage`'a yazılan tek şey, o da yalnızca işaretlerseniz, “click to load” seçimidir (`vitrina_c2l` anahtarı).
- İletişim kurulan sunucu, yalnızca “Display” düğmesine bastığınızda: `www.facebook.com` (modülün iframe'i). Meta, politikalarına uygun olarak IP adresinizi, tarayıcı verilerinizi ve görüntülenen URL'yi alır ve iframe içinde çerez ayarlayabilir. Gönderilen Referrer kaynakla sınırlıdır (`strict-origin-when-cross-origin`).
- Sayfada yalnızca `facebook.com` için çerçevelere izin veren bir CSP politikası (`meta http-equiv`) vardır; kendi betiği bir SHA-256 özetiyle yetkilendirilir (`script-src` içinde `'unsafe-inline'` yok); harici betik veya kaynak yoktur. Meta modüllerinin gerçekten yüklenmesi geliştirme ortamından test edilemedi (ağ erişimi yok).
- Analitik yok; uygulama verileri başka hiçbir yere göndermez. Hiçbir tarayıcı izni istemez.

## Sınırlar ve uyarılar

- iframe modülleri sizden hiçbir zaman belirteç (token) istemedi; ayrıca Meta, 15 Haziran 2026'da oEmbed API'lerine belirteçsiz erişimi duyurdu (Vitrina bunları kullanmaz) — yazım sırasında Meta'nın geliştirici blogunda yazdığına göre; resmî belgeleri kontrol edin.
- Meta Platform Terms geçerlidir; modülleri yalnızca görüntüleme için kullanın.
- Facebook kimlik doğrulama isteyebilir veya bazı içeriklerin görüntülenmesini reddedebilir; gördükleriniz uygulamaya değil, Meta'ya bağlıdır.
- Herkese açık Gruplardan/Etkinliklerden gelen gönderiler “Meta tarafından resmî olarak onaylanmamıştır” şeklinde işaretlenir.
- Gömmeler `sandbox` ile yalıtılmamıştır (Meta modüllerinin bir sandbox içinde nasıl çalıştığı test edilemedi).

## Yerel olarak / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın. İnternet olmadan arayüz yüklenir, ancak gömmeler görüntülenmez.

## Lisans

MIT — LICENSE dosyasına bakın (README daha önce lisansın belirtilmediğini söylüyordu, oysa dosya depoda mevcut).

## Yazar

Alexio — Alexandru-Ionuț Chiuță, iletişim: alexio@trom.tf

## Özet

Vitrina (“Vitrin”), herkese açık Facebook sayfalarını, gönderilerini ve videolarını Meta'nın resmî Social Plugins iframe'leri aracılığıyla, hesap gerekmeden, 8 dilde gösteren tek dosyalık bir sayfadır. URL doğrulanır (yalnızca facebook.com / fb.watch / fb.com, kimlik bilgisi yok). Hiçbir şey saklanmaz, analitik yoktur; ancak içeriği doğrudan Meta yükler, dolayısıyla IP adresinizi ve görüntülediğiniz URL'yi görür: hesap olmaması, izlenmemek demek değildir. Lisans: MIT, LICENSE'a bakın.

## 11.10.2026 tarihinde doğrulanan kaynaklar

- Meta'nın oEmbed API'lerine belirteçsiz erişim hakkındaki 15 Haziran 2026 tarihli duyurusu: https://developers.facebook.com/blog/post/2026/06/15/tokenless-access-to-meta-oembed-apis/ (duyurunun varlığı doğrulandı; Vitrina oEmbed kullanmaz).

## Geçmiş / Değişiklik günlüğü

### 2.1.0 — 2026-10-27
- İsteğe bağlı “click to load” modu, durum/çevrimdışı satırları, `CHANGELOG.md`. Önceki sürüm: v2.0.0.

### 1.2.5 — 2026-10-23
- Örneğin `https://evilfacebook.com/foo` içeren yapıştırılmış bir metin artık `facebook.com/foo` adresini yüklemez (URL yalnızca `facebook.com`/`fb.watch`/`fb.com` tam bir ana makine adı olduğunda alınır).
- Dokunmatik ekranlarda (`pointer: coarse`) dil seçici, düğmeler ve geçmiş etiketleri 44 px'lik dokunma hedefine sahiptir.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: dokunma hedefleri ve en küçük metin boyutu

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 yineleme, clickjacking karşıtı koruma.

### 1.2.1 — 2026-10-22
- Gömme hatası algılama: Meta çerçevesi 12 saniye içinde yükleme bildirmezse, doğrudan facebook.com bağlantısı içeren bir mesaj (engelleyici, herkese açık olmayan sayfa veya yanıt yok) görünür.
- Mobil: 12 px'in altında metin yok ve dokunma hedefleri en az 24 px (WCAG 2.5.8).

- 1.1.0 — 2026-10-14: Yedekleme ve veri etiketleme (fff-kit).

- 1.0.0 — 2026-10-12: sürüm ve son güncelleme tarihi uygulamada görüntülenir
- **11 Ekim 2026** (7. tur) — `'unsafe-inline'` yerine özet üzerinden `script-src`; `@pagename` kabul edilir; geçersiz/boş bir URL'den sonra vitrin temizlenir (eskimiş etiket yok); yer tutucu 7 dilde güncellendi; test edildi (0 hata, 1280×800 ve 360×740'ta axe 0 ihlal).
- **11 Ekim 2026** — “iframe kodunu kopyala” ve “Vitrina bağlantısını kopyala” düğmeleri (`#u=` ile önceden doldurma, otomatik yükleme yok), yapıştırılan metinden URL ayıklama ve izleme parametrelerinin kaldırılması; 7 dilde metinler; test edildi (0 JS hatası, 1280×800 ve 360×740'ta axe-core 0 ihlal).
- **11 Ekim 2026** — sayfa içeriği artık bir `<main>` işaret noktasına sarılmıştır (header / main / footer), böylece axe-core 1280×800 ve 360×740'ta 0 ihlal verir; README mevcut LICENSE dosyasıyla uyumlu hale getirildi; bir gömmenin görüntülenmesinin iframe'i oluşturduğu ve JS hatası çıkmadığı doğrulandı. Uygulamanın bir sürüm numarası yoktu.
