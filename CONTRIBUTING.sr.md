# Допринос — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · **Српски** · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Верзија: 0.2.1 · Последње ажурирање: 2026-11-20

1. Направите fork овог репозиторијума.
2. Копирајте `data/items/example.json` у `data/items/` и уредите га.
3. Покрените `python scripts/validate.py`.
4. Отворите pull request — доприноси подацима не захтевају програмирање.

## Правила

- Један унос = једна датотека.
- Увек наведите извор.
- Доприносите само материјалом који смете законито да делите (без копираног текста заштићеног ауторским правом).
- Будите љубазни: видети Кодекс понашања.

## Додавање фолклора у архиву

1. Отворите страницу (`index.html`, или https://graiul.chiuta.ro) и идите на картицу „Додај”: изаберите врсту, упишите текст тачно онако како се изговара (са дијакритицима), наведите код језика (`ro`, `hu`, `rom` …) и, ако их знате, регион и округ; загонетка захтева свој `answer`, чини своју `purpose`. Детаљи: `docs/contributor-guide.md`.
2. Увек наведите извор: књигу или веб страницу (са њеном адресом), или особу од које сте чули текст. Унос означите као `sourced` само када сте га преписали из објављеног извора са веб адресом, а као `reviewed` само када га је потврдила особа која нисте ви и навела своје име.
3. Питајте пре него што објавите оно што вам је особа испричала: реците да ће бити објављено са својим извором и под којом лиценцом, и да особа може одбити или тражити да остане непоменута; затим забележите `collector` и `consent` (`informed`, или `anonymised` када се име задржава). Чини увек захтевају сагласност и никада се не представљају као лечење или савет (видети `docs/collecting-guide.md`).
4. Копирајте само оно што смете: дела у јавном домену са њиховим цитатом, сопствено прикупљање, или уносе за које имате дозволу; никада читаву савремену збирку.
5. Притисните „Провери” (приказују се идентични и веома слични уноси), затим „Додај на моју листу”; поновите за сваки унос, или налепите листу под „Додај много одједном”.
6. На картици „Извоз” притисните „Преузми моје уносе као датотеку доприноса (JSON)” и пошаљите датотеку у issue или pull request; одржавалац покреће `python scripts/import_bundle.py graiul-contribution-<date>.json` а затим `python scripts/validate.py`.
7. Ако више волите датотеке, копирајте `data/items/example.json` у `data/items/<lang>-<first words>.json` (прве речи без дијакритика: `ro-cine-se-aseamana-se-aduna.json`; друга ставка са истим првим речима добија `-2`), уредите је и покрените `python scripts/validate.py`.
