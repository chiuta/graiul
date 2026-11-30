# Úlohy vhodné pro začátek

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · **Čeština** · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Přidat přísloví z vlastního regionu s vyplněnými `region` a `county` a zdrojem u každého (z publikovaného díla, nebo od osoby, která souhlasila: pak také `collector` a `consent`)
- [ ] Přidat hádanky (ghicitori) s jejich `answer`, z publikovaného zdroje nebo zdroje ve veřejné doméně
- [ ] Přidat zaříkávadla (descântece) s `purpose`, `collector` a `consent`, jen s informovaným souhlasem nositele a nikdy jako lékařskou radu
- [ ] Přidat tradiční koledy (colinde) nebo koledy ve veřejné doméně s jejich zdrojem
- [ ] Přidat záznamy maďarštiny v Rumunsku (`lang: hu`, region Transilvánie) z citovaného zdroje
- [ ] Přidat francouzské překlady (`translations.fr`) k přísloví, která už v archivu jsou, pokud píšete francouzsky
- [ ] Nechat folkloristu nebo rodilé mluvčí zkontrolovat 10 úvodních přísloví a nastavit `status: reviewed` s `reviewed_by`
- [ ] Nechat rodilé mluvčí zkontrolovat texty rozhraní v `src/i18n.mjs` (francouzština, italština, španělština, portugalština, němčina, maďarština); byly napsány s pomocí AI asistenta
- [ ] Nahradit dlaždicový diagram mapy skutečnou mapou nakreslenou z místního GeoJSON žup ve veřejné doméně, se zachováním textové alternativy a filtru žup
- [ ] Naučit detekci duplicit rozpoznat dvě přísloví, která říkají totéž jinými slovy (například přes jejich překlady), s testy

Všechny je vytvoříte na GitHubu pomocí `scripts/create_issues.sh` (vyžaduje CLI `gh`).
