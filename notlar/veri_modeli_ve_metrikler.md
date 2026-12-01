# Veri Modeli ve Metrik Notları

Bu dosya, raporun arka planındaki veri tablolarını, ölçü mantığını ve dikkat edilmesi gereken birimleri özetler.

## 1. Veri Modeli Tabloları
- **Fact_Arms_Transfers:** Alıcı ülke (`Recipient`), durum (`status`) ve TIV bazlı sipariş/teslimat/kalan iş yükü alanlarını içerir.
- **Fact_Milex:** Ülke ve yıl bazlı savunma harcaması verilerini tutar (`Milex_Current_M_USD`).
- **Fact_TIM_Sector:** Türkiye savunma ve havacılık ihracat verilerini barındırır (`Ihracat_Bin_USD`).
- **Dim_Country:** Ülke bazlı filtreleme ve görselleştirme için boyut tablosu.
- **Dim_Year:** Yıl bazlı filtreleme için boyut tablosu.

## 2. Kritik Metrik Kuralları
- **TIV Birimi:** *Trend-Indicator Value* askeri sistemlerin kapasite ve transfer hacmini ölçen karşılaştırmalı bir endekstir; doğrudan dolar veya para birimi değildir.
- **Kalan İş Yükü TIV:** Teslim edilen TIV değerinin toplam sipariş TIV değerini aştığı kayıt/kırılımlarda negatif sonuç üretmemesi için `0` alt sınır mantığıyla ele alınır.
- **TİM İhracat Göstergesi:** Türkiye genel sektörel ihracatını (ör. 2026 Ocak–Ekim döneminde `$8,05 B`) gösterir; ülke ve yıl filtrelerinden bağımsız çalışır.
