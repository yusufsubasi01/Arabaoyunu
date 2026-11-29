# Yapay Zekaya Verilen Promptlar (Geliştirme Günlüğü)

Bu dosya, projede yapay zekaya (Claude) **gerçekten verilen** promptları ve her birinin sonucunu kaydeder. Her yeni prompt verildikçe, o gün buraya eklenir. Tam metinler için sohbetin ekran görüntüleri `ekran-goruntuleri/prompt-sohbet/` klasörüne konur.

## 29 Kasım 2026 — Prompt 1: İlk üretim (v1.0.0 temeli)

Ödev ekranının görseliyle birlikte gönderildi:

> Kankam bana bir 3d araba park oyunu yapmamız lazım bu oyun Dr. Parking gibi olmalı ama birebir aynısı olmamalı ve hocanın şartlarına uygun olmalı

**Sonuç:** Tek dosyalık WebGL 3D park oyunu (10 seviye, fizik, çarpışma/hasar, yıldız, ses, Hakkında ekranı), uygulama ikonu, mağaza görseli, README ve bu günlük şablonu.

## 29 Kasım 2026 — Prompt 2: Genişletme isteği

"Hakkında" ekranının görüntüsü gönderilerek şu değişiklikler istendi (özet; tam metin için sohbetin ekran görüntüsünü ekle):

- Seviye sayısı 10'dan 50–100'e çıkarılsın.
- Hakkında ekran görüntüsü, gönderilen görüntüyle değiştirilsin.
- Bölüm geçtikçe coin kazanılsın; coinlerle mağazadan farklı arabalar alınabilsin.
- Çarpma sesi daha yumuşak (ama duyulur) olsun.

**Sonuç:**
- 100 seviye: ilk 10 elle tasarlandı, 11–100 arası 5 şablonlu üretici ile oluşturuldu. 10 farklı dünya/tema var. Her seviyenin çözülebilirliği bir rota arama testiyle doğrulandı.
- Coin sistemi (seviye + yıldız + bonus) ve 8 arabalı mağaza. Her arabanın hızı, hızlanması ve manevrası farklı.
- Çarpma sesi, düşük frekanslı yumuşak bir "tok" sese çevrildi.
- Hakkında görüntüsü `ekran-goruntuleri/03-hakkinda.png` olarak değiştirildi. Not: bu görüntü oyunun ilk sürümünden. Bu sürümde "100 seviye" ve "mağaza" yazıyor; yayın öncesi telefondan yeniden alınmalı.

## Sonraki promptlar (gerçekleştikçe doldur)

Her satıra tarihi, verdiğin promptu ve sonucu yaz. Boş satırları, o promptu gerçekten vermeden doldurma.

### Test ve hata düzeltme (telefonda denedikten sonra)
- [ ] Tarih: ____  Prompt: ____  Sonuç: ____

### Yayın hazırlığı (mağaza metni, ikon, gizlilik politikası)
- [ ] Tarih: ____  Prompt: ____  Sonuç: ____

### v1.1.0 güncellemesi
- [ ] Tarih: ____  Prompt: ____  Sonuç: ____

### v1.2.0 güncellemesi
- [ ] Tarih: ____  Prompt: ____  Sonuç: ____

### v1.3.0 güncellemesi
- [ ] Tarih: ____  Prompt: ____  Sonuç: ____
