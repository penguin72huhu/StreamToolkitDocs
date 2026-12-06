---
sidebar_position: 8.3
---

# İzleyici Puanları

İzleyiciler yayınınızı izleyerek yoklama verir ve puan kazanır: sohbete yazarak, takip ederek, abone olarak, Bits göndererek ve bağış yaparak. Puanları sizin belirlediğiniz ödüllere harcayabilir ya da mini oyunlarda kullanabilirler (kumar, slot makinesi, zar ve plinko). Her şey uygulamanın içinde çalışır: puanlar bilgisayarınızda saklanır, sonuçlar OBS'te gösterilir.

Twitch ve YouTube'un her birinin kendi izleyici listesi ve puan kuralları vardır. Ödüller ve oyunlar iki platform için ortaktır.

:::tip
Sol kenar çubuğunda **İzleyici Puanları**'nın yanındaki anahtarı açın, ardından **Ayarlar** sekmesinde **Twitch** ve/veya **YouTube**'u açın. Puanlar yalnızca yayındayken verilir.
:::

:::info YouTube
Uygulama YouTube sohbetine hiçbir zaman yazı göndermez. YouTube'da tüm sonuçlar (yoklamalar, puan sorgulamaları, oyun sonuçları) yalnızca OBS overlay'lerinde gösterilir. YouTube için [tek tıkla giriş](../platforms/youtube) gerekir.
:::

Sayfada yedi sekme vardır: **Ayarlar**, **Puan kaynakları**, **Komutlar**, **Ödül listesi**, **Oyunlar**, **İzleyiciler** ve **Görünüm**.

{/* TODO: 截圖 — 觀眾點數設定頁 */}

## OBS Kaynak Adresleri
Sayfanın üst kısmındaki **OBS kaynak adresi** bölümünden URL'leri kopyalayın ve her birini OBS'e Tarayıcı Kaynağı olarak ekleyin. Bkz. [OBS'e Kaynak Ekleme](../getting-started/obs-source).

| Kaynak | URL | Ne gösterir |
|---|---|---|
| Yoklama / Puan sorgulama | `http://127.0.0.1:7272/points` | Bir izleyici yoklama verdiğinde damgalı bir kart ve komut sonuçlarını gösteren küçük kartlar (YouTube sonuçları yalnızca burada görünür) |
| Sıralama | `http://127.0.0.1:7272/points-board?n=10` | Puana göre en iyi izleyiciler, Twitch ve YouTube tek listede. `n` kaç kişinin gösterileceğini belirler |
| Oyunlar | `http://127.0.0.1:7272/points-games` | Tüm oyunlar sırayla, üstte de oyun bildirimleri |
| Ödül listesi | `http://127.0.0.1:7272/points-rewards` | Açık olan tüm ödüller ve fiyatları, her zaman görünür |

:::warning
Yoklama kartı ve oyunlar ses çalar. Tarayıcı kaynağı özelliklerinde **Sesi OBS üzerinden kontrol et** seçeneğini işaretleyin, aksi hâlde ses yayında duyulmaz.
:::

## Ayarlar Sekmesi
- **Puan adı**: puanlarınızın adı, ör. "Kurabiye". Sohbet yanıtlarında, OBS'te ve sıralama başlığında kullanılır.
- **Yoklama türleri**: birini seçin.
  - **Yayın başına yoklama**: her yayında bir kez. Yayın yapmadığınız günler seriyi bozmaz. Yayını bitirdikten sonra 30 dakika içinde tekrar yayına girerseniz aynı yayın sayılır.
  - **Günlük yoklama**: günde bir kez, her gün yayın yapanlar için. Yayın yapmadığınız günü mola günü olarak işaretleyin (bkz. **İzleyiciler**), aksi hâlde izleyiciler serilerini kaybeder.
- **Sohbetle otomatik yoklama**: izleyicinin yayın sırasındaki ilk mesajı yoklamasını verir, böylece kimsenin yoklama komutunu yazmasına gerek kalmaz. Komutlar da sayılır: ilk mesajı `!points` olan izleyici önce yoklama verir, ardından yeni toplamını görür.
- **Seri dönüm noktaları**: izleyicinin yoklama serisi bu sayılara ulaştığında ek puan (varsayılan 7, 14 ve 28). Sonuncusundan sonra art arda her N yoklamada yeniden puan verilir. Bir kez kaçırmak seriyi sıfırlar.
- **Yok sayılan hesaplar**: hiçbir zaman yoklama vermeyen ve puan kazanmayan hesaplar, ör. diğer sohbet botları. Her satıra bir tane.

## Puan Kaynakları
Her eylemin kaç puan vereceğini ayarlayın. Twitch ve YouTube'un ayarları ayrıdır ve her kaynak kapatılabilir.

| Kaynak | Notlar |
|---|---|
| Yayın başına / günlük yoklama | Her yoklama için puan |
| Sohbet mesajları | Mesaj başına puan; spam yapmak işe yaramasın diye bekleme süresi ve yayın başına üst sınır vardır |
| Takip (Twitch) | Kişi başına yalnızca bir kez |
| Abonelik, hediye abonelikler (Twitch) | Hediye aboneliklerde puanı alanlar değil, hediye eden kazanır |
| Bits (Twitch) | Her 100 Bits için puan |
| Abone olma (YouTube) | Yalnızca abonelikleri herkese açık olan kişiler için çalışır |
| Yeni üyelik, üyelik yenileme, hediye üyelikler (YouTube) | Hediye üyeliklerde puanı hediye eden kazanır |
| Super Chat, Super Sticker (YouTube) | |
| Bağışlar (ödeme hizmetleri) | ECPay, O'Pay, PayPal ve Stripe bağışlarında yalnızca takma ad bulunur, bu yüzden çoğu sohbetteki bir izleyiciyle eşleştirilemez. Varsayılan olarak kapalı |

**Rol bonusları** abonelerin, üyelerin, VIP'lerin ve moderatörlerin yoklama ve sohbet puanlarını çarpar. Bonuslar çarpılarak birleşir (100 × %120 × %150 = 180).

## Komutlar
Tüm komutlar ortak bir önek kullanır (varsayılan `!`). Her komut kelimesini değiştirebilirsiniz. Başka bir özelliğin (Sohbet Botu, Şarkı istekleri, Çekilişler) zaten kullandığı komutlar kırmızı gösterilir.

| Komut | Kim | Ne yapar |
|---|---|---|
| `!checkin` | Herkes | Yoklama verir (otomatik yoklama açıksa gerekmez) |
| `!points` | Herkes | Kendi puanlarınız. `!points @isim` başka birinin puanlarını gösterir |
| `!redeem ödül adı` | Herkes | Bir ödül alır |
| `!shop` | Herkes, **Yalnızca Twitch** | Ödülleri Twitch sohbetinde listeler. YouTube izleyicileri bunun yerine **Ödül listesi** overlay'ine bakar |
| `!addpoints @isim 100` | Yayıncı ve moderatörler | Puan ekler (puan düşmek için negatif sayı kullanın) |
| `!setpoints @isim 500` | Yayıncı ve moderatörler | Bir izleyicinin puanını belirler |

Varsayılan komut kelimeleri uygulama diline göre belirlenir (Geleneksel / Basitleştirilmiş Çince için Çince, diğerleri için İngilizce). Kendi değiştirdiğiniz kelimeler korunur.

**Twitch metin yanıtları**: her komut Twitch sohbetinde yanıt verebilir; bu, komut bazında kapatılabilir. **Twitch sonuçlarını OBS ekranında da göster** Twitch sonuçlarını `/points` üzerinde de gösterir.

### Oyun komutları
Oyun komutlarının salt okunur listesi. Oyun açıkken nokta yeşil, kapalıyken gridir. O oyunu **Oyunlar** sekmesinde açmak için **Düzenle**'ye tıklayın.

### Sohbet sabitleme
İzleyicilerinizin kullanabileceği komutları listeleyen, sohbete yapıştırıp sabitlemeye hazır tek bir satır oluşturur. **Twitch** veya **YouTube**'un yanındaki **Kopyala**'ya tıklayın, satırı sohbete gönderin ve o mesajı sabitleyin.

- Yalnızca izleyicilerin kullanabildiği ve açık olan komutlar listelenir. Yetkili komutları dahil edilmez, otomatik yoklama açıkken yoklama komutu dahil edilmez ve `!shop` yalnızca Twitch satırında yer alır.
- Satır sohbet sınırını aşarsa (Twitch 500, YouTube 200 karakter) kırmızı bir not görünür.

## Ödül listesi Sekmesi
### Ödüller
**+ Ekle**'ye tıklayın ve doldurun:

- **Ödül adı** ve **Fiyat**
- **Alınınca**:
  - **OBS bildirimi (yayıncı kendisi yapar)**: `/points` üzerinde bir kart açılır ve ödülü kendiniz yerine getirirsiniz
  - **Şarkı isteği (sıradaki olarak çalar)**: izleyiciler `!redeem ödül adı şarkı veya bağlantı` yazar; şarkı [Şarkı istekleri](./song-request) içinde sıradaki olarak eklenir
  - **Çarkı bir kez çevir**: [çarklarınızdan](./turntable) birini çevirir
  - **Zamanlayıcıya süre ekle**: [geri sayım zamanlayıcılarınızdan](./timer) birine saniye ekler (veya çıkarır)
- **İzleyici başına, yayın başına** ve **Bekleme** (0 = sınır yok)
- **Yayıncı onayı gerekir**: ödül alımı siz **Onayla** diyene kadar **Onay bekliyor** altında bekler. **Reddet** puanları iade eder
- **Yalnızca yayındayken**

Her ödülün, kartını OBS'te gösteren bir **Test et** düğmesi vardır (hiçbir şey çalışmaz ve kimse ödeme yapmaz). Ödüllerin sırasını değiştirmek için ⠿ tutamacını sürükleyin; ödül listesi overlay'i de aynı sırayı izler.

Ödüllerin altında Twitch ve YouTube için ayrı ayrı **Onay bekliyor** ve **Ödül geçmişi** bulunur.

### Ödül listesi overlay'i
`/points-rewards` açık olan her ödülü fiyatıyla birlikte, başlığın yanında da nasıl alınacağını gösterir. Şarkı isteği ödüllerinin altında tam komut yer alır, ör. `!redeem Şarkı sıradaki şarkı veya bağlantı`. Görünümü **Görünüm** sekmesinde ayarlanır.

## Oyunlar Sekmesi
Dört oyun: **Kumar**, **Slot makinesi**, **Zar** ve **Plinko**. Ayarlar Twitch ve YouTube için ortaktır.

- Oyunlar yalnızca yayındayken çalışır.
- Her sonucu uygulama belirler; OBS yalnızca animasyonu oynatır.
- Puanlar, oyun sıraya girdiği anda düşülür (ve kazanç eklenir). Tüm oyunlar en fazla 20 oyunluk tek bir sırayı paylaşır; sıra doluysa izleyiciye daha sonra tekrar denemesi söylenir ve hiçbir puan düşülmez.
- Her oyunun izleyici başına **En az bahis**, **En fazla bahis** (0 = sınır yok) ve **Bekleme** ayarı vardır. İzleyiciler `all` ile tüm puanlarını yatırabilir.
- Ayarlar sayfası her oyunun **uzun vadeli geri dönüşünü** gösterir. %100'ün üstü, izleyicilerin oynadıkça daha fazla puana sahip olacağı anlamına gelir.
- Her oyunun OBS'te örnek oynatan bir **Test et** düğmesi vardır.

Sekmenin üst kısmında:

- **Oyun bildirimi metni**: `/points-games` üzerinde oyunun üstündeki bildirimlerin yazı tipi, rengi ve boyutu, ör. "Bob: Oyun sırası dolu". Bildirimler her zaman komutun kime ait olduğunu belirtir. Örnekler arasında geçmek için **Bildirimi test et**'e tıklayın.
- **Sohbette sonuç gecikmesi**: kumar, slot ve zar sonuçları OBS'te gösterildikten bu kadar saniye sonra Twitch sohbetine ulaşır; böylece izleyiciler sonucu yayında görmeden önce okumaz. Yayın gecikmenize eşitleyin (Twitch'te genellikle 2–10 saniye).

Her oyunun **Ayarlar** ve **Görünüm** sekmeleri vardır.

### Kumar
`!gamble 500`. Kazanma **şansını** ve kazancın ne kadar ödeyeceğini (bahis × ödeme) ayarlayın. OBS'te bir yazı tura atılır. Görünüm: kazanma/kaybetme görselleri, para renkleri ve metinler.

### Slot makinesi
`!slots 500`. Üç makara; üç aynı sembol bahis × o sembolün **Üçlü** çarpanını, iki aynı sembol ise ortak **İkili** çarpanını öder (0 = hiçbir şey).

- 3 ile 8 arası sembol. Her birinin bir **Ağırlık** değeri vardır (yüksek olan daha sık çıkar); her birinin şansı yanında gösterilir. Sembolün görselini yerinde değiştirebilir, sırasını ⠿ ile sürükleyerek değiştirebilirsiniz.
- Yerleşik sembolleri kullanın veya kendi görsellerinizi yükleyin.
- **Makine görseli**: yerleşik makine (üç rengini değiştirebilirsiniz) ya da makara delikleri saydam olan 1024 × 1024 boyutunda kendi PNG'niz. Deliklerin ve metnin nereye geleceğini görmek için **Şablonu indir**'e tıklayın.
- Dönme sesi, durma tıkları ve kazanma müziği açılıp kapatılabilir. Çarpan her sembolün altında gösterilebilir.

### Zar
Yayındayken her N dakikada bir otomatik olarak bir tur açılır (varsayılan 30) ya da **Şimdi tur aç**'a tıklayın. İzleyiciler bahis süresi boyunca bahis yapar (varsayılan 60 saniye):

| Bahis | Komut | Kazandığı durum |
|---|---|---|
| Tek / Çift | `!odd 1000` / `!even 1000` | 1, 3, 5 / 2, 4, 6 |
| Büyük / Küçük | `!big 1000` / `!small 1000` | 4–6 / 1–3 |
| Tek bir sayı | `!1` ile `!6` arası, ör. `!6 500` | O sayı |

- İzleyiciler bir turda **Kişi başı tur sınırı**'na kadar birden fazla bahis yapabilir. Her bahsin ödemesini siz belirlersiniz.
- Tur sürerken diğer oyunlar durur ve izleyicilere biraz sonra tekrar denemeleri söylenir.
- Yayını kapatmak, **Turu iptal et (bahisleri iade et)** veya uygulamayı kapatmak tüm bahisleri iade eder.
- Bahislere sohbette yanıt verilmez. Twitch'te turun açılışı ve sonucu sohbette birer kez duyurulur.
- Bekleme müziği (8 yerleşik parça veya müziksiz, ses düzeyi ayarlı) ve zar atma sesi.

### Plinko
`!plinko 500`. Top 8–12 sıra çividen geçerek düşer ve düştüğü haznenin çarpanı × bahsi öder. Kenarlar nadir, ortadaki hazneler sıktır; her haznenin çarpanını siz belirlersiniz. Bir izleyici aynı anda en fazla 5 top bırakabilir ve sıradaki oyuncu tahtanın kapanıp yeniden açılmasını beklemez. Plinko sohbette hiçbir zaman yanıt vermez.

## İzleyiciler Sekmesi
İzleyicileri arayın, puanları elle düzenleyin ve her izleyicinin yoklama serisini görün.

- **Mola günleri** (günlük yoklama): kimsenin yoklama veremediği bir günü işaretleyin (yayın yok, ban, elektrik kesintisi). O günü kaçıran izleyiciler serilerini korur. En fazla 14 gün geriye kadar.
- **Seriye sayılmayan yayınlar** (yayın başına yoklama): yalnızca üyelere veya yalnızca abonelere özel yayınları işaretleyin. Bunları kaçıran izleyiciler serilerini korur.

İzleyici verileri kendi dosyasında saklanır ve her yayına girdiğinizde yedeklenir (son 7 yedek saklanır). Dosya okunamazsa en son yedek yüklenir ve uygulama sizi bilgilendirir.

## Görünüm Sekmesi
Üstten **Yoklama / Puan sorgulama**, **Sıralama** veya **Ödül listesi**'ni seçin. Her birinde önizleme, her metin türü için yazı tipi, renk ve boyut, arka plan renkleri ve özel CSS bulunur. **Varsayılana dön** görünümü eski hâline getirir.

Üçü de [tema stilleri](./themes) olarak paylaşılabilir ve Workshop'tan uygulanabilir. Oyunların **Oyunlar** sekmesinde kendi **Görünüm** sekmeleri vardır ve temalara dahil değildir.

:::info Deneme Sürümü
- Aynı anda yalnızca bir oyun açık olabilir
- Slot makinesinde kendi görselleriniz kullanılamaz (semboller veya makine görseli)
- Yalnızca 1 ödül
- Zar bekleme müziği: yalnızca yerleşik parçalar
- Puan adı değiştirilemez (yalnızca varsayılan ad)
- Özel CSS yok ve temalar uygulanamaz
- Overlay'lerde filigran görünür: yoklama ve oyun overlay'lerinde bir şey gösterilirken, sıralama ve ödül listesinde birkaç dakikada bir

Bkz. [Deneme / Tam Sürüm Karşılaştırması](../getting-started/trial-comparison).
:::
