# NumeroLogIA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Versiya:** 2.1.3 · **Soñki yañartma:** 2026-11-22

**Vaziyet:** sabit; alet ile kurs arasındaki farqnı añlata ve Numerologie'ge baglantı bere · **Oflayn:** tam (ağ soraması yoq)

Arayüz tilleri: **Română, English, Français, Italiano, Español, Português (PT), Català, Deutsch, Magyar**

Devir tahlili, uyuşuvlıq ve öz yerli modeliñizde işleyücü ihtiyariy bir yapay zekâ kâhini olğan Pifagorcılar ve Kaldeylilerniñ numerologiyası.

**Canlı ilova:** https://chiuta.github.io/NumeroLogIA/

![Ekran körünişi](screenshot.en.png)

## Bu nedir

NumeroLogIA, tuvğan adnıñ tam şeklinden, tuvğan künden ve ihtiyariy olaraq tuvğan saattan numerologik bir "portret" esaplay. İlova Pifagorcılarnıñ numerologiyasını (Kaldey ihtiyarı ile) qullana, 11/22/33 usta sayılarını saqlay ve 13/14/16/19 karmik borçlarını işaretley; esaplamalar adım-adım kösterile. İlova numerologiyanıñ an'anevi bir remizli sistema olğanını, şahsiy fikir yürsetüv ve medeniy keşif içün teklif etilgenini ve ilim olmağanını açıq ayta.

## İmkânlar

- 9 tilde arayüz: İngilizce, Romence, İtalyanca, İspanyolca, Fransızca, Portugalca, Katalanca, Nemseçe, Macarca.
- **Pifagor / Kaldey** sistema deñiştirgiçi; açıq/qara tema (◐ töymesi); basıp çıqarmaq / PDF olaraq saqlamaq içün **⎙**.
- Sekmeler: **Profil**, **Devirler**, **Tuvuş cedveli**, **Ad esaplayıcısı**, **Uyuşuvlıq**, **Umumiy ve Malumat**, **BaZi**, **Biyoritm**, **YZ**, **Saqlanğanlar**.
- Profildeki töymeler: **Portretni açıq et**, **Portretni sakla**, **Paylaşılğan baglantını nusqala**, **Misal**, **PDF raporı**.
- Er bir ad yaki söz içün, er arifke ayrılıp (sesli ve sessiz arifler), eki sistemada sayı qıymeti esaplayıcısı ve eki adnıñ (sahne adları, evlilik soyadları, tahalluslar) qıyaslanuvı.
- Eki kişi arasında uyuşuvlıq (Ömür Yolu, İfade, Ruh İstegi).
- Künniñ umumiy sayıları ve sayılarnıñ tam malumat bölümi.
- Brauzerde **saqlanğan portretler**, **JSON ihraç / idhal** ile (yedek; idhalda ad, tarih ve saat tekşerile, tekrarlanğanları çıqarıla, azamiy 50 yazma, dosye 1 MB'tan kiçik).
- **Hulâsanı nusqala** (Profil): baş sayılar sade metin olaraq, numerologiyanıñ ilmiy tasdiqı yoq olğanı haqqında nota ile; kirsetilgen yaramaz tarih endi bir haber çıqara.
- **YZ kâhini** (ihtiyariy): portret sentezi, bugün içün yol kösterüv, uyuşuvlıq izaatı ve serbest şekilli suallar; öziñiz belgilegen adresteki til modeline yollana (kelişik: yerli Ollama). Quruldığan modellerni sıralay ve Ollama vasıtasınen modeller indire bile.

## Qullanıcı qılavuzı

1. Til tizmesinden tilni ve sistemanı (Pifagor yaki Kaldey) saylañız.
2. "Profil"de tuvğan adnıñ tam şeklini (diakritikler normallaştırıla), tuvğan tarihni ve istesañiz saatni kirsetiñiz; **Portretni açıq et** töymesine basıñız (sahalarda Enter aynı işni kösterir). **Misal** tanıştırıv malümatlarını toldura.
3. Tahlilniñ qalğanı içün Devirler, Tuvuş cedveli, BaZi ve Biyoritm sekmelerinden keçiñiz.
4. Er bir söz içün "Ad esaplayıcısı"nı, eki kişi içün "Uyuşuvlıq"nı qullanıñız.
5. **Portretni sakla** onı "Saqlanğanlar" sekmesinde saqlay; **Paylaşılğan baglantını nusqala** adnı, tarihni, saatni, tilni ve sistemanı baglantığa qoya.
6. **PDF raporı** yaki **⎙** brauzerniñ basıp çıqarmaq diyalog penceresini aça; ondan PDF olaraq saqlap olasıñız.
7. YZ sekmesi içün: Ollama'nı (yaki OpenAI ile uyuşqan başqa bir sunucını) quruñız, bir model başlatıñız, "Sazlamalar"nı açıñız, adresni (kelişik `http://localhost:11434/v1`) ve modelni tekşeriñiz, saqla / sına töymesine basıñız, soñra bir areket saylañız. Sayfa bir web saytından berilse, ilova brauzerden baglanuvğa izin bermek içün Ollama'nı `OLLAMA_ORIGINS=*` ile başlatmañıznı ayta.

## Mesuliyetten voz keçüv

Malümat/eglence mazmunı olıp, ilmiy tasdıqı yoq: numerologiya, BaZi, astrologiya ve biyoritm an'anevi yaki meşur remizli sistemalar olıp, ilim degil; olar ne tahminler, ne de tıbbiy, malî yaki ukukıy tavsiyeler bermeyler. İlova altbilgide bir "Samimiy nota" köstere; yapay zekâ tarafından yaratılğan metinler yañlış yaki uydurılğan ola bile.

## Mahremiyet ve ağ

- **Yerli saqlav (localStorage):** `numerologia.saved_v1` (saqlanğan portretler), `numerologia.pref.*` açqıçları (til, sistema, tema) ve `numerologia.ai.*` (YZ kâhininiñ adresi, modeli ve kirsetseñiz API açqıçı: kelişik olaraq tek `sessionStorage`de (sekme yapılğanğa qadar) saqlana ve tek "Açqıçnı sessiyalar arasında esimde tut" quticığını işaretleseñiz şifrelenmegen alda `localStorage`ge çıqa; ilova endi YZ Sazlamalarındaki "API açqıçı" sahasınıñ astında, 7 tilniñ ekisinde de körünür bir ihtar köstere).
- **Ağ:** numerologik esaplamalar eç bir soramalar yapmaylar. Mümkün olğan yekâne soramalar YZ sekmesindendir; tek bir YZ areketine (yaki model sıralavına/indirüvine) basqanıñızda, sazlağan adresiñizge, kelişik olaraq `http://localhost:11434` adresine (öz kompyuteriñizdeki Ollama) yollana. Uzaq bir adres belgileseñiz, adlarıñız, malümatlarıñız ve suallarıñız şu sunucığa yetişe. İlovada açqıçlar, analitika yaki telemetriya yoq ve üçünci taraf resurslar yüklenmey; bir CSP siyaseti (`default-src 'none'`, `connect-src http: https:`) sayfanı başqa er türlü yüklevden kısıtlay.
- Paylaşılğan baglantı, `#` işaretinden soñraki qısımda kirsetilgen adnı ve tarihni ihtiva ete (hash er esaplavda yañartıla, bunıñ içün adres satırında/brauzer tarihçesinde de körüne, amma eç bir sunucığa yollanmay); nusqalav tasdıq haberi endi baglantınıñ adnı ve tuvğan tarihni ihtiva etkenini açıq ayta; şuurlı şekilde paylaşıñız.

## Yerli / oflayn işletüv

`index.html` dosyesini indirip brauzerde açıñız; numerologiya internetsiz işley. YZ kâhini içün yerli bir model sunucısı (meselâ Ollama) yaki saylağan adresiñiz kerek.

## NumeroLogIA ve Numerologie: alet ve kurs (2026-10-27)

İlovanıñ astındaki qısqa bir nota (9 tilde) farqnı añlata ve qardaş ilovağa baglantı bere: **NumeroLogIA bir aletdir** (sayılı portret, devirler, uyuşuvlıq, BaZi), **[Numerologie](https://chiuta.github.io/Numerologie/) ise bir kursdır** (tarih, Pifagorcı/Kaldey/Kabalacı sistemalar, temrinler, imtihan). Olar bir-birini tamamlağan, ayrı ilovalardır: **birleştirilmediler** ve eç bir mazmun çıqarılmadı.

## Tarih / Deñişiklikler jurnalı

### 1.2.8 — 2026-10-23

Teftiş: erişilebilirlik. Bölüm başlıqları endi muvafıq bir başlıq seviyesine saip (aria-level, körünişte deñişiklik yoq) ve BaZi sütunlarındaki gizli gövdeler satırı kontrastnı qanaatlandıra (11 px, azaltılğan opaklıq yoq). axe: 360 px'te, qara ve açıq temada on sekmeniñ ekisinde de 0 bozuv.

### 1.2.7 — 2026-10-23

- Saqlav: açqıçlar endi ilova önekini taşıylar (`numerologia.saved_v1`, `numerologia.pref.*`, `numerologia.ai.*`); bar olğan malümatlar başlanğıçta eski açqıç(lar)dan (`numerologie_saved_v1`, `num_pref_*`, `num_ai_*`) avtomatik köçürile ve eski `.fff.json` yedekleri yañıdan idhal etile bile (fff-kit 1.2.0).

### 1.2.5 — 2026-10-22

fff-kit 1.1.4: tutunuv maqsatları ve eñ kiçik metin ölçüsi.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 tekrarlav, clickjacking'ge qarşı qorçalav

### 1.2.3 — 2026-10-22
- YZ kâhini şahsiy malümatlarnı (tuvğan tarih, ad) yollamazdan evel, model adresi tekşerile (tek http/https) ve bu cihazda yaki yerli ağda olmağan er sunucı içün açıq razılıq soralır (sessiya devamında er hostqa ayrı esinde tutula); silüv tasdığı öz diyalog penceresinde; ipucı metni 12 px.

### 1.2.2 — 2026-10-22
- Altbilgideki lisenziya/aloqa notası bütün arayüz tillerine tercime etildi.

### 1.1.0 — 2026-10-14
- Yedeklev ve malümat etiketlev (fff-kit).

### 2026 senesi 12 oktyabr (v1.0.0)
- 1.0.0 — 2026-10-12: versiya ve soñki yañartma tarihi ilovada kösterile

### 2026 senesi 11 oktyabr (ekinci yazma)
- Emniyet: YZ kâhininiñ API açqıçı kelişik olaraq tek sessiya içün saqlana; `localStorage`de saqlav açıq bir ihtiyardır ("Açqıçnı sessiyalar arasında esimde tut", 7 til) ve saqlağanda, ihtiyar işaretlenmegen olsa, `localStorage`degi eski açqıç sessiyağa köçürile. Brauzerde sınaldı.

### 2026 senesi 11 oktyabr
- Erişilebilirlik: mazmun <main> içine alındı, süsleyici canvas ekran oquvcılardan gizlendi, etiketler sahalarğa baglandı (axe: 0 bozuv).
- "Bugün" malümatları (umumiy sayılar, BaZi) cari tarihten dinamik olaraq esaplanıla; eskirgen sabit tarihler yoq. Satır içi `on*` atributları (22) delege etilgen bir dağıtıcı ile (`data-click` / `data-change` / `data-input` / `data-keydown`, fonksiyalarnıñ izin tizmesi, JSON argumentleri) deñiştirildi ve CSP sçript içün bir hash qullana, sçriptler içün `'unsafe-inline'` yoq (stiller içün qala; sazlanabilir YZ model adresi içün `connect-src http: https:` qala).
- Yañı: saqlanğan portretlerniñ JSON ihraç/idhalı, "Hulâsanı nusqala", yaramaz tarih içün haber (7 tilde). Ekran körünişi yañartıldı.

## Lisenziya

MIT — `LICENSE` dosyesine baqıñız. © 2026 Alexandru-Ionuț Chiuță (Alexio). Dosyege kirsetilgen üçünci taraf kitaphaneleri öz lisenziyalarını saqlaylar.

Lisenziya: MIT (LICENSE dosyesine baqıñız). Aloqa: alexio@trom.tf

Aynı beyanat HTML başlığında ve ilovanıñ altbilgisinde (RO + EN) bar. Lisenziya metni LICENSE dosyesindedir.

## Teftiş

Teftiş: 2026-10-10 — Playwright ve axe-core ile tekşerildi (bütün sekmeler, eki tema da); kodda tekşerildi: yekâne bir `fetch` (YZ sekmesi, arekette, sazlanğan adresge); `#n=` baglantısından ve sahalardan kelgen ad, `<img onerror>` ile sınalıp, işletilmey (qaçırıla). Tüzetildi: tarih/saat sahalarındaki eksik etiketler, açıq temadaki kontrast, biyoritm sürgiçindeki erişilebilir ad.

## Müellif

Alexio — Alexandru-Ionuț Chiuță. Aloqa: alexio@trom.tf

## İngilizce hulâsa

NumeroLogIA, 9 tilde bir dosyeli numerologiya aletidir (Pifagorcı ve Kaldey sistemaları, usta sayılar, devirler, tuvuş cedveli, ad esaplayıcısı, uyuşuvlıq, BaZi, biyoritm); saqlanğan portretler localStorage'de tutula. İhtiyariy bir YZ sekmesi tek siz sazlağan bir soñ noqta ile soylaşa (kelişik: localhost:11434 adresindeki yerli Ollama); uzaq bir soñ noqta ile kirsetüvleriñiz oña yollanır. Telemetriya yaki üçünci taraf resurslar yoq. Lisenziya: MIT (LICENSE dosyesine baqıñız) (aloqa: alexio@trom.tf).

3-nci devir (2026-10-11): açıq lisenziya beyanı (evelce beyan etilmegen edi) kirsetildi (başlıq, altbilgi, README); CSP kirsetildi; ezoterik tema ve API açqıçınıñ saqlanuvı müellifniñ qararı olaraq qala.
