# Deñişiklikler jurnalı

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · **Qırımtatarca** · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Biçim: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: brauzer saqlavnı bloklağanda yaki saqlav olmağanda (`localStorage`/`sessionStorage` hata ata yaki yoq), saife endi toqtamaq yerine vaqtlıq hafıza içi saqlav ile başlay; malümat saife qapatılğanda saqlanmay.
- fff-kit 1.8.1: kiçik idare elementlerini 44 px'ge büyütken qılavuz endi saife bedeniniñ ve ata elementniñ kenişligini de ölçey, şuña köre töşmeler sırası ekrandan çıqa almay (büyütüv grupnı pek keñ yapacaq olsa, grupa tiyilmey).

## [0.2.0] - 2026-11-17

### Added
- `src/engine.mjs` içinde motor: diakritiklerge diqqat etmeden sıralamalı qıdıruv, yazılarnıñ doğrulaması, aynı ve pek beñzer yazılar, künniñ atalar sözü, vilâyet başına sanlar, TSV ihracı, iştirak dosyesi ve yapıştırılğan cedvellerniñ ayrıştırıcısı.
- Cedvel programmaları içün TSV ihracı: `=`, `+`, `-` yaki `@` ile başlağan hücre aldına apostrof ala, şuña köre Excel yaki LibreOffice onı formula olaraq çalıştırmay (aqiqaten `-` ile başlağan metin içün şuña köre cedvelde apostrof körüne). Saifeniñ yüklegen dosyesi de UTF-8 bayt-sıra damğası ile başlay, şuña köre diakritikler doğru körüne.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` içinde interfeys: qıdıruv, künniñ atalar sözü, vilâyet haritası, qoşuv (bir yazı yaki bir vaqıtta çoq), ihraç, ithal ve qılavuz; sekiz til, qara ve yaruq temalar, klaviatura, 360 px kenişlikten çalışa, ve haritanıñ CSS Grid olmağan brauzerler içün yedek tertibi bar.
- Klaviatura ve ekran oquvcı qullanıcılarına diqqat: fokus aslâ yoq olmay («Show all counties»'den soñ saylanğan vilâyetniñ plitkasına köçe; qoşuv formasında ışanılırlıqnı deñiştirgeninden soñ o saada qala), «More details» türni deñiştirgende açıq qala, ve til ile bölge süzgeçleri o degerli soñki yazı çıqarılğanda «All languages» ve «All regions»'qa qayta.
- Bir şey yañlış gitkende saife bunı ayta ve işiñizni saqlay: «Add many at once» tarafından reddetilgen satırlar qutuda qala, er biri öz satır nomeri ve sebebi ile; brauzerde yazılarnı saqlamağa yer olmasa, qoşuv ve ithal keri alına ve saqlanğan deyip bildirilmey, onıñ yerine hata köstere; düşmancıl yaki yaramaz degerli saqlanğan vaziyet (`__proto__` kibi id, namälüm til, vilâyet, lisenziya yaki razılıq, pek uzun saalar) saife başlağanda temizlene ve formağa aslâ ulaşmay.
- Tekrarlarnı qıdıruv büyük dosyelerde tez qala: er metin bir kere tahlil etile, yalıñız oşağan büyüklikteki çiftler qıyaslana ve qıyas çek yetilmez olğanı sayın toqtay, adiy tarifnen tam aynı neticeler ile (sınalğan); bir qaç megabaytlıq dosyeni ithal etüv saifeni endi toqtatmay.
- Malümat: kaynaqları ile 10 romen atalar sözü (Wikiquote'tan alınğan ingiliz eşdeşleri CC BY-SA 4.0 olaraq işaretlengen), vilâyet plitkaları `data/counties.json` ve daa qatı `schema.json` (türler, `answer`, `purpose`, `consent`, `county`, `translations`, `status`, `license`).
- `scripts/validate.py`: er dosyeni şemasına ve şemanıñ añlata almağan qaidelerine qarşı tekşere (dosye adı, vilâyet plitkaları, `sourced` ve `reviewed`, razılıq, tekrarlar); `scripts/import_bundle.py` saife yaratqan iştirak dosyesini malümat dosyelerine çevire; `scripts/potd.mjs` bir tarihniñ atalar sözünü statik saife olaraq yaza.
- `docs/contributor-guide.md` ve `docs/collecting-guide.md` (romence de): yazılar nasıl qoşulır ve folklor etik olaraq nasıl toplanır (razılıq, atıf, neni neşir etmemek).
- Sınavlar: `npm test` (motor, malümat, Python skriptleri, künniñ atalar sözü skripti, qurma ve interfeys metinleri) ve hub'daki brauzer sınavları (sekiz til, erişilebilirlik, düşmancıl saqlanğan vaziyet, ithal ve ihraç, kiçik ekranlar).
- `src/` ve `scripts/build.mjs`: yalğız `index.html` endi çeşmelerden, malümat ic qoyulıp qurula, ve `--check` onı tekşere.
- ISSUES_GOOD_FIRST ve CODE_OF_CONDUCT sekiz tilge tercime etildi.
- İngiliz, romen, fransız, italyan, ispan, portugal, alman ve macar tillerinde README: hal ve planlaştırılğan çevre bölükleri (`ISSUES_GOOD_FIRST.md`'den alınğan).
- Quralabile (PWA): `manifest.webmanifest`, `sw.js` ve ortaq qıt (`fff-kit/pwa`) tarafından yaratılğan işaretler; saife HTTPS üzerinden ilk ziyaretten soñra ofline çalışa.
### Changed
- Workflow Ubuntu 26.04'te Node.js 26 ile çalışa ve sınavlarnı, qurma tekşerüvini ve malümat doğrulamasını da çalıştıra.
- `schema.json` namälüm saalarnı reddete ve endi türlerni, tapmacalar içün `answer`'ni, efsunlar içün `purpose`'nı, efsunlar ve `collector`'lı er şey içün `consent`'ni, `county`'ni, `translations`'nı, `source_url`'ni, `license`'ni, `status`'nı ve `reviewed_by`'nı tasvirley.
- README endi planlaştırılğan çevreni sanalamay: saifeniñ neni yapqanını ve daa neni yapmağanını tasvirley.

## [0.1.0] - 2026-11-13

### Added
- İptidaiy iskelet: qurulış, malümat şeması yaki ilk nümuneler, sekiz tilde iştirak qılavuzları.
