# Ödev 2 — House Prices Advanced Regression

**Öğrenci:** Tarık Ferit Ünal  
**Öğrenci No:** 2415501026  
**Ders:** İleri Python Programlama  

## Kaggle Notebook
https://www.kaggle.com/code/tarkferitnal/housingprices-odev2

## Veri Seti
[House Prices - Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques)

- `train.csv` — 1460 satır, 81 sütun (SalePrice mevcut)
- `test.csv` — 1459 satır, 80 sütun (SalePrice yok)

## Hedef
`SalePrice` — Ames, Iowa'daki konutların satış fiyatı (ABD doları)

## Yapılan Analizler

| Bölüm | İçerik |
|---|---|
| 1. Veri Ön İnceleme | Boyut, tip, sayısal/kategorik özet |
| 2. Missing Value Analizi | "Özellik yok" ve gerçek eksik ayrımı, doldurma stratejileri |
| 3. Outlier Analizi | IQR raporu, 2 hatalı satır silindi |
| 4. Görselleştirme | Histogram, korelasyon, kalite-fiyat, mahalle-fiyat grafikleri |
| 5. Feature Engineering | 8 yeni feature (TotalSF, QualArea, TotalBath vb.) |
| 6. XGBoost Modeli | log1p hedef, RMSE: 20,039 $, R²: 0.9273 |
| 7. Feature Müdahalesi | 2 müdahale, önce/sonra karşılaştırması |

## Sonuçlar

| Model | Özellik Sayısı | RMSE | R² |
|---|---:|---:|---:|
| İlk model | 87 | 20,039 $ | 0.9273 |
| Müdahale sonrası | 85 | 20,698 $ | 0.9224 |

İlk model seçildi.

## Dosyalar
- `2415501026_HousePrices.ipynb` — ana notebook
- `submission.csv` — test seti tahminleri (1459 satır)
