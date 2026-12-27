# Jurnal de modificări

Format SemVer (MAJOR.MINOR.PATCH).

## 2.4.2 — 2026-12-27

- fff-kit 1.8.5: bara de zoom nu mai acoperă controale; anularea importului și sincronizarea nu mai pierd date.

## 2.4.1 — 2026-12-27

- «Șterge datele aplicației» golește acum și istoricul (instantaneele locale): la ștergerea cu reîncărcare, datele șterse rămâneau în „mașina timpului” (fff-kit 1.8.4). Dacă ai șters datele înainte de această versiune, apasă butonul încă o dată.

## 2.4.0 — 2026-12-26

- Actualizare automată v2: bara „Este disponibilă o versiune nouă” apare în cele 8 limbi ale interfeței, versiunea nouă se caută la deschidere și la revenirea în filă, iar orice republicare a paginii (nu doar schimbarea numărului de versiune) e detectată; pagina se reîncarcă doar după „Actualizează”.

## 2.3.4 — 2026-11-30

fff-kit 1.8.2 + fff-texturi 1.2.0: bara de distribuire strânsă implicit pe orice ecran; «Buy Me a Coffee» apare după câteva minute de utilizare activă, fără să acopere alte elemente; contrast garantat (WCAG) pentru textul de pe texturile fractale.

## 2.3.3 — 2026-11-20

- La 320 px, în spaniolă și portugheză, controlul „Tip conținut” (patru butoane) depășea ecranul (334 și 331 > 320 px) și pagina derula orizontal; acum controalele segmentate trec pe două rânduri când nu încap (constatat de bateria adversarială din 19 noiembrie 2026; verificat după: 320 px, fără derulare orizontală, în toate cele 8 limbi)

## 2.3.2 — 2026-11-17

- Compatibilitate cu browsere mai vechi (Chrome/Edge 55+, Firefox 52+, Safari 10.1+/iOS 10.3+): kitul 1.8.0 aduce stratul de compatibilitate (rezerve pentru API-urile care lipsesc în motoarele vechi), iar sintaxa JavaScript mai nouă decât ES2017 a fost înlocuită cu forme echivalente acolo unde exista; expresiile regulate noi și `import()` trec prin rezerve. Fără modificări de funcționalitate intenționate. Verificat cu parser ES2017 și într-un motor vechi simulat, nu pe dispozitive reale.

## 2.3.1 — 2026-11-15

- Nou: butoane de distribuire pe rețele sociale (vertical, pe marginea din stânga; fără scripturi externe, doar linkuri deschise la clic); bara de zoom cu lupă și „potrivire ecran” revine pe marginea din dreapta, centrată pe verticală; corectat afișarea suprapusă la zoom mare (panourile cu înălțimi în vh/vw nu mai ies din ecran).

## 2.3.0 — 2026-11-15

- Nou: accesibilitate pe toate ecranele — butonul „Aa” (mărimea textului, contrast ridicat, fără animații, text lizibil, linkuri subliniate, citire cu voce), săgeata „Înapoi sus” și „Sari la conținut”; fereastra se potrivește mereu ecranului; zoom-ul cu lupă și „potrivire ecran” stau acum pe marginea din stânga (fff-kit 1.6.0).

## 2.2.8 — 2026-11-15

- Nou: texturi fractale hiper-detaliate (fff-texturi 1.1.2) — fundalul și suprafețele mari (carduri, panouri, antete, butoane; filele și dialogurile ascunse la încărcare, când se deschid) primesc un material generat local (WebGL2, fără rețea și fără imagini), care se repetă fără cusătură; culorile aplicației rămân ale ei. Se oprește din dialogul „Transparență” sau cu `?notex=1`.

## 2.2.1 — 2026-11-02 (reîmprospătare kit)

- Nou (kit): **Sincronizare între dispozitive** (`FFF.sync`) — în dialogul «Transparență» (clic pe versiune → Copie de siguranță): conectezi două dispozitive direct (WebRTC, cod/QR, fără server și fără cont) și își schimbă datele aplicației; cea mai recentă valoare câștigă, secretele (chei API, parole) nu se trimit, ștergerile nu se propagă. Aplicarea trece prin importul kitului (confirmare, chei permise, rollback).
- Nou (kit): **Istoric local — «mașina timpului»** (`FFF.history`) — instantanee automate ale datelor (IndexedDB, fără secrete), diferență față de starea curentă și restaurare reversibilă; «Șterge datele aplicației» șterge și istoricul.
- Module adăugate: `qr`, `p2p`, `sync`, `history` (+~140 KB). Versiunea aplicației nu se schimbă.

## 2.2.1 — 2026-10-31

Doar interfață (accesibilitate pe telefon, 360×740): casetele de bifare mai mici de 24 px → 24 px (WCAG 2.5.8). Fără alte schimbări de comportament.

## 2.2.0 — 2026-10-27

Anterior: v2.1.0.

- Nou: alegerea „clic pentru încărcare” se poate reține între vizite. Cheia `vitrina_c2l` din `localStorage` (valoare `1` doar când e bifat; debifarea o șterge); toate accesările sunt în try/catch, deci cu stocarea blocată aplicația merge, iar modul funcționează pe durata sesiunii. **Oprit implicit** (prima vizită nu contactează nimic suplimentar față de înainte); eticheta spune acum „(se reține în acest browser)” în 8 limbi (RO/EN scrise, restul traducere automată). Cu modul reținut și un URL în adresă (#), pagina nu contactează Meta până la „Încarcă de la Meta”.
- README (8 limbi): rândul despre stocare actualizat (fără cookie-uri/sessionStorage/IndexedDB; singura excepție este această alegere). Celelalte 6 limbi: traducere automată.
- Teste: `tests/c2l-persist.test.mjs` nou (11 verificări: implicit oprit, scriere/ștergere cheie, persistență la reîncărcare, nicio cerere către facebook.com, localStorage blocat, valoare preexistentă); `click-to-load` 8/8 și `two-click` 24/24 trec.
- Neimplementat: pornirea implicită a modului (decizie de proprietar: schimbă comportamentul existent); testarea iframe-urilor Meta reale după clic (testele folosesc rețea simulată).

## 2.1.0 — 2026-10-27

Anterior: v2.0.0.

- Nou: mod opțional „clic pentru încărcare” (casetă bifabilă, 8 limbi): după „Afișează” apare un substituent și nu se contactează Meta până la „Încarcă de la Meta”. Oprit implicit, nu se reține.
- Documentație: descrierea modului, linii Stare/Offline.
- Nu s-a făcut: modul nu e pornit implicit și nu se reține între sesiuni (decizie de păstrat comportamentul existent; de decis de proprietar).
