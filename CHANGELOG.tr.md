# Değişiklik günlüğü

[English](CHANGELOG.md) · [Română](CHANGELOG.ro.md) · [Français](CHANGELOG.fr.md) · [Italiano](CHANGELOG.it.md) · [Español](CHANGELOG.es.md) · [Português](CHANGELOG.pt.md) · [Deutsch](CHANGELOG.de.md) · [Magyar](CHANGELOG.hu.md) · [Українська](CHANGELOG.uk.md) · [Romani čhib](CHANGELOG.rmy.md) · **Türkçe** · [Qırımtatarca](CHANGELOG.crh.md) · [Русский](CHANGELOG.ru.md) · [Српски](CHANGELOG.sr.md) · [Slovenčina](CHANGELOG.sk.md) · [Български](CHANGELOG.bg.md) · [Hrvatski](CHANGELOG.hr.md) · [Ελληνικά](CHANGELOG.el.md) · [ייִדיש](CHANGELOG.yi.md) · [Čeština](CHANGELOG.cs.md) · [Polski](CHANGELOG.pl.md) · [Հայերեն](CHANGELOG.hy.md) · [Русиньскый язык](CHANGELOG.rue.md) · [Shqip](CHANGELOG.sq.md) · [Македонски](CHANGELOG.mk.md) · [Esperanto](CHANGELOG.eo.md) · [Latina](CHANGELOG.la.md)

Biçim: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) · [SemVer](https://semver.org/).

## [Unreleased]

## [0.2.1] - 2026-11-20

### Değişti
- fff-kit 1.8.1: tarayıcı depolamayı engellediğinde ya da depolama bulunmadığında (`localStorage`/`sessionStorage` hata verir ya da yoktur), sayfa artık durmak yerine geçici bellek içi depolamayla başlar; sayfa kapatıldıktan sonra veriler saklanmaz.
- fff-kit 1.8.1: küçük denetimleri 44 px'e büyüten kılavuz artık sayfa gövdesinin ve üst öğenin genişliğini de ölçer; böylece bir düğme sırası ekranın dışına taşamaz (büyütme grubu çok genişletecekse grup olduğu gibi bırakılır).

## [0.2.0] - 2026-11-17

### Eklendi
- `src/engine.mjs` içindeki motor: aksanlı harflere bakmadan, sıralamalı arama, girdi doğrulaması, özdeş ve çok benzer girdiler, günün atasözü, ilçe başına sayımlar, TSV dışa aktarma, katkı dosyası ve yapıştırılmış listeler için ayrıştırıcı.
- Elektronik tablolar için TSV dışa aktarma: `=`, `+`, `-` ya da `@` ile başlayan bir hücrenin önüne kesme işareti konur; böylece Excel ya da LibreOffice onu formül olarak çalıştırmaz (bu yüzden gerçekten `-` ile başlayan bir metin tabloda kesme işaretini gösterir). Sayfanın indirdiği dosya ayrıca bir UTF-8 bayt sırası işaretiyle başlar; böylece aksanlı harfler doğru görünür.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` içindeki arayüz: arama, günün atasözü, ilçe haritası, ekleme (tek bir girdi ya da birçoğu birden), dışa aktarma, içe aktarma ve kılavuz; sekiz dil, koyu ve açık temalar, klavye, 360 px genişlikten itibaren çalışır ve harita, CSS Grid'i olmayan tarayıcılar için bir yedek düzene sahiptir.
- Klavye ve ekran okuyucu kullanıcıları için özen: odak asla kaybolmaz («Show all counties» sonrasında seçili olan ilçenin kutucuğuna geçer; ekleme formunda güvenilirlik değiştirildikten sonra o alanda kalır), tür değiştirdiğinizde «More details» açık kalır ve o değere sahip son girdi kaldırıldığında dil ve bölge süzgeçleri «All languages» ve «All regions» durumuna döner.
- Bir şey ters gittiğinde sayfa bunu söyler ve çalışmanızı korur: «Add many at once» tarafından reddedilen satırlar, her biri satır numarası ve nedeniyle birlikte kutuda kalır; tarayıcıda girdileri saklamaya yer yoksa ekleme ve içe aktarma geri alınır ve kaydedilmiş olarak bildirmek yerine bir hata gösterilir; düşmanca ya da geçersiz değerli kayıtlı durum (`__proto__` gibi bir kimlik, bilinmeyen bir dil, ilçe, lisans ya da onay, aşırı uzun alanlar) sayfa başlarken temizlenir ve forma asla ulaşmaz.
- Yinelenenlerin aranması büyük dosyalarda hızlı kalır: her metin bir kez çözümlenir, yalnızca benzer boyutlu çiftler karşılaştırılır ve eşiğe artık ulaşılamayacağı anda karşılaştırma durur; sonuçlar düz tanımla tamamen aynıdır (sınandı); birkaç megabaytlık bir dosyayı içe aktarmak artık sayfayı kilitlemez.
- Veriler: kaynaklarıyla 10 Rumen atasözü (Wikiquote'tan alınan İngilizce karşılıklar CC BY-SA 4.0 olarak işaretlidir), ilçe kutucukları `data/counties.json` ve daha katı bir `schema.json` (türler, `answer`, `purpose`, `consent`, `county`, `translations`, `status`, `license`).
- `scripts/validate.py`: her dosyayı şemasına ve bir şemanın ifade edemediği kurallara karşı denetler (dosya adı, ilçe kutucukları, `sourced` ve `reviewed`, onay, yinelenenler); `scripts/import_bundle.py` sayfanın yaptığı katkı dosyasını veri dosyalarına dönüştürür; `scripts/potd.mjs` bir tarihin atasözünü statik bir sayfa olarak yazar.
- `docs/contributor-guide.md` ve `docs/collecting-guide.md` (Rumence de): girdi nasıl eklenir ve halk kültürü ürünleri etik biçimde nasıl toplanır (onay, atıf, neyin yayımlanmaması gerektiği).
- Testler: `npm test` (motor, veriler, Python betikleri, günün atasözü betiği, derleme ve arayüz metinleri) ve merkezde tarayıcı testleri (sekiz dil, erişilebilirlik, düşmanca saklanmış durum, içe ve dışa aktarma, küçük ekranlar).
- `src/` ve `scripts/build.mjs`: tek `index.html` artık verilerle gömülü olarak kaynaklardan derlenir ve `--check` bunu doğrular.
- ISSUES_GOOD_FIRST ve CODE_OF_CONDUCT sekiz dilin hepsine çevrildi.
- İngilizce, Rumence, Fransızca, İtalyanca, İspanyolca, Portekizce, Almanca ve Macarca README: durum ve planlanan kapsam bölümleri (`ISSUES_GOOD_FIRST.md` dosyasından türetildi).
- Kurulabilir (PWA): `manifest.webmanifest`, `sw.js` ve paylaşılan kit (`fff-kit/pwa`) tarafından üretilen simgeler; sayfa HTTPS üzerinden ilk ziyaretten sonra çevrimdışı çalışır.

### Değişti
- İş akışı Node.js 26 ile Ubuntu 26.04 üzerinde çalışır ve ayrıca testleri, derleme denetimini ve veri doğrulamasını çalıştırır.
- `schema.json` bilinmeyen alanları reddeder ve artık türleri, bilmeceler için `answer`, büyüler için `purpose`, büyüler ve bir `collector` içeren her şey için `consent`, `county`, `translations`, `source_url`, `license`, `status` ve `reviewed_by` alanlarını tanımlar.
- README artık planlanan bir kapsam listelemez: sayfanın ne yaptığını ve henüz ne yapmadığını anlatır.

## [0.1.0] - 2026-11-13

### Eklendi
- İlk iskelet: yapı, veri şeması ya da ilk örnekler, sekiz dilde katkı rehberleri.
