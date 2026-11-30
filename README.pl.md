# GRAIUL

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · **Polski** · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Wersja: 0.2.1 · Ostatnia aktualizacja: 22 listopada 2026

🌐 https://graiul.chiuta.ro

> Otwarte archiwum folkloru: przysłowia, zaklęcia, zagadki i kolędy, każde z regionem i źródłem.

Bez handlu (trade-free): bez śledzenia, bez reklam, bez kont, działa offline.

## Stan

Alfa, nadaje się do użytku: pojedynczy plik `index.html` to offline'owe archiwum rumuńskiego folkloru. Wyszukuje przysłowia, zaklęcia, zagadki, kolędy, baśnie, powiedzenia i kołysanki bez względu na znaki diakrytyczne, z filtrami według typu, języka, regionu, okręgu i wiarygodności; pokazuje przysłowie dnia; na schematycznej mapie zlicza wpisy każdego okręgu; pozwala dodawać wpisy ze źródłem i zgodą, sprawdza duplikaty i tworzy plik wkładu, który `scripts/import_bundle.py` zamienia w pliki danych. 10 wpisów startowych to rumuńskie przysłowia z cytowanej strony publicznej; nie ma jeszcze zaklęć, zagadek ani kolęd, a nic nie zostało sprawdzone przez folklorystę ani native speakera.

## Co robi

- Wyszukiwanie według słów z tekstu, tłumaczenia, odpowiedzi, regionu lub okręgu, z pominięciem znaków diakrytycznych: wpisanie `asteapta` znajduje `Așteaptă`. Filtry według typu, języka, regionu, okręgu i wiarygodności (szkic, ze źródłem, zrecenzowane); każdy wynik pokazuje swoje źródło (link, gdy ma adres internetowy), licencję, zgodę i tłumaczenia, a zagadka ukrywa odpowiedź, dopóki o nią nie poprosisz.
- Przysłowie dnia: jedno przysłowie z kolekcji, wybrane wyłącznie na podstawie daty, tak że każde urządzenie pokazuje tego samego dnia to samo przysłowie; możesz przejść do poprzedniego lub następnego dnia albo wpisać datę.
- Mapa: 42 kafelki (41 okręgów i Bukareszt) w układzie schematycznym, każdy z liczbą wpisów; wybór kafelka pokazuje wpisy danego okręgu. To diagram, a nie mapa geograficzna.
- Dodawanie: formularz, który sprawdza każde pole, wymaga źródła oraz, dla zaklęć i wszystkiego, co zebrano od osoby, zgody; odrzuca identyczne wpisy i prosi o potwierdzenie bardzo podobnych; wiele wpisów można dodać z wklejonej listy; to, co dodasz, pozostaje w przeglądarce, dopóki tego nie pobierzesz.
- Eksport i dane: twoje wpisy jako plik wkładu, który możesz wysłać projektowi, tabela (TSV) całej kolekcji lub twoich wpisów, import pliku wkładu i wyszukiwanie duplikatów; jeden plik JSON na wpis w `data/items/` i kafelki okręgów w `data/counties.json`; interfejs w ośmiu językach, ciemny i jasny motyw, klawiatura, działa od szerokości 360 px; bez sieci, bez śledzenia.
- Można zainstalować jako aplikację i jest dostępne offline po pierwszej wizycie, gdy jest serwowane przez HTTPS (service worker przechowuje stronę; nic innego nie jest zapisywane ani wysyłane). Otwarte z pobranego pliku działa tak samo, bez instalacji.

## Jak to działa

- `schema.json` i `counties.schema.json` opisują dane; `scripts/validate.py` sprawdza każdy plik względem nich oraz względem reguł, których schemat nie potrafi wyrazić: nazwa pliku (`<lang>-<first words>`), kafelki okręgów, adres internetowy dla `sourced` i recenzent dla `reviewed`, zgoda dla zaklęć i wszystkiego, co zebrano od osoby, oraz duplikaty (identyczny tekst to błąd, bardzo podobny to ostrzeżenie).
- `src/engine.mjs` to silnik (bez ekranu, bez sieci): reguła normalizacji tekstu używana do wyszukiwania, nazw plików i duplikatów, walidacja, ranking wyników, przysłowie dnia, eksport TSV, plik wkładu i parser wklejanych list. `scripts/validate.py` i `scripts/import_bundle.py` stosują tę samą regułę normalizacji i tę samą miarę podobieństwa (trigramy, współczynnik Dice’a, 0,85 dla „bardzo podobne”); testy porównują implementacje.
- `src/ui.js`, `src/i18n.mjs` i `src/app.css` to interfejs; `node scripts/build.mjs` buduje pojedynczy `index.html` z osadzonymi danymi (`--check` sprawdza, czy się zgadza); `node scripts/potd.mjs` zapisuje przysłowie z danej daty jako małą statyczną stronę, według tej samej reguły co karta.
- `npm test` uruchamia testy silnika, danych, skryptów Pythona, budowania, skryptu przysłowia dnia i tekstów interfejsu; testy przeglądarkowe znajdują się w hubie. Rozwój wymaga Node.js 24 lub nowszego i Pythona 3 z `jsonschema`; sama strona potrzebuje tylko przeglądarki znającej ES2017.
- `manifest.webmanifest`, `sw.js` i ikony są tworzone przez `node scripts/build.mjs` za pomocą wspólnego zestawu (`pwa` w `src/app.json`); `--check` je również weryfikuje, a `npm test` sprawdza, czy manifest, wersja service workera i CSP odpowiadają stronie.

## Czego ta strona nie robi

- Dane startowe są niewielkie: dziesięć rumuńskich przysłów wziętych ze strony Wikiquote „Romanian proverbs”, z ich źródłami, bez zaklęć, zagadek i kolęd oraz bez okręgu. To, co zostanie dodane później, jest tak wiarygodne, jak jego źródło.
- Żaden wpis danych startowych nie został sprawdzony przez folklorystę ani native speakera; wpisy oznaczone „reviewed” podają, kto je zrecenzował. „Sourced” oznacza jedynie, że podano źródło. Teksty interfejsu w językach innych niż angielski i rumuński powstały z pomocą asystenta AI i wymagają sprawdzenia przez native speakerów.
- Kafelki okręgów to schemat, a nie mapa: bez granic, a położenie tylko z grubsza odpowiada rzeczywistemu układowi. Wpis pojawia się na kafelku tylko wtedy, gdy zapisano jego okręg.
- To, co dodasz, pozostaje w tej przeglądarce, dopóki tego nie pobierzesz; wyczyszczenie danych witryny je usuwa. Nic nie jest nigdzie wysyłane.
- Wykrywanie duplikatów porównuje litery, pomijając znaki diakrytyczne, wielkie litery i interpunkcję; nie może wiedzieć, że dwa przysłowia o różnych słowach znaczą to samo.
- Strona nie może sprawdzić, czy zgoda została naprawdę udzielona: to spoczywa na osobie, która zebrała tekst.

## Wnieś wkład w 5 minut

1. Zrób fork tego repozytorium.
2. Skopiuj `data/items/example.json` do `data/items/` i edytuj go.
3. Uruchom `python scripts/validate.py`.
4. Otwórz pull request — wkład w dane nie wymaga programowania.
5. Programowanie nie jest potrzebne: dodaj wpisy na stronie (zakładka „Add”), pobierz swój plik wkładu (zakładka „Export”) i wyślij go w issue lub pull requeście; opiekun importuje go za pomocą `python scripts/import_bundle.py` (zob. `docs/contributor-guide.md`; jeśli zbierasz od ludzi, najpierw przeczytaj `docs/collecting-guide.md`).

## Dobre pierwsze zadania

Zobacz `ISSUES_GOOD_FIRST.md`, aby znaleźć gotowe zadania.

## Licencja

Kod: MIT. Dane wniesione: podaj ich źródło; są wydawane na tej samej licencji, chyba że plik stanowi inaczej.

## Wsparcie

Jeśli ten projekt jest przydatny, możesz [postawić mi kawę](https://buymeacoffee.com/echo.of.the.strings).

## Współtwórcy

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Dodaj siebie, wpisując `@all-contributors please add @you for data` w swoim pull requeście.
