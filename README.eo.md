# NumeroLogIA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

**Versio:** 2.1.3 · **Lasta ĝisdatigo:** 2026-11-22

**Stato:** stabila; klarigas la diferencon inter ilo kaj kurso kaj ligas al Numerologie · **Senrete:** kompleta (neniuj retaj petoj)

Interfacaj lingvoj: **Română, English, Français, Italiano, Español, Português (PT), Català, Deutsch, Magyar**

Pitagora kaj kaldea numerologio, kun analizo de cikloj, kongrueco kaj laŭvola AI-orakolo, kiu funkcias per via propra loka modelo.

**Viva aplikaĵo:** https://chiuta.github.io/NumeroLogIA/

![Ekrankopio](screenshot.en.png)

## Kio ĝi estas

NumeroLogIA kalkulas numerologian „portreton" el la plena naskiĝnomo, la naskiĝdato kaj, laŭvole, la naskiĝhoro. La aplikaĵo uzas pitagoran numerologion (kun kaldea opcio), konservas la majstrajn nombrojn 11/22/33 kaj signalas la karmajn ŝuldojn 13/14/16/19; la kalkuloj estas montrataj paŝo post paŝo. La aplikaĵo eksplicite deklaras, ke numerologio estas tradicia simbola sistemo, proponata por persona pripensado kaj kultura esplorado, ne scienco.

## Funkcioj

- Interfaco en 9 lingvoj: angla, rumana, itala, hispana, franca, portugala, kataluna, germana, hungara.
- Ŝaltilo de sistemo **Pitagoro / kaldea**; hela/malhela etoso (butono ◐); **⎙** por presi / konservi kiel PDF.
- Langetoj: **Profilo**, **Cikloj**, **Naskiĝa krado**, **Nomkalkulilo**, **Kongrueco**, **Universala kaj referenca**, **BaZi**, **Biorito**, **AI**, **Konservitaj**.
- Butonoj en Profilo: **Malkaŝi la portreton**, **Konservi la portreton**, **Kopii kunhaveblan ligilon**, **Ekzemplo**, **PDF-raporto**.
- Kalkulilo de nombra valoro por iu ajn nomo aŭ vorto, malkomponita litero post litero (vokaloj kaj konsonantoj), en ambaŭ sistemoj, kaj komparo de du nomoj (artistaj nomoj, edz(in)ecaj nomoj, pseŭdonimoj).
- Kongrueco inter du homoj (Vojo de la vivo, Esprimo, Deziro de la animo).
- La universalaj nombroj de la tago kaj kompleta referenco de la nombroj.
- **Konservitaj portretoj** en la retumilo, kun **JSON-eksporto / -importo** (rezervkopio; ĉe importo la nomo, dato kaj horo estas validigataj, duoblaĵoj estas forigataj, maksimume 50 eroj, dosiero sub 1 MB).
- **Kopii la resumon** (Profilo): la ĉefaj nombroj kiel simpla teksto, kun noto, ke numerologio ne havas scienctan validigon; nevalida enigita dato nun produktas mesaĝon.
- **AI-orakolo** (laŭvola): sintezo de la portreto, gvidado por hodiaŭ, interpreto de kongrueco kaj liberaj demandoj, senditaj al lingva modelo ĉe adreso, kiun vi mem difinas (defaŭlte: loka Ollama). Ĝi povas listigi instalitajn modelojn kaj elŝuti modelojn per Ollama.

## Uzogvidilo

1. Elektu la lingvon el la lingvolisto kaj la sistemon (Pitagoro aŭ kaldea).
2. En „Profilo" enigu la plenan naskiĝnomon (diakritaj signoj estas normaligataj), la naskiĝdaton kaj, se vi volas, la horon; premu **Malkaŝi la portreton** (Enter en la kampoj faras la samon). **Ekzemplo** plenigas demonstrajn datenojn.
3. Trairu la langetojn Cikloj, Naskiĝa krado, BaZi kaj Biorito por la cetera analizo.
4. Por iu ajn vorto uzu „Nomkalkulilo"; por du homoj, „Kongrueco".
5. **Konservi la portreton** tenas ĝin en la langeto „Konservitaj"; **Kopii kunhaveblan ligilon** metas en la ligilon la nomon, daton, horon, lingvon kaj sistemon.
6. **PDF-raporto** aŭ **⎙** malfermas la presdialogon de la retumilo, el kiu vi povas konservi PDF-on.
7. Por la AI-langeto: instalu Ollama (aŭ alian OpenAI-kongruan servilon), startigu modelon, malfermu „Agordoj", kontrolu la adreson (defaŭlte `http://localhost:11434/v1`) kaj la modelon, premu konservi / testi, poste elektu agon. Se la paĝo estas servata de retejo, la aplikaĵo diras, ke vi startigu Ollama kun `OLLAMA_ORIGINS=*` por permesi la konekton el la retumilo.

## Malgarantio

Informa/distra enhavo, sen scienca validigo: numerologio, BaZi, astrologio kaj biorito estas tradiciaj aŭ popularaj simbolaj sistemoj, ne sciencoj, kaj ne proponas antaŭdirojn nek medicinajn, financajn aŭ juran konsilojn. La aplikaĵo montras „Sinceran noton" en la piedlinio; tekstoj generitaj de AI povas esti malĝustaj aŭ elpensitaj.

## Privateco kaj reto

- **Loka konservado (localStorage):** `numerologia.saved_v1` (la konservitaj portretoj), ŝlosiloj `numerologia.pref.*` (lingvo, sistemo, etoso) kaj `numerologia.ai.*` (la adreso, la modelo kaj, se vi enigas ĝin, la API-ŝlosilo de la AI-orakolo: defaŭlte ĝi estas konservata nur en `sessionStorage` (ĝis la langeto estas fermita) kaj atingas `localStorage` nekriptita nur se vi markas „Memori la ŝlosilon inter seancoj"; la aplikaĵo nun montras videblan averton sub la kampo „API-ŝlosilo" en la AI-agordoj, en ĉiuj 7 lingvoj).
- **Reto:** la numerologiaj kalkuloj faras neniujn petojn. La solaj eblaj petoj venas de la AI-langeto, nur kiam vi premas AI-agon (aŭ listigon/elŝuton de modeloj), al la adreso, kiun vi agordis, defaŭlte `http://localhost:11434` (Ollama en via propra komputilo). Se vi difinas foran adreson, viaj nomoj, datenoj kaj demandoj atingas tiun servilon. La aplikaĵo inkluzivas neniujn ŝlosilojn, analizilojn aŭ telemetrion kaj ne ŝargas rimedojn de triaj partioj; CSP-politiko (`default-src 'none'`, `connect-src http: https:`) limigas la paĝon kontraŭ ajna alia ŝargado.
- La kunhavebla ligilo enhavas, en la parto post `#`, la enigitan nomon kaj daton (la haŝo estas ĝisdatigata ĉe ĉiu kalkulo, do ĝi aperas ankaŭ en la adresobreto/retumila historio, sed ĝi ne estas sendata al iu ajn servilo); la konfirma mesaĝo de kopiado nun eksplicite diras, ke la ligilo enhavas la nomon kaj naskiĝdaton; kunhavigu ĝin konscie.

## Loka / senreta funkciigo

Elŝutu `index.html` kaj malfermu ĝin en retumilo; numerologio funkcias sen interreto. La AI-orakolo bezonas lokan modelservilon (ekzemple Ollama) aŭ adreson laŭ via elekto.

## NumeroLogIA kontraŭ Numerologie: ilo kontraŭ kurso (2026-10-27)

Mallonga noto malsupre en la aplikaĵo (9 lingvoj) klarigas la diferencon kaj ligas al la fratina aplikaĵo: **NumeroLogIA estas ilo** (nombra portreto, cikloj, kongrueco, BaZi), dum **[Numerologie](https://chiuta.github.io/Numerologie/) estas kurso** (historio, pitagora/kaldea/kabala sistemoj, ekzercoj, kvizo). Ili estas komplementaj, apartaj aplikaĵoj: **ili ne estis kunfanditaj** kaj neniu enhavo estis forigita.

## Historio / Ŝanĝoprotokolo

### 1.2.8 — 2026-10-23

Revizio: alirebleco. Sekciaj titoloj nun havas konsekvencan titolnivelon (aria-level, sen vida ŝanĝo) kaj la linio de la kaŝitaj trunkoj en la BaZi-kolonoj plenumas kontraston (11 px, sen reduktita travidebleco). axe: 0 malobservoj en la dek langetoj je 360 px, malhela kaj hela.

### 1.2.7 — 2026-10-23

- Konservado: ŝlosiloj nun portas la prefikson de la aplikaĵo (`numerologia.saved_v1`, `numerologia.pref.*`, `numerologia.ai.*`); ekzistantaj datenoj estas aŭtomate migrataj ĉe starto el la malnovaj ŝlosiloj (`numerologie_saved_v1`, `num_pref_*`, `num_ai_*`), kaj pli malnovaj `.fff.json` rezervkopioj ankoraŭ importiĝas (fff-kit 1.2.0).

### 1.2.5 — 2026-10-22

fff-kit 1.1.4: tuŝceloj kaj minimuma teksta grandeco.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 kun 600 000 iteracioj, protekto kontraŭ clickjacking

### 1.2.3 — 2026-10-22
- Antaŭ ol la AI-orakolo sendas personajn datenojn (naskiĝdaton, nomon), la adreso de la modelo estas validigata (nur http/https) kaj, por ĉiu servilo, kiu ne estas sur ĉi tiu aparato aŭ en la loka reto, eksplicita konsento estas petata (memorata laŭ gastiganto dum la seanco); konfirmo de forigo kiel propra dialogo; konsiltekstoj je 12 px.

### 1.2.2 — 2026-10-22
- Tradukita la noto pri licenco/kontakto en la piedlinio al ĉiuj interfacaj lingvoj.

### 1.1.0 — 2026-10-14
- Rezervkopio kaj etikedado de datenoj (fff-kit).

### 12 oktobro 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: la versio kaj la dato de lasta ĝisdatigo estas montrataj en la aplikaĵo

### 11 oktobro 2026 (dua enskribo)
- Sekureco: la API-ŝlosilo de la AI-orakolo estas defaŭlte konservata nur por la seanco; konservado en `localStorage` estas eksplicita opcio („Memori la ŝlosilon inter seancoj", 7 lingvoj), kaj ĉe konservado malnova ŝlosilo en `localStorage` estas movata al la seanco, se la opcio ne estas markita. Testita en la retumilo.

### 11 oktobro 2026
- Alirebleco: enhavo envolvita en <main>, la dekora kanvaso kaŝita for de ekranlegiloj, etikedoj ligitaj al kampoj (axe: 0 malobservoj).
- La datenoj de „hodiaŭ" (universalaj nombroj, BaZi) estas dinamike kalkulataj el la nuna dato; ne restas malmodernaj fiksaj datoj. La enliniaj atributoj `on*` (22) estis anstataŭitaj per delegita dispeĉero (`data-click` / `data-change` / `data-input` / `data-keydown`, permesolisto de funkcioj, JSON-argumentoj) kaj la CSP uzas haŝon por la skripto, sen `'unsafe-inline'` por skriptoj (ĝi restas por stiloj; `connect-src http: https:` restas por la agordebla adreso de la AI-modelo).
- Nova: JSON-eksporto/importo de konservitaj portretoj, „Kopii la resumon", mesaĝo pri nevalida dato (en 7 lingvoj). Ekrankopio ĝisdatigita.

## Licenco

MIT — vidu la dosieron `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Ĉiuj triaj bibliotekoj inkluzivitaj en la dosiero konservas siajn proprajn licencojn.

Licenco: MIT (vidu la dosieron LICENSE). Kontakto: alexio@trom.tf

La sama deklaro aperas en la HTML-kapo kaj en la piedlinio de la aplikaĵo (RO + EN). La teksto de la licenco estas en la dosiero LICENSE.

## Revizio

Revizio: 2026-10-10 — kontrolita per Playwright kaj axe-core (ĉiuj langetoj, ambaŭ etosoj); kontrolita en la kodo: unu sola `fetch` (AI-langeto, ĉe ago, al la agordita adreso); la nomo el la ligilo `#n=` kaj el la kampoj, testita per `<img onerror>`, ne ruliĝas (estas eskapita). Riparita: mankantaj etikedoj ĉe la dato/hor-kampoj, kontrasto en la hela etoso, alirebla nomo ĉe la biorita ŝovilo.

## Aŭtoro

Alexio — Alexandru-Ionuț Chiuță. Kontakto: alexio@trom.tf

## Angla resumo

NumeroLogIA estas unudosiera numerologia ilo (pitagora kaj kaldea sistemoj, majstraj nombroj, cikloj, naskiĝa krado, nomkalkulilo, kongrueco, BaZi, biorito) en 9 lingvoj, kun konservitaj portretoj en localStorage. Laŭvola AI-langeto komunikas nur kun finpunkto, kiun vi agordas (defaŭlte: loka Ollama ĉe localhost:11434); kun fora finpunkto viaj enigoj estus senditaj tien. Neniu telemetrio nek rimedoj de triaj partioj. Licenco: MIT (vidu la dosieron LICENSE) (kontakto: alexio@trom.tf).

Raŭndo 3 (2026-10-11): aldonita eksplicita licenca deklaro (antaŭe nedeklarita) (kapo, piedlinio, README); aldonita CSP; la esoterika etoso kaj la konservado de la API-ŝlosilo restas decidoj de la aŭtoro.
