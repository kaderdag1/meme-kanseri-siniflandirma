# Meme Kanseri Tümörlerinin Makine Öğrenmesi ile Sınıflandırılması

[![Colab'da Aç](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/kaderdag1/meme-kanseri-siniflandirma/blob/main/meme_kanseri_siniflandirma.ipynb)

**Makine ve Derin Öğrenme Uygulamaları** eğitimi bitirme projesi.
Hücre çekirdeği ölçümlerinden (30 sayısal özellik) bir meme tümörünün **kötü huylu** mu **iyi huylu** mu olduğunu tahmin eden sınıflandırma modeli.

## Veri seti
- **Breast Cancer Wisconsin (Diagnostic)** – UCI Machine Learning Repository
  https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic (lisans: CC BY 4.0)
- 569 örnek (357 iyi huylu, 212 kötü huylu), 30 özellik, eksik değer yok.
- Veri scikit-learn içinde `load_breast_cancer()` ile hazır gelir; ayrıca indirme gerekmez.

## Yöntem
1. Veri keşfi: sınıf dağılımı, özellik dağılımları, korelasyon matrisi, kutu grafikleri
2. Ön işleme: eksik/tekrar/aykırı değer kontrolü, `StandardScaler`, %80/%20 tabakalı bölme
3. Modeller: Logistic Regression (temel model), Random Forest, SVM (RBF)
4. Eğitim: 5 katlı tabakalı çapraz doğrulama + `GridSearchCV` (F1 skoruna göre)
5. Değerlendirme: accuracy, precision, recall, F1, ROC-AUC, confusion matrix
6. Hata analizi ve karar eşiği ayarı

## Sonuçlar (test verisi, 114 örnek)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| **Logistic Regression** | **0.991** | 1.000 | **0.976** | **0.988** | **0.998** |
| Random Forest | 0.974 | 1.000 | 0.929 | 0.963 | 0.995 |
| SVM (RBF) | 0.974 | 1.000 | 0.929 | 0.963 | 0.993 |

En iyi model Logistic Regression: 42 kötü huylu tümörden yalnızca 1'ini kaçırdı, hiç yanlış alarm vermedi.
Karar eşiği 0.5'ten 0.2'ye indirildiğinde kaçırılan kanser sayısı 0'a iniyor (7 yanlış alarm karşılığında).

![Confusion matrix](grafikler/g5_confusion_matrix.png)
![Model karşılaştırma](grafikler/g6_model_karsilastirma.png)

## Dosyalar
| Dosya | Açıklama |
|---|---|
| `meme_kanseri_siniflandirma.ipynb` | Tüm kod, çıktılar ve yorumlar (çalıştırılmış hâli) |
| `grafikler/` | Rapordaki tüm grafikler ve sonuç tabloları (csv) |
| `rapor/` | Proje raporu (Word ve PDF) |
| `requirements.txt` | Gerekli Python kütüphaneleri |

## Çalıştırma
- **En kolay:** Yukarıdaki "Open in Colab" düğmesine tıklayın → *Çalışma zamanı → Tümünü çalıştır*.
- **Yerelde:** `pip install -r requirements.txt` ve `jupyter notebook meme_kanseri_siniflandirma.ipynb`

> Bu çalışma eğitim amaçlıdır; tıbbi tanı aracı değildir.
