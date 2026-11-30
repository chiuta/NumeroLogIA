# NumeroLogIA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

**Versio:** 2.1.3 · **Ultima renovatio:** 2026-11-22

**Status:** stabilis; instrumentum a cursu distinguit et ad Numerologie ducit · **Sine rete:** plene (nullae petitiones retis)

Linguae interfaciei: **Română, English, Français, Italiano, Español, Português (PT), Català, Deutsch, Magyar**

Numerologia Pythagorica et Chaldaica, cum analysi cyclorum, congruentia et oraculo AI optionali, quod in exemplari linguae tuo locali operatur.

**Applicatio viva:** https://chiuta.github.io/NumeroLogIA/

![Imago screenshot](screenshot.en.png)

## Quid sit

NumeroLogIA "imaginem" numerologicam computat ex toto nomine nativitatis, ex die natali et, si placet, ex hora natali. Applicatio numerologia Pythagorica utitur (cum optione Chaldaica), numeros magistros 11/22/33 servat et debita karmica 13/14/16/19 notat; computationes gradatim ostenduntur. Applicatio aperte declarat numerologiam esse systema symbolicum traditicium, ad meditationem personalem et exploratio culturalem oblatum, non scientiam.

## Facultates

- Interfacies in 9 linguis: Anglica, Romanica, Italica, Hispanica, Gallica, Lusitana, Catalana, Germanica, Hungarica.
- Commutator systematis **Pythagoras / Chaldaeus**; thema clarum/obscurum (bottone ◐); **⎙** ad imprimendum / servandum ut PDF.
- Tabulae: **Profile**, **Cycles**, **Birth grid**, **Name calculator**, **Compatibility**, **Universal & Reference**, **BaZi**, **Biorhythm**, **AI**, **Saved**.
- Bottones in Profile: **Reveal the portrait**, **Save the portrait**, **Copy shareable link**, **Example**, **PDF report**.
- Calculator valoris numerici pro quovis nomine vel verbo, littera per litteram resolutus (vocales et consonantes), in utroque systemate, et comparatio duorum nominum (nomina scaenica, nomina maritalia, pseudonyma).
- Congruentia inter duas personas (Life Path, Expression, Soul Urge).
- Numeri universales diei et plena numerorum referentia.
- **Imagines servatae** in navigatro, cum **exportatione / importatione JSON** (copia tuta; in importatione nomen, dies et hora comprobantur, duplicata removentur, maximum 50 inscriptiones, fasciculus infra 1 MB).
- **Summarium describere** (Profile): numeri principales ut textus simplex, cum nota numerologiam nulla scientifica comprobatione carere; dies invalidus insertus nunc nuntium gignit.
- **Oraculum AI** (optionale): synthesis imaginis, directio pro hodierno die, interpretatio congruentiae et quaestiones liberae, ad exemplar linguae missae ad inscriptionem a te ipso constitutam (praedefinite: Ollama localis). Exemplaria instituta enumerare et exemplaria per Ollama deferre potest.

## Manuale usoris

1. Linguam ex indice linguarum et systema (Pythagoras vel Chaldaeus) elige.
2. In "Profile" totum nomen nativitatis (signa diacritica normalizantur), diem natalem et, si vis, horam insere; preme **Reveal the portrait** (Enter in campis idem facit). **Example** data demonstrativa implet.
3. Tabulas Cycles, Birth grid, BaZi et Biorhythm percurre ad reliquam analysin.
4. Pro quovis verbo "Name calculator" utere; pro duabus personis "Compatibility".
5. **Save the portrait** eam in tabula "Saved" servat; **Copy shareable link** nomen, diem, horam, linguam et systema in nexum ponit.
6. **PDF report** vel **⎙** dialogum impressionis navigatri aperiunt, ex quo PDF servare potes.
7. Pro tabula AI: Ollama (vel aliud servitorem OpenAI-compatibilem) installa, exemplar incipe, "Settings" aperi, inscriptionem (praedefinite `http://localhost:11434/v1`) et exemplar inspice, preme servare / probare, deinde actionem elige. Si pagina ex situ interretiali praebetur, applicatio te monet ut Ollama cum `OLLAMA_ORIGINS=*` incipias ad nexum e navigatro permittendum.

## Renuntiatio

Contentum informativum/oblectationis, sine comprobatione scientifica: numerologia, BaZi, astrologia et biorhythmus sunt systemata symbolica traditicia vel popularia, non scientiae, et nullas praedictiones neque consilia medica, oeconomica vel iuridica praebent. Applicatio in pede paginae "Notam sinceram" exhibet; textus ab AI generati errare vel fictos esse possunt.

## Secretum et rete

- **Repositorium locale (localStorage):** `numerologia.saved_v1` (imagines servatae), claves `numerologia.pref.*` (lingua, systema, thema) et `numerologia.ai.*` (inscriptio, exemplar et, si eam inseris, clavis API oraculi AI: praedefinite tantum in `sessionStorage` servatur (donec tabula claudatur) et in `localStorage` non cryptata pervenit tantum si "Remember the key between sessions" signas; applicatio nunc monitionem conspicuam sub campo "API key" in AI Settings exhibet, in omnibus 7 linguis).
- **Rete:** computationes numerologicae nullas petitiones faciunt. Solae petitiones possibiles sunt eae ex tabula AI, tantum cum actionem AI (vel enumerationem/delationem exemplarium) premis, ad inscriptionem a te configuratam, praedefinite `http://localhost:11434` (Ollama in computatro tuo). Si inscriptionem remotam constituis, nomina, data et quaestiones tuae ad illum servitorem perveniunt. Applicatio nullas claves, analytica neque telemetriam includit et nulla subsidia tertiarum partium onerat; norma CSP (`default-src 'none'`, `connect-src http: https:`) paginam ab omni alio onere cohibet.
- Nexus communicabilis in parte post `#` nomen et diem insertos continet (hash in omni computatione renovatur, itaque etiam in sera inscriptionis/historia navigatri apparet, sed ad nullum servitorem non mittitur); nuntius confirmationis copiae nunc aperte dicit nexum nomen et diem natalem continere; conscie communica.

## Localiter / sine rete currere

Defer `index.html` et in navigatro aperi; numerologia sine interrete operatur. Oraculum AI servitorem exemplarium localem (exempli gratia Ollama) vel inscriptionem tuae electionis requirit.

## NumeroLogIA vs. Numerologie: instrumentum vs. cursus (2026-10-27)

Brevis nota in imo applicationis (9 linguae) differentiam explicat et ad applicationem sororem ducit: **NumeroLogIA est instrumentum** (imago numerica, cycli, congruentia, BaZi), dum **[Numerologie](https://chiuta.github.io/Numerologie/) est cursus** (historia, systemata Pythagorica/Chaldaica/Cabbalistica, exercitationes, quaestionarium). Complementariae, separatae applicationes sunt: **non coniunctae sunt** et nullum contentum remotum est.

## Historia / Tabula mutationum

### 1.2.8 — 2026-10-23

Auditio: accessibilitas. Tituli sectionum nunc gradum titulorum constantem habent (aria-level, sine mutatione visuali) et linea caudicum occultorum in columnis BaZi contrastum satisfacit (11 px, sine opacitate reducta). axe: 0 violationes in decem tabulis ad 360 px, obscuro et claro.

### 1.2.7 — 2026-10-23

- Repositorium: claves nunc praefixum applicationis gerunt (`numerologia.saved_v1`, `numerologia.pref.*`, `numerologia.ai.*`); data existentia automatice in initio ex veteribus clavibus migrantur (`numerologie_saved_v1`, `num_pref_*`, `num_ai_*`), et copiae tutae veteres `.fff.json` adhuc importantur (fff-kit 1.2.0).

### 1.2.5 — 2026-10-22

fff-kit 1.1.4: areae tactus et magnitudo textus minima.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iterationes, protectio contra clickjacking

### 1.2.3 — 2026-10-22
- Antequam oraculum AI data personalia (diem natalem, nomen) mittat, inscriptio exemplaris comprobatur (http/https tantum) et, pro quovis servitore qui non est in hoc instrumento vel in rete locali, consensus expressus petitur (per hospitem pro sessione memoratus); confirmatio deletionis ut dialogus proprius; textus admonitionis 12 px.

### 1.2.2 — 2026-10-22
- Nota de licentia/contactu in pede in omnes linguas interfaciei translata.

### 1.1.0 — 2026-10-14
- Copia tuta et notatio datorum (fff-kit).

### 12 Octobris 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: versio et dies ultimae renovationis in applicatione ostenduntur

### 11 Octobris 2026 (secunda inscriptio)
- Securitas: clavis API oraculi AI praedefinite tantum pro sessione servatur; repositio in `localStorage` est optio expressa ("Remember the key between sessions", 7 linguae), et in servando clavem veterem in `localStorage` ad sessionem movetur si optio non signata est. In navigatro probatum.

### 11 Octobris 2026
- Accessibilitas: contentum in <main> involutum, canvas decorativus a lectoribus screen occultatus, etiquettae campis ligatae (axe: 0 violationes).
- Data "hodie" (numeri universales, BaZi) dynamice ex die currenti computantur; nullae dies fixae obsoletae exstant. Attributa inline `on*` (22) per dispatcher delegatum substituta sunt (`data-click` / `data-change` / `data-input` / `data-keydown`, index functionum permissarum, argumenta JSON) et CSP hash pro scripto utitur, sine `'unsafe-inline'` pro scriptis (manet pro stilis; `connect-src http: https:` manet pro inscriptione exemplaris AI configurabili).
- Novum: exportatio/importatio JSON imaginum servatarum, "Copy the summary", nuntius pro die invalido (in 7 linguis). Screenshot renovatum.

## Licentia

MIT — vide fasciculum `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Bibliothecae tertiarum partium in fasciculo inclusae suas licentias servant.

Licentia: MIT (vide fasciculum LICENSE). Contactus: alexio@trom.tf

Eadem declaratio in capite HTML et in pede applicationis apparet (RO + EN). Textus licentiae in fasciculo LICENSE est.

## Auditio

Auditio: 2026-10-10 — comprobatum cum Playwright et axe-core (omnes tabulae, ambo themata); in codice comprobatum: unum `fetch` (tabula AI, ad actionem, ad inscriptionem configuratam); nomen ex nexu `#n=` et ex campis, cum `<img onerror>` probatum, non exsequitur (evasum). Correcta: etiquettae deficientes in campis diei/horae, contrastus in themate claro, nomen accessibile in regulatore biorhythmi.

## Auctor

Alexio — Alexandru-Ionuț Chiuță. Contactus: alexio@trom.tf

## Summarium Anglicum

NumeroLogIA est instrumentum numerologicum in uno fasciculo (systemata Pythagorica et Chaldaica, numeri magistri, cycli, tabula nativitatis, calculator nominum, congruentia, BaZi, biorhythmus) in 9 linguis, cum imaginibus servatis in localStorage. Tabula AI optionalis tantum cum termino a te configurato communicat (praedefinite: Ollama locale ad localhost:11434); cum termino remoto, data tua illuc mitterentur. Nulla telemetria neque subsidia tertiarum partium. Licentia: MIT (vide fasciculum LICENSE) (contactus: alexio@trom.tf).

Circuitus 3 (2026-10-11): declaratio licentiae expressa (antea non declarata) addita (caput, pes, README); CSP addita; thema esotericum et repositio clavis API decisiones auctoris manent.
