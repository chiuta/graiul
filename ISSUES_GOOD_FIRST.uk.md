# Перші прості задачі

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · **Українська** · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · [Türkçe](ISSUES_GOOD_FIRST.tr.md) · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Додати прислів'я зі свого регіону із заповненими `region` і `county` та джерелом для кожного (з опублікованої праці або від людини, яка погодилася: тоді також `collector` і `consent`)
- [ ] Додати загадки (ghicitori) з їхнім `answer`, з опублікованого джерела чи джерела суспільного надбання
- [ ] Додати замовляння (descântece) з `purpose`, `collector` і `consent`, лише за поінформованої згоди носія й ніколи як медичну пораду
- [ ] Додати традиційні колядки (colinde) або колядки суспільного надбання з їхнім джерелом
- [ ] Додати записи угорською в Румунії (`lang: hu`, регіон Трансильванія) із цитованого джерела
- [ ] Додати французькі переклади (`translations.fr`) до прислів'їв, що вже є в архіві, якщо ви пишете французькою
- [ ] Попросити фольклориста чи носіїв мови переглянути 10 початкових прислів'їв і встановити `status: reviewed` із `reviewed_by`
- [ ] Попросити носіїв мови переглянути тексти інтерфейсу в `src/i18n.mjs` (французька, італійська, іспанська, португальська, німецька, угорська); їх було написано за допомогою ШІ-асистента
- [ ] Замінити плиткову діаграму карти справжньою картою, намальованою з локального GeoJSON повітів суспільного надбання, зберігши текстову альтернативу та фільтр повітів
- [ ] Зробити так, щоб виявлення дублікатів бачило два прислів'я, які кажуть те саме різними словами (наприклад, через їхні переклади), з тестами

Створіть їх усі на GitHub за допомогою `scripts/create_issues.sh` (потрібен CLI `gh`).
