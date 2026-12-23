# Görüntü İşleme Dersleri

Bu depoda OpenCV ve NumPy kullanılarak görüntü işleme konuları örneklerle ele alınır. Dosyalar; temel görüntü işlemlerinden nesne tespiti ve gerçek zamanlı analiz uygulamalarına doğru ilerler.

## Ders Dosyaları

- **[1. Ders — Görüntünün Anatomisi](./_1_Ders.py):** Görüntüyü yükler, BGR renk kanallarını ayırır ve her kanalı görselleştirerek görüntünün renk yapısını açıklar.
- **[2. Ders — Görüntü ve Kamera](./_2_Ders.py):** Görüntü dosyası açma ve kameradan canlı görüntü alma işlemlerini gösterir. Yeniden boyutlandırma ve aynalama örnekleri içerir.
- **[3. Ders — ROI, Döndürme ve Yakınlaştırma](./_3_Ders.py):** Görüntünün seçilen bir bölgesini (ROI) işleme, bulanıklaştırma, döndürme ve dijital yakınlaştırma örneklerini sunar.
- **[4. Ders — Canlı Filigran](./_4_Ders.py):** Kamera veya videoya filigran ekler; parlaklık ve filigran saydamlığının ayarlanmasını ve görüntü karesi kaydetmeyi gösterir.
- **[5. Ders — Kenar Algılama ve Video Kaydı](./_5_Ders.py):** Canny yöntemiyle görüntüdeki kenarları belirginleştirir ve işlenmiş görüntüyü video dosyasına kaydeder.
- **[6. Ders — Histogram Analizi](./_6_Ders.py):** Gri tonlamalı görüntülerin histogramını oluşturur ve parlaklık/kontrast dağılımını incelemeye yardımcı olur. Sonraki derslerde kullanılan yardımcı fonksiyonlar da içerir.
- **[7. Ders — Kontrast İyileştirme](./_7_Ders.py):** Normalizasyon, histogram eşitleme ve CLAHE yöntemlerini karşılaştırır; renkli görüntülerde kontrast iyileştirme örneği sunar.
- **[8. Ders — Canlı Görüntü İyileştirme](./_8_Ders.py):** Kamera veya videoda farklı parlaklık ve kontrast iyileştirme yöntemlerini uygular ve histogramı canlı olarak gösterir.
- **[9. Ders — Gürültü ve Filtreler](./_9_Ders.py):** Görüntüye Gauss ve tuz-biber gürültüsü ekler; ortalama, Gauss ve medyan filtrelerini karşılaştırır. PSNR ölçümüyle sonuçları değerlendirir.
- **[10. Ders — Canlı Gürültü Temizleme](./_10_Ders.py):** Ortalama, Gauss, medyan ve bilateral filtreleri canlı görüntü üzerinde karşılaştırır. Filtre boyutunun görüntü keskinliğine etkisini de gösterir.
- **[11. Ders — Kenar Algılama](./_11_Ders.py):** Gürültülü görüntüde bulanıklaştırmanın kenar algılamaya etkisini inceler; Canny ve Sobel yöntemlerini farklı eşik değerleriyle karşılaştırır.
- **[12. Ders — Eşikleme Yöntemleri](./_12_Ders.py):** Sabit eşikleme, Otsu ve adaptif eşikleme yöntemlerini canlı görüntüde karşılaştırır. Eşikleme parametreleri klavye ile ayarlanabilir.
- **[13. Ders — Morfolojik İşlemler](./_13_Ders.py):** Aşındırma, genişletme, açma ve kapama işlemlerini örnek maske üzerinde gösterir; bu işlemlerin nesne ve delik yapısına etkisini karşılaştırır.
- **[14. Ders — Renk Maskesi ve Morfoloji](./_14_Ders.py):** HSV renk aralığını kaydırıcılarla ayarlayarak canlı görüntüde renk maskesi oluşturur. Görüntü merkezinden renk öğrenme ve maskeyi morfolojik işlemlerle temizleme özellikleri içerir.
- **[15. Ders — Kontur ile Nesne Bulma](./_15_Ders.py):** Eşikleme ve kontur analiziyle örnek sahnedeki nesneleri bulur; küçük konturları filtreleyerek tespitleri görüntü üzerinde gösterir.
- **[16. Ders — Nesne Takibi ve Çizgi Sayımı](./_16_Ders.py):** Nesneleri kareler arasında merkez noktalarına göre takip eder, kimliklerini korur ve belirlenen çizgiyi geçen nesneleri sayar. Test için yapay bir hareketli sahne de oluşturabilir.
- **[17. Ders — Görüntü İşleme Kontrol Paneli](./_17_Ders.py):** CustomTkinter arayüzü üzerinden video veya kamera görüntüsünü işler. Eşikleme ve kontur yöntemleriyle nesneleri bulur; kullanıcı tarafından çizilen bölgelerdeki nesneleri farklı renklerle gösterip sayar.
- **[18. Ders — Yüz ve Plaka Maskeleme](./_18_Ders.py):** Haar Cascade ile yüz tespiti yapar ve görüntüde plaka olabilecek bölgeleri arar. Bulunan bölgeleri bulanıklaştırma, mozaikleme veya kapatma yöntemleriyle maskeler.
- **[19. Ders — Su Üstü Hedef Tespiti](./_19_Ders.py):** Görüntüdeki su rengini HSV uzayında öğrenerek su dışındaki hedef adaylarını bulur. Renk ve hareket maskelerini kullanabilir; ufuk çizgisinin üzerindeki alanı ve parlama bölgelerini filtreler.
- **[20. Ders — Otonom Karar Destek Sistemi](./_20_Ders.py):** Su üstündeki hedefleri renk tabanlı yöntemlerle bulup takip eder. Hedefin konumuna göre yön komutu üretir, yasak bölge ihlalini işaretler ve telemetri verilerini JSON dosyasına kaydeder.
- **[21. Ders — YOLOv8 ile Trafik Tespiti](./_21_Ders.py):** YOLOv8 kullanarak görüntü, video veya kamera akışında trafikle ilgili nesneleri tespit eder. Güven eşiğini ayarlama ve `yolov8n.pt` ile `yolov8s.pt` modellerini karşılaştırma örnekleri içerir.
- **[22. Ders — Gerçek Zamanlı Yol Güvenliği Analizi](./_22_Ders.py):** YOLOv8 ve ByteTrack ile araçları tespit edip takip eder; şerit bölgelerine göre araç sayılarını ve trafik yoğunluğunu analiz eder. Analiz özetini JSON dosyasına kaydeder.

## Notlar

- 17. Ders'teki nesne tespiti derin öğrenme modeli kullanmaz; eşikleme, morfoloji ve kontur yöntemlerine dayanır.
- 18. Ders'teki plaka bulma, plaka olabilecek bölgeleri tahmin eder; plaka karakterlerini OCR ile okumaz. Anonimleştirme amacıyla kullanıldığında tespitleri kontrol etmek gerekir.
- 20. Ders'te gösterilen yön komutları, hız ve mesafe değerleri örnek karar destek çıktılarıdır; gerçek kullanım için kamera ve sahneye göre kalibrasyon gerekir.
