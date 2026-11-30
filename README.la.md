# GRAIUL

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · **Latina**

Versio: 0.2.1 · Ultima renovatio: 2026-11-22

🌐 https://graiul.chiuta.ro

> Archivum apertum traditionum popularium: proverbia, incantamenta, aenigmata et cantica natalicia, singula cum regione et fonte.

Sine mercatura (trade-free): sine vestigiis, sine reclamis, sine rationibus, sine rete operatur.

## Status

Alpha, utilis: unicum `index.html` est archivum Romanicarum traditionum popularium sine rete. Proverbia, incantamenta, aenigmata, cantica natalicia, fabulas, dicta et cantus ad somnum invitantes quaerit sine respectu diacriticorum, cum filtris pro genere, lingua, regione, comitatu et fide; proverbium diei exhibet; ingressus cuiusque comitatus in tabula schematica numerat; permittit ingressus addere cum fonte et consensu, duplicata inspicit, et fasciculum collationis efficit, quem `scripts/import_bundle.py` in fasciculos datorum convertit. Decem ingressus initiales sunt proverbia Romanica ex pagina publica citata; incantamenta, aenigmata et cantica natalicia nondum adsunt, et nihil a folkloristica peritis aut a loquente nativo recensitum est.

## Quid faciat

- Quaerere per verba ex textu, translatione, responso, regione vel comitatu, diacriticis neglectis: scribens `asteapta` invenit `Așteaptă`. Filtra pro genere, lingua, regione, comitatu et fide (adumbratum, cum fonte, recensitum); omne exitum fontem suum (nexum, si inscriptionem interretialem habet), licentiam, consensum et translationes ostendit, et aenigma responsum suum celat donec petas.
- Proverbium diei: unum proverbium collectionis, sola die electum, ut omnis machina eodem die idem proverbium ostendat; ad diem priorem vel sequentem procedere vel diem scribere potes.
- Tabula: 42 tesserae (41 comitatus et Bucuresti) in dispositione schematica, singulae cum numero ingressuum; tesseram eligendo ingressus illius comitatus vides. Est diagramma, non tabula geographica.
- Addere: formula quae omnem campum inspicit, fontem requirit et, pro incantamentis et omni quod ab homine collectum est, consensum; ingressus identicos recusat et valde similes ut confirmes rogat; multi ingressus ex indice inserto addi possunt; quod addis in navigatro manet donec deponas.
- Exportare et data: ingressus tuos ut fasciculum collationis, quem ad inceptum mittere potes, tabulam (TSV) totius collectionis vel ingressuum tuorum, importationem fasciculi collationis et inquisitionem duplicatorum; unum fasciculum JSON pro singulo ingressu in `data/items/` et tesseras comitatuum in `data/counties.json`; interfaciem in octo linguis, themata obscurum et lucidum, claviaturam, ab latitudine 360 px operatur; sine rete, sine vestigiis.
- Ut applicatio installari et post primam visitationem sine rete praesto esse potest, cum per HTTPS praebetur (service worker paginam servat; nihil aliud reponitur aut mittitur). Ex fasciculo deposito apertum eodem modo operatur, sine installatione.

## Quomodo operetur

- `schema.json` et `counties.schema.json` data describunt; `scripts/validate.py` omnem fasciculum contra eas et contra regulas inspicit quas schema exprimere non potest: nomen fasciculi (`<lang>-<first words>`), tesseras comitatuum, inscriptionem interretialem pro `sourced` et recensorem pro `reviewed`, consensum pro incantamentis et omni quod ab homine collectum est, et duplicata (textus identicus est error, valde similis monitio).
- `src/engine.mjs` est machina (sine ecrano, sine rete): regula complanandi ad quaerendum, ad nomina fasciculorum et ad duplicata adhibita, validatio, ordinatio exituum, proverbium diei, exportatio TSV, fasciculus collationis et analysator indicum insertorum. `scripts/validate.py` et `scripts/import_bundle.py` eandem regulam complanandi et eandem mensuram similitudinis adhibent (trigrammata, coëfficiens Dice, 0.85 pro “valde simili”); probationes implementationes comparant.
- `src/ui.js`, `src/i18n.mjs` et `src/app.css` sunt interfacies; `node scripts/build.mjs` unicum `index.html` cum datis insertis aedificat (`--check` examinat an congruat); `node scripts/potd.mjs` proverbium diei datae paginam staticam parvam scribit, eadem regula qua tabula.
- `npm test` probationes machinae, datorum, scriptorum Python, aedificationis, scripti proverbii diei et textuum interfaciei exsequitur; probationes navigatri in centro (hub) sunt. Ad evolutionem Node.js 24 vel recentior et Python 3 cum `jsonschema` requiruntur; ipsa pagina tantum navigatrum requirit quod ES2017 novit.
- `manifest.webmanifest`, `sw.js` et icones per `node scripts/build.mjs` per instrumentarium commune (`pwa` in `src/app.json`) producuntur; `--check` etiam eas examinat, et `npm test` inspicit ut manifestum, versio service worker et CSP cum pagina congruant.

## Quid haec pagina non faciat

- Data initialia parva sunt: decem proverbia Romanica ex pagina Wikiquote “Romanian proverbs” sumpta, cum suis fontibus, sine incantamentis, aenigmatis et canticis natalicis et sine comitatu. Quod postea additur tam fide dignum est quam fons eius.
- Nullus ingressus datorum initialium a folkloristica perito aut a loquente nativo recensitus est; ingressus “recensiti” notati nominant quis eos recensuit. “Cum fonte” solum significat fontem citari. Textus interfaciei in aliis linguis quam Anglica et Romanica cum adiutore AI scripti sunt et recensione nativa egent.
- Tesserae comitatuum schema sunt, non tabula: sine finibus, et positiones tantum fere veram dispositionem sequuntur. Ingressus in tessera apparet solum si comitatus eius notatus est.
- Quod addis in hoc navigatro manet donec deponas; data situs delendo deletur. Nihil usquam mittitur.
- Detectio duplicatorum litteras comparat, diacriticis, maiusculis et interpunctione neglectis; scire non potest duo proverbia cum verbis diversis idem significare.
- Pagina inspicere non potest an consensus vere datus sit: id ab homine qui textum collegit pendet.

## Contribue in 5 minutis

1. Furca (fork) hoc repositorium.
2. Exscribe `data/items/example.json` in `data/items/` et muta.
3. Exsequere `python scripts/validate.py`.
4. Aperi petitionem trahendi (pull request) — contributiones datorum nullam programmationem requirunt.
5. Nulla programmatio necessaria: adde ingressus in pagina (tabula “Add”), depone fasciculum collationis tuum (tabula “Export”) et mitte in quaestione (issue) vel petitione trahendi; curator eum cum `python scripts/import_bundle.py` importat (vide `docs/contributor-guide.md`; si ab hominibus colligis, prius lege `docs/collecting-guide.md`).

## Primae quaestiones bonae

Vide `ISSUES_GOOD_FIRST.md` pro muneribus paratis.

## Licentia

Codex: MIT. Data collata: fontem indica; sub eadem licentia emittuntur nisi fasciculus aliter dicit.

## Auxilium

Si hoc inceptum tibi utile est, potes [mihi capulum emere](https://buymeacoffee.com/echo.of.the.strings).

## Contributores

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Adde te ipsum cum `@all-contributors please add @you for data` in petitione tua trahendi.
