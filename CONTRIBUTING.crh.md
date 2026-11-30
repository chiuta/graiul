# İştirak — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · [Türkçe](CONTRIBUTING.tr.md) · **Qırımtatarca** · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Versiya: 0.2.1 · Soñki yañılanuv: 2026-11-20

1. Bu depositoriyni fork et.
2. `data/items/example.json`'nı `data/items/` içine köçür ve tüzet.
3. `python scripts/validate.py` çalıştır.
4. Pull request aç — malümat iştiraki kodlamağa muhtac degil.

## Qaideler

- Bir yazı = bir dosye.
- Daima bir çeşme keltir.
- Yalıñız qanunen paylaşqanıñıznı iştirak ettiriñiz (köçürilgen avtor aqqı bar metin yoq).
- Meraametli ol: Code of Conduct'ke baq.

## Arhivge folklor qoşmaq

1. Saifeni aç (`index.html`, yaki https://graiul.chiuta.ro) ve “Add” sekmesine bar: türni sayla, metinni aytılğanı kibi (diakritikleri ile) yaz, til kodını ber (`ro`, `hu`, `rom` …) ve bilseñ bölgeni ve vilâyetni qoş; tapmacağa `answer`, efsunğa `purpose` kerek. Teferruatlar: `docs/contributor-guide.md`.
2. Daima çeşmeni köster: bir kitap yaki veb saife (adresi ile), yaki metinni eşitkeniñ insan. Yazını yalıñız veb adresli neşir etilgen çeşmeden köçürgeniñde `sourced` olaraq işaretle, ve `reviewed` olaraq yalıñız sen degil, bir insan onı tasdıqlap adını bergende.
3. Bir insan sana aytqanını neşir etmezden evel sora: onıñ çeşmesi ile ve qaysı lisenziya altında neşir etilecegini, ve onıñ ret ete yaki adsız qalmağa taleb ete bilgenini ayt; soñra `collector` ve `consent` yaz (`informed`, yaki ad saqlanğanda `anonymised`). Efsun daima razılıqqa muhtac ve aslâ devalama yaki tevsiye olaraq köstermeymiz (`docs/collecting-guide.md`'ge baq).
4. Yalıñız ruhsat olğanını köçür: keltirmeli kamu malı eserleri, öz toplağanıñ, yaki ruhsat alğan yazılar; aslâ zamanaviy toplamanı bütün olaraq degil.
5. “Check”'ni bas (aynı ve pek beñzer yazılar körsetile), soñra “Add to my list”'ni; er yazı içün tekrarla, yaki “Add many at once” altına cedvel yapıştır.
6. “Export” sekmesinde “Download my entries as a contribution file (JSON)”'ni bas ve dosyeni issue yaki pull request ile yolla; saqlayıcı `python scripts/import_bundle.py graiul-contribution-<date>.json` ve soñra `python scripts/validate.py` çalıştıra.
7. Dosyelerni tercih etseñ, `data/items/example.json`'nı `data/items/<lang>-<first words>.json`'ğa köçür (ilk sözler diakritiklersiz: `ro-cine-se-aseamana-se-aduna.json`; aynı ilk sözlerge saip ikinci yazığa `-2` berile), tüzet ve `python scripts/validate.py` çalıştır.
