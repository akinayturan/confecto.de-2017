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

- `eski/` — yedekten çıkan bayat kopyalar (eski TV Spot sürümleri, HTTrack'in kaydettiği 404 sayfası)
- `eskiler/` — sitenin confecto.de öncesine ait çok daha eski sürümleri (Flash döneminden kalma)

## Dönüştürme Notları

- `index<hash>.html?sayfa=...` biçimindeki CMS çıktıları temiz dosya adlarına yeniden adlandırıldı
  ve tüm iç bağlantılar güncellendi.
- HTTrack artığı `index-2.html` / `index.php` bağlantıları `index.html`'e yönlendirildi.
- Ana sayfa ve bazı eski sürüm sayfaların menüsünde eksik olan **TV SPOT** ve **REFERANSLAR**
  menü öğeleri tamamlandı.
- Orijinalinde de bozuk olan `apple-icon.html` (404) bağlantıları kaldırıldı.
- PHP iletişim formu (`iletisim.html`) statik arşivde çalışmaz; sadece form görünümü durur.
- Şablon (Media Fabric demo) bağlantıları HTML yorumu içinde durduğundan olduğu gibi bırakıldı.
- Harici video bağlantıları (YouTube/Vimeo) ve sosyal medya linkler aktiftir.

## Yerelde Çalıştırma

```sh
python3 -m http.server 8000
# http://localhost:8000
```
