# GRAIUL

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · **Romani čhib** · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versia: 0.2.1 · Ultimo nevidipen: 2026-11-22

🌐 https://graiul.chiuta.ro

> Jek putardo arhivo le folklorosko: paramisa, bajimata, gjindalimata thaj koledi, sa jekh e regiunea thaj e izvoreja.

Trade-free: bi dikhipen pala tute, bi reklame, bi kontura, kerel buti offline.

## Statuso

Alfa, ka efkal te pharuvel: jekh `index.html` si jekh offline arhivo le romane folklorosko. Rodel paramisa, bajimata, gjindalimata, koledi, paramisa, vorbe thaj lalake bi te dikhel pe diakritike, le filtrenca pala sort, ćhib, regiunea, judecu thaj siguripen; sikavel e paramisi e dillake; ginavel le inkarimata vaćare judecuke pe jekh schematikani harta; mukel te thos inkarimata e izvoreja thaj jekh akordo, dikhel le duplikate thaj kerel jekh fișier kontribucijakoro so o `scripts/import_bundle.py` kerel le fișierura e datenge. E 10 inkarimata le startosko si romane paramisa dendar jekh citimo publiko sao; ni si ni bajimata, ni gjindalimata, ni koledi akana, thaj ni jekh na dikhlas le jekh folkloristo vaj jekh vorbitorosko.

## So kerel

- Rodipen pala vorbe andar o tekstos, jekh traducipen, o ghiluvipen, e regiunea vaj e judecu, bi te dikhel pe diakritike: te ćhives `asteapta`, arakhes `Așteaptă`. Filtre pala sort, ćhib, regiunea, judecu thaj siguripen (proiekto, e izvoreja, dikhlo); vaćare rezultato sikavel pesko izvoro (jekh link te si les web adresa), licenca, akordo thaj traducipena, thaj jekh gjindalimos ćhuvel peskoro ghiluvipen garavdo dok na manges les.
- Paramisi e dillako: jekh paramisi andar e kolekcija, alosardi numa pala e data, hoj sa le aparatura sikavena e isi paramisi ando isi dives; džas ko anglo vaj palutno dives vaj ćhiv jekh data.
- Harta: 42 plitke (41 judecuri thaj Bucureștiul) ande jekh schematikani rodipen, vaćare e lengi numara le inkarimatenge; te alosares jekh plitka, dikhes le inkarimata kodoleske judecuke. Si jekh diagrama, na jekh geografikani harta.
- Ćhiv: jekh formularo so dikhel vaćare fusul, mangel jekh izvoro thaj, le bajimatenge thaj sa so si kolektuimo katar jekh manuš, jekh akordo; na lel le jekhutne inkarimata thaj mangel te konfirmines le but sukar; but inkarimata šaj te ćhiven katar jekh lista ćhivdi; so ćhives ačhel ando browseri dok na ćhives les tele.
- Eksporto thaj datura: ćhire inkarimata sar jekh fișier kontribucijakoro so šaj bićhaves o proiekto, jekh tabela (TSV) e sa kolekcijakeri vaj ćhire inkarimatenge, importo jekhe fișierosko kontribucijakoro thaj rodipen le duplikatengo; jekh fișier JSON vaćare inkarimaske ando `data/items/` thaj e plitke le judecuengere ando `data/counties.json`; interfaca ande oxto ćhiba, tunjarimata kalo thaj parno, tastatura, kerel buti katar 360 px phare; bi rețea, bi dikhipen pala tute.
- Instalimos sar aplikacija thaj kerel buti offline palo ujaro dikhipen te si servimo pe HTTPS (jekh service worker rakhel e pagina; ni kaj aver ni ačhel ni bićhavel). Putardo katar jekh fișier tele lino, kerel buti sar kodo, bi instalipen.

## Sar kerel buti

- `schema.json` thaj `counties.schema.json` describin le datura; `scripts/validate.py` dikhel vaćare fișier pala lende thaj pala le regule so jekh schema na šaj te phenel: o anav le fișieroskoro (`<lang>-<first words>`), le plitke le judecuengere, jekh web adresa le `sourced`-eske thaj jekh dikhlo le `reviewed`-eske, jekh akordo le bajimatenge thaj sa so si kolektuimo katar jekh manuš, thaj duplikate (jekh jekhutno teksto si jekh bi-sikavno, jekh but sukar jekh avertismenti).
- `src/engine.mjs` si o motoro (bi ekrano, bi rețea): e regula le jekhipnaskiri so si xasnuime pala rodipen, anava le fișierengere thaj duplikate, validacija, rangipen le rezultatengo, e paramisi e dillako, eksporto TSV, o fișier kontribucijakoro thaj o parser le listenge ćhivde. `scripts/validate.py` thaj `scripts/import_bundle.py` xasnuin e kodola regula e jekhipnaskiri thaj e kodola mera e sukariba (trigrame, koeficientos Dice, 0.85 le „but sukar“-eske); le teste kerena paluno le implementacie.
- `src/ui.js`, `src/i18n.mjs` thaj `src/app.css` si o interfaca; `node scripts/build.mjs` kerel o jekh `index.html` le datenca ćhivde andre (`--check` dikhel te si jekh); `node scripts/potd.mjs` ćhinel e paramisi jekhe datakiri sar jekh cini statikani pagina, pala e kodola regula sar o tab.
- `npm test` mukel le teste le motoreske, le datenge, le Python-ske skripturenge, le buildoske, le skripturaske e paramisaki e dillako thaj le tekstenge le interfacake; le browseroske teste si ando hub. O developipen mangel Node.js 24 vaj nevo thaj Python 3 le `jsonschema`-ja; e pagina korkori mangel numa jekh browseri so džanel ES2017.
- `manifest.webmanifest`, `sw.js` thaj le ikonuri kerde si katar `node scripts/build.mjs` prin o kit jekhutno (`pwa` ando `src/app.json`); `--check` dikhel len ula, thaj `npm test` dikhel hoj o manifesto, e versia le service worker-eskiri thaj o CSP si jekh e paginaja.

## So na kerel kadja pagina

- E datura le startoske si cine: deš romane paramisa lime katar e pagina e Wikiquote-eski „Romanian proverbs“, lenge izvorenca, bi bajimata, gjindalimata thaj koledi thaj bi judecu. So ćhivel pale si pal e izvoro peskoro sar siguro.
- Ni jekh inkarimos le startoske datenge na dikhlas le jekh folkloristo vaj jekh vorbitorosko; le inkarimata cinhade „reviewed“ phenen kon dikhlas len. „Sourced“ phenel numa hoj si jekh izvoro anglo. Le tekstura le interfacake ande ćhiba averenca sar anglikano thaj romano ćhindine sas jekhe AI-asistentoseja thaj mangen jekh dikhipen katar vorbitorura.
- E plitke le judecuengere si jekh schema, na jekh harta: bi granice, thaj le thana si numa pala sar si e realno thana. Jekh inkarimos užarel pe jekh plitka numa te nakhlas o judecu lesko.
- So ćhives ačhel ando kado browseri dok na ćhives les tele; te čhinas le datura le siteske, našavel les. Ni kaj ni bićhavel pe.
- O rodipen le duplikatengo paruvel le literen, bi te dikhel pe diakritike, bare literi thaj punktuacija; na džanel hoj duj paramisa averenca vorbenca phenen o jekh.
- E pagina na šaj te dikhel hoj o akordo sas dino chačipnaskes: kodo si pe e manuš so kolektuisardas o teksto.

## Kontribuisar ande 5 minute

1. Kher fork le kale repozitorioske.
2. Kopiisar `data/items/example.json` ando `data/items/` thaj kheres les.
3. Pusta `python scripts/validate.py`.
4. Putar jekh pull request — le datengere kontribucie na manga programipen.
5. Na mangel programipen: ćhiv inkarimata pe e pagina (tab „Add“), ićhal tele ćhiro fișier kontribucijakoro (tab „Export“) thaj bićhav les ande jekh issue vaj jekh pull request; jekh maintainer importil les le `python scripts/import_bundle.py`-ja (dikh `docs/contributor-guide.md`; te kolektuis katar manuša, genis anglal `docs/collecting-guide.md`).

## Lokhe taskuri vaš o jekhto drom

Dikh `ISSUES_GOOD_FIRST.md` le gata taskurenge.

## Licenca

Kodo: MIT. Kontribuime datura: phen lenge o izvoro; si dende e kodola licenca sa te na phenel o fișier averčhi.

## Sprijini

Te si kado proiekto sikado, šaj [kines mange jekh kafa](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuitora

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Ćhiv tut korkoro e `@all-contributors please add @you for data` ande ćhiro pull request.
