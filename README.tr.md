# OTGateway (Türkçe uyarlama)

OpenTherm destekli kombileri bir ESP32 kartıyla Wi-Fi üzerinden yöneten açık kaynak denetleyici.

Bu depo, Yurii'nin (Laxilef) geliştirdiği [Laxilef/OTGateway](https://github.com/Laxilef/OTGateway) projesinin çatalıdır. Yazılımın kendisi değiştirilmedi; web arayüzüne Türkçe dil seçeneği ve bu Türkçe belge eklendi. Özgün proje ve tüm emeği için teşekkürler.

![Pano](/assets/poster-1.png)

## Ne işe yarar?

Kombinin oda termostatı girişine bağlanan aç-kapa termostatlar kombiyi yalnızca çalıştırıp durdurur. OTGateway kombiyle OpenTherm protokolü üzerinden konuşur: tesisat suyu sıcaklığını kademesiz ayarlar, kombinin ölçtüğü değerleri okur ve hepsini bir web arayüzünde gösterir.

## Özellikler

- Kullanım sıcak suyu sıcaklığının ayarı
- Isıtma sıcaklığının ayarı
- Akıllı ısıtma modları:
  - PID (oda sıcaklığına göre)
  - Equitherm eğrileri (iç ortam ve dış hava sıcaklığına göre)
- Oda sıcaklığını hassas tutmak için histerezis ayarı
- Ek sensör bağlama: Dallas (1-Wire), NTC 10 kΩ, DHT11/DHT22, Bluetooth (BLE). İç ortam ve dış hava sıcaklığı ile boru ya da eşanjör sıcaklıkları izlenebilir.
- Acil durum modu: Wi-Fi, MQTT ya da sensör bağlantısı koptuğunda evin soğumasına izin vermez.
- Arızayı uzaktan sıfırlama (her kombide çalışmaz)
- Teşhis:
  - Cihazın ve OpenTherm bağlantısının durumu
  - Arıza ve teşhis durumu ile kodları
  - Isıtmanın ve sıcak suyun çalışıp çalışmadığı
  - Alev durumu ve modülasyon yüzdesi
  - Tesisat basıncı
  - Tesisat suyunun gidiş, dönüş ve ayar sıcaklığı
  - Kullanım sıcak suyu sıcaklığı
- MQTT üzerinden [Home Assistant](https://www.home-assistant.io/) bağlantısı

## Türkiye'de kullanırken

**Kombinizde OpenTherm var mı?** Kombinin kullanma ya da montaj kılavuzunda "OpenTherm", "OT" ya da "OT+" girişi arayın. Yalnızca aç-kapa oda termostatı girişi olan kombilerle bu proje çalışmaz. Bazı markalar kendi haberleşme protokolünü kullanır (örneğin eBUS ya da EMS); bunlar OpenTherm değildir. Kılavuzda açıkça OpenTherm yazmıyorsa kombiyi uyumlu saymayın. Denenmiş kombilerin listesi özgün projenin [Boilers](https://github.com/Laxilef/OTGateway/wiki/Boilers) sayfasındadır.

**Güvenlik ve garanti.** Kombinin bağlantı kutusunda 220 V şebeke gerilimi bulunur ve kombi gazlı bir cihazdır. Bağlantıyı enerji kesikken, yetkili servise ya da elektrikçiye yaptırın. Kombiye yetkisiz müdahale garantiyi etkileyebilir; önce garanti koşullarınıza bakın. Uygulama tamamen kendi sorumluluğunuzdadır.

**Parçalar.** ESP32 kartı ve sıcaklık sensörleri Türkiye'deki elektronik malzeme satıcılarında bulunur. ESP32 ile kombi arasına bir OpenTherm adaptör kartı gerekir; hazır alınabilir ya da üretim dosyalarıyla yaptırılabilir ([Adapters](https://github.com/Laxilef/OTGateway/wiki/Adapters)).

**Saat dilimi.** Türkiye yıl boyu UTC+3'tür. Sistem ayarlarındaki saat dilimi alanına POSIX biçiminde `<+03>-3` yazılabilir.

## Kurulum

Kurulum, donanım ve ayar belgeleri özgün projenin wiki sayfasındadır: [İngilizce](https://github.com/Laxilef/OTGateway/wiki) · [Rusça](https://github.com/Laxilef/OTGateway/wiki/Home.RU). Wiki henüz Türkçeye çevrilmedi.

Türkçe arayüz bu depodaki kaynak kodda bulunur. Özgün projenin yayımladığı hazır sürümlerde Türkçe yoktur; Türkçe arayüzü kullanmak için yazılımı ve dosya sistemini bu depodan derlemeniz gerekir ([kaynaktan derleme](https://github.com/Laxilef/OTGateway/wiki/Installation#build-from-source)). Arayüzde dil, sayfanın üstündeki dil kutusundan **TR** seçilerek değiştirilir.

Türkçe çeviri gerçek bir cihaz üzerinde henüz denenmedi. Bir yanlışlık ya da daha iyi bir karşılık görürseniz bu depoda konu (issue) açabilirsiniz.

## Bu çatalda değişenler

- 2026-12-07: `src_data/locales/tr.json` eklendi (web arayüzünün Türkçe çevirisi, 416 metin).
- 2026-12-07: Web arayüzü sayfalarındaki dil kutusuna **TR** seçeneği eklendi.
- 2026-12-07: Bu belge (`README.tr.md`) eklendi; `README.md` başına bu belgeye bağlantı kondu.

## Lisans

Özgün proje [GNU GPL v3.0](LICENSE) ile lisanslıdır; bu çatal da aynı lisansla dağıtılır. Telif hakkı özgün yazarlarına aittir.

Türkçe uyarlama: [Portföy Engineering](https://portfoyengineering.com.tr/acik-kaynak)
