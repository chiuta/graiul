# Dobré prvé úlohy

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · **Slovenčina** · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Pridať príslovia z vlastného regiónu s vyplnenými `region` a `county` a zdrojom pre každé (z publikovaného diela alebo od osoby, ktorá súhlasila: vtedy aj `collector` a `consent`)
- [ ] Pridať hádanky (ghicitori) s ich `answer`, z publikovaného zdroja alebo zdroja vo verejnej doméne
- [ ] Pridať zaklínadlá (descântece) s `purpose`, `collector` a `consent`, iba s informovaným súhlasom nositeľa a nikdy ako lekársku radu
- [ ] Pridať tradičné koledy (colinde) alebo koledy vo verejnej doméne s ich zdrojom
- [ ] Pridať záznamy maďarčiny v Rumunsku (`lang: hu`, región Transilvania) z citovaného zdroja
- [ ] Pridať francúzske preklady (`translations.fr`) k prísloviam, ktoré už sú v archíve, ak píšete po francúzsky
- [ ] Nechať folkloristu alebo rodených hovoriacich skontrolovať 10 úvodných prísloví a nastaviť `status: reviewed` s `reviewed_by`
- [ ] Nechať rodených hovoriacich skontrolovať texty rozhrania v `src/i18n.mjs` (francúzština, taliančina, španielčina, portugalčina, nemčina, maďarčina); boli napísané s pomocou AI asistenta
- [ ] Nahradiť dlaždicový diagram mapy skutočnou mapou nakreslenou z lokálneho GeoJSON okresov vo verejnej doméne, so zachovaním textovej alternatívy a filtra okresov
- [ ] Zabezpečiť, aby detekcia duplikátov videla dve príslovia, ktoré hovoria to isté inými slovami (napríklad cez ich preklady), s testmi

Vytvorte ich všetky na GitHub pomocou `scripts/create_issues.sh` (vyžaduje CLI `gh`).
