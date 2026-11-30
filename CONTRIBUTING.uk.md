# Участь у проєкті — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · **Українська** · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версія: 0.2.1 · Останнє оновлення: 2026-11-20

1. Зробіть форк цього репозиторію.
2. Скопіюйте `data/items/example.json` до `data/items/` і відредагуйте його.
3. Запустіть `python scripts/validate.py`.
4. Відкрийте pull request — внески даних не потребують програмування.

## Правила

- Один запис = один файл.
- Завжди вказуйте джерело.
- Вносьте лише матеріал, яким ви можете законно ділитися (без скопійованого тексту, захищеного авторським правом).
- Будьте привітні: див. Кодекс поведінки.

## Додавання фольклору до архіву

1. Відкрийте сторінку (`index.html` або https://graiul.chiuta.ro) і перейдіть на вкладку «Додати»: оберіть тип, напишіть текст точно так, як його кажуть (з діакритичними знаками), вкажіть код мови (`ro`, `hu`, `rom` …) і, якщо знаєте, регіон та повіт; загадка потребує свого `answer`, замовляння — `purpose`. Подробиці: `docs/contributor-guide.md`.
2. Завжди вказуйте джерело: книгу чи вебсторінку (з її адресою) або людину, від якої ви почули текст. Позначайте запис як `sourced` лише тоді, коли ви скопіювали його з опублікованого джерела з вебадресою, і як `reviewed` лише тоді, коли його підтвердила інша людина, ніж ви, і назвала своє ім'я.
3. Питайте, перш ніж публікувати те, що вам розповіла людина: скажіть, що це буде опубліковано із зазначенням джерела та під якою ліцензією, і що вона може відмовитися або попросити не називати її імені; потім зазначте `collector` і `consent` (`informed`, або `anonymised`, коли ім'я приховано). Замовляння завжди потребує згоди й ніколи не подається як лікування чи порада (див. `docs/collecting-guide.md`).
4. Копіюйте лише те, що можна: твори суспільного надбання з їхнім цитуванням, власні збори або записи, на які ви маєте дозвіл; ніколи не цілу сучасну збірку.
5. Натисніть «Перевірити» (показуються однакові та дуже схожі записи), потім «Додати до мого списку»; повторіть для кожного запису або вставте список у «Додати багато одразу».
6. На вкладці «Експорт» натисніть «Завантажити мої записи як файл внеску (JSON)» і надішліть файл у задачі або pull request; супровідник запускає `python scripts/import_bundle.py graiul-contribution-<date>.json`, а потім `python scripts/validate.py`.
7. Якщо ви віддаєте перевагу файлам, скопіюйте `data/items/example.json` до `data/items/<lang>-<first words>.json` (перші слова без діакритичних знаків: `ro-cine-se-aseamana-se-aduna.json`; другий запис із тими самими першими словами отримує `-2`), відредагуйте його й запустіть `python scripts/validate.py`.
