# Changelog

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · **Romani čhib** · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formato: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Paruvdo
- fff-kit 1.8.1: kana o browseri phandel vaj na si les than te thovel (`localStorage`/`sessionStorage` den greša vaj na si), e phurd akana startinel le jekh temporaro storage ande memorie ando than te ačhel; e data na ačhen pale sar phandes e phurd.
- fff-kit 1.8.1: o ghido save bariarel e tikne kontroluri dži ke 44 px akana ćhinel ni e phariba le phurdako body thaj le dadeskoro, aleske jekh rindo butonura maj na šaj te nikjalel avri katar o ekrano (e grupa na si parudi te o bariaripe ka kerel la but phari).

## [0.2.0] - 2026-11-17

### Thodo
- E motorka ande `src/engine.mjs`: rodipe bi te dikhel e diakritice le rangoske, validacia le rinduronge, jekhe thaj fórte sikle rindura, e paramisi le devesiri, e ginavipa pala sako județo, TSV export, o kontribucia fișieri thaj o parser pala e ćhidle listi.
- TSV export pala spreadsheet-ura: jekh cella save startinel le `=`, `+`, `-` vaj `@` lel jekh apostrof angla, aleske Excel vaj LibreOffice te na ćelel la sar jekh formula (jekh lilvaro save ćaćes startinel le `-` aleske sikavel jekh apostrof ande e tabela). O fișieri save telejarel e phurd startinel ni le jekh UTF-8 byte-order mark, aleske e diakritice te dikhen lašes.
- O interfaso ande `src/ui.js`, `src/i18n.mjs` thaj `src/app.css`: rodipe, paramisi le devesiri, harta le județengiri, thovipe (jekh rindo vaj but jekhetane), export, import thaj ghido; oxto čhiba, kale thaj parne themes, tastatura, kerel buti katar 360 px phari, thaj e harta si le jekh fall-back layout pala browseri bi CSS Grid.
- Griža pala e tastatura thaj screen-reader folosinitorura: o focus ni kana na xasaolpe (palo «Show all counties» džal ke o tile le județosko save sas alosardo; palo paruvipe le pačivalipaskoro ando thovipaskoro formo ačhel pe kodo than), «More details» ačhel putrdo kana paruves o tipo, thaj e filturi pala čhib thaj regiuni džan palpale ke «All languages» thaj «All regions» kana o palutno rindo kodole valorosa si ćhido avri.
- Kana jekh so džal nalašes e phurd phenel kodo thaj ačhavel tiri buti: e rindura save «Add many at once» na lel ačhen ando kutiji, sako le peskro rindo numero thaj sostar; te o browseri na si les than te thovel e rindura, o thovipe thaj o importo si pale ćhide thaj sikavelpe jekh greša ando than te phenelpe ke si thovde; o thovdo state le dušmane vaj na-ladže valorenca (jekh id sar `__proto__`, jekh na-džanlo čhib, județo, licenca vaj consent, fórte lungo ćhandura) si ćisto kana startinel e phurd thaj ni kana na avel ke o formo.
- O rodipe le duplicate-urengoro ačhel užo pe bare fișierura: sako lilvaro si analizime jekhvar, si pharade numa e perechi le jekhe baripaske thaj e pharaipe ačhel kana o prago na šaj te araćhol maj, le ćaćes jekhe rezultatenca sar e sado definicia (probime); o importo jekhe fișierosko katar nesave megabytes maj na phandel e phurd.
- Data: 10 Romane paramisi lengere sursenca (e Angleziki jekhipa lele katar Wikiquote si markime CC BY-SA 4.0), e tile-ura le județengere `data/counties.json` thaj jekh maj zuralo `schema.json` (tipura, `answer`, `purpose`, `consent`, `county`, `translations`, `status`, `license`).
- `scripts/validate.py`: dikhel sako fișieri pala lesko schema thaj e rukha save jekh schema na šaj te phenel (anav le fișierosko, county tiles, `sourced` thaj `reviewed`, consent, duplicate-ura); `scripts/import_bundle.py` kerel katar o kontribucia fișieri kerdo le phurdasa data fișierura; `scripts/potd.mjs` ramol e paramisi jekhe datakiri sar jekh statiko phurd.
- `docs/contributor-guide.md` thaj `docs/collecting-guide.md` (ni ande Romanes): sar te thos rindura thaj sar te čhes folklori le etikasa (consent, sursa, so na te publikines).
- Testi: `npm test` (e motorka, e data, e Python script-ura, o script le paramisakoro le devesiri, o build thaj e lilvara le interfasoske) thaj browser testi ando hub (oxto čhiba, accessibility, dušmano thovdo state, import thaj export, tikne ekrana).
- `src/` thaj `scripts/build.mjs`: o korkoro `index.html` akana kerelpe katar e sursi, le datenca andre, thaj `--check` dikhel les.
- ISSUES_GOOD_FIRST thaj CODE_OF_CONDUCT prevodime ande sa e oxto čhiba.
- README ande Angleziko, Romanes, Fransuzeste, Italianeste, Spanioleste, Portugaleste, Nemcike thaj Ungrike: e sekcie pala status thaj pala o planuimo scop (kerde katar `ISSUES_GOOD_FIRST.md`).
- Šaj te instalinelpe (PWA): `manifest.webmanifest`, `sw.js` thaj ikoni kerde katar o shared kit (`fff-kit/pwa`); e phurd kerel buti offline palo angluno dikhiben prin HTTPS.

### Paruvdo
- O workflow ćelel pe Ubuntu 26.04 le Node.js 26 thaj ćelel ni e testi, o build check thaj e validacia le datenge.
- `schema.json` na lel e na džanle ćhandura thaj akana ramol e tipura, `answer` pala e ghicitori, `purpose` pala e descântece, `consent` pala e descântece thaj sako so si le jekh `collector`, `county`, `translations`, `source_url`, `license`, `status` thaj `reviewed_by`.
- O README maj na ginavel jekh planuimo scop: phenel so kerel e phurd thaj so na kerel dži akana.

## [0.1.0] - 2026-11-13

### Thodo
- Angluno skeleto: struktura, schema le datenge vaj e angluna misali, ghidura pala kontribucie ande oxto čhiba.
