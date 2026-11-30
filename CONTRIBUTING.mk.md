# Придонесување — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · **Македонски** · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Верзија: 0.2.1 · Последно ажурирање: 2026-11-20

1. Направете fork на ова складиште.
2. Копирајте го `data/items/example.json` во `data/items/` и уредете го.
3. Извршете `python scripts/validate.py`.
4. Отворете pull request — придонесите со податоци не бараат програмирање.

## Правила

- Еден запис = една датотека.
- Секогаш наведете извор.
- Придонесувајте само материјал што законски смеете да го споделите (без копиран текст заштитен со авторски права).
- Бидете љубезни: видете го Кодексот на однесување.

## Додавање фолклор во архивата

1. Отворете ја страницата (`index.html`, или https://graiul.chiuta.ro) и одете на јазичето „Додај“: изберете типот, напишете го текстот точно како што се кажува (со неговите дијакритици), дајте го јазичниот код (`ro`, `hu`, `rom` …) и, ако ги знаете, регионот и округот; гатанката бара свој `answer`, бајањето своја `purpose`. Детали: `docs/contributor-guide.md`.
2. Секогаш наведете го изворот: книга или веб-страница (со нејзината адреса), или лицето од кое сте го слушнале текстот. Означете запис како `sourced` само кога сте го препишале од објавен извор со веб-адреса, а `reviewed` само кога го потврдило лице различно од вас и го дало своето име.
3. Прашајте пред да објавите што ви кажало некое лице: кажете дека ќе биде објавено со својот извор и под која лиценца, и дека може да одбие или да побара да остане неименувано; потоа забележете `collector` и `consent` (`informed`, или `anonymised` кога името се задржува). Бајањето секогаш бара согласност и никогаш не се претставува како лек или совет (видете `docs/collecting-guide.md`).
4. Копирајте само што смеете: дела во јавен домен со нивниот цитат, вашето сопствено собирање, или записи за кои имате дозвола; никогаш цела современа збирка.
5. Притиснете „Провери“ (се прикажуваат идентични и многу слични записи), потоа „Додај во мојот список“; повторете за секој запис, или залепете список под „Додај повеќе одеднаш“.
6. Во јазичето „Извоз“ притиснете „Преземи ги моите записи како датотека за придонес (JSON)“ и испратете ја датотеката во issue или pull request; одржувач извршува `python scripts/import_bundle.py graiul-contribution-<date>.json` и потоа `python scripts/validate.py`.
7. Ако претпочитате датотеки, копирајте го `data/items/example.json` во `data/items/<lang>-<first words>.json` (првите зборови без дијакритици: `ro-cine-se-aseamana-se-aduna.json`; втора ставка со исти први зборови добива `-2`), уредете ја и извршете `python scripts/validate.py`.
