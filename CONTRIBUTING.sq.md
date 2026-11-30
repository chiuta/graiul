# Kontribut — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · **Shqip** · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versioni: 0.2.1 · Përditësuar së fundi: 2026-11-20

1. Bëni fork të këtij depoje.
2. Kopjoni `data/items/example.json` te `data/items/` dhe redaktojeni.
3. Ekzekutoni `python scripts/validate.py`.
4. Hapni një pull request — kontributet e të dhënave nuk kërkojnë programim.

## Rregullat

- Një hyrje = një skedar.
- Citoni gjithmonë një burim.
- Kontribuoni vetëm material që mund ta ndani ligjërisht (pa tekst të kopjuar me të drejta autori).
- Jini të sjellshëm: shihni Kodin e Sjelljes.

## Shtimi i folklorit në arkiv

1. Hapni faqen (`index.html`, ose https://graiul.chiuta.ro) dhe shkoni te skeda “Shto”: zgjidhni llojin, shkruani tekstin saktësisht siç thuhet (me diakritikët e tij), jepni kodin e gjuhës (`ro`, `hu`, `rom` …) dhe, nëse i dini, rajonin dhe judetin; një gjëegjëzë kërkon `answer` të vetin, një magji `purpose`. Detaje: `docs/contributor-guide.md`.
2. Jepni gjithmonë burimin: një libër ose faqe web (me adresën e saj), ose personin nga i cili e dëgjuat tekstin. Shënojeni një hyrje `sourced` vetëm kur e keni kopjuar nga një burim i botuar me adresë web, dhe `reviewed` vetëm kur një person tjetër nga ju e ka konfirmuar dhe ka dhënë emrin e tij.
3. Pyesni para se të publikoni çfarë ju tha një person: thoni se do të publikohet me burimin e saj dhe nën cilën licencë, dhe se ai mund të thotë jo ose të kërkojë të mbetet pa emër; pastaj shënoni `collector` dhe `consent` (`informed`, ose `anonymised` kur emri mbahet i fshehur). Një magji kërkon gjithmonë pëlqim dhe nuk paraqitet kurrë si trajtim apo këshillë (shih `docs/collecting-guide.md`).
4. Kopjoni vetëm çfarë mund: vepra në domenin publik me citimin e tyre, mbledhjen tuaj, ose hyrje për të cilat keni leje; kurrë një koleksion modern të tërë.
5. Shtypni “Kontrollo” (shfaqen hyrjet identike dhe shumë të ngjashme), pastaj “Shto te lista ime”; përsëritni për çdo hyrje, ose ngjitni një listë te “Shto shumë njëherësh”.
6. Te skeda “Eksport” shtypni “Shkarko hyrjet e mia si skedar kontributi (JSON)” dhe dërgoni skedarin në një issue ose pull request; një mirëmbajtës ekzekuton `python scripts/import_bundle.py graiul-contribution-<date>.json` dhe pastaj `python scripts/validate.py`.
7. Nëse preferoni skedarë, kopjoni `data/items/example.json` te `data/items/<lang>-<first words>.json` (fjalët e para pa diakritikë: `ro-cine-se-aseamana-se-aduna.json`; një hyrje e dytë me të njëjtat fjalë të para merr `-2`), redaktojeni dhe ekzekutoni `python scripts/validate.py`.
