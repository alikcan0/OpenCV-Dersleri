# OpenCV-Dersleri

Bu depo, Python ve OpenCV kütüphanesi kullanılarak geliştirilen temel görüntü işleme ve bilgisayarla görü uygulamalarını içermektedir.

## Ders İçerikleri

* **`_01_Ders.py`** – Görüntü okuma (`imread`), temel geometrik şekil çizimi (`rectangle`, `circle`), görüntü boyut/kanal analizi (`shape`) ve ekranda gösterme (`imshow`)
* **`_02_Ders.py`** – Fonksiyonel yapıda görüntü okuma ve canlı kamera akışı yakalama, yeniden boyutlandırma ve aynalama (`VideoCapture`, `resize`, `flip`)
* **`_03_Ders.py`** – İlgi alanı (ROI) seçimi, bölge bulanıklaştırma (`GaussianBlur`), görüntü döndürme (`warpAffine`) ve dijital zoom uygulamaları
* **`_04_Ders.py`** – Görüntü aritmetiği (`cv2.add`, `cv2.subtract`) ve canlı kamera üzerinde dinamik parlaklık/saydamlık ayarlı filigran ekleme (`addWeighted`)
* **`_05_Ders.py`** – Gerçek zamanlı Canny kenar tespiti (`Canny`) ve işlenmiş kamera görüntüsünü `.mp4` formatında videoya kaydetme (`VideoWriter`)
* **`_06_Ders.py`** – Görüntü histogramı çizimi (`calcHist`), ortalama ve standart sapma ile pozlama/kontrast analizi
* **`_07_Ders.py`** – Kontrast iyileştirme yöntemlerinin (germe, `equalizeHist`, `CLAHE`) ve renkli görüntülerde LAB/BGR karşılaştırması
* **`_08_Ders.py`** – Canlı kamera/video üzerinden anlık histogram çizimi ve tuşlarla kontrast kipi değiştirme
* **`_09_Ders.py`** – Gaussian ve tuz-biber gürültüsü ekleme, ortalama/Gauss/medyan filtrelerinin `PSNR` ile karşılaştırılması
* **`_10_ders.py`** – Canlı görüntüde gürültü temizleme filtreleri (`blur`, `GaussianBlur`, `medianBlur`, `bilateralFilter`), FPS ve Laplacian keskinlik ölçümü
* **`_11_ders.py`** – Bulanıklaştırmanın kenar tespitine etkisi, `Sobel` yönlü türev ve farklı `Canny` eşik değerlerinin karşılaştırılması
* **`_12_ders.py`** – Canlı görüntüde sabit, `Otsu` ve adaptif eşikleme (`adaptiveThreshold`) yöntemlerinin karşılaştırılması
* **`_13_Ders.py`** – Maskeler üzerinde morfolojik işlemler (`erode`, `dilate`, `MORPH_OPEN`, `MORPH_CLOSE`) ile parça ve delik analizi
* **`_14_Ders.py`** – Trackbar ile HSV renk maskeleme (`inRange`), merkezden renk öğrenme ve morfolojik temizleme
* **`_15_Ders.py`** – Kontur bulma (`findContours`), alan filtresi, sınırlayıcı kutu (`boundingRect`) ve ağırlık merkezi (`moments`) tespiti
* **`_16_Ders.py`** – Merkez tabanlı nesne takibi (`MerkezIzleyici`), ID atama, yörünge izi çizimi ve çizgi geçiş sayacı (`CizgiSayaci`)
* **`_17_Ders.py`** – CustomTkinter ile görüntü işleme masaüstü arayüzü; video/kamera oynatma, fare ile çokgen ROI çizimi, parlaklık/kontrast ayarı ve kayıt alma
* **`_18_Ders.py`** – KVKK maskeleme uygulaması; Haar Cascade ile yüz, kontur analizi ile plaka adayı tespiti ve bulanıklaştırma/mozaik/kapatma yöntemleri
* **`_19_Ders.py`** – Su üstü hedef tespiti; `CLAHE` dengeleme, HSV su rengi öğrenme, `MOG2` arka plan çıkarma ve renk-hareket kesişim maskesi
* **`_20_ders.py`** – Otonom karar destek sistemi; hedef takibi, yönlendirme komutu üretimi, mesafe/hız kalibrasyonu, yasak bölge ihlal alarmı ve JSON telemetri kaydı
* **`_21_ders.py`** – `YOLOv8` ile canlı/resim/video üzerinden nesne tespiti, güven eşiği (confidence) deneyi ve model hız karşılaştırması
* **`_22_ders.py`** – `YOLOv8` ve `ByteTrack` ile gerçek zamanlı trafik/şerit yoğunluk analizi, kare atlama (frame skip) optimizasyonu ve JSON raporlama
