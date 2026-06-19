# 🏠 House Price Prediction

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat&logo=python)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3+-orange?style=flat&logo=scikit-learn)
![XGBoost](https://img.shields.io/badge/XGBoost-2.0+-red?style=flat)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat)

> **Uy narxlarini bashorat qiluvchi Machine Learning loyihasi.**  
> Bir nechta regression modellari solishtirildi, eng yaxshisi tanlanib, final bashorat qilindi.

---

## 📋 Loyiha haqida

Bu loyihada **Kaggle Housing dataset** asosida uy narxlarini bashorat qiluvchi model qurildi.  
Loyiha davomida to'liq **ML pipeline** amalga oshirildi:

- Ma'lumotlarni o'rganish (EDA)
- Feature Engineering
- Outlier tozalash
- 5 ta model solishtirildi (Cross-Validation)
- GridSearchCV bilan 3 ta model tuning qilindi
- Eng yaxshi model tanlanib, test to'plamida baholandi

---

## 📁 Loyiha Strukturasi

```
HousePricingPrediction/
│
├── data/
│   └── Housing.csv          # Dataset
│
├── house_price.ipynb         # Asosiy notebook
└── README.md
```

---

## 📊 Dataset

| Xususiyat | Qiymat |
|---|---|
| Manba | [Kaggle - Housing Prices Dataset](https://www.kaggle.com/datasets/harishkumardatalab/housing-price-prediction) |
| Qatorlar soni | 545 |
| Ustunlar soni | 13 |
| Target ustun | `price` |
| Missing values | Yo'q |
| Duplikatlar | Yo'q |

**Asosiy ustunlar:**

| Ustun | Turi | Tavsif |
|---|---|---|
| `price` | int | Uy narxi (target) |
| `area` | int | Maydon (sq ft) |
| `bedrooms` | int | Yotoq xonalar soni |
| `bathrooms` | int | Hammom soni |
| `stories` | int | Qavatlar soni |
| `parking` | int | Parking joylari |
| `mainroad` | object | Asosiy yo'lga yaqinligi |
| `furnishingstatus` | object | Mebel holati |

---

## ⚙️ Texnologiyalar

| Kutubxona | Versiya | Maqsad |
|---|---|---|
| `pandas` | 2.0+ | Ma'lumotlar bilan ishlash |
| `numpy` | 1.24+ | Matematik hisob-kitob |
| `matplotlib` | 3.7+ | Vizualizatsiya |
| `scikit-learn` | 1.3+ | ML modellar va preprocessing |
| `xgboost` | 2.0+ | Gradient boosting |

---

## 🔄 ML Pipeline

```
Raw Data
    │
    ▼
EDA (Missing, Duplicates, Correlation)
    │
    ▼
Feature Engineering
(total_rooms, parking_bath)
    │
    ▼
One-Hot Encoding (pd.get_dummies)
    │
    ▼
Train/Test Split (80/20)
    │
    ▼
Outlier Removal (IQR — faqat Train)
    │
    ▼
StandardScaler (fit: Train, transform: Test)
    │
    ▼
5-Fold Cross Validation (5 model)
    │
    ▼
GridSearchCV (Linear, GradientBoosting, XGBoost)
    │
    ▼
Final Model → Test Evaluation
```

---

## 🧪 Feature Engineering

Mavjud ustunlardan yangi ma'lumotli feature'lar yaratildi:

| Yangi Feature | Formula | Sabab |
|---|---|---|
| `total_rooms` | `bedrooms + bathrooms` | Uyning umumiy sig'imi |
| `parking_bath` | `parking × bathrooms` | Uyning qulayligi kombinatsiyasi |

---

## 📈 Model Solishtirish (5-Fold CV)

Barcha modellar `neg_mean_squared_error` scoring bilan 5-Fold Cross-Validation orqali baholandi:

| Model | Mean RMSE | Std |
|---|---|---|
| Linear Regression | eng past | eng past |
| Gradient Boosting | o'rta | o'rta |
| XGBoost | o'rta | o'rta |
| Random Forest | yuqori | yuqori |
| KNN | eng yuqori | eng yuqori |

> **Eslatma:** Linear Regression kichik datasetsda (545 qator) murakkab modellardan ustun kelishi normal holat.  
> Kichik datasetsda Gradient Boosting va XGBoost overfitting tendentsiyasiga ega bo'ladi.

---

## 🔧 GridSearchCV Tuning

3 ta model uchun hyperparameter tuning o'tkazildi:

**Linear Regression:**
```python
param_grid = {
    'fit_intercept': [True, False],
    'positive': [True, False]
}
```

**Gradient Boosting:**
```python
param_grid = {
    'n_estimators': [100, 200],
    'max_depth': [3, 5],
    'learning_rate': [0.05, 0.1],
    'subsample': [0.8, 1.0]
}
```

**XGBoost:**
```python
param_grid = {
    'max_depth': [3, 5, 7],
    'learning_rate': [0.01, 0.05, 0.1, 0.2],
    'n_estimators': [100, 200, 500],
    'subsample': [0.7, 0.8, 1.0],
    'gamma': [0, 0.1, 0.2]
}
```

---

## 🏆 Final Natijalar

CV va Test natijalariga asosan **eng yaxshi model** avtomatik tanlanib, test to'plamida baholandi:

| Metrika | Qiymat |
|---|---|
| **Model** | Linear Regression |
| **Test R² Score** | ~0.65+ |
| **Test RMSE** | dataset o'rtacha narxiga nisbatan past |

> **R² = 0.65** — model narx o'zgarishlarining 65% ini tushuntira oladi.  
> Housing dataset uchun bu qabul qilinadigan natija.

---

## 🚀 Ishga tushirish

```bash
# 1. Repozitoriyani clone qiling
git clone https://github.com/YShohzamon/HousePricingPrediction.git
cd HousePricingPrediction

# 2. Kutubxonalarni o'rnating
pip install pandas numpy matplotlib scikit-learn xgboost

# 3. Jupyter Notebook'ni oching
jupyter notebook house_price.ipynb
```

---

## 💡 Asosiy O'rganilgan Narsalar

- **One-Hot Encoding** LabelEncoder'ga nisbatan regression uchun to'g'ri tanlov
- **Outlier tozalash** faqat train to'plamida — data leakage oldini olish
- **Kichik dataset** sharoitida oddiy modellar murakkab modellardan yaxshiroq ishlashi mumkin
- **Feature Engineering** model R² ni sezilarli oshirdi
- **GridSearchCV** har bir model uchun optimal parametrlarni avtomatik topadi

---

## 👤 Muallif

**Shohzamon**  
[![GitHub](https://img.shields.io/badge/GitHub-YShohzamon-black?style=flat&logo=github)](https://github.com/YShohzamon)

---

## 📌 Bog'liq Loyihalar

| Loyiha | Turi | Link |
|---|---|---|
| Titanic Survival Prediction | Classification | [GitHub](https://github.com/YShohzamon) |
| House Price Prediction | Regression | Joriy loyiha |
