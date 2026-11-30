# Acta mutationum

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · **Latina**

Forma: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: cum navigatrum repositorium impedit vel non habet (`localStorage`/`sessionStorage` errorem iaciunt vel desunt), pagina nunc cum repositorio temporario in memoria incipit pro eo quod sisteretur; data post paginam clausam non servantur.
- fff-kit 1.8.1: ductus qui parva instrumenta regendi ad 44 px amplificat nunc etiam latitudinem corporis paginae et parentis metitur, ita ut series pulsatorum e screen excurrere iam non possit (grex intactus relinquitur cum amplificatio eum nimis latum faceret).

## [0.2.0] - 2026-11-17

### Added
- Motor in `src/engine.mjs`: quaestio sine respectu diacriticorum cum ordinatione, validatio inscriptionum, inscriptiones identicae et valde similes, proverbium diei, numeri per comitatum, exportatio TSV, fasciculus contributionis et parser pro indicibus inserto.
- Exportatio TSV pro tabulis calculi: cella quae incipit cum `=`, `+`, `-` vel `@` apostrophum ante se accipit, ut Excel vel LibreOffice eam ut formulam non currat (textus qui vere cum `-` incipit igitur apostrophum in tabula ostendit). Fasciculus quem pagina deponit etiam cum nota ordinis byte UTF-8 incipit, ut diacritica recte appareant.
- Interfacies in `src/ui.js`, `src/i18n.mjs` et `src/app.css`: quaestio, proverbium diei, tabula comitatuum, additio (una inscriptio vel multae simul), exportatio, importatio et ductus; octo linguae, themata obscura et clara, tabulatum, ab latitudine 360 px operatur, et tabula dispositionem receptus pro navigatris sine CSS Grid habet.
- Cura pro usoribus tabulati et lectoris screen: focus numquam perditur (post «Show all counties» ad tegulam comitatus electi movetur; post mutationem fiduciae in forma additionis in eo campo manet), «More details» apertum manet cum genus mutas, et filtra linguae et regionis ad «All languages» et «All regions» redeunt cum ultima inscriptio cum illo valore removetur.
- Cum aliquid errat pagina hoc dicit et opus tuum servat: lineae quas «Add many at once» recusat in capsa manent, quaeque cum numero lineae et causa; si navigatrum spatium ad inscriptiones servandas non habet, additio et importatio resolvuntur et error ostenditur pro eo quod servatae referrentur; status servatus cum valoribus hostilibus vel invalidis (id ut `__proto__`, lingua, comitatus, licentia vel consensus ignotus, campi nimis longi) cum pagina incipit purgatur et ad formam numquam pervenit.
- Quaestio duplicatorum in fasciculis magnis celeris manet: quisque textus semel analysatur, solum paria magnitudinis similis comparantur et comparatio sistitur simulac limen attingi non potest, cum exacte eisdem eventibus ac definitio simplex (probatum); fasciculum plurium megabytes importare paginam iam non sistit.
- Data: 10 proverbia Romanica cum fontibus suis (aequivalentia Anglica ex Wikiquote sumpta CC BY-SA 4.0 notantur), tegulae comitatuum `data/counties.json` et `schema.json` strictius (genera, `answer`, `purpose`, `consent`, `county`, `translations`, `status`, `license`).
- `scripts/validate.py`: quemque fasciculum contra schema suum et regulas quas schema exprimere non potest inspicit (nomen fasciculi, tegulae comitatuum, `sourced` et `reviewed`, consensus, duplicata); `scripts/import_bundle.py` fasciculum contributionis a pagina factum in fasciculos datorum vertit; `scripts/potd.mjs` proverbium dati diei ut paginam staticam scribit.
- `docs/contributor-guide.md` et `docs/collecting-guide.md` (etiam Romanice): quomodo inscriptiones addantur et quomodo folklor ethice colligatur (consensus, attributio, quid non publicandum).
- Probationes: `npm test` (motor, data, scripta Python, scriptum proverbii diei, aedificatio et textus interfaciei) et probationes navigatri in hub (octo linguae, accessibilitas, status servatus hostilis, importatio et exportatio, parvi screen).
- `src/` et `scripts/build.mjs`: unicum `index.html` nunc ex fontibus aedificatur, cum datis insertis, et `--check` id verificat.
- ISSUES_GOOD_FIRST et CODE_OF_CONDUCT in omnes octo linguas translata.
- README Anglice, Romanice, Gallice, Italice, Hispanice, Lusitane, Theodisce et Hungarice: sectiones de statu et ambitu disposito (ex `ISSUES_GOOD_FIRST.md` derivatae).
- Installabile (PWA): `manifest.webmanifest`, `sw.js` et icones a kit communi generatae (`fff-kit/pwa`); pagina post primam visitationem per HTTPS offline operatur.

### Changed
- Fluxus operis in Ubuntu 26.04 cum Node.js 26 currit et etiam probationes, inspectionem aedificationis et validationem datorum currit.
- `schema.json` campos ignotos recusat et nunc genera describit, `answer` pro aenigmatibus, `purpose` pro incantamentis, `consent` pro incantamentis et quavis re cum `collector`, `county`, `translations`, `source_url`, `license`, `status` et `reviewed_by`.
- README non iam ambitum dispositum enumerat: describit quid pagina faciat et quid nondum faciat.

## [0.1.0] - 2026-11-13

### Added
- Schema initiale: structura, schema datorum vel primae exempla, ductus contributionis in octo linguis.
