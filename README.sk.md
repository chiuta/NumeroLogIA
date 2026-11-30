# NumeroLogIA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verzia:** 2.1.3 · **Posledná aktualizácia:** 2026-11-22

**Stav:** stabilná; vysvetľuje rozdiel medzi nástrojom a kurzom a odkazuje na Numerologie · **Offline:** úplne (bez sieťových požiadaviek)

Jazyky rozhrania: **Română, English, Français, Italiano, Español, Português (PT), Català, Deutsch, Magyar**

Pytagorejská a chaldejská numerológia s analýzou cyklov, kompatibilitou a voliteľným AI orákulom, ktoré beží na vašom vlastnom lokálnom modeli.

**Živá aplikácia:** https://chiuta.github.io/NumeroLogIA/

![Snímka obrazovky](screenshot.en.png)

## Čo to je

NumeroLogIA vypočíta numerologický „portrét“ z úplného rodného mena, dátumu narodenia a voliteľne času narodenia. Aplikácia používa pytagorejskú numerológiu (s chaldejskou možnosťou), zachováva majstrovské čísla 11/22/33 a označuje karmické dlhy 13/14/16/19; výpočty sa zobrazujú krok za krokom. Aplikácia výslovne uvádza, že numerológia je tradičný symbolický systém, ponúkaný na osobné zamyslenie a kultúrne skúmanie, nie veda.

## Funkcie

- Rozhranie v 9 jazykoch: angličtina, rumunčina, taliančina, španielčina, francúzština, portugalčina, katalánčina, nemčina, maďarčina.
- Prepínač systému **Pytagoras / Chaldejský**; svetlá/tmavá téma (tlačidlo ◐); **⎙** na tlač / uloženie do PDF.
- Karty: **Profil**, **Cykly**, **Mriežka narodenia**, **Kalkulačka mena**, **Kompatibilita**, **Univerzálne a referencie**, **BaZi**, **Biorytmus**, **AI**, **Uložené**.
- Tlačidlá v Profile: **Odhaliť portrét**, **Uložiť portrét**, **Kopírovať zdieľateľný odkaz**, **Príklad**, **PDF správa**.
- Kalkulačka číselnej hodnoty pre ľubovoľné meno alebo slovo, rozložená po písmenách (samohlásky a spoluhlásky), v oboch systémoch, a porovnanie dvoch mien (umelecké mená, manželské priezviská, pseudonymy).
- Kompatibilita medzi dvoma ľuďmi (Životná cesta, Vyjadrenie, Túžba duše).
- Univerzálne čísla dňa a úplný referenčný prehľad čísel.
- **Uložené portréty** v prehliadači s **exportom / importom JSON** (záloha; pri importe sa overuje meno, dátum a čas, duplicity sa odstraňujú, maximálne 50 záznamov, súbor do 1 MB).
- **Kopírovať zhrnutie** (Profil): hlavné čísla ako čistý text s poznámkou, že numerológia nemá vedecké overenie; neplatne zadaný dátum teraz vyvolá správu.
- **AI orákulum** (voliteľné): syntéza portrétu, usmernenie na dnešok, interpretácia kompatibility a otázky vo voľnej forme, odosielané jazykovému modelu na adrese, ktorú si nastavíte sami (predvolene: lokálny Ollama). Dokáže zobraziť zoznam nainštalovaných modelov a sťahovať modely cez Ollama.

## Používateľská príručka

1. Vyberte jazyk zo zoznamu jazykov a systém (Pytagoras alebo Chaldejský).
2. V „Profile“ zadajte úplné rodné meno (diakritika sa normalizuje), dátum narodenia a, ak chcete, čas; stlačte **Odhaliť portrét** (Enter v poliach robí to isté). **Príklad** vyplní ukážkové údaje.
3. Pre zvyšok analýzy prejdite karty Cykly, Mriežka narodenia, BaZi a Biorytmus.
4. Pre ľubovoľné slovo použite „Kalkulačka mena“; pre dvoch ľudí „Kompatibilita“.
5. **Uložiť portrét** ho uloží na kartu „Uložené“; **Kopírovať zdieľateľný odkaz** vloží do odkazu meno, dátum, čas, jazyk a systém.
6. **PDF správa** alebo **⎙** otvoria tlačový dialóg prehliadača, z ktorého môžete uložiť PDF.
7. Pre kartu AI: nainštalujte Ollama (alebo iný server kompatibilný s OpenAI), spustite model, otvorte „Nastavenia“, skontrolujte adresu (predvolene `http://localhost:11434/v1`) a model, stlačte uložiť / otestovať a potom vyberte akciu. Ak sa stránka poskytuje z webovej lokality, aplikácia vám povie, aby ste Ollama spustili s `OLLAMA_ORIGINS=*`, čo umožní pripojenie z prehliadača.

## Vylúčenie zodpovednosti

Informačný/zábavný obsah bez vedeckého overenia: numerológia, BaZi, astrológia a biorytmus sú tradičné alebo populárne symbolické systémy, nie vedy, a neposkytujú predpovede ani lekárske, finančné či právne poradenstvo. Aplikácia v pätičke zobrazuje „Úprimnú poznámku“; texty generované AI môžu byť nesprávne alebo vymyslené.

## Súkromie a sieť

- **Lokálne úložisko (localStorage):** `numerologia.saved_v1` (uložené portréty), kľúče `numerologia.pref.*` (jazyk, systém, téma) a `numerologia.ai.*` (adresa, model a, ak ho zadáte, kľúč API AI orákula: predvolene sa uchováva iba v `sessionStorage` (do zatvorenia karty) a do `localStorage` sa dostane nešifrovaný, iba ak zaškrtnete „Pamätať si kľúč medzi reláciami“; aplikácia teraz zobrazuje viditeľné upozornenie pod poľom „Kľúč API“ v Nastaveniach AI, vo všetkých 7 jazykoch).
- **Sieť:** numerologické výpočty neposielajú žiadne požiadavky. Jediné možné požiadavky pochádzajú z karty AI, iba keď stlačíte akciu AI (alebo zoznam/sťahovanie modelov), na adresu, ktorú ste nastavili, predvolene `http://localhost:11434` (Ollama na vašom vlastnom počítači). Ak nastavíte vzdialenú adresu, vaše mená, údaje a otázky sa dostanú na tento server. Aplikácia neobsahuje žiadne kľúče, analytiku ani telemetriu a nenačítava zdroje tretích strán; politika CSP (`default-src 'none'`, `connect-src http: https:`) obmedzuje stránku od akéhokoľvek iného načítavania.
- Zdieľateľný odkaz obsahuje v časti za `#` zadané meno a dátum (hash sa aktualizuje pri každom výpočte, takže sa objaví aj v paneli s adresou/histórii prehliadača, ale neodosiela sa na žiadny server); potvrdzujúca správa o skopírovaní teraz výslovne uvádza, že odkaz obsahuje meno a dátum narodenia; zdieľajte ho uvedomelo.

## Spustenie lokálne / offline

Stiahnite si `index.html` a otvorte ho v prehliadači; numerológia funguje bez internetu. AI orákulum potrebuje lokálny server modelov (napríklad Ollama) alebo adresu podľa vášho výberu.

## NumeroLogIA vs. Numerologie: nástroj vs. kurz (2026-10-27)

Krátka poznámka v dolnej časti aplikácie (v 9 jazykoch) vysvetľuje rozdiel a odkazuje na súrodeneckú aplikáciu: **NumeroLogIA je nástroj** (číselný portrét, cykly, kompatibilita, BaZi), zatiaľ čo **[Numerologie](https://chiuta.github.io/Numerologie/) je kurz** (história, pytagorejský/chaldejský/kabalistický systém, cvičenia, kvíz). Sú to doplnkové, samostatné aplikácie: **neboli zlúčené** a žiadny obsah nebol odstránený.

## História / Zoznam zmien

### 1.2.8 — 2026-10-23

Audit: prístupnosť. Nadpisy sekcií majú teraz konzistentnú úroveň nadpisu (aria-level, bez vizuálnej zmeny) a riadok skrytých kmeňov v pilieroch BaZi spĺňa kontrast (11 px, bez zníženej nepriehľadnosti). axe: 0 porušení na desiatich kartách pri 360 px, v tmavej aj svetlej téme.

### 1.2.7 — 2026-10-23

- Úložisko: kľúče teraz nesú predponu aplikácie (`numerologia.saved_v1`, `numerologia.pref.*`, `numerologia.ai.*`); existujúce údaje sa pri štarte automaticky migrujú zo starých kľúčov (`numerologie_saved_v1`, `num_pref_*`, `num_ai_*`) a staršie zálohy `.fff.json` sa stále importujú (fff-kit 1.2.0).

### 1.2.5 — 2026-10-22

fff-kit 1.1.4: dotykové ciele a minimálna veľkosť textu.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterácií, ochrana proti clickjackingu

### 1.2.3 — 2026-10-22
- Pred odoslaním osobných údajov (dátum narodenia, meno) AI orákulom sa overí adresa modelu (iba http/https) a pre každý server, ktorý nie je na tomto zariadení alebo v lokálnej sieti, sa vyžaduje výslovný súhlas (pamätá sa pre každého hostiteľa počas relácie); potvrdenie zmazania vo vlastnom dialógu; text nápovedy 12 px.

### 1.2.2 — 2026-10-22
- Poznámka o licencii/kontakte v pätičke preložená do všetkých jazykov rozhrania.

### 1.1.0 — 2026-10-14
- Zálohovanie a označovanie údajov (fff-kit).

### 12. október 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: verzia a dátum poslednej aktualizácie sa zobrazujú v aplikácii

### 11. október 2026 (druhý záznam)
- Bezpečnosť: kľúč API AI orákula sa predvolene uchováva iba počas relácie; ukladanie do `localStorage` je výslovná voľba („Pamätať si kľúč medzi reláciami“, 7 jazykov) a pri ukladaní sa starý kľúč v `localStorage` presunie do relácie, ak voľba nie je zaškrtnutá. Otestované v prehliadači.

### 11. október 2026
- Prístupnosť: obsah zabalený do <main>, dekoratívny canvas skrytý pred čítačkami obrazovky, popisky viazané na polia (axe: 0 porušení).
- Údaje „dnes“ (univerzálne čísla, BaZi) sa počítajú dynamicky z aktuálneho dátumu; nie sú tu žiadne zastarané pevné dátumy. Inline atribúty `on*` (22) boli nahradené delegovaným dispečerom (`data-click` / `data-change` / `data-input` / `data-keydown`, zoznam povolených funkcií, argumenty JSON) a CSP používa hash pre skript, bez `'unsafe-inline'` pre skripty (zostáva pre štýly; `connect-src http: https:` zostáva pre konfigurovateľnú adresu AI modelu).
- Nové: export/import JSON uložených portrétov, „Kopírovať zhrnutie“, správa pre neplatný dátum (v 7 jazykoch). Snímka obrazovky aktualizovaná.

## Licencia

MIT — pozrite súbor `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Akékoľvek knižnice tretích strán zahrnuté v súbore si zachovávajú vlastné licencie.

Licencia: MIT (pozrite súbor LICENSE). Kontakt: alexio@trom.tf

Rovnaké vyhlásenie sa nachádza v hlavičke HTML a v pätičke aplikácie (RO + EN). Text licencie je v súbore LICENSE.

## Audit

Audit: 2026-10-10 — overené pomocou Playwright a axe-core (všetky karty, obe témy); overené v kóde: jediný `fetch` (karta AI, pri akcii, na nakonfigurovanú adresu); meno z odkazu `#n=` a z polí, testované s `<img onerror>`, sa nespúšťa (je escapované). Opravené: chýbajúce popisky na poliach dátumu/času, kontrast vo svetlej téme, prístupný názov posuvníka biorytmu.

## Autor

Alexio — Alexandru-Ionuț Chiuță. Kontakt: alexio@trom.tf

## Zhrnutie v angličtine

NumeroLogIA je jednosúborový numerologický nástroj (pytagorejský a chaldejský systém, majstrovské čísla, cykly, mriežka narodenia, kalkulačka mena, kompatibilita, BaZi, biorytmus) v 9 jazykoch s uloženými portrétmi v localStorage. Voliteľná karta AI komunikuje iba s koncovým bodom, ktorý nakonfigurujete (predvolene: lokálny Ollama na localhost:11434); pri vzdialenom koncovom bode by sa tam odoslali vaše vstupy. Žiadna telemetria ani zdroje tretích strán. Licencia: MIT (pozrite súbor LICENSE) (kontakt: alexio@trom.tf).

3. kolo (2026-10-11): pridané výslovné vyhlásenie o licencii (predtým neuvedenej) (hlavička, pätička, README); pridané CSP; ezoterická téma a ukladanie kľúča API zostávajú rozhodnutiami autora.
