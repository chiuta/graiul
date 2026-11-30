# Принос — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · **Български** · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Версия: 0.2.1 · Последно обновяване: 2026-11-20

1. Направете fork на това хранилище.
2. Копирайте `data/items/example.json` в `data/items/` и го редактирайте.
3. Изпълнете `python scripts/validate.py`.
4. Отворете pull request — приносът на данни не изисква програмиране.

## Правила

- Един запис = един файл.
- Винаги цитирайте източник.
- Допринасяйте само материал, който можете законно да споделяте (без копиран текст, защитен с авторско право).
- Бъдете любезни: вижте Кодекса за поведение.

## Добавяне на фолклор в архива

1. Отворете страницата (`index.html`, или https://graiul.chiuta.ro) и преминете към раздела „Добавяне“: изберете типа, напишете текста точно както се казва (с диакритичните му знаци), задайте езиковия код (`ro`, `hu`, `rom` …) и, ако ги знаете, региона и окръга; гатанката се нуждае от своя `answer`, заклинанието от своя `purpose`. Подробности: `docs/contributor-guide.md`.
2. Винаги посочвайте източника: книга или уеб страница (с адреса ѝ), или човекът, от когото сте чули текста. Отбелязвайте запис като `sourced` само когато сте го копирали от публикуван източник с уеб адрес, и като `reviewed` само когато друг човек освен вас го е потвърдил и е дал името си.
3. Преди да публикувате онова, което човек ви е казал, питайте: кажете, че ще бъде публикувано с източника си и под кой лиценз, и че може да откаже или да поиска да остане безименен; после отбележете `collector` и `consent` (`informed`, или `anonymised`, когато името се укрива). Заклинанието винаги се нуждае от съгласие и никога не се представя като лечение или съвет (вижте `docs/collecting-guide.md`).
4. Копирайте само каквото можете: произведения в публично достояние с цитирането им, собствено събрани материали или записи, за които имате разрешение; никога цяла съвременна колекция.
5. Натиснете „Провери“ (показват се еднакви и много сходни записи), после „Добави в моя списък“; повторете за всеки запис или поставете списък в „Добавяне на много наведнъж“.
6. В раздела „Експорт“ натиснете „Изтегли моите записи като файл с принос (JSON)“ и изпратете файла в issue или pull request; поддържащият изпълнява `python scripts/import_bundle.py graiul-contribution-<date>.json` и после `python scripts/validate.py`.
7. Ако предпочитате файлове, копирайте `data/items/example.json` в `data/items/<lang>-<first words>.json` (първите думи без диакритични знаци: `ro-cine-se-aseamana-se-aduna.json`; втори запис със същите първи думи получава `-2`), редактирайте го и изпълнете `python scripts/validate.py`.
