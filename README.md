# Python-ETL-Data-Pipeline
Ham sipariş verilerini işleyen; veri temizleme (data cleaning), standardizasyon ve özellik mühendisliği (feature engineering) adımlarını içeren uçtan uca Python veri işleme hattı.
# 🚀 Python ile Veri İşleme Hattı (ETL Pipeline)

Bu proje, gerçek dünya senaryolarında karşımıza çıkan "kirli" verilerin nasıl temizleneceğini ve analiz için nasıl anlamlı hale getirileceğini gösteren 4 aşamalı bir veri işleme hattıdır.

### 🛠 Proje Aşamaları

1. **Veri Oluşturma (`kod1`):** Simüle edilmiş ham veri seti (`raw_orders.txt`) oluşturulması.
2. **Veri Kalite Kontrolü (`kod2`):** Eksik verilerin, tip hatalarının ve standart dışı kategorilerin tespit edilmesi.
3. **Veri Temizleme (`kod3`):** - Eksik müşteri isimlerinin "Bilinmiyor" olarak atanması.
   - Sayısal olmayan tutarların normalize edilmesi.
   - Kategorilerin (Giyim, Elektronik vb.) standart formata getirilmesi.
4. **Özellik Mühendisliği - Feature Engineering (`kod4`):**
   - Tutar bazlı sipariş boyutlandırma (Büyük/Orta/Küçük).
   - Hata durumlarının binary (0/1) formatına dönüştürülmesi.

### 💻 Teknik Yetkinlikler
- **Dosya Yönetimi:** Python ile `.txt` okuma ve yazma işlemleri.
- **Veri Manipülasyonu:** String metodları, tip dönüşümleri ve liste yönetimi.
- **Mantıksal Akış:** Hata yönetimi ve koşullu veri işleme.

---
*Bu çalışma, Büyük Veri Analizi eğitim sürecimin bir parçası olarak veri ön işleme yetkinliklerimi geliştirmek amacıyla kurgulanmıştır.*
