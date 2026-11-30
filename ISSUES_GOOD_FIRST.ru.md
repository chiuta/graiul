# Задачи для начинающих

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · **Русский** · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Добавить пословицы из вашего региона с заполненными `region` и `county` и источником для каждой (из опубликованного труда или от человека, который согласился: тогда также `collector` и `consent`)
- [ ] Добавить загадки (ghicitori) с их `answer` из опубликованного источника или источника в общественном достоянии
- [ ] Добавить заговоры (descântece) с `purpose`, `collector` и `consent` — только с осознанного согласия носителя и никогда в виде медицинского совета
- [ ] Добавить традиционные колядки (colinde) или колядки в общественном достоянии с их источником
- [ ] Добавить записи венгерского языка в Румынии (`lang: hu`, регион Трансильвания) из процитированного источника
- [ ] Добавить французские переводы (`translations.fr`) к пословицам, уже имеющимся в архиве, если вы пишете по-французски
- [ ] Попросить фольклориста или носителей языка проверить 10 стартовых пословиц и задать `status: reviewed` с `reviewed_by`
- [ ] Попросить носителей языка проверить тексты интерфейса в `src/i18n.mjs` (французский, итальянский, испанский, португальский, немецкий, венгерский); они написаны с помощью ИИ-ассистента
- [ ] Заменить плиточную схему карты настоящей картой, нарисованной по локальному GeoJSON уездов из общественного достояния, сохранив текстовую альтернативу и фильтр по уездам
- [ ] Научить обнаружение дубликатов видеть две пословицы, говорящие одно и то же разными словами (например, через их переводы), с тестами

Создайте их все на GitHub с помощью `scripts/create_issues.sh` (нужен `gh` CLI).
