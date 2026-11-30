# Doprinos — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · **Hrvatski** · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Verzija: 0.2.1 · Zadnje ažuriranje: 2026-11-20

1. Forkajte ovaj repozitorij.
2. Kopirajte `data/items/example.json` u `data/items/` i uredite ga.
3. Pokrenite `python scripts/validate.py`.
4. Otvorite pull request — doprinosi podacima ne zahtijevaju programiranje.

## Pravila

- Jedan unos = jedna datoteka.
- Uvijek navedite izvor.
- Doprinosite samo građom koju smijete zakonito dijeliti (bez kopiranog teksta zaštićenog autorskim pravom).
- Budite ljubazni: vidi Kodeks ponašanja.

## Dodavanje folklora u arhivu

1. Otvorite stranicu (`index.html` ili https://graiul.chiuta.ro) i idite na karticu „Add”: odaberite vrstu, napišite tekst točno onako kako se izgovara (s dijakriticima), navedite kôd jezika (`ro`, `hu`, `rom` …) i, ako ih znate, regiju i županiju; zagonetka treba svoj `answer`, čini svoju `purpose`. Pojedinosti: `docs/contributor-guide.md`.
2. Uvijek navedite izvor: knjigu ili web-stranicu (s adresom) ili osobu od koje ste čuli tekst. Unos označite kao `sourced` samo kada ste ga prepisali iz objavljenog izvora s web-adresom, a kao `reviewed` samo kada ga je potvrdila osoba koja niste vi i navela svoje ime.
3. Prije objave pitajte ono što vam je osoba rekla: recite da će biti objavljeno s izvorom i pod kojom licencom te da smije reći ne ili zatražiti da ostane neimenovana; zatim zabilježite `collector` i `consent` (`informed`, ili `anonymised` kada se ime zadržava). Čini uvijek trebaju suglasnost i nikada se ne predstavljaju kao liječenje ni savjet (vidi `docs/collecting-guide.md`).
4. Kopirajte samo ono što smijete: djela u javnoj domeni s njihovim navodom, vlastito prikupljanje ili unose za koje imate dopuštenje; nikada cijelu modernu zbirku.
5. Pritisnite „Check” (prikazuju se identični i vrlo slični unosi), zatim „Add to my list”; ponovite za svaki unos ili zalijepite popis pod „Add many at once”.
6. Na kartici „Export” pritisnite „Download my entries as a contribution file (JSON)” i pošaljite datoteku u issueu ili pull requestu; održavatelj pokreće `python scripts/import_bundle.py graiul-contribution-<date>.json`, a zatim `python scripts/validate.py`.
7. Ako više volite datoteke, kopirajte `data/items/example.json` u `data/items/<lang>-<first words>.json` (prve riječi bez dijakritika: `ro-cine-se-aseamana-se-aduna.json`; druga stavka s istim prvim riječima dobiva `-2`), uredite je i pokrenite `python scripts/validate.py`.
