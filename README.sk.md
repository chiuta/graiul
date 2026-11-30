# GRAIUL

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · **Slovenčina** · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzia: 0.2.1 · Naposledy aktualizované: 22. novembra 2026

🌐 https://graiul.chiuta.ro

> Otvorený archív folklóru: príslovia, zaklínadlá, hádanky a koledy, každé s regiónom a zdrojom.

Bez obchodovania (trade-free): bez sledovania, bez reklám, bez účtov, funguje offline.

## Stav

Alfa, použiteľná: jediný súbor `index.html` je offline archív rumunského folklóru. Vyhľadáva príslovia, zaklínadlá, hádanky, koledy, rozprávky, porekadlá a uspávanky bez ohľadu na diakritiku, s filtrami podľa typu, jazyka, regiónu, župy a spoľahlivosti; zobrazuje príslovie dňa; na schematickej mape počíta záznamy každej župy; umožňuje pridávať záznamy so zdrojom a súhlasom, kontroluje duplicity a vytvára súbor príspevku, ktorý `scripts/import_bundle.py` premení na dátové súbory. 10 úvodných záznamov tvoria rumunské príslovia z citovanej verejnej stránky; zaklínadlá, hádanky ani koledy zatiaľ nie sú a nič nekontroloval folklorista ani rodený hovorca.

## Čo robí

- Vyhľadávanie podľa slov z textu, prekladu, odpovede, regiónu alebo župy bez ohľadu na diakritiku: po zadaní `asteapta` nájde `Așteaptă`. Filtre podľa typu, jazyka, regiónu, župy a spoľahlivosti (návrh, so zdrojom, skontrolované); každý výsledok ukazuje svoj zdroj (odkaz, ak má webovú adresu), licenciu, súhlas a preklady a hádanka skrýva odpoveď, kým o ňu nepožiadate.
- Príslovie dňa: jedno príslovie zo zbierky, vybrané len podľa dátumu, takže každé zariadenie ukáže v ten istý deň to isté príslovie; môžete prejsť na predchádzajúci alebo nasledujúci deň, alebo zadať dátum.
- Mapa: 42 dlaždíc (41 žúp a Bukurešť) v schematickom usporiadaní, každá s počtom záznamov; výber dlaždice zobrazí záznamy danej župy. Je to diagram, nie zemepisná mapa.
- Pridať: formulár, ktorý kontroluje každé pole, vyžaduje zdroj a pri zaklínadlách a všetkom, čo bolo zozbierané od osoby, súhlas; odmieta identické záznamy a pri veľmi podobných žiada potvrdenie; z vloženého zoznamu možno pridať veľa záznamov naraz; to, čo pridáte, zostáva v prehliadači, kým si to nestiahnete.
- Export a dáta: vaše záznamy ako súbor príspevku, ktorý môžete poslať projektu, tabuľka (TSV) celej zbierky alebo vašich záznamov, import súboru príspevku a vyhľadávanie duplicít; jeden súbor JSON na záznam v `data/items/` a dlaždice žúp v `data/counties.json`; rozhranie v ôsmich jazykoch, tmavá a svetlá téma, klávesnica, funguje od šírky 360 px; bez siete, bez sledovania.
- Inštalovateľné ako aplikácia a po prvej návšteve dostupné offline, ak sa poskytuje cez HTTPS (service worker uchováva stránku; nič iné sa neukladá ani neodosiela). Otvorené zo stiahnutého súboru funguje rovnako, bez inštalácie.

## Ako to funguje

- `schema.json` a `counties.schema.json` popisujú dáta; `scripts/validate.py` kontroluje každý súbor voči nim a voči pravidlám, ktoré schéma nevyjadrí: názov súboru (`<lang>-<first words>`), dlaždice žúp, webovú adresu pre `sourced` a recenzenta pre `reviewed`, súhlas pri zaklínadlách a všetkom, čo bolo zozbierané od osoby, a duplicity (identický text je chyba, veľmi podobný varovanie).
- `src/engine.mjs` je jadro (bez obrazovky, bez siete): pravidlo zjednodušenia textu používané pri vyhľadávaní, názvoch súborov a duplicitách, validácia, radenie výsledkov, príslovie dňa, export TSV, súbor príspevku a parser vložených zoznamov. `scripts/validate.py` a `scripts/import_bundle.py` uplatňujú rovnaké pravidlo zjednodušenia a rovnakú mieru podobnosti (trigramy, Diceov koeficient, 0,85 pre „veľmi podobné“); testy porovnávajú implementácie.
- `src/ui.js`, `src/i18n.mjs` a `src/app.css` tvoria rozhranie; `node scripts/build.mjs` zostaví jediný `index.html` so vloženými dátami (`--check` overí, že sa zhoduje); `node scripts/potd.mjs` zapíše príslovie daného dátumu ako malú statickú stránku, podľa rovnakého pravidla ako karta.
- `npm test` spustí testy jadra, dát, skriptov v Pythone, zostavenia, skriptu príslovia dňa a textov rozhrania; testy v prehliadači sú v hube. Vývoj vyžaduje Node.js 24 alebo novší a Python 3 s `jsonschema`; samotná stránka potrebuje len prehliadač, ktorý pozná ES2017.
- `manifest.webmanifest`, `sw.js` a ikony vytvára `node scripts/build.mjs` prostredníctvom spoločnej súpravy (`pwa` v `src/app.json`); `--check` ich tiež overuje a `npm test` kontroluje, že manifest, verzia service workera a CSP zodpovedajú stránke.

## Čo táto stránka nerobí

- Úvodné dáta sú malé: desať rumunských prísloví prevzatých zo stránky Wikiquote „Romanian proverbs“, s ich zdrojmi, bez zaklínadiel, hádaniek a kolied a bez župy. To, čo sa pridá neskôr, je len tak spoľahlivé ako jeho zdroj.
- Žiadny záznam úvodných dát nekontroloval folklorista ani rodený hovorca; záznamy označené „reviewed“ uvádzajú, kto ich skontroloval. „Sourced“ znamená iba to, že je citovaný zdroj. Texty rozhrania v iných jazykoch než angličtine a rumunčine vznikli s pomocou AI asistenta a potrebujú kontrolu rodeným hovorcom.
- Dlaždice žúp sú schéma, nie mapa: bez hraníc a polohy len približne zodpovedajú skutočnému rozloženiu. Záznam sa na dlaždici objaví, len ak bola jeho župa zaznamenaná.
- To, čo pridáte, zostáva v tomto prehliadači, kým si to nestiahnete; vymazanie údajov stránky to odstráni. Nič sa nikam neposiela.
- Zisťovanie duplicít porovnáva písmená bez ohľadu na diakritiku, veľké písmená a interpunkciu; nemôže vedieť, že dve príslovia s rôznymi slovami znamenajú to isté.
- Stránka nedokáže overiť, či bol súhlas skutočne daný: spočíva to na osobe, ktorá text zozbierala.

## Prispejte za 5 minút

1. Forknite tento repozitár.
2. Skopírujte `data/items/example.json` do `data/items/` a upravte ho.
3. Spustite `python scripts/validate.py`.
4. Otvorte pull request — príspevky dát nevyžadujú programovanie.
5. Programovanie nie je potrebné: pridajte záznamy na stránke (karta „Add“), stiahnite si súbor príspevku (karta „Export“) a pošlite ho v issue alebo pull requeste; správca ho naimportuje pomocou `python scripts/import_bundle.py` (pozri `docs/contributor-guide.md`; ak zbierate od ľudí, najprv si prečítajte `docs/collecting-guide.md`).

## Dobré prvé úlohy

Hotové úlohy nájdete v `ISSUES_GOOD_FIRST.md`.

## Licencia

Kód: MIT. Prispeté dáta: uveďte ich zdroj; vydávajú sa pod rovnakou licenciou, ak súbor neuvádza inak.

## Podpora

Ak je tento projekt užitočný, môžete mi [kúpiť kávu](https://buymeacoffee.com/echo.of.the.strings).

## Prispievatelia

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pridajte sa do zoznamu pomocou `@all-contributors please add @you for data` vo svojom pull requeste.
