# GRAIUL

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · **Čeština** · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verze: 0.2.1 · Naposledy aktualizováno: 22. listopadu 2026

🌐 https://graiul.chiuta.ro

> Otevřený archiv folkloru: přísloví, zaklínadla, hádanky a koledy, každé s regionem a zdrojem.

Bez obchodování (trade-free): bez sledování, bez reklam, bez účtů, funguje offline.

## Stav

Alfa, použitelná: jediný soubor `index.html` je offline archiv rumunského folkloru. Vyhledává přísloví, zaklínadla, hádanky, koledy, pohádky, pořekadla a ukolébavky bez ohledu na diakritiku, s filtry podle typu, jazyka, regionu, župy a spolehlivosti; zobrazuje přísloví dne; na schematické mapě počítá záznamy každé župy; umožňuje přidávat záznamy se zdrojem a souhlasem, kontroluje duplicity a vytváří soubor příspěvku, který `scripts/import_bundle.py` přemění na datové soubory. 10 úvodních záznamů tvoří rumunská přísloví z citované veřejné stránky; zaklínadla, hádanky ani koledy zatím nejsou a nic neprověřil folklorista ani rodilý mluvčí.

## Co dělá

- Vyhledávání podle slov z textu, překladu, odpovědi, regionu nebo župy bez ohledu na diakritiku: po zadání `asteapta` najde `Așteaptă`. Filtry podle typu, jazyka, regionu, župy a spolehlivosti (koncept, se zdrojem, zkontrolováno); každý výsledek ukazuje svůj zdroj (odkaz, má-li webovou adresu), licenci, souhlas a překlady a hádanka skrývá odpověď, dokud o ni nepožádáte.
- Přísloví dne: jedno přísloví ze sbírky, vybrané pouze podle data, takže každé zařízení ukáže v týž den totéž přísloví; můžete přejít na předchozí nebo následující den, nebo zadat datum.
- Mapa: 42 dlaždic (41 žup a Bukurešť) ve schematickém uspořádání, každá s počtem záznamů; výběr dlaždice zobrazí záznamy dané župy. Je to diagram, nikoli zeměpisná mapa.
- Přidat: formulář, který kontroluje každé pole, vyžaduje zdroj a u zaklínadel a všeho, co bylo získáno od osoby, souhlas; odmítá totožné záznamy a u velmi podobných žádá potvrzení; z vloženého seznamu lze přidat mnoho záznamů najednou; to, co přidáte, zůstává v prohlížeči, dokud si to nestáhnete.
- Export a data: vaše záznamy jako soubor příspěvku, který můžete poslat projektu, tabulka (TSV) celé sbírky nebo vašich záznamů, import souboru příspěvku a vyhledávání duplicit; jeden soubor JSON na záznam v `data/items/` a dlaždice žup v `data/counties.json`; rozhraní v osmi jazycích, tmavé a světlé téma, klávesnice, funguje od šířky 360 px; bez sítě, bez sledování.
- Instalovatelné jako aplikace a po první návštěvě dostupné offline, je-li poskytováno přes HTTPS (service worker uchovává stránku; nic dalšího se neukládá ani neodesílá). Otevřené ze staženého souboru funguje stejně, bez instalace.

## Jak to funguje

- `schema.json` a `counties.schema.json` popisují data; `scripts/validate.py` kontroluje každý soubor vůči nim a vůči pravidlům, která schéma nevyjádří: název souboru (`<lang>-<first words>`), dlaždice žup, webovou adresu pro `sourced` a recenzenta pro `reviewed`, souhlas u zaklínadel a všeho, co bylo získáno od osoby, a duplicity (totožný text je chyba, velmi podobný varování).
- `src/engine.mjs` je jádro (bez obrazovky, bez sítě): pravidlo sjednocení textu používané při vyhledávání, v názvech souborů a u duplicit, validace, řazení výsledků, přísloví dne, export TSV, soubor příspěvku a parser vložených seznamů. `scripts/validate.py` a `scripts/import_bundle.py` uplatňují stejné pravidlo sjednocení a stejnou míru podobnosti (trigramy, Diceův koeficient, 0,85 pro „velmi podobné“); testy porovnávají implementace.
- `src/ui.js`, `src/i18n.mjs` a `src/app.css` tvoří rozhraní; `node scripts/build.mjs` sestaví jediný `index.html` s vloženými daty (`--check` ověří, že se shoduje); `node scripts/potd.mjs` zapíše přísloví daného data jako malou statickou stránku, podle stejného pravidla jako karta.
- `npm test` spouští testy jádra, dat, skriptů v Pythonu, sestavení, skriptu přísloví dne a textů rozhraní; testy v prohlížeči jsou v hubu. Vývoj vyžaduje Node.js 24 nebo novější a Python 3 s `jsonschema`; samotná stránka potřebuje jen prohlížeč, který zná ES2017.
- `manifest.webmanifest`, `sw.js` a ikony vytváří `node scripts/build.mjs` prostřednictvím sdílené sady (`pwa` v `src/app.json`); `--check` je rovněž ověřuje a `npm test` kontroluje, že manifest, verze service workeru a CSP odpovídají stránce.

## Co tato stránka nedělá

- Úvodní data jsou malá: deset rumunských přísloví převzatých ze stránky Wikiquote „Romanian proverbs“, s jejich zdroji, bez zaklínadel, hádanek a koled a bez župy. To, co se přidá později, je spolehlivé jen tak, jako je jeho zdroj.
- Žádný záznam úvodních dat neprověřil folklorista ani rodilý mluvčí; záznamy označené „reviewed“ uvádějí, kdo je prověřil. „Sourced“ znamená pouze to, že je citován zdroj. Texty rozhraní v jiných jazycích než angličtině a rumunštině vznikly s pomocí AI asistenta a potřebují kontrolu rodilým mluvčím.
- Dlaždice žup jsou schéma, nikoli mapa: bez hranic a polohy jen zhruba odpovídají skutečnému rozložení. Záznam se na dlaždici objeví, jen pokud byla jeho župa zaznamenána.
- To, co přidáte, zůstává v tomto prohlížeči, dokud si to nestáhnete; vymazání dat webu to odstraní. Nic se nikam neodesílá.
- Zjišťování duplicit porovnává písmena bez ohledu na diakritiku, velká písmena a interpunkci; nemůže vědět, že dvě přísloví s různými slovy znamenají totéž.
- Stránka nemůže ověřit, zda byl souhlas skutečně udělen: to spočívá na osobě, která text shromáždila.

## Přispějte za 5 minut

1. Forkněte tento repozitář.
2. Zkopírujte `data/items/example.json` do `data/items/` a upravte jej.
3. Spusťte `python scripts/validate.py`.
4. Otevřete pull request — příspěvky dat nevyžadují programování.
5. Programování není potřeba: přidejte záznamy na stránce (karta „Add“), stáhněte si soubor příspěvku (karta „Export“) a pošlete jej v issue nebo pull requestu; správce jej naimportuje pomocí `python scripts/import_bundle.py` (viz `docs/contributor-guide.md`; pokud sbíráte od lidí, nejdřív si přečtěte `docs/collecting-guide.md`).

## Dobré první úkoly

Hotové úkoly najdete v `ISSUES_GOOD_FIRST.md`.

## Licence

Kód: MIT. Přispěná data: uveďte jejich zdroj; vydávají se pod stejnou licencí, pokud soubor neuvádí jinak.

## Podpora

Pokud je tento projekt užitečný, můžete mi [koupit kávu](https://buymeacoffee.com/echo.of.the.strings).

## Přispěvatelé

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Přidejte se pomocí `@all-contributors please add @you for data` ve svém pull requestu.
