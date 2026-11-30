# Dobri prvi zadaci

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · **Hrvatski** · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Dodati poslovice iz vlastite regije s popunjenima `region` i `county` i izvorom za svaku (iz objavljenog djela ili od osobe koja je pristala: tada i `collector` i `consent`)
- [ ] Dodati zagonetke (ghicitori) s njihovim `answer`, iz objavljenog izvora ili izvora u javnoj domeni
- [ ] Dodati čini (descântece) s `purpose`, `collector` i `consent`, samo uz informiranu suglasnost nositelja i nikada kao medicinski savjet
- [ ] Dodati tradicionalne božićne pjesme ili one u javnoj domeni (colinde) s njihovim izvorom
- [ ] Dodati unose mađarskog u Rumunjskoj (`lang: hu`, regija Transilvanija) iz navedenog izvora
- [ ] Dodati francuske prijevode (`translations.fr`) poslovicama koje su već u arhivi, ako pišete francuski
- [ ] Neka folklorist ili izvorni govornici pregledaju 10 početnih poslovica i postave `status: reviewed` s `reviewed_by`
- [ ] Neka izvorni govornici pregledaju tekstove sučelja u `src/i18n.mjs` (francuski, talijanski, španjolski, portugalski, njemački, mađarski); napisani su uz AI asistenta
- [ ] Zamijeniti dijagram pločica karte pravom kartom iscrtanom iz lokalnog GeoJSON-a županija u javnoj domeni, uz zadržavanje tekstualne alternative i filtra županija
- [ ] Omogućiti da otkrivanje duplikata prepozna dvije poslovice koje govore isto drugim riječima (na primjer preko njihovih prijevoda), s testovima

Sve ih stvorite na GitHubu pomoću `scripts/create_issues.sh` (treba CLI `gh`).
