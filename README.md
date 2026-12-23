# OpenCV ile Görüntü İşleme

**22 ders · Python · OpenCV · NumPy · YOLOv8 · ByteTrack**

Bu depoda görüntü işleme atölyesinde yaptığım uygulamaları bir araya getirdim. İlk derste bir görüntünün piksel boyutlarını okuyarak başladım. Son derste ise videodaki araçları takip ederek şerit yoğunluğunu inceledim.

[Deneyler](#deneyler) · [Dersler](#dersler) · [Kurulum](#kurulum)

## Deneyler

### Tuz ve biber gürültüsünü hangi filtre daha iyi temizledi?

![Gürültülü görüntü ile ortalama, Gauss ve medyan filtrelerinin sonuçları](gorseller/09-2.png)

[9. dersteki](_09_Ders.py) bu denemede **medyan filtresi** temiz görüntüye en yakın sonucu verdi. PSNR değeri medyanda **32,53 dB**, Gauss filtresinde 27,83 dB, ortalama filtresinde 27,77 dB çıktı. Aynı referans görüntü için daha yüksek PSNR, daha düşük piksel hatası anlamına geliyor.

<details>
<summary>Gürültü türü değişince sonuç da değişiyor mu?</summary>

![Gauss gürültüsü filtre karşılaştırması](gorseller/09-1.png)

Gauss gürültüsünde ortalama ve Gauss filtreleri arasındaki fark 1 dB’in altına indi.

</details>

### Aynı ortalama parlaklık, farklı kontrast

![Dört farklı pozlama ve kontrast örneğinin histogramları](gorseller/06-1.png)

[6. dersteki](_06_Ders.py) ortadaki iki görüntünün ortalama parlaklıkları neredeyse aynı (135,7 ve 135,6). Sağdakinde tonlar daha geniş bir aralığa yayıldığı için şekiller zeminden daha net ayrılıyor.

<details>
<summary>Kenar tespiti · Bulanıklaştırma, Sobel ve Canny</summary>

[11. ders](_11_ders.py) · Önce gürültünün oluşturduğu kenarları, ardından yatay ve dikey değişimleri karşılaştırdım. Son panelde eşikler yükseldikçe düşük kontrastlı şekillerin kenarları kayboluyor.

![Bulanıklaştırmanın kenar tespitine etkisi](gorseller/11-1.png)
![Sobel ile yönlü türevler](gorseller/11-2.png)
![Farklı Canny eşiklerinde kenarlar](gorseller/11-3.png)

</details>

<details>
<summary>Maske temizleme · Açma ve kapama</summary>

[13. derste](_13_Ders.py) açma işlemiyle küçük beyaz lekeleri temizledim. Ardından kapama işlemiyle şeklin içindeki boşlukları doldurdum.

![Morfolojik işlemlerden önce ve sonra maske](gorseller/13-1.png)

</details>

> Görseller ders kodlarının ürettiği test görüntülerinden alındı. Rastgele gürültü nedeniyle ölçümler her çalıştırmada değişebilir.

## Dersler


### Temel işlemler ve video

| Ders ve kod | Uygulama |
|---|---|
| [01 · Görüntü okuma ve çizim](_01_Ders.py) | Piksel boyutlarını ve renk kanallarını inceleyip şekiller çiziyorum. |
| [02 · Kamera akışı](_02_Ders.py) | Canlı görüntüyü yeniden boyutlandırıp aynalıyorum. |
| [03 · Bölgesel işlemler](_03_Ders.py) | Seçili alanı bulanıklaştırıyor, görüntüyü döndürüyor ve yakınlaştırıyorum. |
| [04 · Filigran](_04_Ders.py) | İki görüntüyü farklı ağırlıklarla birleştirip saydamlığı ayarlıyorum. |
| [05 · Kenarları videoya kaydetme](_05_Ders.py) | Canny ile bulduğum kenarları yeşil renkle vurgulayıp videoya kaydediyorum. |

### Histogram ve kontrast

| Ders ve kod | Uygulama |
|---|---|
| [06 · Histogram](_06_Ders.py) | Parlaklık dağılımını ortalama ve standart sapmayla yorumluyorum. |
| [07 · Kontrast iyileştirme](_07_Ders.py) | Kontrast germe, histogram eşitleme ve CLAHE sonuçlarını karşılaştırıyorum. |
| [08 · Canlı histogram](_08_Ders.py) | Video üzerinde kontrast yöntemleri arasında geçiş yapıyorum. |

### Filtreler ve kenarlar

| Ders ve kod | Uygulama |
|---|---|
| [09 · Gürültü giderme](_09_Ders.py) | Ortalama, Gauss ve medyan filtrelerini PSNR ile karşılaştırıyorum. |
| [10 · Canlı filtreleme](_10_ders.py) | Filtrelerin kare hızına ve keskinliğe etkisini ölçüyorum. |
| [11 · Sobel ve Canny](_11_ders.py) | Bulanıklaştırma ve eşik değerlerinin kenarları nasıl değiştirdiğini inceliyorum. |

### Eşikleme ve maskeler

| Ders ve kod | Uygulama |
|---|---|
| [12 · Eşikleme](_12_ders.py) | Sabit, Otsu ve adaptif eşikleme sonuçlarını karşılaştırıyorum. |
| [13 · Morfolojik işlemler](_13_Ders.py) | Açma ve kapama ile maskelerdeki lekeleri ve boşlukları temizliyorum. |
| [14 · Renk seçimi](_14_Ders.py) | HSV aralıklarını kaydırıcılarla değiştirip renk maskesi oluşturuyorum. |

### Konturlar ve takip

| Ders ve kod | Uygulama |
|---|---|
| [15 · Konturlar](_15_Ders.py) | Nesneleri alanlarına göre süzüp merkezlerini ve sınırlarını buluyorum. |
| [16 · Nesne takibi](_16_Ders.py) | Nesnelere kimlik atıyor, izlerini çiziyor ve çizgiden geçişlerini sayıyorum. |

### Arayüz ve gizlilik

| Ders ve kod | Uygulama |
|---|---|
| [17 · Masaüstü arayüzü](_17_Ders.py) | Fareyle çokgen bir bölge seçip görüntü ayarlarını değiştiriyorum. |
| [18 · Gizlilik için maskeleme](_18_Ders.py) | Yüzleri ve olası plaka bölgelerini bulanıklaştırıyor veya kapatıyorum. |

### Hareket analizi ve karar desteği

| Ders ve kod | Uygulama |
|---|---|
| [19 · Su yüzeyinde nesne tespiti](_19_Ders.py) | Renk ve hareket maskelerinin kesişimini inceliyorum. |
| [20 · Karar desteği](_20_ders.py) | Bölge ihlallerini izleyip ölçümleri JSON olarak kaydediyorum. |

### Derin öğrenme ve trafik

| Ders ve kod | Uygulama |
|---|---|
| [21 · YOLOv8 ile nesne tespiti](_21_ders.py) | Güven eşiğinin tespitlere etkisini ve model hızlarını karşılaştırıyorum. |
| [22 · Trafik analizi](_22_ders.py) | YOLOv8 ve ByteTrack ile şerit yoğunluğunu inceleyip raporluyorum. |

## Kurulum

Python 3 yüklü bir bilgisayarda deponun ana klasöründen başlayın.

```bash
python -m pip install numpy opencv-python
python _06_Ders.py
```

6. ders kendi test görüntüsünü oluşturur. Sonucu görmek için masaüstünde çalıştırın ve pencereyi kapatmak için bir tuşa basın.

- **7 ve 8. dersler** histogram işlevlerini aynı klasördeki `_06_Ders.py` dosyasından alır.
- **17. ders** için Tkinter ile birlikte `python -m pip install customtkinter pillow` gerekir.
- **21 ve 22. dersler** için `python -m pip install ultralytics` komutunu çalıştırın. İlk kullanımda model ağırlıklarının indirilmesi gerekebilir.
- Bazı uygulamalar kamera veya yerel dosya kullanır. Örneğin 1. ders `resim/renk2.gif`, 22. ders `veri/video/trafik.mp4` bekler. Bu dosyalar depoya dahil değil. Kendi dosyalarınızı ilgili konuma yerleştirin veya kod içindeki yolu değiştirin.
