# İlk katkı için uygun sorunlar

[English](ISSUES_GOOD_FIRST.md) · [Română](ISSUES_GOOD_FIRST.ro.md) · [Français](ISSUES_GOOD_FIRST.fr.md) · [Italiano](ISSUES_GOOD_FIRST.it.md) · [Español](ISSUES_GOOD_FIRST.es.md) · [Português](ISSUES_GOOD_FIRST.pt.md) · [Deutsch](ISSUES_GOOD_FIRST.de.md) · [Magyar](ISSUES_GOOD_FIRST.hu.md) · [Українська](ISSUES_GOOD_FIRST.uk.md) · [Romani čhib](ISSUES_GOOD_FIRST.rmy.md) · **Türkçe** · [Qırımtatarca](ISSUES_GOOD_FIRST.crh.md) · [Русский](ISSUES_GOOD_FIRST.ru.md) · [Српски](ISSUES_GOOD_FIRST.sr.md) · [Slovenčina](ISSUES_GOOD_FIRST.sk.md) · [Български](ISSUES_GOOD_FIRST.bg.md) · [Hrvatski](ISSUES_GOOD_FIRST.hr.md) · [Ελληνικά](ISSUES_GOOD_FIRST.el.md) · [ייִדיש](ISSUES_GOOD_FIRST.yi.md) · [Čeština](ISSUES_GOOD_FIRST.cs.md) · [Polski](ISSUES_GOOD_FIRST.pl.md) · [Հայերեն](ISSUES_GOOD_FIRST.hy.md) · [Русиньскый язык](ISSUES_GOOD_FIRST.rue.md) · [Shqip](ISSUES_GOOD_FIRST.sq.md) · [Македонски](ISSUES_GOOD_FIRST.mk.md) · [Esperanto](ISSUES_GOOD_FIRST.eo.md) · [Latina](ISSUES_GOOD_FIRST.la.md)

- [ ] Kendi bölgenizden atasözleri ekleyin; `region` ve `county` doldurulmuş ve her biri için bir kaynakla (yayımlanmış bir eserden ya da kabul eden bir kişiden: bu durumda ayrıca `collector` ve `consent`)
- [ ] Yayımlanmış ya da kamu malı bir kaynaktan, `answer` alanlarıyla bilmeceler (ghicitori) ekleyin
- [ ] `purpose`, `collector` ve `consent` ile büyüler (descântece) ekleyin; yalnızca taşıyıcının bilgilendirilmiş onayıyla ve asla tıbbi öğüt olarak değil
- [ ] Kaynaklarıyla geleneksel ya da kamu malı kolindalar (colinde) ekleyin
- [ ] Alıntılanmış bir kaynaktan Romanya'daki Macarca girdiler ekleyin (`lang: hu`, bölge Transilvanya)
- [ ] Fransızca yazıyorsanız arşivdeki atasözlerine Fransızca çeviriler (`translations.fr`) ekleyin
- [ ] Bir halk bilimcisine ya da ana dili konuşanlara 10 başlangıç atasözünü gözden geçirtin ve `reviewed_by` ile `status: reviewed` olarak ayarlayın
- [ ] Ana dili konuşanlara `src/i18n.mjs` içindeki arayüz metinlerini (Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca, Macarca) gözden geçirtin; bunlar bir yapay zekâ yardımcısıyla yazıldı
- [ ] Haritanın kutucuk şemasını, ilçelerin yerel bir kamu malı GeoJSON'undan çizilmiş gerçek bir haritayla değiştirin; metin alternatifini ve ilçe süzgecini koruyun
- [ ] Yinelenen tespitinin, aynı şeyi farklı sözcüklerle söyleyen iki atasözünü görmesini sağlayın (örneğin çevirileri aracılığıyla), testleriyle birlikte

Hepsini `scripts/create_issues.sh` ile GitHub'da oluşturun (`gh` CLI gerekir).
