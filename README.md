# Python-ETL-Data-Pipeline
Ham sipariş verilerini işleyen; veri temizleme (data cleaning), standardizasyon ve özellik mühendisliği (feature engineering) adımlarını içeren uçtan uca Python veri işleme hattı.
01_raw_data_generator.py (Veri Üretimi): - Analiz için gerekli olan ham sipariş verilerini (raw_orders.txt) programatik olarak oluşturur.

02_data_quality_control.py (Kalite Kontrol): - Veri setindeki eksik değerleri (null), tip hatalarını (sayısal olması gereken yerdeki metinler) ve kategori uyumsuzluklarını tespit eder.

03_data_cleaning_handler.py (Veri Temizleme): - Eksik müşteri bilgilerini "Bilinmiyor" olarak günceller.

Hatalı tutarları "0" değerine normalize eder.

Kategorileri büyük/küçük harf standardına getirir.

04_feature_engineering.py (Özellik Mühendisliği): - Sipariş Boyutlandırma: Sipariş tutarına göre "Büyük", "Orta" veya "Küçük" etiketlerini atar.

Hata Flagleme: "Status" sütunundaki hata durumlarını makine öğrenmesine hazır hale getirmek için binary (0/1) formatına dönüştürür.

---
*Bu çalışma, Büyük Veri Analizi eğitim sürecimin bir parçası olarak veri ön işleme yetkinliklerimi geliştirmek amacıyla kurgulanmıştır.*
