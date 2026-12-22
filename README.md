# confecto.de — 2017 Site Yedeği

`confecto.de` web sitesinin **23 Eylül 2017** tarihli yedeğinden (`backup-2017-09-23-confecto.de.rar`)
çıkarılmış, statik HTML arşividir.

## İçerik

Site, Media Fabric CMS üzerinde yayınlanıyordu ve HTTrack ile statik olarak arşivlenmişti.
Bu depoda yedekten çıkarılan sayfalar anlamlı dosya adlarına kavuşturulmuş ve iç bağlantılar
düzeltmiştir; site herhangi bir sunucu/PHP gerektirmeden, salt statik dosya olarak çalışır.

| Sayfa | Dosya |
|---|---|
| Ana Sayfa | `index.html` |
| Hakkımızda | `hakkimizda.html` |
| Hizmetler | `hizmetler.html` |
| Mecralar | `mecralar.html` |
| TV Spot | `tv-spot.html` |
| Referanslar | `referanslar.html` |
| Referanslar (kategori filtreleri) | `referanslar-<kategori>.html` (turizm, gida, egitim, mobilya, yardim-kurumlari, tekstil, insaat, saglik) |
| İletişim | `iletisim.html` |

- `eskiler/` — sitenin confecto.de öncesine ait çok daha eski sürümleri (Flash döneminden kalma)

## Dönüştürme Notları

- `index<hash>.html?sayfa=...` biçimindeki CMS çıktıları temiz dosya adlarına yeniden adlandırıldı
  ve tüm iç bağlantılar güncellendi.
- HTTrack artığı `index-2.html` / `index.php` bağlantıları `index.html`'e yönlendirildi.
- Ana sayfa ve bazı eski sürüm sayfaların menüsünde eksik olan **TV SPOT** ve **REFERANSLAR**
  menü öğeleri tamamlandı.
- Orijinalinde de bozuk olan `apple-icon.html` (404) bağlantıları kaldırıldı.
- Siteyle alakasız öğeler temizlendi:
  - Header'daki **Media Fabric** (CMS satıcısı) Facebook/Twitter ikonları kaldırıldı
  - Başlıklardaki ve footer'daki "Media Fabric" marka metinleri düzeltildi
  - Menüdeki şablon demo linkleri (yorum içindeki `index-version*`, "Dropdown Level" vb.) silindi
  - HTTrack "Mirrored from" yorumları temizlendi
  - Kullanılmayan 5 `timthumb` görseli ve bayat sayfa kopyaları (`eski/`),
    `_notes/`, boş `cgi-bin/` silindi
- **TimThumb önbelleği tamamen kaldırıldı:** Orijinal sitede `timthumb.php?src=...` script'i
  görselleri küçültüyordu; yedekte bu önbellek dosyaları `timthumb25ce.png` gibi anlamsız
  adlarla duruyordu. Her biri sorgu parametresindeki orijinal yoluna taşındı (ör.
  `timthumbdccf.png?src=images/kanallar/tgrt.png` → `images/kanallar/tgrt.png`) ve HTML
  referansları güncellendi. Orijinali diskte zaten var olan 29 önbellek dosyası silindi,
  105 dosya anlamlı adlarına kavuştu. Böylece güvenlik açığıyla ünlü TimThumb script'inden
  kalma tek bir dosya bile kalmadı.
- `eskiler/old/index.html` içindeki `setup.jpg` referansı yedekte hiç bulunmadığı için bozuk haliyle bırakıldı (Flash dönemi artığı).
- PHP iletişim formu (`iletisim.html`) statik arşivde çalışmaz; sadece form görünümü durur.
- Şablon (Media Fabric demo) bağlantıları HTML yorumu içinde durduğundan olduğu gibi bırakıldı.
- Harici video bağlantıları (YouTube/Vimeo) ve sosyal medya linkler aktiftir.

## Yerelde Çalıştırma

```sh
python3 -m http.server 8000
# http://localhost:8000
```
