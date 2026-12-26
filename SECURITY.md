# Güvenlik Politikası · İzDers

İzDers, YKS ve LGS'ye hazırlanan öğrenciler için ücretsiz bir çalışma takip uygulamasıdır.
Bu dosya uygulamanın güvenlik yaklaşımını ve bir güvenlik açığını nasıl bildirebileceğinizi anlatır.

## Desteklenen sürüm

| Sürüm | Destek |
|-------|--------|
| 2.5   | ✅ Güncel |
| 2.4 ve öncesi | ❌ Güncellenmez (sayfa açıldığında otomatik olarak 2.5'e geçer) |

## Veriler nerede?

- **Sunucu yok.** Uygulama tek bir statik sayfadır (GitHub Pages). Kayıtlar internete gönderilmez; tek istisna, kullanıcının kendi oluşturup gönderdiği özet bağlantısıdır (aşağıda).
- Çalışma kayıtları, notlar, denemeler ve ayarlar yalnızca kullanıcının cihazındaki tarayıcı depolamasında (`localStorage`) tutulur.
- Denemelere eklenen PDF ve fotoğraflar yalnızca cihazdaki tarayıcı veritabanında (`IndexedDB`) tutulur.
- Hesap, reklam, analitik, çerez ya da takip aracı yoktur. Dış kütüphane kullanılmaz.

## Alınan önlemler

- **İçerik Güvenlik Politikası (CSP):** Sayfa yalnızca kendi dosyalarını yükleyebilir; dış sitelere bağlantı kuramaz (`connect-src 'self'`), başka sitelerden betik çalıştıramaz, form gönderemez, `<object>`/`<iframe>` yükleyemez.
- **XSS koruması:** Kullanıcının yazdığı her metin (ad, ders, konu, not, deneme adı, dosya adı) ekrana basılmadan önce `esc()` ile zararsız hale getirilir. Yedek dosyasından gelen veriler `temizleVeri()` ile tek tek doğrulanır; `__proto__` gibi tehlikeli anahtarlar reddedilir.
- **Dosya yükleme:** Yalnızca PDF, JPG, PNG ve WEBP kabul edilir. Tür, dosya uzantısına değil dosyanın ilk baytlarına (imza) bakılarak doğrulanır; SVG ve HTML gibi betik taşıyabilen türler reddedilir. Dosya başına en fazla 10 MB.
- **CSV dışa aktarma:** Excel formül enjeksiyonuna karşı `= + - @` ile başlayan hücreler etkisizleştirilir.
- **Çerçeveleme (clickjacking):** Yayındaki site başka bir sitenin içine gömülürse kendini ana pencereye taşır.
- **Yönlendiren bilgisi:** `no-referrer`: dış bağlantılara (YouTube aramaları gibi) hangi sayfadan gelindiği gönderilmez.
- **Gizli anahtar yok:** Depoda hiçbir API anahtarı, şifre ya da gizli bilgi bulunmaz.

## Bilinen sınırlar

- Uygulamanın kodu herkese açıktır; bu bir açık değildir. Veriler kodda değil, her kullanıcının kendi cihazındadır.
- Cihaza fiziksel erişimi olan biri tarayıcı verilerini görebilir. Telefonun kendi ekran kilidini kullanın.
- Tarayıcı verileri silinirse kayıtlar da silinir. Asistan sayfasından düzenli yedek dosyası alın.

## Açık bildirme

Bir güvenlik açığı bulduysanız lütfen herkese açık "Issue" açmayın.
Depo sahibine GitHub üzerinden **Security → Report a vulnerability** (özel bildirim) ile ulaşın.
Bildiriminize açığın nasıl tekrar oluşturulacağını ekleyin. En kısa sürede dönüş yapılır.

*Son güncelleme: 26 Aralık 2026*

## Hedef fotoğrafı (2.2)

- Seçtiğin arka plan fotoğrafı yalnızca cihazında saklanır; uygulama galerine erişemez ve fotoğrafı hiçbir yere göndermez.
- Sadece JPG/PNG/WEBP kabul edilir (dosya imzası kontrol edilir). Fotoğraf cihazda yeniden çizilip küçültülür; bu sırada konum (GPS) ve diğer EXIF bilgileri silinir.
- Fotoğraf yedek dosyasına girmez; profil silinince ya da "Kaldır" denince cihazdan da silinir.

## Asistana sor (2.4)

- Sorular ve cevaplar tamamen cihazda hesaplanır; hiçbir yapay zekâ servisine ya da sunucuya gönderilmez.
- Soru en fazla 200 karakterdir ve ekrana basılmadan önce kaçışlanır. Sohbet kaydedilmez, uygulama kapanınca silinir.
- Cevaplardaki düğmeler yalnızca uygulamanın kendi sabit komutlarını çalıştırır; `eval` / `new Function` kullanılmaz.

## Özet bağlantısı (2.5)

- Özet, adresin `#` kısmında taşınır; tarayıcı bu kısmı sunucuya göndermez. İçerik AES-256-GCM ile şifrelenir, ECDSA P-256 ile imzalanır (tarayıcının kendi WebCrypto'su, dış kütüphane yok).
- İmza anahtarı cihazda, dışa aktarılamaz biçimde `IndexedDB`'de durur. Bir profilin bütün bağlantıları aynı **imza kodunu** taşır.
- Bağlantı açılınca imza, süre (en fazla 7 gün) ve her alan doğrulanır. Uygulama başlatılmaz; açan kişinin cihazındaki kayıtlar okunmaz ve değişmez.
- **Sınırları:** Şifre anahtarı bağlantının içindedir, bağlantıyı alan herkes açabilir. Süre, açan cihazın saatiyle kontrol edilir. Sunucu olmadığı için bağlantı iptal edilemez. İmza, verinin değişmediğini gösterir; öğrencinin kayıtları doğru girdiğini kanıtlamaz.

## Veri indirme ve silme (2.5)

- "Tüm verimi indir" bütün profilleri JSON olarak verir; geri yüklerken her alan `temizleVeri()` ile doğrulanır.
- "Her şeyi sil" yazılı onay ister; `localStorage` kayıtlarını, otomatik yedekleri ve `IndexedDB` içeriğini siler.
