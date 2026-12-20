# NumeroLogIA

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

**Wersja:** 2.1.3 · **Ostatnia aktualizacja:** 22.11.2026

**Status:** stabilna; wyjaśnia różnicę między narzędziem a kursem i odsyła do Numerologie · **Offline:** pełny (brak żądań sieciowych)

Języki interfejsu: **Română, English, Français, Italiano, Español, Português (PT), Català, Deutsch, Magyar**

Numerologia pitagorejska i chaldejska, z analizą cykli, zgodnością i opcjonalną wyrocznią AI działającą na Twoim własnym lokalnym modelu.

**Aplikacja online:** https://chiuta.github.io/NumeroLogIA/

![Zrzut ekranu](screenshot.en.png)

## Czym jest

NumeroLogIA oblicza numerologiczny „portret" na podstawie pełnego imienia i nazwiska z urodzenia, daty urodzenia oraz, opcjonalnie, godziny urodzenia. Aplikacja stosuje numerologię pitagorejską (z opcją chaldejską), zachowuje liczby mistrzowskie 11/22/33 i oznacza długi karmiczne 13/14/16/19; obliczenia są pokazywane krok po kroku. Aplikacja wyraźnie stwierdza, że numerologia jest tradycyjnym systemem symbolicznym, oferowanym do osobistej refleksji i poznawania kultury, a nie nauką.

## Funkcje

- Interfejs w 9 językach: angielskim, rumuńskim, włoskim, hiszpańskim, francuskim, portugalskim, katalońskim, niemieckim, węgierskim.
- Przełącznik systemu **Pitagoras / chaldejski**; motyw jasny/ciemny (przycisk ◐); **⎙** do drukowania / zapisu jako PDF.
- Karty: **Profil**, **Cykle**, **Siatka urodzeniowa**, **Kalkulator imion**, **Zgodność**, **Uniwersalne i odniesienia**, **BaZi**, **Biorytm**, **AI**, **Zapisane**.
- Przyciski w Profilu: **Odkryj portret**, **Zapisz portret**, **Kopiuj link do udostępnienia**, **Przykład**, **Raport PDF**.
- Kalkulator wartości liczbowej dowolnego imienia lub słowa, rozbity litera po literze (samogłoski i spółgłoski), w obu systemach, oraz porównanie dwóch imion (pseudonimy sceniczne, nazwiska po ślubie, pseudonimy).
- Zgodność dwóch osób (Droga życia, Ekspresja, Pragnienie duszy).
- Liczby uniwersalne dnia i pełne zestawienie liczb.
- **Zapisane portrety** w przeglądarce, z **eksportem / importem JSON** (kopia zapasowa; przy imporcie sprawdzane są imię, data i godzina, usuwane są duplikaty, maksymalnie 50 wpisów, plik poniżej 1 MB).
- **Kopiuj podsumowanie** (Profil): główne liczby jako zwykły tekst, z uwagą, że numerologia nie ma naukowego potwierdzenia; wpisanie nieprawidłowej daty powoduje teraz wyświetlenie komunikatu.
- **Wyrocznia AI** (opcjonalna): synteza portretu, wskazówki na dziś, interpretacja zgodności i pytania swobodne, wysyłane do modelu językowego pod adresem, który ustawiasz samodzielnie (domyślnie: lokalna Ollama). Potrafi wyświetlać zainstalowane modele i pobierać modele przez Ollama.

## Podręcznik użytkownika

1. Wybierz język z listy języków oraz system (Pitagoras lub chaldejski).
2. W „Profilu" wpisz pełne imię i nazwisko z urodzenia (znaki diakrytyczne są normalizowane), datę urodzenia i, jeśli chcesz, godzinę; naciśnij **Odkryj portret** (Enter w polach działa tak samo). **Przykład** wypełnia dane demonstracyjne.
3. Przejrzyj karty Cykle, Siatka urodzeniowa, BaZi i Biorytm, aby poznać resztę analizy.
4. Dla dowolnego słowa użyj „Kalkulatora imion"; dla dwóch osób „Zgodności".
5. **Zapisz portret** zachowuje go w karcie „Zapisane"; **Kopiuj link do udostępnienia** umieszcza w linku imię i nazwisko, datę, godzinę, język i system.
6. **Raport PDF** lub **⎙** otwierają okno drukowania przeglądarki, z którego można zapisać PDF.
7. Dla karty AI: zainstaluj Ollama (lub inny serwer zgodny z OpenAI), uruchom model, otwórz „Ustawienia", sprawdź adres (domyślnie `http://localhost:11434/v1`) i model, naciśnij zapisz / testuj, a następnie wybierz akcję. Jeśli strona jest serwowana z witryny internetowej, aplikacja informuje, że należy uruchomić Ollama z `OLLAMA_ORIGINS=*`, aby zezwolić na połączenie z przeglądarki.

## Zastrzeżenie

Treści informacyjne/rozrywkowe, bez naukowego potwierdzenia: numerologia, BaZi, astrologia i biorytm są tradycyjnymi lub popularnymi systemami symbolicznymi, a nie naukami, i nie oferują żadnych przepowiedni ani porad medycznych, finansowych czy prawnych. Aplikacja wyświetla w stopce „Szczerą uwagę"; teksty generowane przez AI mogą być błędne lub zmyślone.

## Prywatność i sieć

- **Pamięć lokalna (localStorage):** `numerologia.saved_v1` (zapisane portrety), klucze `numerologia.pref.*` (język, system, motyw) oraz `numerologia.ai.*` (adres, model oraz, jeśli go wpiszesz, klucz API wyroczni AI: domyślnie jest przechowywany wyłącznie w `sessionStorage` (do zamknięcia karty) i trafia do `localStorage` niezaszyfrowany tylko wtedy, gdy zaznaczysz „Zapamiętaj klucz między sesjami"; aplikacja wyświetla teraz widoczne ostrzeżenie pod polem „Klucz API" w Ustawieniach AI, we wszystkich 7 językach).
- **Sieć:** obliczenia numerologiczne nie wysyłają żadnych żądań. Jedyne możliwe żądania pochodzą z karty AI, wyłącznie po naciśnięciu akcji AI (lub wyświetleniu/pobraniu modeli), pod skonfigurowany przez Ciebie adres, domyślnie `http://localhost:11434` (Ollama na Twoim własnym komputerze). Jeśli ustawisz adres zdalny, Twoje imiona i nazwiska, dane i pytania trafią na ten serwer. Aplikacja nie zawiera kluczy, analityki ani telemetrii i nie ładuje zasobów stron trzecich; polityka CSP (`default-src 'none'`, `connect-src http: https:`) uniemożliwia stronie wszelkie inne ładowanie.
- Link do udostępnienia zawiera, w części po `#`, wpisane imię i nazwisko oraz datę (hash jest aktualizowany przy każdym obliczeniu, więc pojawia się także w pasku adresu/historii przeglądarki, ale nie jest wysyłany do żadnego serwera); komunikat potwierdzający skopiowanie wyraźnie mówi teraz, że link zawiera imię i nazwisko oraz datę urodzenia; udostępniaj go świadomie.

## Uruchamianie lokalne / offline

Pobierz `index.html` i otwórz go w przeglądarce; numerologia działa bez internetu. Wyrocznia AI potrzebuje lokalnego serwera modeli (na przykład Ollama) lub adresu według własnego wyboru.

## NumeroLogIA a Numerologie: narzędzie a kurs (2026-10-27)

Krótka uwaga na dole aplikacji (9 języków) wyjaśnia różnicę i odsyła do aplikacji siostrzanej: **NumeroLogIA jest narzędziem** (portret liczbowy, cykle, zgodność, BaZi), natomiast **[Numerologie](https://chiuta.github.io/Numerologie/) jest kursem** (historia, systemy pitagorejski/chaldejski/kabalistyczny, ćwiczenia, quiz). Są to uzupełniające się, osobne aplikacje: **nie zostały scalone** i żadna treść nie została usunięta.

## Historia / Dziennik zmian

### 1.2.8 — 2026-10-23

Audyt: dostępność. Nagłówki sekcji mają teraz spójny poziom nagłówka (aria-level, bez zmiany wizualnej), a wiersz ukrytych pni w filarach BaZi spełnia wymagania kontrastu (11 px, bez zmniejszonej przezroczystości). axe: 0 naruszeń w dziesięciu kartach przy 360 px, w trybie ciemnym i jasnym.

### 1.2.7 — 2026-10-23

- Przechowywanie: klucze mają teraz prefiks aplikacji (`numerologia.saved_v1`, `numerologia.pref.*`, `numerologia.ai.*`); istniejące dane są automatycznie migrowane przy uruchomieniu ze starych kluczy (`numerologie_saved_v1`, `num_pref_*`, `num_ai_*`), a starsze kopie zapasowe `.fff.json` nadal można importować (fff-kit 1.2.0).

### 1.2.5 — 2026-10-22

fff-kit 1.1.4: cele dotykowe i minimalny rozmiar tekstu.

### 1.2.4 — 2026-10-22
- fff-kit 1.1.2: PBKDF2 600 000 iteracji, ochrona przed clickjackingiem

### 1.2.3 — 2026-10-22
- Zanim wyrocznia AI wyśle dane osobowe (datę urodzenia, imię i nazwisko), adres modelu jest walidowany (tylko http/https), a dla każdego serwera, który nie znajduje się na tym urządzeniu ani w sieci lokalnej, wymagana jest wyraźna zgoda (zapamiętywana dla hosta na czas sesji); potwierdzenie usunięcia jako własne okno dialogowe; tekst podpowiedzi 12 px.

### 1.2.2 — 2026-10-22
- Przetłumaczono notę o licencji/kontakcie w stopce na wszystkie języki interfejsu.

### 1.1.0 — 2026-10-14
- Kopia zapasowa i etykietowanie danych (fff-kit).

### 12 października 2026 (v1.0.0)
- 1.0.0 — 2026-10-12: wersja i data ostatniej aktualizacji są wyświetlane w aplikacji

### 11 października 2026 (drugi wpis)
- Bezpieczeństwo: klucz API wyroczni AI jest domyślnie przechowywany tylko na czas sesji; zapis w `localStorage` jest opcją jawną („Zapamiętaj klucz między sesjami", 7 języków), a przy zapisie stary klucz w `localStorage` jest przenoszony do sesji, jeśli opcja nie jest zaznaczona. Przetestowano w przeglądarce.

### 11 października 2026
- Dostępność: treść opakowana w <main>, dekoracyjny canvas ukryty przed czytnikami ekranu, etykiety powiązane z polami (axe: 0 naruszeń).
- Dane „na dziś" (liczby uniwersalne, BaZi) są obliczane dynamicznie na podstawie bieżącej daty; nie ma nieaktualnych stałych dat. Atrybuty inline `on*` (22) zastąpiono delegowanym dyspozytorem (`data-click` / `data-change` / `data-input` / `data-keydown`, lista dozwolonych funkcji, argumenty JSON), a CSP używa skrótu dla skryptu, bez `'unsafe-inline'` dla skryptów (pozostaje dla stylów; `connect-src http: https:` pozostaje ze względu na konfigurowalny adres modelu AI).
- Nowe: eksport/import JSON zapisanych portretów, „Kopiuj podsumowanie", komunikat o nieprawidłowej dacie (w 7 językach). Zrzut ekranu zaktualizowany.

## Licencja

MIT — zob. plik `LICENSE`. © 2026 Alexandru-Ionuț Chiuță (Alexio). Wszelkie biblioteki stron trzecich zawarte w pliku zachowują własne licencje.

Licencja: MIT (zob. plik LICENSE). Kontakt: alexio@trom.tf

To samo oświadczenie pojawia się w nagłówku HTML i w stopce aplikacji (RO + EN). Tekst licencji znajduje się w pliku LICENSE.

## Audyt

Audyt: 2026-10-10 — zweryfikowano przy użyciu Playwright i axe-core (wszystkie karty, oba motywy); zweryfikowano w kodzie: jedno `fetch` (karta AI, przy akcji, pod skonfigurowany adres); imię i nazwisko z linku `#n=` oraz z pól, testowane z `<img onerror>`, nie jest wykonywane (jest escapowane). Naprawiono: brakujące etykiety pól daty/godziny, kontrast w jasnym motywie, dostępną nazwę suwaka biorytmu.

## Autor

Alexio — Alexandru-Ionuț Chiuță. Kontakt: alexio@trom.tf

## Podsumowanie angielskie

NumeroLogIA to jednoplikowe narzędzie numerologiczne (systemy pitagorejski i chaldejski, liczby mistrzowskie, cykle, siatka urodzeniowa, kalkulator imion, zgodność, BaZi, biorytm) w 9 językach, z zapisanymi portretami w localStorage. Opcjonalna karta AI komunikuje się wyłącznie z punktem końcowym, który skonfigurujesz (domyślnie: lokalna Ollama pod localhost:11434); w przypadku zdalnego punktu końcowego Twoje dane wejściowe zostałyby tam wysłane. Brak telemetrii i zasobów stron trzecich. Licencja: MIT (zob. plik LICENSE) (kontakt: alexio@trom.tf).

Runda 3 (2026-10-11): dodano jawną deklarację licencji (wcześniej niedeklarowanej) (nagłówek, stopka, README); dodano CSP; esoteryczny motyw i przechowywanie klucza API pozostają decyzjami autora.
