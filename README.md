# EuroSAT RGB – CNN ile Uydu Görüntüsü Sınıflandırma

Bu repo, **EuroSAT RGB** veri setindeki 10 arazi örtüsü sınıfını sınıflandıran iki CNN modelini karşılaştırır. Proje, derin öğrenme dersinde işlenen veri ayrımı, CNN katmanları, normalizasyon, optimizasyon, overfitting ve değerlendirme kavramlarını uygulamalı olarak gösterir.

## Proje özeti

| | Açıklama |
|---|---|
| Veri seti | EuroSAT RGB – 27.000 adet 64×64 RGB görüntü, 10 sınıf |
| Ayrım | 18.900 eğitim (%70), 4.050 validation (%15), 4.050 test (%15) |
| Yöntem | Stratified split, `tf.data`, normalizasyon, CNN |
| Model A | Conv2D + MaxPooling + Flatten + Dense + Dropout |
| Model B | Data augmentation, BatchNorm, SeparableConv2D, SpatialDropout2D, AdamW |
| Kayıp | `sparse_categorical_crossentropy` |
| Metrikler | Accuracy, loss, classification report, confusion matrix |

## Önceki deneyden elde edilen sonuçlar

| Model | Test Accuracy | Test Loss | Parametre |
|---|---:|---:|---:|
| Temel CNN | **%83,23** | **0,5031** | 2.117.962 |
| Geliştirilmiş CNN | **%94,02** | **0,1778** | 159.722 |

> **Sonuçların kaynağı:** Bu değerler ilk çalıştırılan `Untitled0.ipynb` dosyasının kaydedilmiş çıktılarına dayanır. Temizlenen notebook bu ortamda yeniden eğitilmedi; yeniden çalıştırıldığında sonuçlar farklılaşabilir. Orijinal deneyde temel model test kümesinde ara aşamada da değerlendirilmişti; kodun temiz sürümü test aşamasını sona taşır.

Geliştirilmiş modelin daha yüksek performansına **tek bir bileşenin** neden olduğu sonucu çıkarılamaz; mimari, augmentasyon ve optimizasyon ayarları birlikte farklıdır.

## Görseller

**Veri örnekleri** (orijinal notebook çıktısı):

![EuroSAT sınıfları](figures/veri_ornekleri.png)

**Temel CNN eğitim eğrileri** (orijinal notebook çıktıları):

![Temel CNN doğruluk](figures/temel_cnn_accuracy.png)

![Temel CNN kayıp](figures/temel_cnn_loss.png)

**Test confusion matrix karşılaştırması** (orijinal notebook çıktıları):

| Temel CNN | Geliştirilmiş CNN |
|---|---|
| ![Temel CNN](figures/temel_cnn_confusion_matrix.png) | ![Geliştirilmiş CNN](figures/gelismis_cnn_confusion_matrix.png) |

## Çalıştırma

1. [`EuroSAT_CNN_GitHub.ipynb`](EuroSAT_CNN_GitHub.ipynb) dosyasını Google Colab'da açın.
2. İsterseniz GPU çalışma zamanı seçin. Özellikle gelişmiş CNN'in eğitimi CPU'da uzun sürebilir.
3. Hücreleri **yukarıdan aşağıya** çalıştırın. Veri seti açık kaynak URL üzerinden indirilir; depo içine eklenmemiştir.
4. İki modelin eğitimini bitirdikten sonra nihai test ve confusion matrix hücrelerini çalıştırın.

Yerel ortamda ihtiyaç duyulan Python paketleri için `pip install -r requirements.txt` kullanılabilir. Yerel çalıştırmada `wget` komutunun kurulu olması gerekir.

Eğitimde oluşan `.keras` dosyaları `artifacts/` içine kaydedilir ve `.gitignore` ile depo dışında tutulur.

## Temel kararların gerekçesi

- **Stratified %70/%15/%15:** Sınıf oranları korunarak ayrı eğitim, doğrulama ve test kümeleri elde edilir.
- **Conv2D:** Görsellerden özellik çıkarır; **MaxPooling** çözünürlüğü azaltır.
- **Flatten / Dense:** Özellikleri sınıflandırmada kullanır.
- **Dropout / SpatialDropout2D:** Overfitting'i azaltmaya yardımcı olabilir.
- **Adam / AdamW:** Gradyan temelli ağırlık güncelleme yöntemleridir.
- **EarlyStopping:** Validation loss iyileşmeyince eğitimi sonlandırır.
- **Test kümesi:** Model seçimi tamamlandıktan sonra kullanılmalıdır.

## Kaynaklar

- EuroSAT: https://github.com/phelber/EuroSAT
- Kullanılan RGB ZIP adresi: https://data.source.coop/opengeos/geoai/EuroSAT-RGB.zip

Bu sürüm, aynı çalışmadaki tekrarlı indirme, yeniden oluşturulan veri kümeleri, Google Drive'a bağlı kod ve yarım kalan ara deney hücrelerinin çıkarılmasıyla hazırlanmıştır.
