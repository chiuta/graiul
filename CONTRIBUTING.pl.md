# Współtworzenie — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · **Polski** · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Wersja: 0.2.1 · Ostatnia aktualizacja: 2026-11-20

1. Zrób fork tego repozytorium.
2. Skopiuj `data/items/example.json` do `data/items/` i edytuj go.
3. Uruchom `python scripts/validate.py`.
4. Otwórz pull request — wkład w dane nie wymaga programowania.

## Zasady

- Jeden wpis = jeden plik.
- Zawsze podawaj źródło.
- Wnoś tylko materiał, którym wolno Ci legalnie się dzielić (żadnego kopiowanego tekstu chronionego prawem autorskim).
- Bądź uprzejmy: zob. Kodeks postępowania.

## Dodawanie folkloru do archiwum

1. Otwórz stronę (`index.html` lub https://graiul.chiuta.ro) i przejdź do karty „Dodaj": wybierz typ, wpisz tekst dokładnie tak, jak jest wypowiadany (ze znakami diakrytycznymi), podaj kod języka (`ro`, `hu`, `rom` …) oraz, jeśli je znasz, region i powiat; zagadka wymaga `answer`, zaklęcie `purpose`. Szczegóły: `docs/contributor-guide.md`.
2. Zawsze podawaj źródło: książkę lub stronę WWW (z jej adresem) albo osobę, od której usłyszałeś tekst. Oznacz wpis jako `sourced` tylko wtedy, gdy skopiowałeś go z opublikowanego źródła z adresem WWW, a jako `reviewed` tylko wtedy, gdy potwierdziła go inna niż Ty osoba i podała swoje imię i nazwisko.
3. Zanim opublikujesz to, co ktoś Ci powiedział, zapytaj: powiedz, że zostanie opublikowane wraz ze źródłem i na jakiej licencji, oraz że osoba ta może odmówić lub poprosić o pozostanie anonimową; następnie zapisz `collector` i `consent` (`informed` lub `anonymised`, gdy nazwisko jest zatajone). Zaklęcie zawsze wymaga zgody i nigdy nie jest przedstawiane jako leczenie ani porada (zob. `docs/collecting-guide.md`).
4. Kopiuj tylko to, co wolno: dzieła z domeny publicznej wraz z cytowaniem, własne zbiory lub wpisy, na które masz zgodę; nigdy całej współczesnej kolekcji.
5. Naciśnij „Sprawdź" (pokazywane są wpisy identyczne i bardzo podobne), potem „Dodaj do mojej listy"; powtórz dla każdego wpisu lub wklej listę w „Dodaj wiele naraz".
6. Na karcie „Eksport" naciśnij „Pobierz moje wpisy jako plik wkładu (JSON)" i wyślij plik w zgłoszeniu lub pull requeście; opiekun uruchamia `python scripts/import_bundle.py graiul-contribution-<date>.json`, a następnie `python scripts/validate.py`.
7. Jeśli wolisz pliki, skopiuj `data/items/example.json` do `data/items/<lang>-<first words>.json` (pierwsze słowa bez znaków diakrytycznych: `ro-cine-se-aseamana-se-aduna.json`; drugi element z tymi samymi pierwszymi słowami dostaje `-2`), edytuj go i uruchom `python scripts/validate.py`.
