# Türkiye'de Kadın Cinayetleri (2008-2026)

[anitsayac.com](http://anitsayac.com/) kaynağından derlenen **5.798 vaka** üzerinden Türkiye'deki kadın cinayetlerini inceleyen uçtan uca bir veri bilimi projesi: veriyi çekmekten başlayıp temizleme, keşifsel analiz, görselleştirme ve zaman serisi modellemesine kadar tüm adımlar kodla birlikte paylaşılmıştır.

**Veri kapsamı:** Eylül 2001 – 25 Ağustos 2026 (analizler ağırlıklı olarak 2008-2026 dönemine odaklanır; 2001-2007 arası kayıtlar seyrektir).

### Bu repoda ne var?

| İçerik | Ayrıntı |
|---|---|
| **Veri seti** | Ham (`veriler.csv`) ve temizlenmiş (`temizlenmis_veriler.csv`) hâlleriyle 5.798 vaka; 26 sütun, her ham alanın yanında normalize edilmiş `_clean` karşılığı |
| **Kod** | 4 Jupyter notebook: artımlı web scraping, kural tabanlı temizleme, görselleştirme ve tahmin modeli |
| **Görseller** | 11 grafik: yıllık trend, yıl × ay ısı haritası, fail kategorisi, nüfusa normalize il oranları, Türkiye choropleth haritası |
| **Model** | SARIMAX / auto_arima / ETS karşılaştırması, artık diagnostikleri ve 2026 tahmininin gerçekleşen verilerle doğrulanması |
| **Belgeleme** | Veri sözlüğü, sınıflandırma kalitesi raporu, etik kullanım notu ve bilinen sınırlamalar |

Veri seti tek başına da kullanılabilir: temizlenmiş dosyada şehir, fail–mağdur ilişkisi, öldürülme şekli, neden ve failin adli durumu standartlaştırılmış kategoriler hâlindedir.

---

## Öne Çıkan Bulgular

### 1. Failin kimliği: şiddet çoğunlukla evin içinden geliyor

Failin mağdurla ilişkisi bilinen 4.722 vakada:

| Fail kategorisi | Vaka | Pay |
|---|---:|---:|
| **Eş / Partner** (koca, eski koca, sevgili, eski sevgili, nişanlı) | 2.988 | **%63,3** |
| Aile üyesi (çekirdek aile) | 764 | %16,2 |
| Tanıdık çevre | 553 | %11,7 |
| Aile üyesi (geniş aile) | 250 | %5,3 |
| Tanımadık / yabancı | 167 | %3,5 |

Popüler "sokaktaki yabancı saldırgan" algısının aksine, vakaların yalnızca **%3,5'i** mağdurun tanımadığı biri tarafından işlenmiştir.

<img src="03-gorsellestirme/figures/06_killer_category.png" width="700">

> **Yüzdeler neden tabloyla grafikte farklı?** Yukarıdaki tablo, failin kim olduğunun **bilindiği 4.722 vaka** üzerinden hesaplanmıştır (ör. Tanımadık/Yabancı: 167/4.722 = %3,5). Grafik ise **5.798 kaydın tamamı** üzerinden hesaplar; failin bilinmediği 1.052 vaka da paydaya dahil olduğu için oranlar daha düşük çıkar (167/5.798 = %2,9). İkisi de doğrudur, yalnızca paydaları farklıdır. Metindeki karşılaştırmalarda, failin bilinmemesi bir kategori olmadığı için **bilinen vakalar** paydası tercih edilmiştir.

### 2. Ayrılık, riski azaltmıyor

Eş/partner kategorisindeki vakaların **%17,8'inde** fail *eski* partnerdir (eski koca, eski sevgili). Ayrılma/boşanma süreci, riskin bittiği değil kritikleştiği bir dönem olabilir.

### 3. Yıllık trend

Yıllık vaka sayısı 2008'de 68 iken 2024 ve 2025'te 457'şer vakaya ulaşmıştır. Son yıllarda seviye yüksek bir platoda seyretmektedir.

> **2026 kısmi bir yıldır** (veri 25 Ağustos 2026'ya kadardır). Grafikteki son noktanın düşük görünmesi bir azalma değil, yılın henüz tamamlanmamış olmasıdır.

<img src="03-gorsellestirme/figures/01_year_trend.png" width="700">

### 4. Coğrafya: ham sayı ≠ risk

Ham sayılarda İstanbul, İzmir, Antalya, Ankara başı çeker — ancak bu büyük ölçüde nüfus büyüklüğünü yansıtır. TÜİK ADNKS 2025 nüfuslarıyla normalize edildiğinde sıralama belirgin biçimde değişir.

<img src="03-gorsellestirme/figures/11_turkey_choropleth.png" width="700">
<img src="03-gorsellestirme/figures/10_city_rate_per_100k.png" width="480">

### 5. Diğer bulgular

- **Öldürülme şekli:** Yöntemi bilinen vakaların %52,0'ı ateşli silah, %27,7'si kesici alet — ikisi birlikte yaklaşık %80.
- **Koruma talebi:** Durumu bilinen vakaların yalnızca **%4,1'inde** resmi koruma talebi/kararı kaydı vardır. Bunun "talep edilmediği" mi yoksa "kayda geçmediği" mi anlamına geldiği bu veriyle ayırt edilemez.

### 6. Tahmin modeli 2026'yı sistematik olarak yüksek tahmin etti

SARIMAX(1,1,1)×(1,1,1,12) modeli **yalnızca 2008-2025 verisiyle** eğitilip 2026 için tahmin üretti; ardından modelin hiç görmediği gerçek 2026 verileriyle karşılaştırıldı:

| Model | Backtest MAE | Backtest MAPE |
|---|---:|---:|
| **SARIMAX (elle seçilmiş)** | **8,16** | **%23,0** |
| ETS (Holt-Winters) | 8,32 | %24,0 |
| auto_arima | 8,82 | %25,7 |
| Baseline (mevsimsel ortalama) | 14,33 | %34,3 |

Artıklar beyaz gürültüdür (Ljung-Box p=0,56) — model yapısal olarak yeterlidir. Ancak 2026'nın tamamlanmış 7 ayında model **gerçekleşenden sistematik olarak yüksek** tahmin vermiştir (MAE 11,2). Bunun nedeni, modelin geçmiş yıllardaki yükseliş eğilimini geleceğe uzatması, gerçekte ise son yılların yüksek bir platoda seyretmesidir.

<img src="04-tahmin/forecast_vs_actual_2026.png" width="700">

---

## Klasör Yapısı ve Çalıştırma Sırası

```
01-webscraping/       anitsayac.com'dan veri çekme (artımlı)
02-veri-temizleme/    Temizleme, kategorileştirme, kalite raporu
03-gorsellestirme/    11 grafik (Türkiye il haritası dahil)
04-tahmin/            SARIMAX / auto_arima / ETS karşılaştırması
```

Notebook'lar bu sırayla çalıştırılmalıdır (her biri bir öncekinin çıktısını okur):

1. **`01-webscraping/Kadin_Cinayetleri_Webscraping.ipynb`** → `veriler.csv`
   *Artımlı çalışır:* `SourceID` sütunu sayesinde yalnızca yeni vakaları çeker. İlk çalıştırma ~60-70 dk, sonrakiler birkaç dakika.
2. **`02-veri-temizleme/Data Cleaning.ipynb`** → `temizlenmis_veriler.csv`
   Son hücrede otomatik veri kalitesi raporu üretir.
3. **`03-gorsellestirme/Data visualization.ipynb`** → `figures/01-11_*.png`
4. **`04-tahmin/Prediction.ipynb`** → `forecast_2026_monthly_report.csv`, model karşılaştırması, artık diagnostikleri

Tüm yollar **göreli**dir; notebook'lar kendi klasörlerinden çalıştırıldığı sürece herhangi bir bilgisayarda çalışır.

## Kurulum

```bash
pip install -r requirements.txt
```

`03-gorsellestirme/geo/tr-cities-utf8.json` (il sınırları) choropleth harita için gereklidir. Kaynak: [cihadturhan/tr-geojson](https://github.com/cihadturhan/tr-geojson) (OpenStreetMap türevi, ODbL).

## Veri Sözlüğü (özet)

Temizlenmiş veri setinde her ham alan korunur, yanına normalize edilmiş `_clean` sütunu eklenir:

| Sütun | Açıklama |
|---|---|
| `Age_numeric` / `Age_category` | Sayısal yaş (yalnızca ~100 kayıtta mevcut) / Reşit–Reşit Değil–Bilinmiyor |
| `City_clean` | 81 il + ilçe→il eşlemesiyle standartlaştırılmış |
| `Date_parsed`, `Year`, `Month`, `Weekday` | Tarihten türetilmiş alanlar |
| `Why_clean` | Birincil neden (19 kategori) |
| `Killer_clean` / `Killer_category` | Spesifik ilişki (~40) / geniş grup (6) |
| `Killer_is_ex_partner` | Fail "eski" partner mi |
| `Killingway_clean` | Birincil öldürülme yöntemi (15 kategori) |
| `StatusofKiller_clean` | Failin durumu (10 kategori) |
| `*_multi` | Kaynakta birden fazla değer belirtilmiş mi |

**Sınıflandırma kalitesi** (sınıflandırılamayan "Diğer" oranı): `City` %0,0 · `Killingway` %0,2 · `Killer` %0,4 · `StatusofKiller` %0,0 · `Why` %2,6.

## Veri Kaynağı ve Atıf

Tüm ham veri **anitsayac.com** ("Kadın Cinayetlerini Durduracağız Platformu" dijital anıtı) sitesinden toplanmıştır. Veriyi kamuya açık tutan platforma teşekkür ederiz. Bu proje, anitsayac.com ile resmi bağlantısı olmayan bağımsız bir analitik çalışmadır.

> **Neden sivil toplum verisi?** TÜİK, Türkiye'de "kadın cinayeti" (femicide) kategorisinde vaka bazlı resmi bir veri seti yayınlamamaktadır. Mevcut olan, İçişleri Bakanlığı'nın yıllık toplam "kasten öldürme" rakamlarıdır ve fail-mağdur ilişkisini içermez. Bu boşluk, sivil toplum kaynaklı veri setlerini bu alandaki temel kaynak haline getirmektedir.


## Etik Not

Veri setinde, kaynak haber sitelerinde kamuya açık olarak yayınlanmış **gerçek kurban isimleri** bulunmaktadır (`Name` sütunu).

Buna karşılık, **istatistiksel analizlerin hiçbirinde isim kullanılmamaktadır**; tüm bulgular toplulaştırılmış kategoriler üzerinden üretilir. Bu projeyi kullanırken:

- **Akademik yayında** isim göstermekten kaçının — istatistiksel analiz için isim gerekmez, `Name` sütununu çıkararak çalışabilirsiniz.
- Mağdurlara ve yakınlarına saygılı bir dil kullanın; bulguları tekil hikâyeler değil, sistemik bir sorunun kanıtı olarak sunun.
- Failin de kişisel verisi olduğunu unutmayın; isim yerine ilişki kategorisi (`Killer_category`) kullanın bu projede zaten böyle yapılmıştır.
- Veriyi yeniden paylaşırken amaç sınırlılığını gözetin; ticari kullanımdan kaçının.

## Bilinen Sınırlamalar

- **Tek veri kaynağı.** Sistematik çapraz doğrulama yapılabilecek, yapılandırılmış/indirilebilir alternatif bir kaynak bulunmamaktadır (diğer platformlar yalnızca PDF rapor yayınlar).
- **Raporlama gecikmesi.** En güncel 1-2 ay kaynak sitede henüz tam işlenmemiş olabilir. `Prediction.ipynb` bunu otomatik tespit edip içinde bulunulan ayı karşılaştırma dışı bırakır.
- **Erişilemeyen kayıtlar.** Kaynak sitedeki 4 vaka sayfası (5.828 kaydın %0,07'si) sunucu tarafında sürekli bağlantı hatası verdiği için çekilememiştir.
- **Kural tabanlı temizleme.** Serbest metin alanları kök-kelime eşleştirmesiyle kategorize edilmiştir; alanlara göre %0-2,6 arası kayıt "Diğer" kategorisinde kalmıştır.
- **Yaş verisi.** Sayısal yaş yalnızca ~100 kayıtta mevcuttur; çoğu kayıt yalnızca "Reşit / Reşit Değil" bilgisi içerir.
- **Nedensellik yoktur.** Bu çalışma gözlemsel ve tanımlayıcıdır; hiçbir analiz nedensellik kanıtlamaz.
- **2026 kısmi yıldır.** Grafiklerdeki son yıl sütununun düşük görünmesi bir azalma değil, yılın henüz tamamlanmamış olmasıdır.

## Lisans

Kod [MIT Lisansı](LICENSE) altındadır. Veri anitsayac.com kaynaklıdır ve o platformun kendi koşullarına tabidir — lütfen kaynağa atıf yapın ve mağdurlara saygılı bir kullanım gözetin.
