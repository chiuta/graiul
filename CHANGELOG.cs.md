# Seznam změn

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · **Čeština** · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formát: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: když prohlížeč úložiště blokuje nebo nemá (`localStorage`/`sessionStorage` vyvolají chybu nebo chybí), stránka se nyní spustí s dočasným úložištěm v paměti místo zastavení; data se po zavření stránky neuchovají.
- fff-kit 1.8.1: pomůcka, která zvětšuje malé ovládací prvky na 44 px, nyní měří také šířku těla stránky a rodiče, takže řada tlačítek už nemůže přesáhnout obrazovku (skupina se nechá beze změny, pokud by zvětšení způsobilo, že by byla příliš široká).

## [0.2.0] - 2026-11-17

### Added
- Engine v `src/engine.mjs`: vyhledávání bez ohledu na diakritiku s řazením, validace záznamů, shodné a velmi podobné záznamy, přísloví dne, počty podle žup, export do TSV, soubor příspěvku a parser pro vložené seznamy.
- Export TSV pro tabulky: buňka začínající `=`, `+`, `-` nebo `@` dostane na začátek apostrof, aby ji Excel nebo LibreOffice nespustil jako vzorec (text, který skutečně začíná `-`, proto v tabulce ukazuje apostrof). Soubor, který stránka stahuje, také začíná značkou pořadí bajtů UTF-8, aby se diakritika zobrazovala správně.
- Rozhraní v `src/ui.js`, `src/i18n.mjs` a `src/app.css`: vyhledávání, přísloví dne, mapa žup, přidávání (jeden záznam nebo mnoho najednou), export, import a průvodce; osm jazyků, tmavý i světlý motiv, klávesnice, funguje od šířky 360 px a mapa má záložní rozvržení pro prohlížeče bez CSS Grid.
- Péče o uživatele klávesnice a čteček obrazovky: fokus se nikdy neztratí (po «Zobrazit všechny župy» přejde na dlaždici vybrané župy; po změně spolehlivosti ve formuláři přidání zůstane na tomto poli), «Více podrobností» zůstává otevřené při změně typu a filtry jazyka a regionu se vrátí na «Všechny jazyky» a «Všechny regiony», když je odstraněn poslední záznam s danou hodnotou.
- Když se něco pokazí, stránka to řekne a zachová vaši práci: řádky, které «Přidat mnoho najednou» odmítne, zůstanou v poli, každý s číslem řádku a důvodem; pokud prohlížeč nemá místo pro uložení záznamů, přidávání a import se vrátí zpět a zobrazí se chyba místo hlášení o uložení; uložený stav s nepřátelskými nebo neplatnými hodnotami (id jako `__proto__`, neznámý jazyk, župa, licence nebo souhlas, příliš dlouhá pole) se při spuštění stránky vyčistí a nikdy se nedostane do formuláře.
- Hledání duplicit zůstává rychlé u velkých souborů: každý text se analyzuje jednou, porovnávají se jen dvojice podobné velikosti a porovnání se zastaví, jakmile už nelze dosáhnout prahu, s přesně stejnými výsledky jako prostá definice (otestováno); import souboru o velikosti několika megabajtů už stránku nezasekne.
- Data: 10 rumunských přísloví s jejich zdroji (anglické ekvivalenty převzaté z Wikicitátů jsou označeny CC BY-SA 4.0), dlaždice žup `data/counties.json` a přísnější `schema.json` (typy, `answer`, `purpose`, `consent`, `county`, `translations`, `status`, `license`).
- `scripts/validate.py`: kontroluje každý soubor podle schématu a pravidel, která schéma nevyjádří (název souboru, dlaždice žup, `sourced` a `reviewed`, souhlas, duplicity); `scripts/import_bundle.py` převede soubor příspěvku vytvořený stránkou na datové soubory; `scripts/potd.mjs` zapíše přísloví zadaného data jako statickou stránku.
- `docs/contributor-guide.md` a `docs/collecting-guide.md` (také v rumunštině): jak přidávat záznamy a jak eticky sbírat folklor (souhlas, uvedení autorství, co nepublikovat).
- Testy: `npm test` (engine, data, skripty v Pythonu, skript přísloví dne, sestavení a texty rozhraní) a testy v prohlížeči v hubu (osm jazyků, přístupnost, nepřátelský uložený stav, import a export, malé obrazovky).
- `src/` a `scripts/build.mjs`: jediný `index.html` se nyní sestavuje ze zdrojů, s vloženými daty, a `--check` ho ověřuje.
- ISSUES_GOOD_FIRST a CODE_OF_CONDUCT přeloženy do všech osmi jazyků.
- README v angličtině, rumunštině, francouzštině, italštině, španělštině, portugalštině, němčině a maďarštině: sekce o stavu a plánovaném rozsahu (odvozené z `ISSUES_GOOD_FIRST.md`).
- Instalovatelné (PWA): `manifest.webmanifest`, `sw.js` a ikony generované sdílenou sadou (`fff-kit/pwa`); stránka po první návštěvě přes HTTPS funguje offline.

### Changed
- Workflow běží na Ubuntu 26.04 s Node.js 26 a spouští také testy, kontrolu sestavení a validaci dat.
- `schema.json` odmítá neznámá pole a nyní popisuje typy, `answer` pro hádanky, `purpose` pro zaříkávadla, `consent` pro zaříkávadla a cokoli s `collector`, `county`, `translations`, `source_url`, `license`, `status` a `reviewed_by`.
- README už neuvádí plánovaný rozsah: popisuje, co stránka dělá a co zatím nedělá.

## [0.1.0] - 2026-11-13

### Added
- Úvodní kostra: struktura, datové schéma nebo první příklady, příručky pro přispěvatele v osmi jazycích.
