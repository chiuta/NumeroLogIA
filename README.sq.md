# NumeroLogIA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versioni:** 2.1.3 · **Përditësimi i fundit:** 22 nëntor 2026

**Statusi:** i qëndrueshëm; shpjegon dallimin mes mjetit dhe kursit dhe lidh me Numerologie · **Offline:** i plotë (pa kërkesa rrjeti)

Gjuhët e ndërfaqes: **Română, English, Français, Italiano, Español, Português (PT), Català, Deutsch, Magyar**

Numerologji pitagoriane dhe kaldease, me analizë ciklesh, përputhshmëri dhe një orakull opsional me IA që punon në modelin tuaj lokal.

**Aplikacioni live:** https://chiuta.github.io/NumeroLogIA/

![Pamje ekrani](screenshot.en.png)

## Çfarë është

NumeroLogIA llogarit një „portret" numerologjik nga emri i plotë i lindjes, data e lindjes dhe, opsionalisht, ora e lindjes. Aplikacioni përdor numerologjinë pitagoriane (me opsion kaldease), ruan numrat master 11/22/33 dhe sinjalizon borxhet karmike 13/14/16/19; llogaritjet shfaqen hap pas hapi. Aplikacioni deklaron shprehimisht se numerologjia është një sistem tradicional simbolik, i ofruar për reflektim personal dhe eksplorim kulturor, jo një shkencë.

## Veçoritë

- Ndërfaqe në 9 gjuhë: anglisht, rumanisht, italisht, spanjisht, frëngjisht, portugalisht, katalanisht, gjermanisht, hungarisht.
- Ndërrues sistemi **Pitagora / kaldease**; temë e çelët/e errët (butoni ◐); **⎙** për printim / ruajtje si PDF.
- Skeda: **Profili**, **Ciklet**, **Rrjeta e lindjes**, **Llogaritësi i emrave**, **Përputhshmëria**, **Universale dhe referencë**, **BaZi**, **Biorrituma**, **IA**, **Të ruajtura**.
- Butonat në Profil: **Zbulo portretin**, **Ruaj portretin**, **Kopjo lidhjen e ndarjes**, **Shembull**, **Raport PDF**.
- Llogaritës i vlerës numerike për çdo emër ose fjalë, i zbërthyer shkronjë pas shkronje (zanore dhe bashkëtingëllore), në të dy sistemet, dhe krahasim i dy emrave (emra skenik, emra martese, pseudonime).
- Përputhshmëria mes dy personash (Udha e Jetës, Shprehja, Dëshira e Shpirtit).
- Numrat universalë të ditës dhe një referencë e plotë e numrave.
- **Portrete të ruajtura** në shfletues, me **eksport / import JSON** (kopje rezervë; gjatë importit validohen emri, data dhe ora, hiqen dublikatat, maksimumi 50 zëra, skedar nën 1 MB).
- **Kopjo përmbledhjen** (Profili): numrat kryesorë si tekst i thjeshtë, me shënimin se numerologjia nuk ka vlerësim shkencor; një datë e pavlefshme e futur tani shfaq një mesazh.
- **Orakulli IA** (opsional): sintezë e portretit, orientim për sot, interpretim i përputhshmërisë dhe pyetje të lira, dërguar një modeli gjuhësor në një adresë që e caktoni vetë (parazgjedhja: Ollama lokale). Mund të listojë modelet e instaluara dhe të shkarkojë modele përmes Ollama.

## Udhëzuesi i përdoruesit

1. Zgjidhni gjuhën nga lista e gjuhëve dhe sistemin (Pitagora ose kaldease).
2. Te „Profili", futni emrin e plotë të lindjes (diakritikët normalizohen), datën e lindjes dhe, nëse dëshironi, orën; shtypni **Zbulo portretin** (Enter në fusha bën të njëjtën gjë). **Shembull** plotëson të dhëna demonstruese.
3. Kaloni nëpër skedat Ciklet, Rrjeta e lindjes, BaZi dhe Biorrituma për pjesën tjetër të analizës.
4. Për çdo fjalë përdorni „Llogaritësi i emrave"; për dy persona, „Përputhshmëria".
5. **Ruaj portretin** e mban te skeda „Të ruajtura"; **Kopjo lidhjen e ndarjes** vendos në lidhje emrin, datën, orën, gjuhën dhe sistemin.
6. **Raport PDF** ose **⎙** hapin dialogun e printimit të shfletuesit, nga ku mund të ruani një PDF.
7. Për skedën IA: instaloni Ollama (ose një server tjetër të përputhshëm me OpenAI), nisni një model, hapni „Cilësimet", kontrolloni adresën (parazgjedhja `http://localhost:11434/v1`) dhe modelin, shtypni ruaj / testo, pastaj zgjidhni një veprim. Nëse faqja shërbehet nga një sajt, aplikacioni ju thotë të nisni Ollama me `OLLAMA_ORIGINS=*` për të lejuar lidhjen nga shfletuesi.

## Njoftim

Përmbajtje informuese/argëtuese, pa vlerësim shkencor: numerologjia, BaZi, astrologjia dhe biorrituma janë sisteme simbolike tradicionale ose popullore, jo shkenca, dhe nuk ofrojnë parashikime as këshilla mjekësore, financiare apo juridike. Aplikacioni shfaq një „Shënim të sinqertë" në fund të faqes; tekstet e gjeneruara nga IA mund të jenë të gabuara ose të shpikura.

## Privatësia dhe rrjeti

- **Ruajtja lokale (localStorage):** `numerologia.saved_v1` (portretet e ruajtura), çelësat `numerologia.pref.*` (gjuha, sistemi, tema) dhe `numerologia.ai.*` (adresa, modeli dhe, nëse e futni, çelësi API i orakullit IA: si parazgjedhje ruhet vetëm në `sessionStorage` (deri sa mbyllet skeda) dhe arrin në `localStorage` i pashifruar vetëm nëse shënoni „Kujto çelësin mes sesioneve"; aplikacioni tani shfaq një paralajmërim të dukshëm nën fushën „Çelësi API" te Cilësimet e IA, në të 7 gjuhët).
- **Rrjeti:** llogaritjet numerologjike nuk bëjnë asnjë kërkesë. Të vetmet kërkesa të mundshme vijnë nga skeda IA, vetëm kur shtypni një veprim IA (ose listimin/shkarkimin e modeleve), te adresa që keni konfiguruar, si parazgjedhje `http://localhost:11434` (Ollama në kompjuterin tuaj). Nëse caktoni një adresë të largët, emrat, të dhënat dhe pyetjet tuaja arrijnë në atë server. Aplikacioni nuk përfshin çelësa, analitikë apo telemetri dhe nuk ngarkon burime të palëve të treta; një politikë CSP (`default-src 'none'`, `connect-src http: https:`) e kufizon faqen nga çdo ngarkim tjetër.
- Lidhja e ndarjes përmban, në pjesën pas `#`, emrin dhe datën e futur (hash përditësohet në çdo llogaritje, prandaj shfaqet edhe në shiritin e adresës/historikun e shfletuesit, por nuk dërgohet te asnjë server); mesazhi i konfirmimit të kopjimit tani thotë shprehimisht se lidhja përmban emrin dhe datën e lindjes; ndajeni me ndërgjegje.

## Ekzekutimi lokal / offline

Shkarkoni `index.html` dhe hapeni në një shfletues; numerologjia punon pa internet. Orakulli IA kërkon një server lokal modelesh (për shembull Ollama) ose një adresë të zgjedhjes suaj.

## NumeroLogIA kundrejt Numerologie: mjet kundrejt kursi (2026-10-27)

Një shënim i shkurtër në fund të aplikacionit (9 gjuhë) shpjegon dallimin dhe lidh me aplikacionin motër: **NumeroLogIA është një mjet** (portret numerik, cikle, përputhshmëri, BaZi), ndërsa **[Numerologie](https://chiuta.github.io/Numerologie/) është një kurs** (histori, sisteme pitagoriane/kaldease/kabaliste, ushtrime, kuiz). Janë aplikacione plotësuese, të veçanta: **nuk janë bashkuar** dhe asnjë përmbajtje nuk është hequr.

## Historiku / Ditari i ndryshimeve

### 1.2.8 — 2026-10-23

Auditim: aksesueshmëria. Titujt e seksioneve kanë tani një nivel titulli të qëndrueshëm (aria-level, pa ndryshim vizual) dhe rreshti i trungjeve të fshehura te shtyllat BaZi përmbush kontrastin (11 px, pa tejdukshmëri të zvogëluar). axe: 0 shkelje në dhjetë skedat në 360 px, temë e errët dhe e çelët.

### 1.2.7 — 2026-10-23

- Ruajtja: çelësat tani mbajnë prefiksin e aplikacionit (`numerologia.saved_v1`, `numerologia.pref.*`, `numerologia.ai.*`); të dhënat ekzistuese migrohen automatikisht në nisje nga çelësat e vjetër (`numerologie_saved_v1`, `num_pref_*`, `num_ai_*`), dhe kopjet rezervë më të vjetra `.fff.json` importohen ende (fff-kit 1.2.0).

### 1.2.5 — 2026-10-22

fff-kit 1.1.4: objektivat e prekjes dhe madhësia minimale e tekstit.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 me 600.000 iteracione, mbrojtje kundër clickjacking

### 1.2.3 — 2026-10-22
- Para se orakulli IA të dërgojë të dhëna personale (datën e lindjes, emrin), adresa e modelit validohet (vetëm http/https) dhe, për çdo server që nuk është në këtë pajisje ose në rrjetin lokal, kërkohet pëlqim i shprehur (mbahet mend për çdo host gjatë sesionit); konfirmimi i fshirjes si dialog i vetëm; teksti i ndihmës 12 px.

### 1.2.2 — 2026-10-22
- U përkthye shënimi i licencës/kontaktit në fund të faqes në të gjitha gjuhët e ndërfaqes.

### 1.1.0 — 2026-10-14
- Kopje rezervë dhe etiketim i të dhënave (fff-kit).

### 12 tetor 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: versioni dhe data e përditësimit të fundit shfaqen në aplikacion

### 11 tetor 2026 (zëri i dytë)
- Siguria: çelësi API i orakullit IA ruhet si parazgjedhje vetëm për sesionin; ruajtja në `localStorage` është një opsion i shprehur („Kujto çelësin mes sesioneve", 7 gjuhë), dhe gjatë ruajtjes një çelës i vjetër në `localStorage` zhvendoset te sesioni nëse opsioni nuk është i shënuar. Testuar në shfletues.

### 11 tetor 2026
- Aksesueshmëria: përmbajtja e mbështjellë në <main>, kanavacja dekorative e fshehur nga lexuesit e ekranit, etiketat të lidhura me fushat (axe: 0 shkelje).
- Të dhënat e „sot" (numrat universalë, BaZi) llogariten në mënyrë dinamike nga data aktuale; nuk ka data fikse të vjetruara. Atributet inline `on*` (22) u zëvendësuan me një dispeçer të deleguar (`data-click` / `data-change` / `data-input` / `data-keydown`, listë e lejuar funksionesh, argumente JSON) dhe CSP përdor një hash për skriptin, pa `'unsafe-inline'` për skriptet (mbetet për stilet; `connect-src http: https:` mbetet për adresën e konfigurueshme të modelit IA).
- E re: eksport/import JSON i portreteve të ruajtura, „Kopjo përmbledhjen", mesazh për datë të pavlefshme (në 7 gjuhë). Pamja e ekranit u përditësua.

## Licenca

MIT — shihni skedarin `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Çdo bibliotekë e palëve të treta e përfshirë në skedar ruan licencat e veta.

Licenca: MIT (shihni skedarin LICENSE). Kontakt: alexio@trom.tf

I njëjti deklarim shfaqet në kokën e HTML dhe në fund të faqes së aplikacionit (RO + EN). Teksti i licencës është në skedarin LICENSE.

## Auditimi

Auditim: 2026-10-10 — verifikuar me Playwright dhe axe-core (të gjitha skedat, të dy temat); verifikuar në kod: një `fetch` i vetëm (skeda IA, me veprim, te adresa e konfiguruar); emri nga lidhja `#n=` dhe nga fushat, i testuar me `<img onerror>`, nuk ekzekutohet (është escape-uar). Rregulluar: etiketat që mungonin te fushat e datës/orës, kontrasti në temën e çelët, emri i aksesueshëm te rrëshqitësi i biorritmit.

## Autori

Alexio — Alexandru-Ionuț Chiuță. Kontakt: alexio@trom.tf

## Përmbledhje në anglisht

NumeroLogIA është një mjet numerologjie me një skedar të vetëm (sisteme pitagoriane dhe kaldease, numra master, cikle, rrjetë lindjeje, llogaritës emrash, përputhshmëri, BaZi, biorritëm) në 9 gjuhë, me portrete të ruajtura në localStorage. Një skedë opsionale IA komunikon vetëm me një pikë fundore që e konfiguroni ju (parazgjedhja: Ollama lokale te localhost:11434); me një pikë fundore të largët të dhënat tuaja do të dërgoheshin atje. Pa telemetri apo burime të palëve të treta. Licenca: MIT (shihni skedarin LICENSE) (kontakt: alexio@trom.tf).

Raundi 3 (2026-10-11): u shtua deklarimi i shprehur i licencës (më parë i padeklaruar) (koka, fundi i faqes, README); u shtua CSP; tema ezoterike dhe ruajtja e çelësit API mbeten vendime të autorit.
