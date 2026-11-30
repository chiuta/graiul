# Прінос — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · **Русиньскый язык** · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версія: 0.2.1 · Остатня актуалізація: 2026-11-20

1. Зробте fork того репозиторію.
2. Скопіруйте `data/items/example.json` до `data/items/` і єго едітуйте.
3. Пустіть `python scripts/validate.py`.
4. Отворте pull request — прінос даных не потребує кодованя.

## Правила

- Єден запис = єдна датотека.
- Все наведьте жрідло.
- Присперавайте лем матеріал, котры можете правно ділити (ніч скопірованого текст под авторскым правом).
- Будьте добры: видзте Кодекс поведіня.

## Додаваня фолклору до архіву

1. Отворте сторінку (`index.html`, або https://graiul.chiuta.ro) і ідте на картку „Додати“: выберте тып, напишіте текст точно так, як ся ґоворить (з діакрітіками), додайте код языка (`ro`, `hu`, `rom` …) і, кідь іх знате, реґіон і жудец; загадка потребує свою `answer`, заклинаня своє `purpose`. Детайлы: `docs/contributor-guide.md`.
2. Все наведьте жрідло: книжку або веб-сторінку (з єй адресов), або особу, од котрой сте текст чули. Запис означте `sourced` лем кідь сте го скопіровали з выданого жрідла з веб-адресов, а `reviewed` лем кідь го потвердзела особа окрем вас і подала своє мено.
3. Перед публікаціов, што вам особа повіла, ся спытайте: повійте, же то будзе опубліковане зо жрідлом і під котров ліценціов, і же може повісти не або просити, жебы остала без мена; потім запишіте `collector` і `consent` (`informed`, або `anonymised`, кідь ся мено задержує). Заклинаня все потребує сугласіє і николи не є представлене як лічіня або порада (видзте `docs/collecting-guide.md`).
4. Копіруйте лем тото, што можете: діла у публічным домені з їх цітатом, ваше властне збіраня або записы, на котры маете дозвіл; николи цалу сучасну збірку.
5. Клікніте „Check“ (указують ся ідентічны і барз подобны записы), потім „Add to my list“; повторте про кажды запис, або вложте список під „Add many at once“.
6. На картці „Export“ клікніте „Download my entries as a contribution file (JSON)“ і пошліте датотеку у issue або pull request; зуправитель пущі `python scripts/import_bundle.py graiul-contribution-<date>.json` а потім `python scripts/validate.py`.
7. Кідь воліте датотекы, скопіруйте `data/items/example.json` до `data/items/<lang>-<first words>.json` (перши слова без діакрітік: `ro-cine-se-aseamana-se-aduna.json`; другый запис зо тыма самыма першыма словами достане `-2`), єго едітуйте і пустіть `python scripts/validate.py`.
