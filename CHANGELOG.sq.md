# Ditari i ndryshimeve

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · **Shqip** · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Formati: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kur shfletuesi bllokon ose nuk ka ruajtje (`localStorage`/`sessionStorage` hedhin gabim ose mungojnë), faqja tani niset me ruajtje të përkohshme në memorie në vend që të ndalojë; të dhënat nuk mbahen pasi faqja mbyllet.
- fff-kit 1.8.1: udhëzuesi që zmadhon kontrollet e vogla në 44 px tani mat edhe gjerësinë e trupit të faqes dhe të prindit, kështu që një rresht butonash nuk mund të dalë më jashtë ekranit (grupi lihet i paprekur kur zmadhimi do ta bënte shumë të gjerë).

## [0.2.0] - 2026-11-17

### Added
- Motori te `src/engine.mjs`: kërkim pa marrë parasysh diakritikët me renditje, validim i hyrjeve, hyrje identike dhe shumë të ngjashme, proverbi i ditës, numërime sipas judetit, eksport TSV, skedari i kontributit dhe analizuesi për lista të ngjitura.
- Eksport TSV për fletë llogaritjeje: një qelizë që fillon me `=`, `+`, `-` ose `@` merr një apostrof përpara, që Excel ose LibreOffice të mos e ekzekutojë si formulë (një tekst që fillon vërtet me `-` prandaj shfaq një apostrof në fletë). Skedari që shkarkon faqja fillon edhe me një shenjë renditjeje bajtesh UTF-8, që diakritikët të shfaqen saktë.
- Ndërfaqja te `src/ui.js`, `src/i18n.mjs` dhe `src/app.css`: kërkim, proverbi i ditës, harta e judeteve, shtim (një hyrje ose shumë njëherësh), eksport, import dhe udhëzues; tetë gjuhë, tema të errët dhe të çelët, tastierë, funksionon nga 360 px gjerësi, dhe harta ka një strukturë rezervë për shfletues pa CSS Grid.
- Kujdes për përdoruesit e tastierës dhe të lexuesve të ekranit: fokusi nuk humbet kurrë (pas «Shfaq të gjitha judetet» lëviz te pllaka e judetit që ishte zgjedhur; pas ndryshimit të besueshmërisë në formularin e shtimit mbetet te ajo fushë), «Më shumë detaje» mbetet e hapur kur ndryshoni llojin, dhe filtrat e gjuhës dhe rajonit kthehen te «Të gjitha gjuhët» dhe «Të gjitha rajonet» kur hiqet hyrja e fundit me atë vlerë.
- Kur diçka shkon keq faqja e thotë dhe e mban punën tuaj: rreshtat që «Shto shumë njëherësh» i refuzon mbeten në kuti, secili me numrin e rreshtit dhe arsyen; nëse shfletuesi nuk ka vend për të ruajtur hyrje, shtimi dhe importi zhbëhen dhe shfaqet një gabim në vend që të raportohen si të ruajtur; gjendja e ruajtur me vlera armiqësore ose të pavlefshme (një identifikues si `__proto__`, gjuhë, judet, licencë ose pëlqim i panjohur, fusha tepër të gjata) pastrohet kur nis faqja dhe nuk arrin kurrë te formulari.
- Kërkimi i dublikateve mbetet i shpejtë në skedarë të mëdhenj: çdo tekst analizohet një herë, krahasohen vetëm çifte me madhësi të ngjashme dhe krahasimi ndalon sapo pragu nuk mund të arrihet më, me saktësisht të njëjtat rezultate si përkufizimi i thjeshtë (testuar); importi i një skedari me disa megabajte nuk e ngadalëson më faqen.
- Të dhëna: 10 proverba rumune me burimet e tyre (ekuivalentët anglisht të marrë nga Wikiquote shënohen CC BY-SA 4.0), pllakat e judeteve `data/counties.json` dhe një `schema.json` më i rreptë (lloje, `answer`, `purpose`, `consent`, `county`, `translations`, `status`, `license`).
- `scripts/validate.py`: kontrollon çdo skedar kundrejt skemës dhe rregullave që një skemë nuk i shpreh (emri i skedarit, pllakat e judeteve, `sourced` dhe `reviewed`, pëlqimi, dublikatet); `scripts/import_bundle.py` e kthen skedarin e kontributit të bërë nga faqja në skedarë të dhënash; `scripts/potd.mjs` shkruan proverbin e një date si faqe statike.
- `docs/contributor-guide.md` dhe `docs/collecting-guide.md` (edhe në rumanisht): si të shtohen hyrje dhe si të mblidhet folklori në mënyrë etike (pëlqim, atribuim, çfarë të mos publikohet).
- Teste: `npm test` (motori, të dhënat, skriptet Python, skripti i proverbit të ditës, ndërtimi dhe tekstet e ndërfaqes) dhe teste shfletuesi në hub (tetë gjuhë, qasshmëri, gjendje e ruajtur armiqësore, import dhe eksport, ekrane të vegjël).
- `src/` dhe `scripts/build.mjs`: `index.html` i vetëm tani ndërtohet nga burimet, me të dhënat të ngulitura, dhe `--check` e verifikon.
- ISSUES_GOOD_FIRST dhe CODE_OF_CONDUCT u përkthyen në të tetë gjuhët.
- README në anglisht, rumanisht, frëngjisht, italisht, spanjisht, portugalisht, gjermanisht dhe hungarisht: seksionet e gjendjes dhe të shtrirjes së planifikuar (nga `ISSUES_GOOD_FIRST.md`).
- I instalueshëm (PWA): `manifest.webmanifest`, `sw.js` dhe ikona të gjeneruara nga kiti i përbashkët (`fff-kit/pwa`); faqja funksionon jashtë linje pas vizitës së parë mbi HTTPS.

### Changed
- Workflow-ja ekzekutohet në Ubuntu 26.04 me Node.js 26 dhe ekzekuton edhe testet, kontrollin e ndërtimit dhe validimin e të dhënave.
- `schema.json` refuzon fusha të panjohura dhe tani përshkruan llojet, `answer` për gjëegjëza, `purpose` për magji, `consent` për magji dhe çdo gjë me `collector`, `county`, `translations`, `source_url`, `license`, `status` dhe `reviewed_by`.
- README nuk liston më shtrirje të planifikuar: përshkruan çfarë bën faqja dhe çfarë nuk bën ende.

## [0.1.0] - 2026-11-13

### Added
- Skeleti fillestar: struktura, skema e të dhënave ose shembujt e parë, udhëzues kontributi në tetë gjuhë.
