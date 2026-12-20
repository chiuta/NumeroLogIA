# NumeroLogIA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Verze:** 2.1.3 · **Poslední aktualizace:** 22. 11. 2026

**Stav:** stabilní; vysvětluje rozdíl mezi nástrojem a kurzem a odkazuje na Numerologie · **Offline:** úplné (žádné síťové požadavky)

Jazyky rozhraní: **Română, English, Français, Italiano, Español, Português (PT), Català, Deutsch, Magyar**

Pythagorejská a chaldejská numerologie s analýzou cyklů, kompatibilitou a volitelným AI orákulem, které běží na vašem vlastním lokálním modelu.

**Živá aplikace:** https://chiuta.github.io/NumeroLogIA/

![Snímek obrazovky](screenshot.en.png)

## Co to je

NumeroLogIA vypočítá numerologický „portrét" z celého rodného jména, data narození a volitelně času narození. Aplikace používá pythagorejskou numerologii (s chaldejskou variantou), zachovává mistrovská čísla 11/22/33 a označuje karmické dluhy 13/14/16/19; výpočty se zobrazují krok za krokem. Aplikace výslovně uvádí, že numerologie je tradiční symbolický systém, nabízený pro osobní zamyšlení a kulturní poznávání, nikoli věda.

## Funkce

- Rozhraní v 9 jazycích: angličtina, rumunština, italština, španělština, francouzština, portugalština, katalánština, němčina, maďarština.
- Přepínač systému **Pythagoras / chaldejský**; světlý/tmavý motiv (tlačítko ◐); **⎙** pro tisk / uložení do PDF.
- Karty: **Profil**, **Cykly**, **Rodná mřížka**, **Kalkulačka jmen**, **Kompatibilita**, **Univerzální a referenční**, **BaZi**, **Biorytmus**, **AI**, **Uložené**.
- Tlačítka v Profilu: **Odhalit portrét**, **Uložit portrét**, **Kopírovat sdílitelný odkaz**, **Příklad**, **Zpráva v PDF**.
- Kalkulačka číselné hodnoty libovolného jména či slova, rozepsaná písmeno po písmenu (samohlásky a souhlásky), v obou systémech, a porovnání dvou jmen (umělecká jména, jména po sňatku, pseudonymy).
- Kompatibilita dvou osob (Životní cesta, Vyjádření, Touha duše).
- Univerzální čísla dne a úplný přehled čísel.
- **Uložené portréty** v prohlížeči, s **exportem / importem JSON** (záloha; při importu se ověřuje jméno, datum a čas, odstraňují se duplicity, maximálně 50 záznamů, soubor do 1 MB).
- **Kopírovat shrnutí** (Profil): hlavní čísla jako prostý text, s poznámkou, že numerologie nemá vědecké ověření; zadané neplatné datum nyní vyvolá zprávu.
- **AI orákulum** (volitelné): syntéza portrétu, rada pro dnešek, výklad kompatibility a volné otázky, odesílané jazykovému modelu na adresu, kterou si sami nastavíte (výchozí: lokální Ollama). Dokáže vypsat nainstalované modely a stahovat modely přes Ollama.

## Uživatelská příručka

1. Vyberte jazyk ze seznamu jazyků a systém (Pythagoras nebo chaldejský).
2. V „Profilu" zadejte celé rodné jméno (diakritika se normalizuje), datum narození a případně čas; stiskněte **Odhalit portrét** (Enter v polích dělá totéž). **Příklad** vyplní ukázková data.
3. Zbytek analýzy projděte na kartách Cykly, Rodná mřížka, BaZi a Biorytmus.
4. Pro libovolné slovo použijte „Kalkulačka jmen"; pro dvě osoby „Kompatibilitu".
5. **Uložit portrét** ho uloží na kartu „Uložené"; **Kopírovat sdílitelný odkaz** vloží do odkazu jméno, datum, čas, jazyk a systém.
6. **Zpráva v PDF** nebo **⎙** otevřou tiskový dialog prohlížeče, z něhož lze uložit PDF.
7. Pro kartu AI: nainstalujte Ollama (nebo jiný server kompatibilní s OpenAI), spusťte model, otevřete „Nastavení", zkontrolujte adresu (výchozí `http://localhost:11434/v1`) a model, stiskněte uložit / otestovat a pak zvolte akci. Pokud je stránka poskytována z webu, aplikace vám sdělí, že musíte spustit Ollama s `OLLAMA_ORIGINS=*`, aby bylo povoleno připojení z prohlížeče.

## Upozornění

Informativní/zábavní obsah bez vědeckého ověření: numerologie, BaZi, astrologie a biorytmus jsou tradiční nebo populární symbolické systémy, nikoli vědy, a nenabízejí žádné předpovědi ani lékařské, finanční či právní rady. Aplikace v patičce zobrazuje „Upřímnou poznámku"; texty generované AI mohou být chybné nebo vymyšlené.

## Soukromí a síť

- **Místní úložiště (localStorage):** `numerologia.saved_v1` (uložené portréty), klíče `numerologia.pref.*` (jazyk, systém, motiv) a `numerologia.ai.*` (adresa, model a, pokud ho zadáte, klíč API AI orákula: ve výchozím nastavení je uchováván pouze v `sessionStorage` (do zavření karty) a do `localStorage` se nešifrovaně dostane jen tehdy, když zaškrtnete „Pamatovat klíč mezi relacemi"; aplikace nyní zobrazuje viditelné varování pod polem „Klíč API" v nastavení AI, ve všech 7 jazycích).
- **Síť:** numerologické výpočty neprovádějí žádné požadavky. Jediné možné požadavky pocházejí z karty AI, a to jen když stisknete akci AI (nebo výpis/stažení modelů), na adresu, kterou jste nastavili, ve výchozím stavu `http://localhost:11434` (Ollama na vašem vlastním počítači). Pokud nastavíte vzdálenou adresu, vaše jména, údaje a otázky se dostanou na onen server. Aplikace neobsahuje žádné klíče, analytiku ani telemetrii a nenačítá žádné zdroje třetích stran; politika CSP (`default-src 'none'`, `connect-src http: https:`) brání stránce v jakémkoli jiném načítání.
- Sdílitelný odkaz obsahuje v části za `#` zadané jméno a datum (hash se aktualizuje při každém výpočtu, takže se objevuje i v adresním řádku/historii prohlížeče, ale není odesílán žádnému serveru); potvrzovací zpráva o zkopírování nyní výslovně říká, že odkaz obsahuje jméno a datum narození; sdílejte ho uvědoměle.

## Spuštění lokálně / offline

Stáhněte `index.html` a otevřete jej v prohlížeči; numerologie funguje bez internetu. AI orákulum potřebuje lokální server modelů (například Ollama) nebo adresu podle vaší volby.

## NumeroLogIA vs. Numerologie: nástroj vs. kurz (2026-10-27)

Krátká poznámka dole v aplikaci (9 jazyků) vysvětluje rozdíl a odkazuje na sesterskou aplikaci: **NumeroLogIA je nástroj** (číselný portrét, cykly, kompatibilita, BaZi), zatímco **[Numerologie](https://chiuta.github.io/Numerologie/) je kurz** (historie, pythagorejský/chaldejský/kabalistický systém, cvičení, kvíz). Jsou to doplňující se, oddělené aplikace: **nebyly sloučeny** a žádný obsah nebyl odstraněn.

## Historie / Seznam změn

### 1.2.8 — 2026-10-23

Audit: přístupnost. Nadpisy sekcí mají nyní konzistentní úroveň nadpisu (aria-level, bez vizuální změny) a řádek skrytých kmenů v pilířích BaZi splňuje kontrast (11 px, bez snížené průhlednosti). axe: 0 porušení v deseti kartách při 360 px, tmavý i světlý motiv.

### 1.2.7 — 2026-10-23

- Úložiště: klíče nyní nesou předponu aplikace (`numerologia.saved_v1`, `numerologia.pref.*`, `numerologia.ai.*`); stávající data se při spuštění automaticky migrují ze starých klíčů (`numerologie_saved_v1`, `num_pref_*`, `num_ai_*`) a starší zálohy `.fff.json` lze stále importovat (fff-kit 1.2.0).

### 1.2.5 — 2026-10-22

fff-kit 1.1.4: dotykové cíle a minimální velikost textu.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterací, ochrana proti clickjackingu

### 1.2.3 — 2026-10-22
- Než AI orákulum odešle osobní údaje (datum narození, jméno), ověří se adresa modelu (pouze http/https) a pro každý server, který není na tomto zařízení ani v místní síti, se vyžaduje výslovný souhlas (pamatuje se pro hostitele po dobu relace); potvrzení smazání jako vlastní dialog; text nápovědy 12 px.

### 1.2.2 — 2026-10-22
- Poznámka o licenci/kontaktu v patičce přeložena do všech jazyků rozhraní.

### 1.1.0 — 2026-10-14
- Záloha a označování dat (fff-kit).

### 12. října 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: v aplikaci se zobrazuje verze a datum poslední aktualizace

### 11. října 2026 (druhý záznam)
- Zabezpečení: klíč API AI orákula je ve výchozím nastavení uchováván pouze po dobu relace; uložení do `localStorage` je výslovná volba („Pamatovat klíč mezi relacemi", 7 jazyků) a při ukládání se starý klíč v `localStorage` přesune do relace, pokud volba není zaškrtnuta. Otestováno v prohlížeči.

### 11. října 2026
- Přístupnost: obsah zabalen do <main>, dekorativní canvas skrytý před čtečkami obrazovky, popisky svázané s poli (axe: 0 porušení).
- Údaje „dnes" (univerzální čísla, BaZi) se počítají dynamicky z aktuálního data; nezůstala žádná zastaralá pevná data. Inline atributy `on*` (22) byly nahrazeny delegovaným dispečerem (`data-click` / `data-change` / `data-input` / `data-keydown`, seznam povolených funkcí, argumenty JSON) a CSP používá pro skript hash, bez `'unsafe-inline'` pro skripty (zůstává pro styly; `connect-src http: https:` zůstává kvůli konfigurovatelné adrese AI modelu).
- Nové: export/import JSON uložených portrétů, „Kopírovat shrnutí", zpráva o neplatném datu (v 7 jazycích). Snímek obrazovky aktualizován.

## Licence

MIT — viz soubor `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Případné knihovny třetích stran obsažené v souboru si zachovávají své vlastní licence.

Licence: MIT (viz soubor LICENSE). Kontakt: alexio@trom.tf

Totéž prohlášení se objevuje v záhlaví HTML a v patičce aplikace (RO + EN). Text licence je v souboru LICENSE.

## Audit

Audit: 2026-10-10 — ověřeno pomocí Playwright a axe-core (všechny karty, oba motivy); ověřeno v kódu: jediný `fetch` (karta AI, při akci, na nastavenou adresu); jméno z odkazu `#n=` i z polí, testované s `<img onerror>`, se nespustí (je escapováno). Opraveno: chybějící popisky u polí data/času, kontrast ve světlém motivu, přístupný název posuvníku biorytmu.

## Autor

Alexio — Alexandru-Ionuț Chiuță. Kontakt: alexio@trom.tf

## Anglické shrnutí

NumeroLogIA je jednosouborový numerologický nástroj (pythagorejský a chaldejský systém, mistrovská čísla, cykly, rodná mřížka, kalkulačka jmen, kompatibilita, BaZi, biorytmus) v 9 jazycích, s uloženými portréty v localStorage. Volitelná karta AI komunikuje pouze s koncovým bodem, který nastavíte (výchozí: lokální Ollama na localhost:11434); u vzdáleného koncového bodu by se tam odeslaly vaše vstupy. Žádná telemetrie ani zdroje třetích stran. Licence: MIT (viz soubor LICENSE) (kontakt: alexio@trom.tf).

Kolo 3 (2026-10-11): přidáno výslovné prohlášení o licenci (dříve nedeklarováno) (záhlaví, patička, README); přidáno CSP; esoterický motiv a ukládání klíče API zůstávají rozhodnutím autora.
