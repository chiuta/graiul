# Dnevnik promjena

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · [Türkçe](CHANGELOG.tr.md) · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · **Hrvatski** · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Changed
- fff-kit 1.8.1: kada preglednik blokira pohranu ili je nema (`localStorage`/`sessionStorage` bacaju iznimku ili nedostaju), stranica sada počinje s privremenom pohranom u memoriji umjesto da stane; podaci se ne čuvaju nakon zatvaranja stranice.
- fff-kit 1.8.1: vodič koji povećava male kontrole na 44 px sada mjeri i širinu tijela stranice i roditelja, pa red gumba više ne može iskliznuti sa zaslona (skupina se ne dira kada bi povećanje bilo preširoko).

## [0.2.0] - 2026-11-17

### Added
- Pogon u `src/engine.mjs`: pretraga bez obzira na dijakritike s rangiranjem, provjera unosa, identični i vrlo slični unosi, poslovica dana, brojevi po županijama, izvoz TSV, datoteka doprinosa i parser za zalijepljene popise.
- Izvoz TSV za proračunske tablice: ćelija koja počinje s `=`, `+`, `-` ili `@` dobiva apostrof ispred, kako je Excel ili LibreOffice ne bi izvršio kao formulu (tekst koji doista počinje s `-` stoga u tablici prikazuje apostrof). Datoteka koju stranica preuzima također počinje UTF-8 oznakom redoslijeda bajtova, kako bi se dijakritici ispravno prikazali.
- Sučelje u `src/ui.js`, `src/i18n.mjs` i `src/app.css`: pretraga, poslovica dana, karta županija, dodavanje (jedan unos ili mnogo odjednom), izvoz, uvoz i vodič; osam jezika, tamna i svijetla tema, tipkovnica, radi od širine 360 px, a karta ima zamjenski raspored za preglednike bez CSS Grida.
- Briga za korisnike tipkovnice i čitača zaslona: fokus se nikada ne gubi (nakon «Show all counties» prelazi na pločicu odabrane županije; nakon promjene pouzdanosti u obrascu za dodavanje ostaje na tom polju), «More details» ostaje otvoren kada promijenite vrstu, a filtri jezika i regije vraćaju se na «All languages» i «All regions» kada se ukloni zadnji unos s tom vrijednošću.
- Kada nešto pođe po zlu, stranica to kaže i čuva vaš rad: retci koje «Add many at once» odbije ostaju u okviru, svaki sa svojim brojem retka i razlogom; ako preglednik nema mjesta za pohranu unosa, dodavanje i uvoz se poništavaju i prikazuje se pogreška umjesto da se prijavi da su spremljeni; spremljeno stanje sa zlonamjernim ili nevažećim vrijednostima (id poput `__proto__`, nepoznat jezik, županija, licenca ili suglasnost, predugačka polja) čisti se pri pokretanju stranice i nikada ne dospije u obrazac.
- Traženje duplikata ostaje brzo na velikim datotekama: svaki se tekst analizira jednom, uspoređuju se samo parovi slične veličine, a usporedba staje čim se prag više ne može dosegnuti, s točno istim rezultatima kao obična definicija (testirano); uvoz datoteke od nekoliko megabajta više ne zaustavlja stranicu.
- Podaci: 10 rumunjskih poslovica s izvorima (engleski ekvivalenti preuzeti s Wikiquotea označeni su CC BY-SA 4.0), pločice županija `data/counties.json` i strožja `schema.json` (vrste, `answer`, `purpose`, `consent`, `county`, `translations`, `status`, `license`).
- `scripts/validate.py`: provjerava svaku datoteku prema njezinoj shemi i pravilima koja shema ne može izraziti (naziv datoteke, pločice županija, `sourced` i `reviewed`, suglasnost, duplikati); `scripts/import_bundle.py` pretvara datoteku doprinosa koju izrađuje stranica u podatkovne datoteke; `scripts/potd.mjs` zapisuje poslovicu određenog datuma kao statičnu stranicu.
- `docs/contributor-guide.md` i `docs/collecting-guide.md` (također na rumunjskom): kako dodavati unose i kako etički prikupljati folklor (suglasnost, atribucija, što ne objavljivati).
- Testovi: `npm test` (pogon, podaci, Python skripte, skripta poslovice dana, izgradnja i tekstovi sučelja) i testovi preglednika u hubu (osam jezika, pristupačnost, zlonamjerno pohranjeno stanje, uvoz i izvoz, mali zasloni).
- `src/` i `scripts/build.mjs`: jedinstveni `index.html` sada se gradi iz izvora, s ugrađenim podacima, a `--check` ga provjerava.
- ISSUES_GOOD_FIRST i CODE_OF_CONDUCT prevedeni na svih osam jezika.
- README na engleskom, rumunjskom, francuskom, talijanskom, španjolskom, portugalskom, njemačkom i mađarskom: odjeljci o statusu i planiranom opsegu (izvedeni iz `ISSUES_GOOD_FIRST.md`).
- Instalabilno (PWA): `manifest.webmanifest`, `sw.js` i ikone koje generira zajednički komplet (`fff-kit/pwa`); stranica radi izvan mreže nakon prvog posjeta preko HTTPS-a.

### Changed
- Tijek rada radi na Ubuntu 26.04 s Node.js 26 i također pokreće testove, provjeru izgradnje i provjeru podataka.
- `schema.json` odbija nepoznata polja i sada opisuje vrste, `answer` za zagonetke, `purpose` za čini, `consent` za čini i sve s `collector`, `county`, `translations`, `source_url`, `license`, `status` i `reviewed_by`.
- README više ne navodi planirani opseg: opisuje što stranica radi, a što još ne radi.

## [0.1.0] - 2026-11-13

### Added
- Početni kostur: struktura, shema podataka ili prvi primjeri, vodiči za doprinos na osam jezika.
