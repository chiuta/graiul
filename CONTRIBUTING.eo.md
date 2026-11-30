# Kontribui — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · **Esperanto** · [Latina](CONTRIBUTING.la.md)

Versio: 0.2.1 · Laste ĝisdatigita: 2026-11-20

1. Forku ĉi tiun deponejon.
2. Kopiu `data/items/example.json` en `data/items/` kaj redaktu ĝin.
3. Ruligu `python scripts/validate.py`.
4. Malfermu tirpeton (pull request) — datumaj kontribuoj ne bezonas programadon.

## Reguloj

- Unu ero = unu dosiero.
- Ĉiam citu fonton.
- Kontribuu nur materialon, kiun vi laŭleĝe rajtas kunhavigi (neniu kopiita kopirajtigita teksto).
- Estu afabla: vidu la Konduto-Kodon.

## Aldono de folkloro al la arĥivo

1. Malfermu la paĝon (`index.html`, aŭ https://graiul.chiuta.ro) kaj iru al la langeto “Add”: elektu la tipon, skribu la tekston precize kiel ĝi estas dirata (kun ĝiaj diakritaj signoj), donu la lingvan kodon (`ro`, `hu`, `rom` …) kaj, se vi konas ilin, la regionon kaj la departementon (județ); enigmo bezonas sian `answer`, sorĉo sian `purpose`. Detaloj: `docs/contributor-guide.md`.
2. Ĉiam donu la fonton: libron aŭ retpaĝon (kun ĝia adreso), aŭ la personon, de kiu vi aŭdis la tekston. Markku eron `sourced` nur kiam vi kopiis ĝin el publikigita fonto kun reta adreso, kaj `reviewed` nur kiam alia persono ol vi konfirmis ĝin kaj donis sian nomon.
3. Demandu antaŭ ol publikigi tion, kion persono rakontis al vi: diru, ke ĝi estos publikigita kun sia fonto kaj sub kiu licenco, kaj ke la persono povas rifuzi aŭ peti resti sennoma; poste notu `collector` kaj `consent` (`informed`, aŭ `anonymised` kiam la nomo estas kaŝita). Sorĉo ĉiam bezonas konsenton kaj neniam estas prezentata kiel kuracado aŭ konsilo (vidu `docs/collecting-guide.md`).
4. Kopiu nur tion, kion vi rajtas: verkojn en publika havaĵo kun ilia citaĵo, vian propran kolektadon, aŭ erojn, por kiuj vi havas permeson; neniam modernan kolekton tutan.
5. Premu “Check” (identaj kaj tre similaj eroj estas montrataj), poste “Add to my list”; ripetu por ĉiu ero, aŭ algluu liston sub “Add many at once”.
6. En la langeto “Export” premu “Download my entries as a contribution file (JSON)” kaj sendu la dosieron en problemo (issue) aŭ tirpeto; prizorganto ruligas `python scripts/import_bundle.py graiul-contribution-<date>.json` kaj poste `python scripts/validate.py`.
7. Se vi preferas dosierojn, kopiu `data/items/example.json` al `data/items/<lang>-<first words>.json` (la unuaj vortoj sen diakritaj signoj: `ro-cine-se-aseamana-se-aduna.json`; dua ero kun la samaj unuaj vortoj ricevas `-2`), redaktu ĝin kaj ruligu `python scripts/validate.py`.
