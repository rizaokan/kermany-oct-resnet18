# Retinal OCT Görüntü Sınıflandırma (ResNet18)

Bu proje, **Kermany Retinal OCT (Optical Coherence Tomography)** veri setini kullanarak retina hastalıklarını derin öğrenme ile otomatik olarak sınıflandırmayı amaçlar. Model mimarisi olarak **ResNet18** kullanılmış ve eğitim süreci Google Colab (T4 GPU) ortamında gerçekleştirilmiştir.

## Proje Özeti

Retina hastalıklarının erken teşhisi, kalıcı görme kaybını önlemek açısından kritik öneme sahiptir. Bu çalışmada OCT taramaları 4 farklı klinik sınıfa ayrılmaktadır:

* **CNV:** Koroidal Neovaskülarizasyon (Choroidal Neovascularization)
* **DME:** Diyabetik Maküla Ödemi (Diabetic Macular Edema)
* **DRUSEN:** Yaşa Bağlı Maküla Dejenerasyonu (AMD) erken belirtisi
* **NORMAL:** Sağlıklı retina

## Veri Seti

Veri seti Kaggle üzerinden (`paultimothymooney/kermany2018`) `kagglehub` kütüphanesi ile indirilmiştir. Eğitim setindeki sınıf dağılımı şu şekildedir:

| Sınıf | Görüntü Sayısı (Train) |
| :--- | :---: |
| **CNV** | 37.205 |
| **NORMAL** | 26.315 |
| **DME** | 11.348 |
| **DRUSEN** | 8.616 |
| **Toplam** | **83.484** |

## Kullanılan Teknolojiler

* **Dil:** Python 3
* **Derin Öğrenme:** PyTorch / Torchvision
* **Model:** ResNet18 (Transfer Learning)
* **Veri İndirme:** `kagglehub`
* **Görselleştirme:** Matplotlib, Grad-CAM
* **Ortam:** Google Colab (NVIDIA T4 GPU)

## Kurulum ve Çalıştırma

1. Bu depoyu klonlayın veya `.ipynb` dosyasını doğrudan Google Colab'da açın:
   ```bash
   git clone [https://github.com/rizaokan/kermany-oct-resnet18.git](https://github.com/rizaokan/kermany-oct-resnet18.git)
