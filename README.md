# VaoseleNW • Ücretsiz Minecraft pluginleri

[VaoseleNW](https://vaoselenw.net.tr/) · [Plugin kataloğu](https://vaoselenw.net.tr/plugins) · [Destek](https://vaoselenw.net.tr/contact)

## VaoBomb 1.0.1 · Bombayı Devret

**Minigame · 36 Paper sürümü · 2–16 oyuncu ve tek kişilik bot düellosu**

TNT sende mi? Bir rakibe vurup bombayı devret. Fitil durmaz. Süre dolunca taşıyıcı elenir ve kalanlardan biri yeni bombayı alır. Son kalan kazanır.

[36 sürüm için JAR dosyaları ve kurulum kılavuzu (ZIP)](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaobomb-1.0.1/VaoBomb-1.0.1-Minecraft-Java.zip) · [Sürüm sayfası](https://github.com/Vaosele/vaoselenw-plugins/releases/tag/vaobomb-1.0.1)

| Paper | Java hedefi |
|---|---|
| 1.16.5, 1.17.1, 1.18–1.20.4 | 17 |
| 1.20.5–1.21.11 | 21 |
| 26.1, 26.1.1, 26.1.2, 26.2, 26.3, 26.4, 26.4.1 | 25 |

1. Sunucuda /version yaz ve tam sürüme uygun tek bir JAR seç. Sunucuyu durdurup yedek al. Eski JAR dosyasını çıkar, plugins/VaoBomb klasörünü ve arena.uuid dosyasını koru.
2. JAR dosyasını plugins klasörüne koyup sunucuyu aç. Üç harita otomatik hazırlanır. OP olarak /vaobomb ayar ile haritayı, fitili ve dili değiştir.
3. /vaobomb katil ile sıraya gir. İki kişiyle 15 saniyelik geri sayım başlar. OP olarak boş arenada /vaobomb antrenman ile VaoBot'a karşı oyna.

4. F ile TNT taşırken 2 saniye hızlan, kaçarken ileri atıl. Bekleme süreleri sırasıyla 7 ve 9 saniyedir. Bomba el değiştirince bekleme sürer.
5. OP olarak boş arenada `/vaobomb gez` ile harita seç. `/vaobomb gez 1`, `2`, `3` ile harita değiştir. `/vaobomb cik` ile geri dön.

36 API hedefi derleme ve mantık testlerinden geçti. Paper 26.2 üzerinde sunucu testi yapıldı. Önce kendi test ortamında dene. Bazı bloklar eski sürümlerde farklı görünebilir.

## VaoLava 1.0.0 · Lav Yükseliyor

**Minigame · 34 Paper sürümü · 2–16 oyuncu**

Blok topla, kuleni kur ve lavdan kaç. Son hayatta kalan kazanır. Tek başına antrenman da yapabilirsin.

[Kurulum paketi (ZIP)](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaolava-1.0.0/VaoLava-1.0.0-Minecraft-Java.zip) · [Paper 26.2 JAR](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaolava-1.0.0/VaoLava-1.0.0.jar)

Sunucuda /version yaz. ZIP içinden yalnızca tam sunucu sürümüne ait JAR dosyasını seç.

| Paper | Java hedefi |
|---|---|
| 1.16.5, 1.17.1, 1.18–1.20.4 | 17 |
| 1.20.5–1.21.11 | 21 |
| 26.1, 26.1.1, 26.1.2, 26.2, 26.3 | 25 |

34 hedef derleme ve mantık testlerinden geçti. Sunucu testi Paper 26.2 ile yapıldı. 1.16.5 sürümünde bakır yerine demir kullanılır.

1. Sunucuyu durdur. Önceki JAR dosyasını çıkar. VaoLava klasörünü ve arena.uuid dosyasını koru.
2. Yeni JAR dosyasını plugins klasörüne koyup sunucuyu başlat. İlk kurulumda /vaolav kur yaz.
3. /vaolav ayar menüsünden haritayı, lav hızını, rastgele eşyaları ve dili seç.
4. /vaolav katil ile sıraya gir. Tek oyuncuyla antrenman için yönetici olarak /vaolav baslat yaz.

Envanter Paper oyuncu verisine kaydedilir. Dünya başına envanter yöneten eklentilerle önce test sunucusunda dene.

## VaoKaos 1.0.0

SMP ve Survival sunucularında oyuncular sıradaki etkinliği seçer. Yönetici tüm dünyayı veya iki köşe arasındaki alanı kullanabilir. Süre, ödüller, oylama ve BossBar ayarları `config.yml` içindedir. Ek veritabanı gerekmez.

**[Kurulum kılavuzu ve tüm JAR dosyaları (ZIP)](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-Minecraft-Java.zip)** · [Sürüm sayfası](https://github.com/Vaosele/vaoselenw-plugins/releases/tag/vaokaos-1.0.0)

### Kurulum

1. Sunucuda `/version` ile Minecraft sürümünü öğren. Tablodan bu sürüme ait **tek bir JAR** indir.
2. Sunucuyu durdur. Varsa önceki VaoKaos JAR dosyasını çıkar, ayar klasörünü koru. Yeni JAR dosyasını `plugins` içine koy ve sunucuyu başlat.
3. OP veya `vaokaos.admin` yetkisiyle `/vaokaos kur` menüsünden dünyayı veya iki köşeyi seç.
4. `/vaokaos baslat` ile oylamayı aç. Oyuncular `/vaokaos oy` ile katılabilir. `/vaokaos sayac ac` bekleme çubuğunu etkinleştirir.

Varsayılan aralık 60 dakika, oylama 30 saniye, etkinlik 3 dakikadır. `/vaokaos liste` etkinlikleri, `/vaokaos durum` süreyi ve hedefi, `/vaokaos puan` tur puanını gösterir.

### Sürüm seçimi

Spigot ve Paper için hazırlanmıştır. JAR’ın gerektirdiği en düşük Java sürümü tabloda belirtilir. Sunucunun kendi Java gereksinimi daha yüksek olabilir. Özellikle eski sürümlerde Java 17 desteğini kontrol et. Vanilla, Fabric ve Folia desteklenmez.

26.2'de temel oyun akışı denendi. 34 hedefin her biri ilgili Spigot API ile derlendi ve otomatik mantık testlerinden geçti. Diğer hedefler için önce bir test sunucusu kullan. 1.19.4 öncesinde sandık zırh askısıyla gösterilir. 1.16.5'te demir ve altın cevheri bonus vermez.

| Minecraft Java | En düşük Java | VaoKaos 1.0.0 |
| --- | --- | --- |
| 26.3 | 25 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-26.3-Java25.jar) |
| 26.2 | 25 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-26.2-Java25.jar) |
| 26.1.2 | 25 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-26.1.2-Java25.jar) |
| 26.1.1 | 25 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-26.1.1-Java25.jar) |
| 26.1 | 25 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-26.1-Java25.jar) |
| 1.21.11 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.21.11-Java21.jar) |
| 1.21.10 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.21.10-Java21.jar) |
| 1.21.9 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.21.9-Java21.jar) |
| 1.21.8 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.21.8-Java21.jar) |
| 1.21.7 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.21.7-Java21.jar) |
| 1.21.6 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.21.6-Java21.jar) |
| 1.21.5 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.21.5-Java21.jar) |
| 1.21.4 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.21.4-Java21.jar) |
| 1.21.3 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.21.3-Java21.jar) |
| 1.21.2 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.21.2-Java21.jar) |
| 1.21.1 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.21.1-Java21.jar) |
| 1.21 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.21-Java21.jar) |
| 1.20.6 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.20.6-Java21.jar) |
| 1.20.5 | 21 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.20.5-Java21.jar) |
| 1.20.4 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.20.4-Java17.jar) |
| 1.20.3 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.20.3-Java17.jar) |
| 1.20.2 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.20.2-Java17.jar) |
| 1.20.1 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.20.1-Java17.jar) |
| 1.20 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.20-Java17.jar) |
| 1.19.4 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.19.4-Java17.jar) |
| 1.19.3 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.19.3-Java17.jar) |
| 1.19.2 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.19.2-Java17.jar) |
| 1.19.1 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.19.1-Java17.jar) |
| 1.19 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.19-Java17.jar) |
| 1.18.2 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.18.2-Java17.jar) |
| 1.18.1 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.18.1-Java17.jar) |
| 1.18 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.18-Java17.jar) |
| 1.17.1 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.17.1-Java17.jar) |
| 1.16.5 | 17 | [JAR indir](https://github.com/Vaosele/vaoselenw-plugins/releases/download/vaokaos-1.0.0/VaoKaos-1.0.0-MC-1.16.5-Java17.jar) |

Bu depo dağıtım dosyalarını ve kurulum bilgilerini içerir.
