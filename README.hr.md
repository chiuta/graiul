# GRAIUL

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · [Türkçe](README.tr.md) · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · **Hrvatski** · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Verzija: 0.2.1 · Zadnje ažuriranje: 22. studenoga 2026.

🌐 https://graiul.chiuta.ro

> Otvoreni arhiv folklora: poslovice, basme (zagovori), zagonetke i koledari, svaki s regijom i izvorom.

Bez trgovine (trade-free): bez praćenja, bez oglasa, bez računa, radi izvan mreže.

## Stanje

Alfa, upotrebljiva: jedina datoteka `index.html` izvanmrežni je arhiv rumunjskog folklora. Pretražuje poslovice, zagovore, zagonetke, koledare, priče, izreke i uspavanke bez obzira na dijakritike, s filtrima za vrstu, jezik, regiju, županiju i pouzdanost; prikazuje poslovicu dana; na shematskoj karti broji zapise svake županije; omogućuje dodavanje zapisa s izvorom i privolom, provjerava duplikate i izrađuje datoteku doprinosa koju `scripts/import_bundle.py` pretvara u podatkovne datoteke. 10 početnih zapisa rumunjske su poslovice s navedene javne stranice; zagovora, zagonetki i koledara još nema, a ništa nije pregledao folklorist ili izvorni govornik.

## Što radi

- Pretraga prema riječima iz teksta, prijevoda, odgovora, regije ili županije, zanemarujući dijakritike: upisivanjem `asteapta` pronalazi se `Așteaptă`. Filtri za vrstu, jezik, regiju, županiju i pouzdanost (nacrt, s izvorom, pregledano); svaki rezultat prikazuje svoj izvor (poveznicu ako ima web-adresu), licenciju, privolu i prijevode, a zagonetka skriva svoj odgovor dok ga ne zatražite.
- Poslovica dana: jedna poslovica iz zbirke, odabrana samo prema datumu, tako da svaki uređaj istoga dana prikazuje istu poslovicu; možete prijeći na prethodni ili sljedeći dan ili upisati datum.
- Karta: 42 pločice (41 županija i Bukurešt) u shematskom rasporedu, svaka s brojem zapisa; odabirom pločice prikazuju se zapisi te županije. To je dijagram, a ne zemljopisna karta.
- Dodavanje: obrazac koji provjerava svako polje, zahtijeva izvor te, za zagovore i sve prikupljeno od osobe, privolu; odbija identične zapise, a vrlo slične traži potvrditi; mnogo zapisa može se dodati iz zalijepljenog popisa; ono što dodate ostaje u pregledniku dok ga ne preuzmete.
- Izvoz i podaci: vaši zapisi kao datoteka doprinosa koju možete poslati projektu, tablica (TSV) cijele zbirke ili vaših zapisa, uvoz datoteke doprinosa i traženje duplikata; po jedna JSON datoteka za svaki zapis u `data/items/` i pločice županija u `data/counties.json`; sučelje na osam jezika, tamna i svijetla tema, tipkovnica, radi od širine 360 px; bez mreže, bez praćenja.
- Može se instalirati kao aplikacija i dostupna je izvan mreže nakon prvog posjeta kad se poslužuje preko HTTPS-a (service worker čuva stranicu; ništa drugo se ne pohranjuje niti šalje). Otvorena iz preuzete datoteke radi jednako, bez instalacije.

## Kako radi

- `schema.json` i `counties.schema.json` opisuju podatke; `scripts/validate.py` provjerava svaku datoteku prema njima i prema pravilima koja shema ne može izraziti: naziv datoteke (`<lang>-<first words>`), pločice županija, web-adresu za `sourced` i recenzenta za `reviewed`, privolu za zagovore i sve prikupljeno od osobe te duplikate (identičan tekst je pogreška, vrlo sličan upozorenje).
- `src/engine.mjs` je jezgra (bez zaslona, bez mreže): pravilo svođenja teksta koje se koristi za pretragu, nazive datoteka i duplikate, validacija, rangiranje rezultata, poslovica dana, izvoz u TSV, datoteka doprinosa i parser zalijepljenih popisa. `scripts/validate.py` i `scripts/import_bundle.py` primjenjuju isto pravilo svođenja i istu mjeru sličnosti (trigrami, Diceov koeficijent, 0,85 za „vrlo slično“); testovi uspoređuju implementacije.
- `src/ui.js`, `src/i18n.mjs` i `src/app.css` čine sučelje; `node scripts/build.mjs` gradi jedinstveni `index.html` s ugrađenim podacima (`--check` provjerava podudara li se); `node scripts/potd.mjs` zapisuje poslovicu određenog datuma kao malu statičku stranicu, prema istom pravilu kao kartica.
- `npm test` pokreće testove jezgre, podataka, Python skripti, izgradnje, skripte poslovice dana i tekstova sučelja; testovi u pregledniku nalaze se u hubu. Razvoj zahtijeva Node.js 24 ili noviji i Python 3 s `jsonschema`; sama stranica treba samo preglednik koji poznaje ES2017.
- `manifest.webmanifest`, `sw.js` i ikone izrađuje `node scripts/build.mjs` putem zajedničkog kompleta (`pwa` u `src/app.json`); `--check` i njih provjerava, a `npm test` provjerava da se manifest, verzija service workera i CSP podudaraju sa stranicom.

## Što ova stranica ne radi

- Početni podaci su mali: deset rumunjskih poslovica preuzetih sa stranice Wikiquotea „Romanian proverbs“, s njihovim izvorima, bez zagovora, zagonetki i koledara te bez županije. Ono što se doda kasnije pouzdano je koliko i njegov izvor.
- Nijedan zapis početnih podataka nije pregledao folklorist ili izvorni govornik; zapisi označeni kao „reviewed“ navode tko ih je pregledao. „Sourced“ znači samo da je naveden izvor. Tekstovi sučelja na jezicima različitima od engleskog i rumunjskog napisani su uz pomoć AI asistenta i trebaju pregled izvornih govornika.
- Pločice županija su shema, a ne karta: bez granica, a položaji samo okvirno prate stvarni raspored. Zapis se na pločici pojavljuje samo ako je njegova županija zabilježena.
- Ono što dodate ostaje u ovom pregledniku dok ga ne preuzmete; brisanje podataka web-mjesta briše ga. Ništa se nikamo ne šalje.
- Otkrivanje duplikata uspoređuje slova, zanemarujući dijakritike, velika slova i interpunkciju; ne može znati da dvije poslovice s različitim riječima znače isto.
- Stranica ne može provjeriti je li privola doista dana: to je na osobi koja je prikupila tekst.

## Doprinesite za 5 minuta

1. Forkajte ovaj repozitorij.
2. Kopirajte `data/items/example.json` u `data/items/` i uredite ga.
3. Pokrenite `python scripts/validate.py`.
4. Otvorite pull request — doprinosi podataka ne zahtijevaju programiranje.
5. Programiranje nije potrebno: dodajte zapise na stranici (kartica „Add“), preuzmite svoju datoteku doprinosa (kartica „Export“) i pošaljite je u issueu ili pull requestu; održavatelj je uvozi pomoću `python scripts/import_bundle.py` (vidi `docs/contributor-guide.md`; ako prikupljate od ljudi, prvo pročitajte `docs/collecting-guide.md`).

## Dobri prvi zadaci

Pogledajte `ISSUES_GOOD_FIRST.md` za gotove zadatke.

## Licencija

Kod: MIT. Doprineseni podaci: navedite njihov izvor; objavljuju se pod istom licencijom osim ako datoteka ne kaže drukčije.

## Podrška

Ako je ovaj projekt koristan, možete [mi kupiti kavu](https://buymeacoffee.com/echo.of.the.strings).

## Suradnici

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Dodajte se s `@all-contributors please add @you for data` u svom pull requestu.
