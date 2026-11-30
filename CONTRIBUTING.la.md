# Contribuere — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · **Latina**

Versio: 0.2.1 · Ultima renovatio: 2026-11-20

1. Hoc repositorium fork.
2. `data/items/example.json` in `data/items/` copia et eum muta.
3. `python scripts/validate.py` curre.
4. Pull request aperi — contributiones datorum nullam programmationem requirunt.

## Regulae

- Una inscriptio = unus fasciculus.
- Semper fontem cita.
- Solum materiam confer quam licite communicare potes (nullus textus sub iure auctoris copiatus).
- Benignus esto: vide Codicem Conduct.

## Folklorem in archivum addere

1. Paginam aperi (`index.html`, vel https://graiul.chiuta.ro) et ad tabulam “Add” vade: genus elige, textum scribe exacte ut dicitur (cum diacriticis suis), codicem linguae da (`ro`, `hu`, `rom` …) et, si noveris, regionem et comitatum; aenigma `answer` suum requirit, incantamentum `purpose` suum. Singula: `docs/contributor-guide.md`.
2. Semper fontem da: librum vel paginam interretialem (cum inscriptione eius), vel personam a qua textum audivisti. Inscriptionem `sourced` signa solum cum ex fonte publicato cum inscriptione interretiali copiasti, et `reviewed` solum cum persona alia quam tu eam confirmavit et nomen suum dedit.
3. Roga antequam publices quod persona tibi narravit: dic id cum fonte suo et sub qua licentia publicatum iri, et eam negare posse vel sine nomine manere petere; deinde `collector` et `consent` nota (`informed`, vel `anonymised` cum nomen retinetur). Incantamentum semper consensum requirit et numquam ut curatio vel consilium praesentatur (vide `docs/collecting-guide.md`).
4. Solum copia quod licet: opera in dominio publico cum citatione sua, tuam collectionem, vel inscriptiones pro quibus permissionem habes; numquam collectionem modernam totam.
5. “Check” preme (inscriptiones identicae et valde similes ostenduntur), deinde “Add to my list”; pro quaque inscriptione itera, vel indicem sub “Add many at once” insere.
6. In tabula “Export” “Download my entries as a contribution file (JSON)” preme et fasciculum in issue vel pull request mitte; curator `python scripts/import_bundle.py graiul-contribution-<date>.json` et deinde `python scripts/validate.py` currit.
7. Si fasciculos mavis, `data/items/example.json` in `data/items/<lang>-<first words>.json` copia (prima verba sine diacriticis: `ro-cine-se-aseamana-se-aduna.json`; secundum item cum eisdem primis verbis `-2` accipit), eum muta et `python scripts/validate.py` curre.
