# Jak přispívat — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · **Čeština** · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verze: 0.2.1 · Naposledy aktualizováno: 2026-11-20

1. Forkněte tento repozitář.
2. Zkopírujte `data/items/example.json` do `data/items/` a upravte ho.
3. Spusťte `python scripts/validate.py`.
4. Otevřete pull request — datové příspěvky nevyžadují programování.

## Pravidla

- Jeden záznam = jeden soubor.
- Vždy uveďte zdroj.
- Přispívejte jen materiálem, který smíte legálně sdílet (žádný zkopírovaný text chráněný autorským právem).
- Buďte laskaví: viz Kodex chování.

## Přidávání folkloru do archivu

1. Otevřete stránku (`index.html`, nebo https://graiul.chiuta.ro) a přejděte na kartu „Přidat“: vyberte typ, napište text přesně tak, jak se říká (s diakritikou), uveďte kód jazyka (`ro`, `hu`, `rom` …) a, pokud je znáte, region a župu; hádanka potřebuje svou `answer`, zaříkávadlo svůj `purpose`. Podrobnosti: `docs/contributor-guide.md`.
2. Vždy uveďte zdroj: knihu nebo webovou stránku (s adresou), nebo osobu, od které jste text slyšeli. Záznam označte `sourced` jen tehdy, když jste ho zkopírovali z publikovaného zdroje s webovou adresou, a `reviewed` jen tehdy, když ho potvrdila jiná osoba než vy a uvedla své jméno.
3. Než zveřejníte, co vám osoba řekla, zeptejte se: sdělte, že to bude zveřejněno s uvedením zdroje a pod jakou licencí, a že může odmítnout nebo požádat o zachování anonymity; poté zaznamenejte `collector` a `consent` (`informed`, nebo `anonymised`, když se jméno zamlčuje). Zaříkávadlo vždy potřebuje souhlas a nikdy se nepředstavuje jako léčba nebo rada (viz `docs/collecting-guide.md`).
4. Kopírujte jen to, co smíte: díla ve veřejné doméně s jejich citací, vlastní sběr nebo záznamy, na které máte svolení; nikdy ne celou moderní sbírku.
5. Stiskněte „Zkontrolovat“ (zobrazí se shodné a velmi podobné záznamy), poté „Přidat do mého seznamu“; opakujte pro každý záznam, nebo vložte seznam pod „Přidat mnoho najednou“.
6. Na kartě „Export“ stiskněte „Stáhnout mé záznamy jako soubor příspěvku (JSON)“ a pošlete soubor v issue nebo pull requestu; správce spustí `python scripts/import_bundle.py graiul-contribution-<date>.json` a poté `python scripts/validate.py`.
7. Pokud dáváte přednost souborům, zkopírujte `data/items/example.json` do `data/items/<lang>-<first words>.json` (první slova bez diakritiky: `ro-cine-se-aseamana-se-aduna.json`; druhá položka se stejnými prvními slovy dostane `-2`), upravte ho a spusťte `python scripts/validate.py`.
