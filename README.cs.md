# Vitrina

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.3.3 · **Poslední aktualizace:** 22. listopadu 2026

**Stav:** stabilní. **Offline:** ne — obsah se načítá od společnosti Meta (facebook.com), když stisknete „Display“; rozhraní, generování kódu iframe/dvou kliků a historie fungují bez internetu.

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Deutsch, Magyar**

Zobrazuje veřejné stránky, příspěvky a videa na Facebooku v jediném souboru HTML prostřednictvím oficiálních modulů Mety (Social Plugins), bez účtu, v 8 jazycích.

**Živá aplikace:** https://chiuta.github.io/Vitrina/

![Snímek obrazovky](screenshot.en.png)

## Co to je

Vložíte URL už veřejné stránky na Facebooku a aplikace vytvoří `<iframe>` mířící na `plugins/page.php`, `plugins/post.php` nebo `plugins/video.php` na `www.facebook.com`. Rozhraní: rumunsky, anglicky, francouzsky, italsky, španělsky, portugalsky, německy, maďarsky. Je to osobní, neoficiální projekt, nijak nesouvisející s Metou.

## Funkce

- Automatické rozpoznání typu (stránka / příspěvek / video, včetně reelů) nebo ruční volba.
- Volba šířky (Compact 340, Standard 500, Wide 620) a výšky (500, 700, 900); šířka se přizpůsobí úzkým obrazovkám a Page Plugin je omezen na 500.
- Ověření URL: pouze `facebook.com`, `fb.watch`, `fb.com` (s předponami `www.`/`m.`/`web.`), `http(s)`, bez uživatelského jména/hesla v URL; domény jako `facebook.com.evil.tld` nebo `facebook.com@evil.tld` jsou odmítnuty (ověřeno automatizovaným testem).
- Výslovná zpráva pro Skupiny, Události a Marketplace (pro jejich časovou osu neexistuje oficiální modul).
- Historie posledních 8 zobrazení, uchovávaná pouze v paměti karty; štítek s typem, zdrojem a časem a odkaz „open on facebook.com“ (`rel="noopener noreferrer"`).
- Změna jazyka nenačte vložený obsah znovu.
- **Jména s @:** `@pagename` se přijímá jako zkratka pro `https://www.facebook.com/pagename`.
- Po neplatné nebo prázdné URL se výloha vyprázdní, takže štítek (typ/zdroj) již nezůstává z předchozího zobrazení.
- **Kopírování kódu iframe:** po zobrazení tlačítko vloží do schránky kód `<iframe>` připravený k vložení na váš vlastní web (funguje i bez sítě).
- **Odkaz Vitrina:** „copy the Vitrina link“ vytvoří odkaz s `#u=…` (URL, typ, šířka, výška). Po otevření odkaz pouze **předvyplní** pole; od Mety se nic nenačte, dokud nestisknete „Display“. Část za `#` se nikam na server neodesílá.
- **Tolerantní vkládání:** pokud vložíte celý text (např. sdílenou zprávu), vyextrahuje se první URL z facebook.com / fb.watch / fb.com; sledovací parametry (`fbclid`, `mibextid`, `utm_*` atd.) se před zobrazením z URL odstraní.
- **Vložení na dva kliky (2.0.0):** „two-click code“ vygeneruje zástupný prvek (upozornění na soukromí + tlačítko), který nekontaktuje Metu, dokud návštěvník vašeho webu nesouhlasí; teprve poté se vytvoří iframe. „Test the placeholder“ jej zobrazí před zveřejněním a „copy the whole history“ zkopíruje kódy všech položek historie.
- **Kliknutí pro načtení (2.1.0, volitelné):** zaškrtněte „Ask before contacting Meta (click to load)“. Stisknutí „Display“ pak zobrazí pouze zástupný prvek s URL a upozornění, co by Meta obdržela (vaši IP adresu, údaje o prohlížeči, otevřenou URL); **na facebook.com nejde žádný požadavek**, dokud nestisknete „Load from Meta“. Ve výchozím stavu je vypnuto (stisknutí „Display“ už bylo výslovným úkonem); od 2.2.0 se při zaškrtnutí volba zapamatuje v tomto prohlížeči (`localStorage`, klíč `vitrina_c2l`; pokud je úložiště zablokováno, platí jen pro relaci). Není to totéž jako *kód* na dva kliky pro váš vlastní web, který dělá ekvivalent pro vaše návštěvníky.

## Jak používat

1. Zkopírujte URL veřejné stránky, příspěvku nebo videa na Facebooku.
2. Vložte ji do pole „Facebook URL“ a stiskněte „Display“.
3. Volitelně před zobrazením zvolte typ, šířku a výšku.
4. Chcete-li URL zobrazit znovu, klikněte na ni v části „Viewed in this session“.
5. „empty the display case“ zobrazení vymaže.
6. Pokud výloha zůstane prázdná, může zobrazení odmítnout blokovač reklam nebo Meta (například vyžadováním ověření); použijte odkaz „open on facebook.com“.

## Soukromí a síť

**Žádný účet ≠ žádné sledování.**

- Úložiště: nepoužívají se cookies, `sessionStorage` ani IndexedDB; historie žije jen v paměti karty. Jediné, co se zapisuje do `localStorage`, a to pouze pokud to zaškrtnete, je volba „click to load“ (klíč `vitrina_c2l`).
- Kontaktovaný server, pouze když stisknete „Display“: `www.facebook.com` (iframe modulu). Meta obdrží vaši IP adresu, údaje o vašem prohlížeči a zobrazovanou URL a podle svých zásad může v iframe nastavit cookies. Odesílaný Referrer je omezen na původ (`strict-origin-when-cross-origin`).
- Stránka má politiku CSP (`meta http-equiv`), která povoluje rámce pouze na `facebook.com`; její vlastní skript je povolen hashem SHA-256 (bez `'unsafe-inline'` v `script-src`); nemá žádné externí skripty ani zdroje. Skutečné načítání modulů Mety nebylo možné otestovat z vývojového prostředí (bez přístupu k síti).
- Žádná analytika; aplikace neposílá data nikam jinam. Nežádá o oprávnění prohlížeče.

## Omezení a upozornění

- Moduly iframe od vás nikdy nevyžadovaly token; samostatně Meta 15. června 2026 oznámila přístup k rozhraním oEmbed API bez tokenu (Vitrina je nepoužívá) — podle vývojářského blogu Mety v době psaní; ověřte si oficiální dokumentaci.
- Platí Meta Platform Terms; moduly používejte pouze k zobrazení.
- Facebook může vyžadovat ověření nebo odmítnout zobrazit některý obsah; co vidíte, závisí na Metě, nikoli na aplikaci.
- Příspěvky z veřejných Skupin/Událostí jsou označeny „not officially confirmed by Meta“.
- Vložené prvky nejsou izolovány pomocí `sandbox` (nebylo možné otestovat, jak moduly Mety fungují v sandboxu).

## Spuštění lokálně / offline

Stáhněte `index.html` a otevřete jej v prohlížeči. Bez internetu se rozhraní načte, ale vložené prvky se nezobrazí.

## Licence

MIT — viz soubor LICENSE (README dříve uvádělo, že licence není deklarována, ačkoli soubor v repozitáři existuje).

## Autor

Alexio — Alexandru-Ionuț Chiuță, kontakt: alexio@trom.tf

## Shrnutí

Vitrina („Výloha“) je jednosouborová stránka, která zobrazuje veřejné stránky, příspěvky a videa na Facebooku prostřednictvím oficiálních iframe Social Plugins od Mety, bez nutnosti účtu, v 8 jazycích. URL se ověřuje (pouze facebook.com / fb.watch / fb.com, bez přihlašovacích údajů). Nic se neukládá, žádná analytika, ale Meta načítá obsah přímo, takže vidí vaši IP adresu a URL, kterou si prohlížíte: žádný účet neznamená žádné sledování. Licence: MIT, viz LICENSE.

## Zdroje ověřené 11. 10. 2026

- Oznámení Mety z 15. června 2026 o přístupu k oEmbed API bez tokenu: https://developers.facebook.com/blog/post/2026/06/15/tokenless-access-to-meta-oembed-apis/ (existence oznámení potvrzena; Vitrina oEmbed nepoužívá).

## Historie / Seznam změn

### 2.1.0 — 2026-10-27
- Volitelný režim „click to load“, řádky stavu/offline, `CHANGELOG.md`. Dříve: v2.0.0.

### 1.2.5 — 2026-10-23
- Vložený text obsahující např. `https://evilfacebook.com/foo` již nenačte `facebook.com/foo` (URL se nyní bere pouze tehdy, když je `facebook.com`/`fb.watch`/`fb.com` celým názvem hostitele).
- Na dotykových obrazovkách (`pointer: coarse`) mají volba jazyka, tlačítka a štítky historie dotykovou plochu 44 px.

### 1.2.3 — 2026-10-22
- fff-kit 1.1.4: dotykové plochy a minimální velikost textu

### 1.2.2 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 s 600 000 iteracemi, ochrana proti clickjackingu.

### 1.2.1 — 2026-10-22
- Detekce selhání vložení: pokud rámec Mety nenahlásí načtení do 12 sekund, zobrazí se zpráva (blokovač, neveřejná stránka nebo žádná odpověď) s přímým odkazem na facebook.com.
- Mobilní zařízení: žádný text pod 12 px a dotykové plochy alespoň 24 px (WCAG 2.5.8).

- 1.1.0 — 2026-10-14: Záloha a označování dat (fff-kit).

- 1.0.0 — 2026-10-12: verze a datum poslední aktualizace se zobrazují v aplikaci
- **11. října 2026** (kolo 7) — `script-src` na hashi místo `'unsafe-inline'`; přijímá se `@pagename`; po neplatné/prázdné URL se výloha vyprázdní (žádný zastaralý štítek); zástupný prvek aktualizován v 7 jazycích; otestováno (0 chyb, axe 0 porušení při 1280×800 a 360×740).
- **11. října 2026** — tlačítka „copy iframe code“ a „copy the Vitrina link“ (předvyplnění přes `#u=`, bez automatického načítání), extrakce URL z vloženého textu a odstranění sledovacích parametrů; texty v 7 jazycích; otestováno (0 chyb JS, axe-core 0 porušení při 1280×800 a 360×740).
- **11. října 2026** — obsah stránky je nyní zabalen do landmarku `<main>` (header / main / footer), takže axe-core hlásí 0 porušení při 1280×800 a 360×740; README sladěno s existujícím souborem LICENSE; ověřeno, že zobrazení vložení vytvoří iframe a že se neobjevují chyby JS. Aplikace neměla číslo verze.
