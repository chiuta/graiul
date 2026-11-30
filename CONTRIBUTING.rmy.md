# Kontribucia — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · **Romani čhib** · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versia: 0.2.1 · Palutno paruvipe: 2026-11-20

1. Fork-in kaja repozitorie.
2. Kopiin `data/items/example.json` ande `data/items/` thaj paruv les.
3. Ćel `python scripts/validate.py`.
4. Putr jekh pull request — e kontribucie le datenge na kamen programiba.

## Rukha

- Jekh rindo = jekh fișieri.
- Sagda ćhin jekh sursa.
- Del numa material save šaj te des legalo (bi kopiime lilvara le autoreskere zakonenca).
- Av lašo: dikh o Code of Conduct.

## Te thos folklori ando arhivo

1. Putr e phurd (`index.html`, vaj https://graiul.chiuta.ro) thaj dža ke tab “Add”: alosar o tipo, ramo o lilvaro ćaćes sar phenelpe (le diakritice), de o čhibako kodo (`ro`, `hu`, `rom` …) thaj, te džanes len, e regiuni thaj o județo; jekh ghicitoare kamel peskro `answer`, jekh descântec peskro `purpose`. Detaliuri: `docs/contributor-guide.md`.
2. Sagda de e sursa: jekh lil vaj jekh web phurd (lesko adresa), vaj o manuš katar save šundan o lilvaro. Markin jekh rindo `sourced` numa kana kopiisardan les katar jekh publikime sursa le web adresasa, thaj `reviewed` numa kana jekh manuš avereso sar tu pačardja les thaj dija peskro anav.
3. Puč angla te publikines so phendja tuke jekh manuš: phen ke ka publikinelpe lesko sursasa thaj tele savi licenca, thaj ke šaj te phenel na vaj te mangel te ačhel bi anav; atunči ramo `collector` thaj `consent` (`informed`, vaj `anonymised` kana o anav na si dino). Jekh descântec sagda kamel consent thaj ni kana na sikavelpe sar kuraciba vaj sfato (dikh `docs/collecting-guide.md`).
4. Kopiin numa so šaj: buti ande publiko domeniu lengere citacienca, tiri korkori čhidipe, vaj rindura pala save si tut mukhlipe; ni kana jekh moderno kolekcia sasti.
5. Ladž “Check” (e jekhe thaj fórte sikle rindura sikavenpe), atunči “Add to my list”; kerdo pale pala sako rindo, vaj čhiv jekh lista tele “Add many at once”.
6. Ande tab “Export” ladž “Download my entries as a contribution file (JSON)” thaj bičhal o fișieri ande jekh issue vaj jekh pull request; jekh maintainer ćelel `python scripts/import_bundle.py graiul-contribution-<date>.json` thaj atunči `python scripts/validate.py`.
7. Te kames maj lašes fișierura, kopiin `data/items/example.json` ke `data/items/<lang>-<first words>.json` (e angluna lava bi diakritice: `ro-cine-se-aseamana-se-aduna.json`; jekh dujto item le isto angluna lava lel `-2`), paruv les thaj ćel `python scripts/validate.py`.
