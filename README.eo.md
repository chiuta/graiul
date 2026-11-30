# GRAIUL

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · **Esperanto** · [Latina](README.la.md)

Versio: 0.2.1 · Laste ĝisdatigita: 2026-11-22

🌐 https://graiul.chiuta.ro

> Malferma arkivo de folkloro: proverboj, sorĉoj, enigmoj kaj kristnaskaj kantoj, ĉiu kun regiono kaj fonto.

Sen komerco (trade-free): sen spurado, sen reklamoj, sen kontoj, funkcias senkonekte.

## Stato

Alfa, uzebla: la sola `index.html` estas senkonekta arkivo de rumana folkloro. Ĝi serĉas proverbojn, sorĉojn, enigmojn, kristnaskajn kantojn, rakontojn, diraĵojn kaj lulkantojn sen konsidero de diakritaĵoj, kun filtriloj laŭ tipo, lingvo, regiono, departemento kaj fidindeco; montras la proverbon de la tago; sur skema mapo kalkulas la enskribojn de ĉiu departemento; ebligas aldoni enskribojn kun fonto kaj konsento, kontrolas duoblaĵojn kaj produktas kontribuan dosieron, kiun `scripts/import_bundle.py` konvertas en datumdosierojn. La 10 komencaj enskriboj estas rumanaj proverboj el citita publika paĝo; ankoraŭ ne ekzistas sorĉoj, enigmoj aŭ kristnaskaj kantoj, kaj nenio estis kontrolita de folkloristo aŭ denaska parolanto.

## Kion ĝi faras

- Serĉo laŭ vortoj el la teksto, traduko, respondo, regiono aŭ departemento, ignorante diakritaĵojn: tajpante `asteapta` oni trovas `Așteaptă`. Filtriloj laŭ tipo, lingvo, regiono, departemento kaj fidindeco (skizo, kun fonto, kontrolita); ĉiu rezulto montras sian fonton (ligilon, kiam ĝi havas retadreson), permesilon, konsenton kaj tradukojn, kaj enigmo tenas sian respondon kaŝita ĝis vi petas ĝin.
- Proverbo de la tago: unu proverbo de la kolekto, elektita nur laŭ la dato, tiel ke ĉiu aparato montras la saman proverbon en la sama tago; vi povas iri al la antaŭa aŭ sekva tago, aŭ tajpi daton.
- Mapo: 42 kaheloj (41 departementoj kaj Bukareŝto) en skema aranĝo, ĉiu kun sia nombro de enskriboj; elektante kahelon oni vidas la enskribojn de tiu departemento. Ĝi estas diagramo, ne geografia mapo.
- Aldoni: formularo, kiu kontrolas ĉiun kampon, postulas fonton kaj, por sorĉoj kaj ĉio kolektita de homo, konsenton; ĝi rifuzas identajn enskribojn kaj petas konfirmon por tre similaj; multajn enskribojn eblas aldoni el algluita listo; tio, kion vi aldonas, restas en la retumilo ĝis vi elŝutas ĝin.
- Eksporto kaj datumoj: viaj enskriboj kiel kontribua dosiero, kiun vi povas sendi al la projekto, tabelo (TSV) de la tuta kolekto aŭ de viaj enskriboj, importo de kontribua dosiero kaj serĉo de duoblaĵoj; unu JSON-dosiero por ĉiu enskribo en `data/items/` kaj la kaheloj de departementoj en `data/counties.json`; interfaco en ok lingvoj, malhela kaj hela temoj, klavaro, funkcias ekde larĝo de 360 px; sen reto, sen spurado.
- Instalebla kiel aplikaĵo kaj disponebla senkonekte post la unua vizito, kiam servata per HTTPS (service worker konservas la paĝon; nenio alia estas konservata aŭ sendata). Malfermita el elŝutita dosiero ĝi funkcias same, sen instalado.

## Kiel ĝi funkcias

- `schema.json` kaj `counties.schema.json` priskribas la datumojn; `scripts/validate.py` kontrolas ĉiun dosieron kontraŭ ili kaj kontraŭ la reguloj, kiujn skemo ne povas esprimi: la dosiernomo (`<lang>-<first words>`), la kaheloj de departementoj, retadreso por `sourced` kaj recenzanto por `reviewed`, konsento por sorĉoj kaj ĉio kolektita de homo, kaj duoblaĵoj (identa teksto estas eraro, tre simila estas averto).
- `src/engine.mjs` estas la motoro (sen ekrano, sen reto): la normiga regulo uzata por serĉo, dosiernomoj kaj duoblaĵoj, validigo, rangigo de rezultoj, la proverbo de la tago, TSV-eksporto, la kontribua dosiero kaj la analizilo por algluitaj listoj. `scripts/validate.py` kaj `scripts/import_bundle.py` aplikas la saman normigan regulon kaj la saman mezuron de simileco (trigramoj, Dice-koeficiento, 0,85 por „tre simila“); la testoj komparas la realigojn.
- `src/ui.js`, `src/i18n.mjs` kaj `src/app.css` estas la interfaco; `node scripts/build.mjs` konstruas la solan `index.html` kun enigitaj datumoj (`--check` kontrolas, ke ĝi kongruas); `node scripts/potd.mjs` skribas la proverbon de dato kiel malgrandan statikan paĝon, laŭ la sama regulo kiel la langeto.
- `npm test` ruligas la testojn de la motoro, la datumoj, la Python-skriptoj, la konstruado, la skripto de la proverbo de la tago kaj la interfacaj tekstoj; la retumilaj testoj troviĝas en la hub. Evoluigo postulas Node.js 24 aŭ pli novan kaj Python 3 kun `jsonschema`; la paĝo mem bezonas nur retumilon, kiu konas ES2017.
- `manifest.webmanifest`, `sw.js` kaj la piktogramoj estas produktataj de `node scripts/build.mjs` per la komuna ilaro (`pwa` en `src/app.json`); `--check` ankaŭ kontrolas ilin, kaj `npm test` kontrolas, ke la manifesto, la versio de service worker kaj la CSP kongruas kun la paĝo.

## Kion ĉi tiu paĝo ne faras

- La komencaj datumoj estas malmultaj: dek rumanaj proverboj prenitaj el la paĝo „Romanian proverbs“ de Wikiquote, kun iliaj fontoj, sen sorĉoj, enigmoj aŭ kristnaskaj kantoj kaj sen departemento. Kio estas aldonita poste estas tiel fidinda, kiel ĝia fonto.
- Neniu enskribo de la komencaj datumoj estis kontrolita de folkloristo aŭ denaska parolanto; enskriboj markitaj „reviewed“ nomas, kiu kontrolis ilin. „Sourced“ signifas nur, ke fonto estas citita. La interfacaj tekstoj en aliaj lingvoj ol la angla kaj la rumana estis verkitaj helpe de AI-asistanto kaj bezonas kontrolon de denaskaj parolantoj.
- La kaheloj de departementoj estas skemo, ne mapo: sen limoj, kaj la pozicioj sekvas la realan aranĝon nur proksimume. Enskribo aperas sur kahelo nur se ĝia departemento estis registrita.
- Tio, kion vi aldonas, restas en ĉi tiu retumilo ĝis vi elŝutas ĝin; forigo de la retejaj datumoj forigas ĝin. Nenio estas sendata ien.
- La detekto de duoblaĵoj komparas literojn, ignorante diakritaĵojn, majusklojn kaj interpunkcion; ĝi ne povas scii, ke du proverboj kun malsamaj vortoj signifas la samon.
- La paĝo ne povas kontroli, ke konsento vere estis donita: tio dependas de la persono, kiu kolektis la tekston.

## Kontribuu en 5 minutoj

1. Forku ĉi tiun deponejon.
2. Kopiu `data/items/example.json` en `data/items/` kaj redaktu ĝin.
3. Ruligu `python scripts/validate.py`.
4. Malfermu pull request — datumaj kontribuoj ne postulas programadon.
5. Programado ne necesas: aldonu enskribojn en la paĝo (langeto „Add“), elŝutu vian kontribuan dosieron (langeto „Export“) kaj sendu ĝin en issue aŭ pull request; prizorganto importas ĝin per `python scripts/import_bundle.py` (vidu `docs/contributor-guide.md`; se vi kolektas de homoj, unue legu `docs/collecting-guide.md`).

## Bonaj unuaj taskoj

Vidu `ISSUES_GOOD_FIRST.md` por pretaj taskoj.

## Permesilo

Kodo: MIT. Kontribuitaj datumoj: indiku ilian fonton; ili estas publikigitaj laŭ la sama permesilo, krom se la dosiero diras alie.

## Subteno

Se ĉi tiu projekto utilas al vi, vi povas [aĉeti al mi kafon](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuantoj

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Aldonu vin per `@all-contributors please add @you for data` en via pull request.
