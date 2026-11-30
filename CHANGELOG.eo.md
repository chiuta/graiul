# Ŝanĝaro

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · **Esperanto** · [Latina](CHANGELOG.la.md)

Formato: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kiam la retumilo blokas aŭ mankas konservejon (`localStorage`/`sessionStorage` ĵetas eraron aŭ mankas), la paĝo nun startas per provizora konservejo en memoro anstataŭ halti; datumoj ne restas post la fermo de la paĝo.
- fff-kit 1.8.1: la gvidilo, kiu pligrandigas malgrandajn kontrolojn al 44 px, nun mezuras ankaŭ la larĝon de la paĝa korpo kaj de la gepatro, tiel ke vico de butonoj ne plu povas elflui el la ekrano (la grupo restas netuŝita, kiam pligrandigo igus ĝin tro larĝa).

## [0.2.0] - 2026-11-17

### Added
- La motoro en `src/engine.mjs`: serĉo sen konsidero de diakritaj signoj kun rangado, validigo de eroj, identaj kaj tre similaj eroj, la proverbo de la tago, kalkuloj laŭ departemento (județ), eksporto TSV, la kontribua dosiero kaj la analizilo por algluitaj listoj.
- Eksporto TSV por kalkultabeloj: ĉelo, kiu komenciĝas per `=`, `+`, `-` aŭ `@`, ricevas apostrofon antaŭe, por ke Excel aŭ LibreOffice ne ruligu ĝin kiel formulon (teksto, kiu vere komenciĝas per `-`, do montras apostrofon en la tabelo). La dosiero elŝutata de la paĝo ankaŭ komenciĝas per UTF-8-bajtordo-marko, por ke la diakritaj signoj aperu ĝuste.
- La interfaco en `src/ui.js`, `src/i18n.mjs` kaj `src/app.css`: serĉo, proverbo de la tago, mapo de departementoj, aldono (unu ero aŭ multaj samtempe), eksporto, importo kaj gvidilo; ok lingvoj, malhelaj kaj helaj temoj, klavaro, funkcias ekde larĝo 360 px, kaj la mapo havas rezervan aranĝon por retumiloj sen CSS Grid.
- Zorgo por uzantoj de klavaro kaj ekranlegilo: la fokuso neniam perdiĝas (post «Show all counties» ĝi moviĝas al la kahelo de la departemento, kiu estis elektita; post ŝanĝo de la fidindeco en la aldona formularo ĝi restas sur tiu kampo), «More details» restas malfermita, kiam vi ŝanĝas la tipon, kaj la lingvaj kaj regionaj filtriloj revenas al «All languages» kaj «All regions», kiam la lasta ero kun tiu valoro estas forigita.
- Kiam io misfunkcias, la paĝo tion diras kaj konservas vian laboron: la linioj, kiujn «Add many at once» rifuzas, restas en la skatolo, ĉiu kun sia linionumero kaj kialo; se la retumilo ne havas spacon por konservi erojn, aldono kaj importo estas malfaritaj kaj eraro estas montrata anstataŭ raporti ilin kiel konservitajn; konservita stato kun malamikaj aŭ nevalidaj valoroj (identigilo kiel `__proto__`, nekonata lingvo, departemento, licenco aŭ konsento, tro longaj kampoj) estas purigita je la starto de la paĝo kaj neniam atingas la formularon.
- La serĉo de duoblaĵoj restas rapida sur grandaj dosieroj: ĉiu teksto estas analizata unufoje, nur paroj de simila grando estas komparataj kaj la komparo haltas tuj kiam la sojlo ne plu povas esti atingita, kun precize samaj rezultoj kiel la simpla difino (testite); importo de dosiero de kelkaj megabajtoj ne plu haltigas la paĝon.
- Datumoj: 10 rumanaj proverboj kun iliaj fontoj (la anglaj ekvivalentoj prenitaj el Wikiquote estas markitaj CC BY-SA 4.0), la departementaj kaheloj `data/counties.json` kaj pli strikta `schema.json` (tipoj, `answer`, `purpose`, `consent`, `county`, `translations`, `status`, `license`).
- `scripts/validate.py`: kontrolas ĉiun dosieron kontraŭ ĝia skemo kaj la regulojn, kiujn skemo ne povas esprimi (dosiernomo, departementaj kaheloj, `sourced` kaj `reviewed`, konsento, duoblaĵoj); `scripts/import_bundle.py` konvertas la kontribuan dosieron farita de la paĝo en datumdosierojn; `scripts/potd.mjs` skribas la proverbon de dato kiel statikan paĝon.
- `docs/contributor-guide.md` kaj `docs/collecting-guide.md` (ankaŭ en la rumana): kiel aldoni erojn kaj kiel kolekti folkloron etike (konsento, atribuo, kion ne publikigi).
- Testoj: `npm test` (la motoro, la datumoj, la Python-skriptoj, la skripto de la proverbo de la tago, la konstruo kaj la interfacaj tekstoj) kaj retumilaj testoj en la hub (ok lingvoj, alirebleco, malamika konservita stato, importo kaj eksporto, malgrandaj ekranoj).
- `src/` kaj `scripts/build.mjs`: la unuopa `index.html` nun estas konstruita el la fontoj, kun enigitaj datumoj, kaj `--check` kontrolas ĝin.
- ISSUES_GOOD_FIRST kaj CODE_OF_CONDUCT tradukitaj en ĉiujn ok lingvojn.
- README en la angla, rumana, franca, itala, hispana, portugala, germana kaj hungara: sekcioj pri stato kaj planita amplekso (derivitaj el `ISSUES_GOOD_FIRST.md`).
- Instalebla (PWA): `manifest.webmanifest`, `sw.js` kaj piktogramoj generitaj de la komuna ilaro (`fff-kit/pwa`); la paĝo funkcias senrete post la unua vizito per HTTPS.

### Changed
- La laborfluo funkcias sur Ubuntu 26.04 kun Node.js 26 kaj ankaŭ ruligas la testojn, la konstrukontrolon kaj la datuman validigon.
- `schema.json` rifuzas nekonatajn kampojn kaj nun priskribas la tipojn, `answer` por enigmoj, `purpose` por sorĉoj, `consent` por sorĉoj kaj ĉio kun `collector`, `county`, `translations`, `source_url`, `license`, `status` kaj `reviewed_by`.
- La README ne plu listigas planitan amplekson: ĝi priskribas, kion la paĝo faras kaj kion ĝi ankoraŭ ne faras.

## [0.1.0] - 2026-11-13

### Added
- Komenca skeleto: strukturo, datuma skemo aŭ unuaj ekzemploj, kontribuaj gvidiloj en ok lingvoj.
