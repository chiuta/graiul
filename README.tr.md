# GRAIUL

[English](README.md) · [Română](README.ro.md) · [Français](README.fr.md) · [Italiano](README.it.md) · [Español](README.es.md) · [Português](README.pt.md) · [Deutsch](README.de.md) · [Magyar](README.hu.md) · [Українська](README.uk.md) · [Romani čhib](README.rmy.md) · **Türkçe** · [Qırımtatarca](README.crh.md) · [Русский](README.ru.md) · [Српски](README.sr.md) · [Slovenčina](README.sk.md) · [Български](README.bg.md) · [Hrvatski](README.hr.md) · [Ελληνικά](README.el.md) · [ייִדיש](README.yi.md) · [Čeština](README.cs.md) · [Polski](README.pl.md) · [Հայերեն](README.hy.md) · [Русиньскый язык](README.rue.md) · [Shqip](README.sq.md) · [Македонски](README.mk.md) · [Esperanto](README.eo.md) · [Latina](README.la.md)

Sürüm: 0.2.1 · Son güncelleme: 2026-11-22

🌐 https://graiul.chiuta.ro

> Halk edebiyatının açık bir arşivi: atasözleri, büyüler, bilmeceler ve kolindalar; her biri bölgesi ve kaynağıyla.

Trade-free: izleme yok, reklam yok, hesap yok, çevrimdışı çalışır.

## Durum

Alfa, kullanılabilir: tek bir `index.html`, Rumen halk edebiyatının çevrimdışı bir arşividir. Atasözlerini, büyüleri, bilmeceleri, kolindaları, masalları, deyişleri ve ninnileri aksan işaretlerini gözetmeden arar; tür, dil, bölge, il ve güvenilirlik süzgeçleri vardır; günün atasözünü gösterir; her ilin kayıt sayısını şematik bir haritada sayar; kaynak ve rıza ile kayıt eklemenize olanak tanır, yinelenenleri denetler ve `scripts/import_bundle.py` betiğinin veri dosyalarına dönüştürdüğü bir katkı dosyası üretir. 10 başlangıç kaydı, alıntılanmış bir herkese açık sayfadan alınan Rumen atasözleridir; henüz büyü, bilmece ya da kolinda yoktur ve hiçbir şey bir halk bilimci veya ana dili konuşucusu tarafından gözden geçirilmemiştir.

## Ne yapar

- Metindeki, bir çevirideki, yanıttaki, bölgedeki veya ildeki sözcüklere göre, aksan işaretlerini yok sayarak arama: `asteapta` yazmak `Așteaptă` kaydını bulur. Tür, dil, bölge, il ve güvenilirlik (taslak, kaynaklı, gözden geçirilmiş) süzgeçleri; her sonuç kaynağını (web adresi varsa bir bağlantı), lisansını, rızasını ve çevirilerini gösterir, bilmece ise siz isteyene kadar yanıtını gizli tutar.
- Günün atasözü: koleksiyondan yalnızca tarihe göre seçilen bir atasözü; böylece her cihaz aynı gün aynı atasözünü gösterir; önceki veya sonraki güne geçin ya da bir tarih yazın.
- Harita: şematik bir düzende 42 karo (41 il ve Bükreş), her biri kayıt sayısıyla; bir karoyu seçmek o ilin kayıtlarını gösterir. Bu bir diyagramdır, coğrafi bir harita değildir.
- Ekle: her alanı denetleyen, bir kaynak ve büyüler ile bir kişiden derlenen her şey için rıza isteyen bir form; birebir aynı kayıtları reddeder ve çok benzer olanların onaylanmasını ister; yapıştırılmış bir listeden birçok kayıt eklenebilir; eklediğiniz şey siz indirene kadar tarayıcıda kalır.
- Dışa aktarma ve veri: projeye gönderebileceğiniz bir katkı dosyası olarak kayıtlarınız, tüm koleksiyonun veya kayıtlarınızın bir tablosu (TSV), bir katkı dosyasının içe aktarılması ve yinelenen araması; `data/items/` içinde kayıt başına bir JSON dosyası ve `data/counties.json` içinde il karoları; sekiz dilde arayüz, koyu ve açık temalar, klavye, 360 px genişlikten itibaren çalışır; ağ yok, izleme yok.
- HTTPS üzerinden sunulduğunda bir uygulama olarak kurulabilir ve ilk ziyaretten sonra çevrimdışı kullanılabilir (bir service worker sayfayı saklar; başka hiçbir şey saklanmaz veya gönderilmez). İndirilmiş bir dosyadan açıldığında kurulum olmadan aynı şekilde çalışır.

## Nasıl çalışır

- `schema.json` ve `counties.schema.json` verileri tanımlar; `scripts/validate.py` her dosyayı bunlara karşı ve bir şemanın ifade edemediği kurallara karşı denetler: dosya adı (`<lang>-<first words>`), il karoları, `sourced` için bir web adresi ve `reviewed` için bir gözden geçiren, büyüler ve bir kişiden derlenen her şey için rıza ve yinelenenler (birebir aynı metin bir hatadır, çok benzer olan bir uyarı).
- `src/engine.mjs` motordur (ekran yok, ağ yok): arama, dosya adları ve yinelenenler için kullanılan katlama kuralı, doğrulama, sonuçların sıralanması, günün atasözü, TSV dışa aktarımı, katkı dosyası ve yapıştırılmış listeler için ayrıştırıcı. `scripts/validate.py` ve `scripts/import_bundle.py` aynı katlama kuralını ve aynı benzerlik ölçüsünü uygular (trigramlar, Dice katsayısı, “çok benzer” için 0,85); testler gerçekleştirimleri karşılaştırır.
- `src/ui.js`, `src/i18n.mjs` ve `src/app.css` arayüzdür; `node scripts/build.mjs` verilerin gömülü olduğu tek `index.html` dosyasını derler (`--check` eşleştiğini doğrular); `node scripts/potd.mjs` bir tarihin atasözünü sekmeyle aynı kurala göre küçük bir statik sayfa olarak yazar.
- `npm test` motorun, verilerin, Python betiklerinin, derlemenin, günün atasözü betiğinin ve arayüz metinlerinin testlerini çalıştırır; tarayıcı testleri hub içindedir. Geliştirme için Node.js 24 veya daha yenisi ve `jsonschema` ile Python 3 gerekir; sayfanın kendisi yalnızca ES2017'yi bilen bir tarayıcı gerektirir.
- `manifest.webmanifest`, `sw.js` ve simgeler, paylaşılan kit üzerinden (`src/app.json` içindeki `pwa`) `node scripts/build.mjs` tarafından üretilir; `--check` bunları da doğrular ve `npm test` manifestonun, service worker sürümünün ve CSP'nin sayfayla eşleştiğini denetler.

## Bu sayfanın yapmadıkları

- Başlangıç verisi küçüktür: Wikiquote'un “Romanian proverbs” sayfasından alınan on Rumen atasözü, kaynaklarıyla birlikte, büyü, bilmece ve kolinda olmadan ve il bilgisi olmadan. Sonradan eklenen şey yalnızca kaynağı kadar güvenilirdir.
- Başlangıç verisinin hiçbir kaydı bir halk bilimci veya ana dili konuşucusu tarafından gözden geçirilmemiştir; “reviewed” olarak işaretlenen kayıtlar kimin gözden geçirdiğini belirtir. “Sourced” yalnızca bir kaynağın gösterildiği anlamına gelir. İngilizce ve Rumenceden başka dillerdeki arayüz metinleri bir yapay zekâ asistanıyla yazılmıştır ve ana dili konuşucularınca gözden geçirilmesi gerekir.
- İl karoları bir haritayı değil, bir şemayı gösterir: sınır yok ve konumlar gerçek düzeni yalnızca kabaca izler. Bir kayıt, yalnızca ili kaydedilmişse bir karoda görünür.
- Eklediğiniz şey siz indirene kadar bu tarayıcıda kalır; sitenin verilerini temizlemek onu siler. Hiçbir yere hiçbir şey gönderilmez.
- Yinelenen tespiti harfleri; aksan işaretlerini, büyük harfleri ve noktalamayı yok sayarak karşılaştırır; farklı sözcüklere sahip iki atasözünün aynı anlama geldiğini bilemez.
- Sayfa rızanın gerçekten verilip verilmediğini denetleyemez: bu, metni derleyen kişiye aittir.

## 5 dakikada katkıda bulunun

1. Bu depoyu çatallayın (fork).
2. `data/items/example.json` dosyasını `data/items/` içine kopyalayın ve düzenleyin.
3. `python scripts/validate.py` komutunu çalıştırın.
4. Bir pull request açın — veri katkıları kodlama gerektirmez.
5. Kodlama gerekmez: sayfada kayıt ekleyin (“Add” sekmesi), katkı dosyanızı indirin (“Export” sekmesi) ve bir issue veya pull request içinde gönderin; bir bakımcı bunu `python scripts/import_bundle.py` ile içe aktarır (bkz. `docs/contributor-guide.md`; insanlardan derliyorsanız önce `docs/collecting-guide.md` dosyasını okuyun).

## Başlangıç için iyi görevler

Hazır görevler için `ISSUES_GOOD_FIRST.md` dosyasına bakın.

## Lisans

Kod: MIT. Katkı verileri: kaynağını belirtin; dosya aksini söylemedikçe aynı lisansla yayımlanır.

## Destek

Bu proje işinize yarıyorsa [bana bir kahve ısmarlayabilirsiniz](https://buymeacoffee.com/echo.of.the.strings).

## Katkıda bulunanlar

<!-- ALL-CONTRIBUTORS-LIST:START -->
<!-- ALL-CONTRIBUTORS-LIST:END -->

Pull request içinize `@all-contributors please add @you for data` yazarak kendinizi ekleyin.
