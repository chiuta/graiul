# Подходящи първи задачи

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · **Български** · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Добавете поговорки от вашия регион с попълнени `region` и `county` и източник за всяка (от публикувано произведение или от човек, който се е съгласил: тогава също `collector` и `consent`)
- [ ] Добавете гатанки (ghicitori) с техния `answer`, от публикуван източник или източник в публично достояние
- [ ] Добавете заклинания (descântece) с `purpose`, `collector` и `consent`, само със съгласието на носителя след информиране и никога като медицински съвет
- [ ] Добавете традиционни коледни песни (colinde) или такива в публично достояние с източника им
- [ ] Добавете записи на унгарски в Румъния (`lang: hu`, регион Трансилвания) от цитиран източник
- [ ] Добавете френски преводи (`translations.fr`) към поговорките, които вече са в архива, ако пишете на френски
- [ ] Нека фолклорист или носители на езика прегледат 10-те начални поговорки и зададат `status: reviewed` с `reviewed_by`
- [ ] Нека носители на езика прегледат текстовете на интерфейса в `src/i18n.mjs` (френски, италиански, испански, португалски, немски, унгарски); те са написани с помощта на ИИ асистент
- [ ] Заменете диаграмата с плочки на картата с истинска карта, начертана от локален GeoJSON на окръзите в публично достояние, като запазите текстова алтернатива и филтъра по окръг
- [ ] Накарайте откриването на дубликати да вижда две поговорки, които казват едно и също с различни думи (например чрез преводите им), с тестове

Създайте ги всички в GitHub с `scripts/create_issues.sh` (изисква `gh` CLI).
