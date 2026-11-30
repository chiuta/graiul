# Katkıda bulunma — GRAIUL

[English](CONTRIBUTING.md) · [Română](CONTRIBUTING.ro.md) · [Français](CONTRIBUTING.fr.md) · [Italiano](CONTRIBUTING.it.md) · [Español](CONTRIBUTING.es.md) · [Português](CONTRIBUTING.pt.md) · [Deutsch](CONTRIBUTING.de.md) · [Magyar](CONTRIBUTING.hu.md) · [Українська](CONTRIBUTING.uk.md) · [Romani čhib](CONTRIBUTING.rmy.md) · **Türkçe** · [Qırımtatarca](CONTRIBUTING.crh.md) · [Русский](CONTRIBUTING.ru.md) · [Српски](CONTRIBUTING.sr.md) · [Slovenčina](CONTRIBUTING.sk.md) · [Български](CONTRIBUTING.bg.md) · [Hrvatski](CONTRIBUTING.hr.md) · [Ελληνικά](CONTRIBUTING.el.md) · [ייִדיש](CONTRIBUTING.yi.md) · [Čeština](CONTRIBUTING.cs.md) · [Polski](CONTRIBUTING.pl.md) · [Հայերեն](CONTRIBUTING.hy.md) · [Русиньскый язык](CONTRIBUTING.rue.md) · [Shqip](CONTRIBUTING.sq.md) · [Македонски](CONTRIBUTING.mk.md) · [Esperanto](CONTRIBUTING.eo.md) · [Latina](CONTRIBUTING.la.md)

Sürüm: 0.2.1 · Son güncelleme: 2026-11-20

1. Bu depoyu çatallayın (fork).
2. `data/items/example.json` dosyasını `data/items/` içine kopyalayın ve düzenleyin.
3. `python scripts/validate.py` komutunu çalıştırın.
4. Bir çekme isteği (pull request) açın — veri katkıları kodlama gerektirmez.

## Kurallar

- Bir girdi = bir dosya.
- Her zaman bir kaynak belirtin.
- Yalnızca yasal olarak paylaşabileceğiniz malzemeyi katkı olarak verin (telif hakkı korumalı metin kopyalamayın).
- Nazik olun: Davranış Kuralları'na bakın.

## Arşive halk kültürü ürünü ekleme

1. Sayfayı açın (`index.html` ya da https://graiul.chiuta.ro) ve “Add” sekmesine gidin: türü seçin, metni söylendiği gibi tam olarak yazın (aksanlı harfleriyle), dil kodunu (`ro`, `hu`, `rom` …) ve biliyorsanız bölgeyi ve ilçeyi verin; bir bilmecenin `answer` alanı, bir büyünün `purpose` alanı gerekir. Ayrıntılar: `docs/contributor-guide.md`.
2. Kaynağı her zaman belirtin: bir kitap ya da bir web sayfası (adresiyle) ya da metni duyduğunuz kişi. Bir girdiyi yalnızca web adresi olan yayımlanmış bir kaynaktan kopyaladıysanız `sourced` olarak, yalnızca sizden başka bir kişi onayladıysa ve adını verdiyse `reviewed` olarak işaretleyin.
3. Bir kişinin size anlattığını yayımlamadan önce sorun: kaynağıyla ve hangi lisans altında yayımlanacağını söyleyin ve hayır diyebileceğini ya da adsız kalmayı isteyebileceğini belirtin; sonra `collector` ve `consent` değerlerini not edin (`informed` ya da ad saklanıyorsa `anonymised`). Bir büyü her zaman bir onay gerektirir ve asla tedavi ya da öğüt olarak sunulmaz (bkz. `docs/collecting-guide.md`).
4. Yalnızca kopyalayabileceğinizi kopyalayın: atıfla kamu malı eserler, kendi derlemeniz ya da izniniz olan girdiler; asla modern bir derlemeyi bütünüyle değil.
5. “Check” düğmesine basın (özdeş ve çok benzer girdiler gösterilir), sonra “Add to my list”; her girdi için tekrarlayın ya da “Add many at once” altına bir liste yapıştırın.
6. “Export” sekmesinde “Download my entries as a contribution file (JSON)” düğmesine basın ve dosyayı bir sorun ya da çekme isteği içinde gönderin; bir bakımcı `python scripts/import_bundle.py graiul-contribution-<date>.json` ve ardından `python scripts/validate.py` çalıştırır.
7. Dosyaları tercih ederseniz `data/items/example.json` dosyasını `data/items/<lang>-<first words>.json` olarak kopyalayın (ilk sözcükler aksanlı harfler olmadan: `ro-cine-se-aseamana-se-aduna.json`; aynı ilk sözcüklere sahip ikinci bir öğe `-2` alır), düzenleyin ve `python scripts/validate.py` çalıştırın.
