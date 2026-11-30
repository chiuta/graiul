# Dobre pierwsze zadania

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · **Polski** · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Dodać przysłowia z własnego regionu z wypełnionymi `region` i `county` oraz źródłem dla każdego (z opublikowanego dzieła lub od osoby, która wyraziła zgodę: wtedy także `collector` i `consent`)
- [ ] Dodać zagadki (ghicitori) z ich `answer`, z opublikowanego źródła lub źródła z domeny publicznej
- [ ] Dodać zaklęcia (descântece) z `purpose`, `collector` i `consent`, wyłącznie za świadomą zgodą osoby, od której pochodzą, i nigdy jako poradę medyczną
- [ ] Dodać tradycyjne kolędy (colinde) lub z domeny publicznej wraz ze źródłem
- [ ] Dodać wpisy węgierskie w Rumunii (`lang: hu`, region Transylwania) z cytowanego źródła
- [ ] Dodać francuskie tłumaczenia (`translations.fr`) do przysłów już znajdujących się w archiwum, jeśli piszesz po francusku
- [ ] Poprosić folklorystę lub rodzimych użytkowników języka o przejrzenie 10 przysłów startowych i ustawienie `status: reviewed` z `reviewed_by`
- [ ] Poprosić rodzimych użytkowników języka o przejrzenie tekstów interfejsu w `src/i18n.mjs` (francuski, włoski, hiszpański, portugalski, niemiecki, węgierski); napisano je z asystentem AI
- [ ] Zastąpić diagram kafelkowy mapy prawdziwą mapą narysowaną z lokalnego GeoJSON powiatów z domeny publicznej, zachowując alternatywę tekstową i filtr powiatów
- [ ] Sprawić, by wykrywanie duplikatów dostrzegało dwa przysłowia mówiące to samo innymi słowami (na przykład przez ich tłumaczenia), z testami

Utwórz je wszystkie na GitHubie za pomocą `scripts/create_issues.sh` (wymaga CLI `gh`).
