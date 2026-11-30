# Dziennik zmian

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · **Polski** · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Zmieniono
- fff-kit 1.8.1: gdy przeglądarka blokuje pamięć lub jej nie ma (`localStorage`/`sessionStorage` zgłaszają błąd lub nie istnieją), strona startuje teraz z tymczasową pamięcią w RAM zamiast się zatrzymać; dane nie są zachowywane po zamknięciu strony.
- fff-kit 1.8.1: przewodnik powiększający małe kontrolki do 44 px mierzy teraz także szerokość treści strony i elementu nadrzędnego, więc rząd przycisków nie może już wyjść poza ekran (grupa pozostaje nietknięta, gdy powiększenie uczyniłoby ją zbyt szeroką).

## [0.2.0] - 2026-11-17

### Dodano
- Silnik w `src/engine.mjs`: wyszukiwanie bez względu na znaki diakrytyczne z rankingiem, walidacja wpisów, wpisy identyczne i bardzo podobne, przysłowie dnia, liczby według powiatów, eksport TSV, plik wkładu i parser wklejanych list.
- Eksport TSV do arkuszy kalkulacyjnych: komórka zaczynająca się od `=`, `+`, `-` lub `@` dostaje apostrof na początku, aby Excel lub LibreOffice nie uruchomił jej jako formuły (tekst, który naprawdę zaczyna się od `-`, pokazuje więc w arkuszu apostrof). Plik pobierany przez stronę zaczyna się też od znacznika kolejności bajtów UTF-8, aby znaki diakrytyczne wyświetlały się poprawnie.
- Interfejs w `src/ui.js`, `src/i18n.mjs` i `src/app.css`: wyszukiwanie, przysłowie dnia, mapa powiatów, dodawanie (jeden wpis lub wiele naraz), eksport, import i przewodnik; osiem języków, ciemny i jasny motyw, klawiatura, działa od szerokości 360 px, a mapa ma układ zapasowy dla przeglądarek bez CSS Grid.
- Dbałość o użytkowników klawiatury i czytników ekranu: fokus nigdy nie jest tracony (po «Pokaż wszystkie powiaty» przechodzi na kafelek wybranego powiatu; po zmianie wiarygodności w formularzu dodawania zostaje na tym polu), «Więcej szczegółów» pozostaje otwarte po zmianie typu, a filtry języka i regionu wracają do «Wszystkie języki» i «Wszystkie regiony», gdy usunięto ostatni wpis z daną wartością.
- Gdy coś pójdzie nie tak, strona to mówi i zachowuje Twoją pracę: wiersze odrzucone przez «Dodaj wiele naraz» zostają w polu, każdy z numerem wiersza i powodem; jeśli przeglądarka nie ma miejsca na zapis wpisów, dodawanie i importowanie są cofane i pokazywany jest błąd zamiast zgłaszania ich jako zapisanych; zapisany stan z wrogimi lub nieprawidłowymi wartościami (identyfikator taki jak `__proto__`, nieznany język, powiat, licencja lub zgoda, zbyt długie pola) jest czyszczony przy starcie strony i nigdy nie trafia do formularza.
- Wyszukiwanie duplikatów pozostaje szybkie na dużych plikach: każdy tekst jest analizowany raz, porównywane są tylko pary o podobnym rozmiarze, a porównanie kończy się, gdy próg nie może już zostać osiągnięty, z dokładnie takimi samymi wynikami jak zwykła definicja (przetestowane); import pliku o wielu megabajtach nie zawiesza już strony.
- Dane: 10 rumuńskich przysłów ze źródłami (angielskie odpowiedniki wzięte z Wikiquote są oznaczone CC BY-SA 4.0), kafelki powiatów `data/counties.json` i bardziej rygorystyczny `schema.json` (typy, `answer`, `purpose`, `consent`, `county`, `translations`, `status`, `license`).
- `scripts/validate.py`: sprawdza każdy plik względem jego schematu i reguł, których schemat nie wyrazi (nazwa pliku, kafelki powiatów, `sourced` i `reviewed`, zgoda, duplikaty); `scripts/import_bundle.py` zamienia plik wkładu utworzony przez stronę na pliki danych; `scripts/potd.mjs` zapisuje przysłowie danej daty jako stronę statyczną.
- `docs/contributor-guide.md` i `docs/collecting-guide.md` (także po rumuńsku): jak dodawać wpisy i jak etycznie zbierać folklor (zgoda, uznanie autorstwa, czego nie publikować).
- Testy: `npm test` (silnik, dane, skrypty Python, skrypt przysłowia dnia, budowanie i teksty interfejsu) oraz testy przeglądarkowe w hubie (osiem języków, dostępność, wrogi zapisany stan, import i eksport, małe ekrany).
- `src/` i `scripts/build.mjs`: pojedynczy `index.html` jest teraz budowany ze źródeł, z osadzonymi danymi, a `--check` go weryfikuje.
- ISSUES_GOOD_FIRST i CODE_OF_CONDUCT przetłumaczone na wszystkie osiem języków.
- README po angielsku, rumuńsku, francusku, włosku, hiszpańsku, portugalsku, niemiecku i węgiersku: sekcje stanu i planowanego zakresu (wywiedzione z `ISSUES_GOOD_FIRST.md`).
- Możliwość instalacji (PWA): `manifest.webmanifest`, `sw.js` i ikony wygenerowane przez wspólny zestaw (`fff-kit/pwa`); strona działa offline po pierwszej wizycie przez HTTPS.

### Zmieniono
- Workflow działa na Ubuntu 26.04 z Node.js 26 i uruchamia także testy, sprawdzenie budowy i walidację danych.
- `schema.json` odrzuca nieznane pola i opisuje teraz typy, `answer` dla zagadek, `purpose` dla zaklęć, `consent` dla zaklęć i wszystkiego z `collector`, `county`, `translations`, `source_url`, `license`, `status` i `reviewed_by`.
- README nie wymienia już planowanego zakresu: opisuje, co strona robi, a czego jeszcze nie robi.

## [0.1.0] - 2026-11-13

### Dodano
- Początkowy szkielet: struktura, schemat danych lub pierwsze przykłady, przewodniki dla współtwórców w ośmiu językach.
