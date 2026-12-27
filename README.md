# 📊 Satış, Bütçe ve Stok Analizi — Power BI Dashboard

Bu proje, uçtan uca bir İş Zekâsı (BI) iş akışını sergilemek amacıyla **Power BI Desktop**, **Power Query** ve **DAX** kullanılarak geliştirilmiş etkileşimli bir satış, bütçe ve stok performans raporudur.

---

## 🎯 Projenin Amacı
Perakende satış verilerini bütçe hedefleri ve stok durumuyla birleştirerek yönetim ekibinin;
* Aylık ve yıllık bazda ciro, kâr ve kâr marjı performansını takip etmesini,
* Gerçekleşen satışların bütçe hedeflerine ulaşma oranını görmesini,
* Bölge, kanal ve yıl bazında dinamik filtreleme yapabilmesini,
* Kategori bazlı kârlılığı ve ürün bazlı mevcut stok seviyelerini analiz etmesini sağlar.

---

## 🗂️ Veri Modeli (Star Schema)
Veri seti, performanslı ve ölçeklenebilir bir **Yıldız Şeması (Star Schema)** yapısında modellenmiştir:

* **Fact Tabloları:** `Fact_Satislar`, `Fact_Butce`, `Fact_Stok`
* **Dimension (Boyut) Tabloları:** `Dim_Tarih`, `Dim_Musteriler`, `Dim_Urunler`, `Dim_Kategori`
* **Ölçü Tablosu:** Tüm DAX hesaplamaları düzenli bir yönetim için **`_Measures`** tablosunda toplanmıştır.
* **Zaman Zekâsı:** `Dim_Tarih` tablosu resmi *Tarih Tablosu* olarak işaretlenmiş; aktif (`Siparis_Tarihi`) ve pasif (`Teslim_Tarihi`) ilişkiler kurulmuştur.

---

## 🧮 Kullanılan Temel DAX Ölçüleri
* **Toplam Ciro** — Gerçekleşen toplam satış geliri
* **Toplam Maliyet** — `SUMX` ile satır bazlı adet × birim maliyet hesabı
* **Net Kar** — Toplam Ciro - Toplam Maliyet
* **Kar Marji %** — `DIVIDE` ile güvenli kârlılık oranı
* **Hedef Ciro** — `Fact_Butce` tablosundan gelen aylık bütçe hedefleri
* **Butce Gerceklesme %** — Gerçekleşen cironun hedefe oranı
* **Gecen Yil Ciro (LY)** — `SAMEPERIODLASTYEAR` ile geçen yılın aynı dönemi
* **Ciro Buyume % (YoY)** — Yıllık ciro büyüme yüzdesi

---

## 🖼️ Rapor Ekran Görüntüleri

### 1. Sayfa: Toplam Ciro ve Hedef Ciro (Genel Bakış)
KPI kartları (`Toplam Ciro`, `Net Kar`, `Kar Marji %`, `Butce Gerceklesme %`), aylık ciro vs. hedef çizgi-sütun grafiği ve etkileşimli `Yıl`, `Bölge`, `Kanal` dilimleyicileri.

![Toplam Ciro ve Hedef Ciro Dashboard](sayfa1.jpg)

### 2. Sayfa: Ürün & Stok Analizi
Kategori bazında `Toplam Ciro` ve `Net Kar` karşılaştırması (kümelenmiş çubuk grafik) ile ürün ve marka bazlı güncel stok durumu tablosu.

![Ürün ve Stok Analizi Dashboard](sayfa2.jpg)

---

## 🚀 Nasıl Kullanılır?
1. Depoda bulunan **`Satis_Butce_Stok_Raporu.pbix.pbix`** dosyasını indirin.
2. Dosyayı **Power BI Desktop** ile açarak tüm sayfaları, filtreleri ve veri modelini etkileşimli olarak inceleyin.

---

## 🛠️ Kullanılan Teknolojiler
* **Microsoft Power BI Desktop**
* **Power Query (M)** — Veri temizleme ve dönüştürme
* **DAX** — KPI ve zaman zekâsı hesaplamaları
