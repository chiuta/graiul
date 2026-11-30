# Prispievanie — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · **Slovenčina** · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verzia: 0.2.1 · Naposledy aktualizované: 2026-11-20

1. Forknite tento repozitár.
2. Skopírujte `data/items/example.json` do `data/items/` a upravte ho.
3. Spustite `python scripts/validate.py`.
4. Otvorte pull request — dátové príspevky nevyžadujú programovanie.

## Pravidlá

- Jeden záznam = jeden súbor.
- Vždy uveďte zdroj.
- Prispievajte iba materiálom, ktorý môžete legálne zdieľať (žiadny skopírovaný text chránený autorským právom).
- Buďte láskaví: pozri Kódex správania.

## Pridávanie folklóru do archívu

1. Otvorte stránku (`index.html`, alebo https://graiul.chiuta.ro) a prejdite na kartu „Add“: vyberte typ, napíšte text presne tak, ako sa vraví (s diakritikou), uveďte kód jazyka (`ro`, `hu`, `rom` …) a, ak ich poznáte, región a okres; hádanka potrebuje svoje `answer`, zaklínadlo svoje `purpose`. Podrobnosti: `docs/contributor-guide.md`.
2. Vždy uveďte zdroj: knihu alebo webovú stránku (s adresou), alebo osobu, od ktorej ste text počuli. Záznam označte `sourced` iba vtedy, keď ste ho skopírovali z publikovaného zdroja s webovou adresou, a `reviewed` iba vtedy, keď ho potvrdila iná osoba než vy a uviedla svoje meno.
3. Opýtajte sa pred zverejnením toho, čo vám osoba povedala: povedzte, že sa to zverejní s jeho zdrojom a pod akou licenciou, a že môže odmietnuť alebo požiadať o zostanie nepomenovanou; potom zapíšte `collector` a `consent` (`informed`, alebo `anonymised`, keď sa meno zadržiava). Zaklínadlo vždy potrebuje súhlas a nikdy sa nepredstavuje ako liečba alebo rada (pozri `docs/collecting-guide.md`).
4. Kopírujte iba to, čo smiete: diela vo verejnej doméne s ich citáciou, vlastné zbieranie alebo záznamy, na ktoré máte povolenie; nikdy celú modernú zbierku.
5. Stlačte „Check“ (zobrazia sa identické a veľmi podobné záznamy), potom „Add to my list“; opakujte pre každý záznam, alebo vložte zoznam pod „Add many at once“.
6. Na karte „Export“ stlačte „Download my entries as a contribution file (JSON)“ a pošlite súbor v issue alebo pull requeste; správca spustí `python scripts/import_bundle.py graiul-contribution-<date>.json` a potom `python scripts/validate.py`.
7. Ak uprednostňujete súbory, skopírujte `data/items/example.json` do `data/items/<lang>-<first words>.json` (prvé slová bez diakritiky: `ro-cine-se-aseamana-se-aduna.json`; druhá položka s rovnakými prvými slovami dostane `-2`), upravte ho a spustite `python scripts/validate.py`.
