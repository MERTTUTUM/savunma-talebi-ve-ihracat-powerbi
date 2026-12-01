# Savunma Sanayii Talep, Kalan TIV İş Yükü ve İhracat Takibi (Power BI)

<img width="973" height="566" alt="Çalışma1" src="https://github.com/user-attachments/assets/93cfba4b-e7c8-44b2-a80b-fb0ccbb6374a" /> <img width="977" height="470" alt="Veri Modeli" src="https://github.com/user-attachments/assets/5bfbe256-4bce-441e-93eb-11beb965d475" />
| Rapor Arayüzü (Dashboard) | Veri Modeli (Star Schema) |
| :---: | :---: |
| ![Dashboard](Görseller/Çalısma1.png) | ![Veri Modeli](Görseller/veri-modeli.png) |

Açık kaynaklı **SIPRI** (Askeri Harcamalar & Silah Transferleri) ve **TİM** (Sektörel İhracat) verilerini tek ekranda birleştiren etkileşimli **Power BI** raporu. Çalışma; küresel savunma talep ve teslimat dengesini, kalan iş yükünü, askeri bütçe eğilimlerini ve Türkiye'nin savunma/havacılık ihracat performansını birlikte incelemek için hazırlanmıştır.

## Rapor Neyi Anlatır?
* **Sipariş Hacmi ve Kalan TIV İş Yükü (`2,70 B`):** Alıcı ülkelere göre verilen siparişlerin teslimat durumunu ve henüz teslim edilmemiş kalan iş yükünü gösterir. Kalan sipariş iş yükü, teslimatların kayıtlı siparişi aştığı durumlarda negatif değer üretmeyecek alt sınır (`0`) mantığıyla hesaplanır.
* **Askeri Bütçe Eğilimleri (SIPRI Milex):** Ülkelerin savunma harcamalarının yıllar içindeki seyrini ortaya koyarak talep ve transfer hareketlerini bütçe dinamikleriyle birlikte okumayı sağlar.
* **Türkiye Savunma ve Havacılık İhracatı (TİM):** Savunma ve Havacılık sektörünün gerçekleşen ihracat değerini (`$8,05 B`, 2026 Ocak–Ekim dönemi) sunar. Bu gösterge ülke ve yıl dilimleyicilerinden bağımsız çalışan genel sektörel bir veridir.

## Veri Kaynakları ve Birim Ayrımı
* **TIV Birimi (İş / Kapasite Endeksi):** SIPRI transfer verisindeki *Trend-Indicator Value* (**TIV**) doğrudan dolar veya para birimi değildir; askeri sistemlerin kapasite ve transfer hacmini ölçen karşılaştırmalı bir endekstir. Türkçe arayüzde görünen `B` kısaltması **Bin** anlamına gelir; bu nedenle **Teslim Edilen TIV** ve **Kalan İş Yükü TIV** değerleri parasal tutar olarak değil, iş/kapasite hacmi olarak okunmalıdır.
* **TİM İhracat Verisi (Parasal Değer):** Savunma ve Havacılık ihracat kartı gerçek parasal ihracat tutarını (`$8,05 B`) gösterir ve endeks değerleriyle karıştırılmamalıdır.

## Power Query Veri Temizliği ve Veri Modelleme
* **Yerel Ayar ve Ondalık Düzeltmesi:** Ham CSV dosyasındaki İngilizce ondalık noktalarının (`.`) farklı yerel ayarla okunmasından kaynaklanan basamak kayması giderildi; TIV alanları İngilizce (ABD) yerel ayarıyla ondalık sayıya dönüştürülerek gerçek sipariş ve teslimat değerleri elde edildi.
* **Satır ve Karakter Temizliği:** Açıklama/meta satırları ayıklandı; belirsizlik (`?`) ve çoklu yıl (`;`) içeren alanlar raporlama yapısına uygun şekilde düzenlendi.
* **Kalan İş Yükü Hesabı:** Sipariş hacmi ile teslim edilen hacim arasındaki fark üzerinden negatif iş yükünü engelleyen koşul kurgulandı (`2,70 B` toplam kalan iş yükü).
* **Yıl Dilimleyicisi ve İlişki Kurulumu:** `Dim_Year[Yil]` ile `Fact_Arms_Transfers[Year of order]` arasında etkin ilişki kuruldu ve görsel etkileşimleri düzenlenerek yıl çubuğunun KPI kartlarını ve yığılmış çubuk grafiği birlikte filtrelemesi sağlandı.

## Raporu Nasıl Kullanmalı?
1. Üstteki **KPI kartlarından** sipariş hacmini, kalan iş yükünü (`2,70 B`), askeri harcama eğilimini ve gerçekleşen sektörel ihracatı (`$8,05 B`) inceleyin.
2. Sol alttaki **yığılmış çubuk grafikte** alıcı ülkelere göre teslim edilen hacim ile kalan iş yükünü karşılaştırın.
3. Alt kısımdaki **Yıl dilimleyicisini** hareket ettirerek seçilen dönemdeki bütçe ve transfer değişimlerini takip edebilirsiniz.

## Kaynakça ve Kullanım Notu

* **SIPRI (Stockholm International Peace Research Institute):** Küresel silah transferleri (*Arms Transfers Database*) ve askeri harcama (*Military Expenditure Database*) göstergeleri için kaynak alınmıştır (Erişim: 2026). Ham veri setleri repoda yeniden dağıtılmamakta olup güncel verilere [sipri.org](https://www.sipri.org) üzerinden erişilebilir.
* **TİM (Türkiye İhracatçılar Meclisi):** Savunma ve Havacılık sektörü ihracat göstergeleri için kaynak alınmıştır (Erişim: 2026). Güncel sektörel istatistiklere [tim.org.tr](https://tim.org.tr) üzerinden ulaşılabilir.

> **Not:** Bu çalışma, kamuya açık verilerin Power BI üzerinde modellenmesi ve görselleştirilmesi amacıyla hazırlanmış ticari olmayan kişisel bir portfolyo projesidir; ilgili kurumların resmi görüşlerini veya onayını temsil etmez.

