# NumeroLogIA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzija:** 2.1.3 · **Posljednje ažuriranje:** 2026-11-22

**Status:** stabilna; objašnjava razliku između alata i tečaja te povezuje na Numerologie · **Izvan mreže:** potpuno (bez mrežnih zahtjeva)

Jezici sučelja: **Română, English, Français, Italiano, Español, Português (PT), Català, Deutsch, Magyar**

Pitagorejska i kaldejska numerologija s analizom ciklusa, kompatibilnošću i neobveznim AI proročištem koje radi na vašem vlastitom lokalnom modelu.

**Aplikacija uživo:** https://chiuta.github.io/NumeroLogIA/

![Snimka zaslona](screenshot.en.png)

## Što je to

NumeroLogIA izračunava numerološki „portret” iz punog rodnog imena, datuma rođenja i, po želji, vremena rođenja. Aplikacija koristi pitagorejsku numerologiju (s kaldejskom opcijom), zadržava majstorske brojeve 11/22/33 i označava karmičke dugove 13/14/16/19; izračuni se prikazuju korak po korak. Aplikacija izričito navodi da je numerologija tradicionalan simbolički sustav, ponuđen za osobno razmišljanje i kulturno istraživanje, a ne znanost.

## Značajke

- Sučelje na 9 jezika: engleski, rumunjski, talijanski, španjolski, francuski, portugalski, katalonski, njemački, mađarski.
- Prekidač sustava **Pitagora / Kaldejski**; svijetla/tamna tema (gumb ◐); **⎙** za ispis / spremanje u PDF.
- Kartice: **Profil**, **Ciklusi**, **Rešetka rođenja**, **Kalkulator imena**, **Kompatibilnost**, **Univerzalno i referenca**, **BaZi**, **Bioritam**, **AI**, **Spremljeno**.
- Gumbi u Profilu: **Otkrij portret**, **Spremi portret**, **Kopiraj poveznicu za dijeljenje**, **Primjer**, **PDF izvješće**.
- Kalkulator brojčane vrijednosti za bilo koje ime ili riječ, rašlanjen slovo po slovo (samoglasnici i suglasnici), u oba sustava, te usporedba dvaju imena (umjetnička imena, prezimena po braku, pseudonimi).
- Kompatibilnost između dviju osoba (Životni put, Izražavanje, Žudnja duše).
- Univerzalni brojevi dana i potpuna referenca brojeva.
- **Spremljeni portreti** u pregledniku, s **JSON izvozom / uvozom** (sigurnosna kopija; pri uvozu se provjeravaju ime, datum i vrijeme, duplikati se uklanjaju, najviše 50 unosa, datoteka manja od 1 MB).
- **Kopiraj sažetak** (Profil): glavni brojevi kao običan tekst, uz napomenu da numerologija nema znanstvenu potvrdu; neispravno unesen datum sada daje poruku.
- **AI proročište** (neobvezno): sinteza portreta, smjernice za danas, tumačenje kompatibilnosti i pitanja u slobodnom obliku, koja se šalju jezičnom modelu na adresi koju sami postavite (zadano: lokalni Ollama). Može popisati instalirane modele i preuzimati modele putem Ollame.

## Korisnički vodič

1. Odaberite jezik s popisa jezika i sustav (Pitagora ili Kaldejski).
2. U „Profilu” unesite puno rodno ime (dijakritici se normaliziraju), datum rođenja i, ako želite, vrijeme; pritisnite **Otkrij portret** (Enter u poljima radi isto). **Primjer** popunjava demonstracijske podatke.
3. Prođite kartice Ciklusi, Rešetka rođenja, BaZi i Bioritam za ostatak analize.
4. Za bilo koju riječ upotrijebite „Kalkulator imena”; za dvije osobe „Kompatibilnost”.
5. **Spremi portret** ga pohranjuje u karticu „Spremljeno”; **Kopiraj poveznicu za dijeljenje** stavlja ime, datum, vrijeme, jezik i sustav u poveznicu.
6. **PDF izvješće** ili **⎙** otvaraju dijalog za ispis preglednika, iz kojeg možete spremiti PDF.
7. Za karticu AI: instalirajte Ollamu (ili drugi poslužitelj kompatibilan s OpenAI-jem), pokrenite model, otvorite „Postavke”, provjerite adresu (zadano `http://localhost:11434/v1`) i model, pritisnite spremi / testiraj, zatim odaberite radnju. Ako se stranica poslužuje s web-mjesta, aplikacija vam govori da pokrenete Ollamu s `OLLAMA_ORIGINS=*` kako biste dopustili povezivanje iz preglednika.

## Odricanje od odgovornosti

Informativni/zabavni sadržaj, bez znanstvene potvrde: numerologija, BaZi, astrologija i bioritam tradicionalni su ili popularni simbolički sustavi, a ne znanosti, i ne nude predviđanja niti medicinske, financijske ili pravne savjete. Aplikacija u podnožju prikazuje „Iskrenu napomenu”; tekstovi koje generira AI mogu biti pogrešni ili izmišljeni.

## Privatnost i mreža

- **Lokalna pohrana (localStorage):** `numerologia.saved_v1` (spremljeni portreti), ključevi `numerologia.pref.*` (jezik, sustav, tema) i `numerologia.ai.*` (adresa, model i, ako ga unesete, API ključ AI proročišta: zadano se čuva samo u `sessionStorage` (do zatvaranja kartice) i u `localStorage` dospijeva nešifriran samo ako označite „Zapamti ključ između sesija”; aplikacija sada prikazuje vidljivo upozorenje ispod polja „API ključ” u AI postavkama, na svih 7 jezika).
- **Mreža:** numerološki izračuni ne šalju nikakve zahtjeve. Jedini mogući zahtjevi dolaze iz kartice AI, samo kad pritisnete AI radnju (ili popis/preuzimanje modela), na adresu koju ste postavili, zadano `http://localhost:11434` (Ollama na vašem računalu). Ako postavite udaljenu adresu, vaša imena, podaci i pitanja stižu na taj poslužitelj. Aplikacija ne sadrži ključeve, analitiku ni telemetriju i ne učitava resurse trećih strana; CSP pravilnik (`default-src 'none'`, `connect-src http: https:`) ograničava stranicu od bilo kakvog drugog učitavanja.
- Poveznica za dijeljenje sadrži, u dijelu iza `#`, uneseno ime i datum (hash se ažurira pri svakom izračunu, pa se pojavljuje i u adresnoj traci/povijesti preglednika, ali se ne šalje ni na jedan poslužitelj); poruka potvrde kopiranja sada izričito kaže da poveznica sadrži ime i datum rođenja; dijelite je svjesno.

## Pokretanje lokalno / izvan mreže

Preuzmite `index.html` i otvorite ga u pregledniku; numerologija radi bez interneta. AI proročištu treba lokalni poslužitelj modela (na primjer Ollama) ili adresa po vašem izboru.

## NumeroLogIA nasuprot Numerologie: alat nasuprot tečaju (2026-10-27)

Kratka napomena na dnu aplikacije (na 9 jezika) objašnjava razliku i povezuje na srodnu aplikaciju: **NumeroLogIA je alat** (brojčani portret, ciklusi, kompatibilnost, BaZi), dok je **[Numerologie](https://chiuta.github.io/Numerologie/) tečaj** (povijest, pitagorejski/kaldejski/kabalistički sustavi, vježbe, kviz). One su komplementarne, zasebne aplikacije: **nisu spojene** i nijedan sadržaj nije uklonjen.

## Povijest / Dnevnik promjena

### 1.2.8 — 2026-10-23

Revizija: pristupačnost. Naslovi odjeljaka sada imaju dosljednu razinu naslova (aria-level, bez vizualne promjene), a redak skrivenih stabala u BaZi stupovima zadovoljava kontrast (11 px, bez smanjene neprozirnosti). axe: 0 povreda na deset kartica pri 360 px, u tamnoj i svijetloj temi.

### 1.2.7 — 2026-10-23

- Pohrana: ključevi sada nose prefiks aplikacije (`numerologia.saved_v1`, `numerologia.pref.*`, `numerologia.ai.*`); postojeći se podaci pri pokretanju automatski migriraju sa starih ključeva (`numerologie_saved_v1`, `num_pref_*`, `num_ai_*`), a starije sigurnosne kopije `.fff.json` i dalje se uvoze (fff-kit 1.2.0).

### 1.2.5 — 2026-10-22

fff-kit 1.1.4: ciljevi dodira i najmanja veličina teksta.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 iteracija, zaštita od clickjackinga

### 1.2.3 — 2026-10-22
- Prije nego što AI proročište pošalje osobne podatke (datum rođenja, ime), adresa modela se provjerava (samo http/https) i, za svaki poslužitelj koji nije na ovom uređaju ili lokalnoj mreži, traži se izričita privola (pamti se po hostu za sesiju); potvrda brisanja u vlastitom dijalogu; tekst savjeta od 12 px.

### 1.2.2 — 2026-10-22
- Napomena o licenciji/kontaktu u podnožju prevedena je na sve jezike sučelja.

### 1.1.0 — 2026-10-14
- Sigurnosna kopija i označavanje podataka (fff-kit).

### 12. listopada 2026. (v1.0.0)
- 1.0.0 — 2026-10-12: verzija i datum posljednjeg ažuriranja prikazuju se u aplikaciji

### 11. listopada 2026. (drugi unos)
- Sigurnost: API ključ AI proročišta zadano se čuva samo za sesiju; pohrana u `localStorage` izričita je opcija („Zapamti ključ između sesija”, 7 jezika), a pri spremanju se stari ključ u `localStorage` premješta u sesiju ako opcija nije označena. Testirano u pregledniku.

### 11. listopada 2026.
- Pristupačnost: sadržaj omotan u <main>, dekorativni canvas skriven od čitača zaslona, oznake vezane uz polja (axe: 0 povreda).
- Podaci za „danas” (univerzalni brojevi, BaZi) računaju se dinamički iz trenutnog datuma; nema zastarjelih fiksnih datuma. Ugrađeni `on*` atributi (22) zamijenjeni su delegiranim dispečerom (`data-click` / `data-change` / `data-input` / `data-keydown`, popis dopuštenih funkcija, JSON argumenti), a CSP koristi hash za skriptu, bez `'unsafe-inline'` za skripte (ostaje za stilove; `connect-src http: https:` ostaje za podesivu adresu AI modela).
- Novo: JSON izvoz/uvoz spremljenih portreta, „Kopiraj sažetak”, poruka za neispravan datum (na 7 jezika). Snimka zaslona ažurirana.

## Licencija

MIT — pogledajte datoteku `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Sve biblioteke trećih strana uključene u datoteku zadržavaju vlastite licencije.

Licencija: MIT (pogledajte datoteku LICENSE). Kontakt: alexio@trom.tf

Ista izjava nalazi se u HTML zaglavlju i u podnožju aplikacije (RO + EN). Tekst licencije nalazi se u datoteci LICENSE.

## Revizija

Revizija: 2026-10-10 — provjereno pomoću Playwrighta i axe-corea (sve kartice, obje teme); provjereno u kodu: jedan jedini `fetch` (kartica AI, na radnju, na konfiguriranu adresu); ime iz poveznice `#n=` i iz polja, testirano s `<img onerror>`, ne izvršava se (escapirano je). Popravljeno: oznake koje nedostaju na poljima datuma/vremena, kontrast u svijetloj temi, pristupačan naziv klizača bioritma.

## Autor

Alexio — Alexandru-Ionuț Chiuță. Kontakt: alexio@trom.tf

## Sažetak na engleskom

NumeroLogIA je numerološki alat u jednoj datoteci (pitagorejski i kaldejski sustav, majstorski brojevi, ciklusi, rešetka rođenja, kalkulator imena, kompatibilnost, BaZi, bioritam) na 9 jezika, sa spremljenim portretima u localStorageu. Neobvezna kartica AI komunicira samo s krajnjom točkom koju sami konfigurirate (zadano: lokalni Ollama na localhost:11434); s udaljenom krajnjom točkom vaši bi se unosi tamo poslali. Bez telemetrije i resursa trećih strana. Licencija: MIT (pogledajte datoteku LICENSE) (kontakt: alexio@trom.tf).

3. krug (2026-10-11): dodana izričita izjava o licenciji (prethodno nenavedenoj) (zaglavlje, podnožje, README); dodan CSP; ezoterična tema i pohrana API ključa ostaju autorove odluke.
