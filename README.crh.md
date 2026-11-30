# GRAIUL

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · **Qırımtatarca** · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Versiya: 0.2.1 · Soñki yañalama: 2026-11-22

🌐 https://graiul.chiuta.ro

> Halq edebiyatınıñ açıq arhivi: ata sözleri, efsunlar, bulmacalar ve kolyadalar; er biri mıntıqası ve menbası ile.

Trade-free: közetüv yoq, reklama yoq, esap yoq, oflayn çalışa.

## Hal

Alfa, qullanuvğa yarar: bir `index.html` Rumıniya halq edebiyatınıñ oflayn arhividir. Ata sözlerini, efsunlarnı, bulmacalarnı, kolyadalarnı, masallarnı, sözlerni ve beşik cırlarını diakritik işaretlerge baqmadan arar; tür, til, mıntıqa, ilçe ve ışanuvlılıq süzgüçleri bar; künniñ ata sözünü köstere; er ilçeniñ yazma sanını şematik haritada sayar; menba ve razılıq ile yazma qoşmağa imkân bere, tekrarlarnı teşkere ve `scripts/import_bundle.py` betiniñ malümat dosyalarına çevirgen bir hisse dosyasını yaratır. 10 başlanğıç yazması keltirilgen bir umumiy saifeden alınğan Rumıniya ata sözleridir; ale efsun, bulmaca ya da kolyada yoq ve hiç bir şey bir folklorşunas ya da ana tilini bilgen kişi tarafından teşkerilmegen.

## Ne yapa

- Metindeki, tercimedeki, cevaptaki, mıntıqadaki ya da ilçedeki sözlerge köre, diakritik işaretlerge baqmadan izlev: `asteapta` yazsañız `Așteaptă` tapıla. Tür, til, mıntıqa, ilçe ve ışanuvlılıq (taslaq, menbalı, teşkerilgen) süzgüçleri; er netice menbasını (web adresi olsa bir bağlantı), ruhsetini, razılığını ve tercimelerini köstere, bulmaca ise siz istegence cevabını yaşırıp tuta.
- Künniñ ata sözü: kolleksiyadan yalıñız tarihke köre saylanğan bir ata sözü, şu sebepten er cihaz añı kününde añı ata sözünü köstere; evelki ya da soñraki künge keçiñiz ya da bir tarih yazıñız.
- Harita: şematik tertipte 42 plitka (41 ilçe ve Bükreş), er biri yazma sanı ile; bir plitkanı saylasañız şu ilçeniñ yazmaları köstermesi bola. Bu bir diagramadır, coğrafiy harita degil.
- Qoşmaq: er yerni teşkergen, menba isteyen ve efsunlar ile bir kişiden toplanğan er şey içün razılıq isteyen bir forma; birbirine tam benzegen yazmalarnı ret ete ve pek benzegenlerni tasdiqlamanı sora; yapıştırılğan bir listeden çoq yazma qoşulıp ola; qoşqanıñız siz endirgence brauzerde qala.
- İhraç ve malümat: proyektke yibere bilgen hisse dosyası kibi yazmalarıñız, bütün kolleksiyanıñ ya da yazmalarıñıznıñ bir cedveli (TSV), bir hisse dosyasınıñ ithalı ve tekrar izlevi; `data/items/` içinde er yazma içün bir JSON dosyası ve `data/counties.json` içinde ilçe plitkaları; sekiz tilde interfeys, qara ve açıq temalar, klaviatura, 360 px enden başlap çalışa; ağ yoq, közetüv yoq.
- HTTPS ile berilgende bir ilova kibi quralıp ola ve ilk ziyaretten soñ oflayn mevcut bola (bir service worker saifeni saqlay; başqa hiç bir şey saqlanmay ya da yiberilmey). Endirilgen bir dosyadan açılsa quruluşsız añı kibi çalışa.

## Nasıl çalışa

- `schema.json` ve `counties.schema.json` malümatnı tarif ete; `scripts/validate.py` er dosyanı olarğa qarşı ve bir şemanıñ ifade etmegen qaidelerge qarşı teşkere: dosya ismi (`<lang>-<first words>`), ilçe plitkaları, `sourced` içün bir web adresi ve `reviewed` içün bir teşkerici, efsunlar ve bir kişiden toplanğan er şey içün razılıq ve tekrarlar (birbirine tam benzegen metin hata, pek benzegeni bir ihtar).
- `src/engine.mjs` motordır (ekran yoq, ağ yoq): izlev, dosya isimleri ve tekrarlar içün qullanılğan katlama qaidesi, teşkerüv, neticelerniñ sıralanması, künniñ ata sözü, TSV ihracı, hisse dosyası ve yapıştırılğan listeler içün tahlilci. `scripts/validate.py` ve `scripts/import_bundle.py` añı katlama qaidesini ve añı benzeşlik ölçüsini qullana (trigramlar, Dice katsayısı, “pek benzegen” içün 0,85); testler tatbiqatnı qıyaslay.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` interfeystir; `node scripts/build.mjs` malümat ğömülgen bir `index.html` dosyasını yığa (`--check` oña uyğunlığını teşkere); `node scripts/potd.mjs` bir tarihniñ ata sözünü sekme ile añı qaide boyunca kiçik bir statik saife kibi yaza.
- `npm test` motornıñ, malümatnıñ, Python betikleriniñ, yığımnıñ, künniñ ata sözü betiniñ ve interfeys metinleriniñ testlerini çalıştıra; brauzer testleri hub içinde. Cıyılıp çalışmaq içün Node.js 24 ya da daa yañısı ve `jsonschema` ile Python 3 kerek; saifeniñ özü yalıñız ES2017 bilgen bir brauzer kerek.
- `manifest.webmanifest`, `sw.js` ve işaretler ortaq kit vasıtasınen (`src/app.json` içinde `pwa`) `node scripts/build.mjs` tarafından yaratıla; `--check` olarnı da teşkere ve `npm test` manifestniñ, service worker versiyasınıñ ve CSP'niñ saifege uyğunlığını teşkere.

## Bu saifeniñ yapmağanları

- Başlanğıç malümatı kiçik: Wikiquote'nıñ “Romanian proverbs” saifesinden alınğan on Rumıniya ata sözü, menbaları ile, efsunsız, bulmacasız, kolyadasız ve ilçesiz. Soñradan qoşulğan şey yalıñız menbası qadar ışanuvlıdır.
- Başlanğıç malümatınıñ hiç bir yazması bir folklorşunas ya da ana tilini bilgen kişi tarafından teşkerilmegen; “reviewed” dep işaretlengen yazmalar kimniñ teşkergenini körsete. “Sourced” yalıñız menba keltirilgenini añlata. İngilizce ve Rumınceden başqa tillerdeki interfeys metinleri bir sünii zekâ yardımcısı ile yazıldı ve ana tilini bilgenler tarafından teşkerilmesi kerek.
- İlçe plitkaları bir harita degil, bir şemadır: sıñırlar yoq ve yerler hakiqiy tertipni yalıñız tahminen taqip ete. Bir yazma, ilçesi yazılğan olsa, ancaq bir plitkada körüne.
- Qoşqanıñız siz endirgence bu brauzerde qala; saytnıñ malümatını temizlemek onı silip qoya. Hiç bir yerge hiç bir şey yiberilmey.
- Tekrarnı tapuv arflerni, diakritik işaretlerni, büyük arflerni ve noqtalama işaretlerini saymay qıyaslay; farqlı sözlerge sahip eki ata sözünüñ añı manağa kelgenini bilmey.
- Saife razılıqnıñ aqiqaten berilgenini teşkerip olmay: bu metinni toplağan kişige bağlı.

## 5 daqiqada hisse qoşuñız

1. Bu repozitoriyni çatallañız (fork).
2. `data/items/example.json` dosyasını `data/items/` içine köçürip tüzetiñiz.
3. `python scripts/validate.py` komandasını çalıştırıñız.
4. Bir pull request açıñız — malümat hisseleri programlamanı talap etmey.
5. Programlama kerekmey: saifede yazma qoşuñız (“Add” sekmesi), hisse dosyañıznı endiriñiz (“Export” sekmesi) ve bir issue ya da pull request içinde yiberiñiz; bir saqlayıcı onı `python scripts/import_bundle.py` ile ithal ete (baqıñız `docs/contributor-guide.md`; insanlardan topla olsañız evel `docs/collecting-guide.md` oqıñız).

## Başlamaq içün yahşı vazifeler

Azır vazifeler içün `ISSUES_GOOD_FIRST.md` dosyasına baqıñız.

## Ruhset

Kod: MIT. Hisse malümatı: menbasını körsetiñiz; dosya başqasını aytmasa, añı ruhset altında yayımlana.

## Destek

Bu proyekt faydalı olsa, [maña bir qave ısmarlap olasıñız](https://buymeacoffee.com/echo.of.the.strings).

## Hisse qoşqanlar

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pull request'ıñızda `@all-contributors please add @you for data` yazıp özüñizni qoşuñız.
