# NumeroLogIA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Sürüm:** 2.1.3 · **Son güncelleme:** 2026-11-22

**Durum:** kararlı; araç ile kurs arasındaki farkı açıklar ve Numerologie'ye bağlantı verir · **Çevrimdışı:** tam (ağ isteği yok)

Arayüz dilleri: **Română, English, Français, Italiano, Español, Português (PT), Català, Deutsch, Magyar**

Döngü analizi, uyumluluk ve kendi yerel modelinizde çalışan isteğe bağlı bir yapay zekâ kâhini içeren Pisagorcu ve Keldani numeroloji.

**Canlı uygulama:** https://chiuta.github.io/NumeroLogIA/

![Ekran görüntüsü](screenshot.en.png)

## Nedir

NumeroLogIA, tam doğum adından, doğum tarihinden ve isteğe bağlı olarak doğum saatinden numerolojik bir "portre" hesaplar. Uygulama Pisagorcu numerolojiyi (Keldani seçeneğiyle) kullanır, 11/22/33 usta sayılarını korur ve 13/14/16/19 karmik borçlarını işaretler; hesaplamalar adım adım gösterilir. Uygulama, numerolojinin geleneksel bir simgesel sistem olduğunu, kişisel düşünme ve kültürel keşif için sunulduğunu ve bir bilim olmadığını açıkça belirtir.

## Özellikler

- 9 dilde arayüz: İngilizce, Romence, İtalyanca, İspanyolca, Fransızca, Portekizce, Katalanca, Almanca, Macarca.
- **Pisagor / Keldani** sistem anahtarı; açık/koyu tema (◐ düğmesi); yazdırmak / PDF olarak kaydetmek için **⎙**.
- Sekmeler: **Profil**, **Döngüler**, **Doğum ızgarası**, **İsim hesaplayıcı**, **Uyumluluk**, **Evrensel ve Başvuru**, **BaZi**, **Biyoritim**, **YZ**, **Kaydedilenler**.
- Profil'deki düğmeler: **Portreyi ortaya çıkar**, **Portreyi kaydet**, **Paylaşılabilir bağlantıyı kopyala**, **Örnek**, **PDF raporu**.
- Herhangi bir isim veya sözcük için, harf harf (ünlüler ve ünsüzler) ayrıştırılmış, her iki sistemde sayısal değer hesaplayıcısı ve iki ismin (sahne adları, evlilik soyadları, takma adlar) karşılaştırılması.
- İki kişi arasında uyumluluk (Yaşam Yolu, İfade, Ruh Arzusu).
- Günün evrensel sayıları ve sayıların eksiksiz bir başvuru kaynağı.
- Tarayıcıda **kaydedilmiş portreler**, **JSON dışa / içe aktarma** ile (yedek; içe aktarmada ad, tarih ve saat doğrulanır, yinelenenler kaldırılır, en çok 50 kayıt, dosya 1 MB'tan küçük).
- **Özeti kopyala** (Profil): ana sayılar düz metin olarak, numerolojinin bilimsel bir doğrulaması olmadığı notuyla; girilen geçersiz bir tarih artık bir ileti üretir.
- **YZ kâhini** (isteğe bağlı): portre sentezi, bugün için rehberlik, uyumluluk yorumu ve serbest biçimli sorular; kendi belirlediğiniz bir adresteki dil modeline gönderilir (varsayılan: yerel Ollama). Kurulu modelleri listeleyebilir ve Ollama aracılığıyla model indirebilir.

## Kullanım kılavuzu

1. Dil listesinden dili ve sistemi (Pisagor veya Keldani) seçin.
2. "Profil" bölümünde tam doğum adını (aksanlı harfler normalleştirilir), doğum tarihini ve isterseniz saati girin; **Portreyi ortaya çıkar** düğmesine basın (alanlarda Enter aynı işi yapar). **Örnek**, gösterim verilerini doldurur.
3. Analizin geri kalanı için Döngüler, Doğum ızgarası, BaZi ve Biyoritim sekmelerine göz atın.
4. Herhangi bir sözcük için "İsim hesaplayıcı"yı, iki kişi için "Uyumluluk"u kullanın.
5. **Portreyi kaydet** onu "Kaydedilenler" sekmesinde saklar; **Paylaşılabilir bağlantıyı kopyala** adı, tarihi, saati, dili ve sistemi bağlantıya koyar.
6. **PDF raporu** veya **⎙** tarayıcının yazdırma iletişim kutusunu açar; buradan PDF olarak kaydedebilirsiniz.
7. YZ sekmesi için: Ollama'yı (veya OpenAI uyumlu başka bir sunucuyu) kurun, bir model başlatın, "Ayarlar"ı açın, adresi (varsayılan `http://localhost:11434/v1`) ve modeli kontrol edin, kaydet / sına düğmesine basın, ardından bir eylem seçin. Sayfa bir web sitesinden sunuluyorsa, uygulama tarayıcıdan bağlantıya izin vermek için Ollama'yı `OLLAMA_ORIGINS=*` ile başlatmanızı söyler.

## Sorumluluk reddi

Bilgilendirme/eğlence içeriği olup bilimsel doğrulaması yoktur: numeroloji, BaZi, astroloji ve biyoritim geleneksel veya popüler simgesel sistemlerdir, bilim değildir; tahmin ya da tıbbi, mali veya hukuki tavsiye sunmaz. Uygulama alt bilgide bir "Dürüst not" gösterir; yapay zekâ tarafından üretilen metinler yanlış veya uydurma olabilir.

## Gizlilik ve ağ

- **Yerel depolama (localStorage):** `numerologia.saved_v1` (kaydedilmiş portreler), `numerologia.pref.*` anahtarları (dil, sistem, tema) ve `numerologia.ai.*` (YZ kâhininin adresi, modeli ve girerseniz API anahtarı: varsayılan olarak yalnızca `sessionStorage` içinde (sekme kapanana kadar) tutulur ve yalnızca "Anahtarı oturumlar arasında hatırla" kutusunu işaretlerseniz şifrelenmeden `localStorage` içine ulaşır; uygulama artık YZ Ayarları'ndaki "API anahtarı" alanının altında, 7 dilin tümünde görünür bir uyarı gösterir).
- **Ağ:** numerolojik hesaplamalar hiçbir istek yapmaz. Olası tek istekler YZ sekmesinden gelenlerdir; yalnızca bir YZ eylemine (veya model listelemeye/indirmeye) bastığınızda, yapılandırdığınız adrese, varsayılan olarak `http://localhost:11434` adresine (kendi bilgisayarınızdaki Ollama) gönderilir. Uzak bir adres belirlerseniz adlarınız, verileriniz ve sorularınız o sunucuya ulaşır. Uygulama anahtar, analitik veya telemetri içermez ve üçüncü taraf kaynak yüklemez; bir CSP ilkesi (`default-src 'none'`, `connect-src http: https:`) sayfayı başka her türlü yüklemeden kısıtlar.
- Paylaşılabilir bağlantı, `#` işaretinden sonraki bölümde girilen adı ve tarihi içerir (karma her hesaplamada güncellenir, bu nedenle adres çubuğunda/tarayıcı geçmişinde de görünür, ancak hiçbir sunucuya gönderilmez); kopyalama onay iletisi artık bağlantının adı ve doğum tarihini içerdiğini açıkça belirtir; bilinçli olarak paylaşın.

## Yerel / çevrimdışı çalıştırma

`index.html` dosyasını indirin ve bir tarayıcıda açın; numeroloji internetsiz çalışır. YZ kâhini için yerel bir model sunucusu (örneğin Ollama) veya seçtiğiniz bir adres gerekir.

## NumeroLogIA ve Numerologie: araç ve kurs (2026-10-27)

Uygulamanın altındaki kısa bir not (9 dilde) farkı açıklar ve kardeş uygulamaya bağlantı verir: **NumeroLogIA bir araçtır** (sayısal portre, döngüler, uyumluluk, BaZi), **[Numerologie](https://chiuta.github.io/Numerologie/) ise bir kurstur** (tarih, Pisagorcu/Keldani/Kabalacı sistemler, alıştırmalar, sınav). Birbirini tamamlayan, ayrı uygulamalardır: **birleştirilmediler** ve hiçbir içerik kaldırılmadı.

## Geçmiş / Değişiklik günlüğü

### 1.2.8 — 2026-10-23

Denetim: erişilebilirlik. Bölüm başlıkları artık tutarlı bir başlık düzeyine sahip (aria-level, görsel değişiklik yok) ve BaZi sütunlarındaki gizli gövdeler satırı kontrastı karşılıyor (11 px, azaltılmış opaklık yok). axe: 360 px'te, koyu ve açık temada on sekmenin tümünde 0 ihlal.

### 1.2.7 — 2026-10-23

- Depolama: anahtarlar artık uygulama önekini taşıyor (`numerologia.saved_v1`, `numerologia.pref.*`, `numerologia.ai.*`); mevcut veriler başlangıçta eski anahtar(lar)dan (`numerologie_saved_v1`, `num_pref_*`, `num_ai_*`) otomatik olarak taşınır ve eski `.fff.json` yedekleri hâlâ içe aktarılır (fff-kit 1.2.0).

### 1.2.5 — 2026-10-22

fff-kit 1.1.4: dokunma hedefleri ve en küçük metin boyutu.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600.000 yineleme, tıklama hırsızlığı (clickjacking) koruması

### 1.2.3 — 2026-10-22
- YZ kâhini kişisel verileri (doğum tarihi, ad) göndermeden önce model adresi doğrulanır (yalnızca http/https) ve bu cihazda veya yerel ağda olmayan her sunucu için açık onay istenir (oturum boyunca ana makine başına hatırlanır); silme onayı kendi iletişim kutusunda; ipucu metni 12 px.

### 1.2.2 — 2026-10-22
- Alt bilgideki lisans/iletişim notu tüm arayüz dillerine çevrildi.

### 1.1.0 — 2026-10-14
- Yedekleme ve veri etiketleme (fff-kit).

### 12 Ekim 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: sürüm ve son güncelleme tarihi uygulamada gösterilir

### 11 Ekim 2026 (ikinci kayıt)
- Güvenlik: YZ kâhininin API anahtarı varsayılan olarak yalnızca oturum boyunca tutulur; `localStorage` içinde saklama açık bir seçenektir ("Anahtarı oturumlar arasında hatırla", 7 dil) ve kaydederken, seçenek işaretli değilse `localStorage` içindeki eski bir anahtar oturuma taşınır. Tarayıcıda sınandı.

### 11 Ekim 2026
- Erişilebilirlik: içerik <main> içine alındı, süsleme amaçlı canvas ekran okuyuculardan gizlendi, etiketler alanlara bağlandı (axe: 0 ihlal).
- "Bugün" verileri (evrensel sayılar, BaZi) geçerli tarihten dinamik olarak hesaplanır; güncelliğini yitirmiş sabit tarih yoktur. Satır içi `on*` öznitelikleri (22) devredilmiş bir dağıtıcıyla (`data-click` / `data-change` / `data-input` / `data-keydown`, işlev izin listesi, JSON bağımsız değişkenleri) değiştirildi ve CSP betik için bir karma kullanır, betikler için `'unsafe-inline'` yoktur (stiller için kalır; yapılandırılabilir YZ model adresi için `connect-src http: https:` kalır).
- Yeni: kaydedilmiş portrelerin JSON dışa/içe aktarımı, "Özeti kopyala", geçersiz tarih için ileti (7 dilde). Ekran görüntüsü güncellendi.

## Lisans

MIT — `LICENSE` dosyasına bakın. © 2026 Alexandru-Ionuț Chiuță (Alexio). Dosyaya dahil edilen üçüncü taraf kitaplıkları kendi lisanslarını korur.

Lisans: MIT (LICENSE dosyasına bakın). İletişim: alexio@trom.tf

Aynı beyan HTML başlığında ve uygulamanın alt bilgisinde (RO + EN) yer alır. Lisans metni LICENSE dosyasındadır.

## Denetim

Denetim: 2026-10-10 — Playwright ve axe-core ile doğrulandı (tüm sekmeler, her iki tema); kodda doğrulandı: tek bir `fetch` (YZ sekmesi, eylemde, yapılandırılan adrese); `#n=` bağlantısından ve alanlardan gelen ad, `<img onerror>` ile sınanmış olup çalıştırılmaz (kaçışlanır). Düzeltildi: tarih/saat alanlarındaki eksik etiketler, açık temadaki kontrast, biyoritim kaydırıcısındaki erişilebilir ad.

## Yazar

Alexio — Alexandru-Ionuț Chiuță. İletişim: alexio@trom.tf

## İngilizce özet

NumeroLogIA, 9 dilde tek dosyalı bir numeroloji aracıdır (Pisagorcu ve Keldani sistemler, usta sayılar, döngüler, doğum ızgarası, isim hesaplayıcı, uyumluluk, BaZi, biyoritim); kaydedilmiş portreler localStorage içinde tutulur. İsteğe bağlı bir YZ sekmesi yalnızca sizin yapılandırdığınız bir uç noktayla konuşur (varsayılan: localhost:11434 adresinde yerel Ollama); uzak bir uç noktayla girdileriniz oraya gönderilir. Telemetri veya üçüncü taraf kaynak yoktur. Lisans: MIT (LICENSE dosyasına bakın) (iletişim: alexio@trom.tf).

3. Tur (2026-10-11): açık lisans beyanı (daha önce beyan edilmemişti) eklendi (başlık, alt bilgi, README); CSP eklendi; ezoterik tema ve API anahtarının saklanması yazarın kararı olarak kalır.
