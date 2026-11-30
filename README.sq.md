# GRAIUL

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · **Shqip** · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versioni: 0.2.1 · Përditësuar së fundi: 22 nëntor 2026

🌐 https://graiul.chiuta.ro

> Një arkiv i hapur folklori: proverba, magji, gjëegjëza dhe kolinda, secila me rajonin dhe burimin.

Pa tregti (trade-free): pa gjurmim, pa reklama, pa llogari, funksionon pa internet.

## Gjendja

Alfa, e përdorshme: skedari i vetëm `index.html` është një arkiv i folklorit rumun që punon pa internet. Kërkon proverba, magji, gjëegjëza, kolinda, përralla, thënie dhe ninulla pa marrë parasysh shenjat diakritike, me filtra sipas llojit, gjuhës, rajonit, qarkut dhe besueshmërisë; shfaq proverbën e ditës; në një hartë skematike numëron regjistrimet e çdo qarku; ju lejon të shtoni regjistrime me burim dhe pëlqim, kontrollon dublikatat dhe prodhon një skedar kontributi që `scripts/import_bundle.py` e shndërron në skedarë të dhënash. 10 regjistrimet fillestare janë proverba rumune nga një faqe publike e cituar; ende nuk ka magji, gjëegjëza apo kolinda, dhe asgjë nuk është shqyrtuar nga një folklorist apo një folës amtare.

## Çfarë bën

- Kërkim sipas fjalëve nga teksti, përkthimi, përgjigjja, rajoni ose qarku, duke shpërfillur shenjat diakritike: shkruani `asteapta` dhe gjen `Așteaptă`. Filtra sipas llojit, gjuhës, rajonit, qarkut dhe besueshmërisë (draft, me burim, i shqyrtuar); çdo rezultat tregon burimin e tij (një lidhje kur ka adresë uebi), licencën, pëlqimin dhe përkthimet, ndërsa një gjëegjëzë e mban përgjigjen të fshehur derisa ta kërkoni.
- Proverba e ditës: një proverbë e koleksionit, e zgjedhur vetëm sipas datës, që çdo pajisje të shfaqë të njëjtën proverbë në të njëjtën ditë; mund të kaloni te dita e mëparshme ose e ardhshme, ose të shkruani një datë.
- Harta: 42 pllaka (41 qarqe dhe Bukureshti) në një shtrim skematik, secila me numrin e regjistrimeve të saj; zgjedhja e një pllake tregon regjistrimet e atij qarku. Është një diagram, jo hartë gjeografike.
- Shtimi: një formular që kontrollon çdo fushë, kërkon burim dhe, për magjitë dhe çdo gjë të mbledhur nga një person, pëlqim; refuzon regjistrimet identike dhe kërkon të konfirmoni ato shumë të ngjashme; shumë regjistrime mund të shtohen nga një listë e ngjitur; ajo që shtoni mbetet në shfletues derisa ta shkarkoni.
- Eksporti dhe të dhënat: regjistrimet tuaja si skedar kontributi që mund t’ia dërgoni projektit, një tabelë (TSV) e gjithë koleksionit ose e regjistrimeve tuaja, importimi i një skedari kontributi dhe një kërkim për dublikata; një skedar JSON për çdo regjistrim te `data/items/` dhe pllakat e qarqeve te `data/counties.json`; ndërfaqe në tetë gjuhë, tema e errët dhe e çelët, tastierë, punon nga gjerësia 360 px; pa rrjet, pa gjurmim.
- Mund të instalohet si aplikacion dhe është i disponueshëm pa internet pas vizitës së parë kur shërbehet përmes HTTPS (një service worker e ruan faqen; asgjë tjetër nuk ruhet apo dërgohet). I hapur nga një skedar i shkarkuar, punon njësoj, pa instalim.

## Si funksionon

- `schema.json` dhe `counties.schema.json` përshkruajnë të dhënat; `scripts/validate.py` kontrollon çdo skedar ndaj tyre dhe ndaj rregullave që një skemë nuk mund t’i shprehë: emrin e skedarit (`<lang>-<first words>`), pllakat e qarqeve, një adresë uebi për `sourced` dhe një shqyrtues për `reviewed`, një pëlqim për magjitë dhe çdo gjë të mbledhur nga një person, dhe dublikatat (një tekst identik është gabim, një shumë i ngjashëm është paralajmërim).
- `src/engine.mjs` është motori (pa ekran, pa rrjet): rregulli i njëtrajtësimit që përdoret për kërkimin, emrat e skedarëve dhe dublikatat, vlerësimi, renditja e rezultateve, proverba e ditës, eksporti TSV, skedari i kontributit dhe analizuesi për listat e ngjitura. `scripts/validate.py` dhe `scripts/import_bundle.py` zbatojnë të njëjtin rregull njëtrajtësimi dhe të njëjtën masë ngjashmërie (trigrame, koeficienti Dice, 0,85 për “shumë të ngjashme”); testet krahasojnë zbatimet.
- `src/ui.js`, `src/i18n.mjs` dhe `src/app.css` janë ndërfaqja; `node scripts/build.mjs` ndërton `index.html`-in e vetëm me të dhënat e ngulitura (`--check` verifikon që përputhet); `node scripts/potd.mjs` shkruan proverbën e një date si një faqe të vogël statike, me të njëjtin rregull si skeda.
- `npm test` ekzekuton testet e motorit, të dhënave, skripteve Python, ndërtimit, skriptit të proverbës së ditës dhe teksteve të ndërfaqes; testet në shfletues janë në hub. Zhvillimi kërkon Node.js 24 ose më të ri dhe Python 3 me `jsonschema`; vetë faqja kërkon vetëm një shfletues që njeh ES2017.
- `manifest.webmanifest`, `sw.js` dhe ikonat prodhohen nga `node scripts/build.mjs` përmes kompletit të përbashkët (`pwa` te `src/app.json`); `--check` i verifikon edhe ato, dhe `npm test` kontrollon që manifesti, versioni i service worker dhe CSP të përputhen me faqen.

## Çfarë nuk bën kjo faqe

- Të dhënat fillestare janë të pakta: dhjetë proverba rumune të marra nga faqja e Wikiquote “Romanian proverbs”, me burimet e tyre, pa magji, gjëegjëza apo kolinda dhe pa qark. Ajo që shtohet më vonë është aq e besueshme sa burimi i saj.
- Asnjë regjistrim i të dhënave fillestare nuk është shqyrtuar nga një folklorist apo një folës amtare; regjistrimet e shënuara “reviewed” emërtojnë kush i ka shqyrtuar. “Sourced” do të thotë vetëm se citohet një burim. Tekstet e ndërfaqes në gjuhë të tjera përveç anglishtes dhe rumanishtes janë shkruar me një asistent AI dhe kanë nevojë për shqyrtim nga folës amtarë.
- Pllakat e qarqeve janë një skemë, jo hartë: pa kufij, dhe pozicionet e ndjekin vetëm përafërsisht shtrimin real. Një regjistrim shfaqet në një pllakë vetëm nëse qarku i tij është regjistruar.
- Ajo që shtoni mbetet në këtë shfletues derisa ta shkarkoni; pastrimi i të dhënave të sajtit e fshin. Asgjë nuk dërgohet askund.
- Zbulimi i dublikatave krahason shkronjat, duke shpërfillur shenjat diakritike, shkronjat e mëdha dhe pikësimin; nuk mund ta dijë se dy proverba me fjalë të ndryshme kanë të njëjtin kuptim.
- Faqja nuk mund të kontrollojë që pëlqimi është dhënë vërtet: kjo mbetet te personi që e mblodhi tekstin.

## Kontribuoni në 5 minuta

1. Bëni fork këtë depo.
2. Kopjoni `data/items/example.json` te `data/items/` dhe redaktojeni.
3. Ekzekutoni `python scripts/validate.py`.
4. Hapni një pull request — kontributet me të dhëna nuk kërkojnë programim.
5. Nuk nevojitet programim: shtoni regjistrime në faqe (skeda “Add”), shkarkoni skedarin tuaj të kontributit (skeda “Export”) dhe dërgojeni në një issue ose pull request; një mirëmbajtës e importon me `python scripts/import_bundle.py` (shihni `docs/contributor-guide.md`; nëse mblidhni nga njerëz, lexoni më parë `docs/collecting-guide.md`).

## Detyra të mira për fillim

Shihni `ISSUES_GOOD_FIRST.md` për detyra të gatshme.

## Licenca

Kodi: MIT. Të dhënat e kontribuara: tregoni burimin e tyre; ato lëshohen nën të njëjtën licencë, përveçse kur skedari thotë ndryshe.

## Mbështetje

Nëse ky projekt ju hyn në punë, mund të [më qerasni një kafe](https://buymeacoffee.com/echo.of.the.strings).

## Kontribuuesit

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Shtoni veten me `@all-contributors please add @you for data` në pull request-in tuaj.
