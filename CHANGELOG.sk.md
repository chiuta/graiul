# Zoznam zmien

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · **Slovenčina** · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formát: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: keď prehliadač blokuje úložisko alebo ho nemá (`localStorage`/`sessionStorage` vyhadzujú chybu alebo chýbajú), stránka sa teraz spustí s dočasným úložiskom v pamäti namiesto zastavenia; dáta sa po zatvorení stránky neuchovajú.
- fff-kit 1.8.1: sprievodca, ktorý zväčšuje malé ovládacie prvky na 44 px, teraz meria aj šírku tela stránky a rodičovského prvku, takže rad tlačidiel už nemôže vybehnúť mimo obrazovky (skupina sa nechá nedotknutá, keď by zväčšenie spôsobilo príliš veľkú šírku).

## [0.2.0] - 2026-11-17

### Added
- Engine v `src/engine.mjs`: vyhľadávanie bez ohľadu na diakritiku s poradím, validácia záznamov, identické a veľmi podobné záznamy, príslovie dňa, počty podľa okresov, export TSV, súbor príspevku a parser pre vložené zoznamy.
- Export TSV pre tabuľky: bunka začínajúca `=`, `+`, `-` alebo `@` dostane na začiatok apostrof, aby ju Excel alebo LibreOffice nespustil ako vzorec (text, ktorý skutočne začína `-`, preto v tabuľke zobrazí apostrof). Súbor, ktorý stránka sťahuje, tiež začína značkou poradia bajtov UTF-8, aby sa diakritika zobrazila správne.
- Rozhranie v `src/ui.js`, `src/i18n.mjs` a `src/app.css`: vyhľadávanie, príslovie dňa, mapa okresov, pridanie (jeden záznam alebo mnoho naraz), export, import a sprievodca; osem jazykov, tmavé a svetlé témy, klávesnica, funguje od šírky 360 px a mapa má záložné rozloženie pre prehliadače bez CSS Grid.
- Starostlivosť o používateľov klávesnice a čítačiek obrazovky: fokus sa nikdy nestratí (po «Show all counties» sa presunie na dlaždicu okresu, ktorý bol vybraný; po zmene spoľahlivosti vo formulári na pridanie zostáva na tomto poli), «More details» zostane otvorené pri zmene typu a filtre jazyka a regiónu sa vrátia na «All languages» a «All regions», keď sa odstráni posledný záznam s touto hodnotou.
- Keď sa niečo pokazí, stránka to povie a zachová vašu prácu: riadky, ktoré «Add many at once» odmietne, zostanú v poli, každý so svojím číslom riadku a dôvodom; ak prehliadač nemá miesto na ukladanie záznamov, pridanie a import sa vrátia späť a zobrazí sa chyba namiesto hlásenia o uložení; uložený stav s nepriateľskými alebo neplatnými hodnotami (id ako `__proto__`, neznámy jazyk, okres, licencia alebo súhlas, príliš dlhé polia) sa pri štarte stránky vyčistí a nikdy sa nedostane do formulára.
- Hľadanie duplikátov zostáva rýchle aj pri veľkých súboroch: každý text sa analyzuje raz, porovnávajú sa iba dvojice podobnej veľkosti a porovnávanie sa zastaví, len čo prah nemožno dosiahnuť, s presne rovnakými výsledkami ako obyčajná definícia (testované); import súboru niekoľkých megabajtov už stránku nezasekne.
- Dáta: 10 rumunských prísloví s ich zdrojmi (anglické ekvivalenty prevzaté z Wikiquote sú označené CC BY-SA 4.0), dlaždice okresov `data/counties.json` a prísnejšia `schema.json` (typy, `answer`, `purpose`, `consent`, `county`, `translations`, `status`, `license`).
- `scripts/validate.py`: kontroluje každý súbor voči jeho schéme a pravidlám, ktoré schéma vyjadriť nevie (názov súboru, dlaždice okresov, `sourced` a `reviewed`, súhlas, duplikáty); `scripts/import_bundle.py` mení súbor príspevku vytvorený stránkou na dátové súbory; `scripts/potd.mjs` zapíše príslovie daného dátumu ako statickú stránku.
- `docs/contributor-guide.md` a `docs/collecting-guide.md` (aj v rumunčine): ako pridávať záznamy a ako eticky zbierať folklór (súhlas, uvedenie autorstva, čo nezverejňovať).
- Testy: `npm test` (engine, dáta, skripty v Pythone, skript prísloví dňa, zostavenie a texty rozhrania) a testy v prehliadači v hube (osem jazykov, prístupnosť, nepriateľský uložený stav, import a export, malé obrazovky).
- `src/` a `scripts/build.mjs`: jediný `index.html` sa teraz zostavuje zo zdrojov, s vloženými dátami, a `--check` ho overuje.
- ISSUES_GOOD_FIRST a CODE_OF_CONDUCT preložené do všetkých ôsmich jazykov.
- README v angličtine, rumunčine, francúzštine, taliančine, španielčine, portugalčine, nemčine a maďarčine: sekcie o stave a plánovanom rozsahu (odvodené z `ISSUES_GOOD_FIRST.md`).
- Inštalovateľné (PWA): `manifest.webmanifest`, `sw.js` a ikony generované zdieľanou súpravou (`fff-kit/pwa`); stránka po prvej návšteve cez HTTPS funguje offline.

### Changed
- Workflow beží na Ubuntu 26.04 s Node.js 26 a spúšťa aj testy, kontrolu zostavenia a validáciu dát.
- `schema.json` odmieta neznáme polia a teraz opisuje typy, `answer` pre hádanky, `purpose` pre zaklínadlá, `consent` pre zaklínadlá a všetko s `collector`, `county`, `translations`, `source_url`, `license`, `status` a `reviewed_by`.
- README už neuvádza plánovaný rozsah: opisuje, čo stránka robí a čo zatiaľ nerobí.

## [0.1.0] - 2026-11-13

### Added
- Úvodná kostra: štruktúra, dátová schéma alebo prvé príklady, príručky pre prispievateľov v ôsmich jazykoch.
