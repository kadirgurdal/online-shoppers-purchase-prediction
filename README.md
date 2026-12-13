[English](README.en.md)

# E-Ticaret Ziyaretçilerinin Satın Alma Davranışı Tahmini

E-ticaret sitesindeki kullanıcı oturum verilerine bakarak ziyaretçinin satın alma yapıp yapmayacağını (`Revenue`: `0` satın almadı, `1` satın aldı) tahmin etmeye yönelik Python sınıflandırma projesi.

## Dosyalar

- `online_shoppers_projesi.ipynb`: Veri hazırlama, özellik işleme, model eğitimi, grafikler ve değerlendirme çıktılarının tamamı
- `online_shoppers_intention.csv`: Çalışmada kullanılan veri seti

## Veri Seti

UCI / Kaggle üzerindeki [Online Shoppers Purchasing Intention Dataset](https://www.kaggle.com/datasets/imakash3011/online-shoppers-purchasing-intention-dataset) (Sakar ve Kastro, 2018) veri setini kullandım.

- Orijinal boyut: 12.330 satır, 18 sütun
- Tekrar eden 125 kayıt çıkarıldıktan sonra: 12.205 gözlem, 0 eksik değer
- Satın alma oranı yaklaşık %15.6 (sınıf dengesizliği mevcut)

## Yapılan İşlemler

Python üzerinde `pandas`, `numpy`, `scikit-learn`, `xgboost` ve `matplotlib` kütüphanelerini kullandım:

- Tekrar eden satırların temizlenmesi ve ikili değişkenlerin (`Revenue`, `Weekend`) 0/1 formatına çevrilmesi
- `ColumnTransformer` ve `Pipeline` ile sayısal değişkenlere `StandardScaler`, kategorik değişkenlere `OneHotEncoder` uygulanması
- `StratifiedKFold` ve `GridSearchCV` ile hiperparametre arama ve çapraz doğrulama (CV)
- 4 yaklaşımın aynı test seti üzerinde karşılaştırılması: Çoğunluk Referansı (Baseline), Lojistik Regresyon, Random Forest ve XGBoost
- Hata matrisi (Confusion Matrix), ROC / Precision-Recall eğrileri ve permütasyon tabanlı değişken önemi analizi

## Test Seti Sonuçları

Satın almalar azınlıkta olduğu için tek başına doğruluk (Accuracy) yerine F1, Recall, ROC-AUC ve Average Precision (PR-AUC) değerlerine baktım:

| Model | Doğruluk | Kesinlik | Duyarlılık | F1 Skoru | ROC-AUC | PR-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Çoğunluk Referansı | 0.8435 | 0.0000 | 0.0000 | 0.0000 | 0.5000 | 0.1565 |
| Lojistik Regresyon | 0.6440 | 0.2760 | 0.7853 | 0.4084 | 0.7583 | 0.3339 |
| Random Forest | 0.7120 | 0.3078 | 0.6728 | 0.4224 | 0.7836 | 0.3621 |
| XGBoost | 0.6907 | 0.3014 | 0.7408 | 0.4285 | 0.7899 | 0.3770 |

- Eğitim çapraz doğrulama (CV F1) sonucuna göre seçilen model **Random Forest**, test setinde en yüksek F1 (0.4285) ve ROC-AUC (0.7899) değerine ulaşan model ise **XGBoost** oldu.
- Permütasyon önem analizinde satın alma tahminini en çok etkileyen değişkenler `ExitRates`, `Month`, `ProductRelated_Duration`, `VisitorType` ve `BounceRates` olarak öne çıktı.

## Çalıştırma

1. `online_shoppers_projesi.ipynb` ve `online_shoppers_intention.csv` dosyalarının aynı klasörde olduğundan emin olun.
2. Gerekli paketler kurulu değilse:
   ```bash
   pip install pandas numpy scikit-learn xgboost matplotlib
   ```
3. Defteri Jupyter Notebook veya VS Code ile açıp hücreleri sırayla çalıştırın.
