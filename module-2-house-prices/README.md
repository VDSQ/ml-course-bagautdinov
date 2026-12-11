# Module 2 - House Prices: предобработка и регрессия

**Автор:** Багаутдинов Владимир, группа АСОиУбз-23-1  
**Дата обучения и сдачи:** 15-12-2026  

## Результаты на тестовой выборке

| Модель | RMSE (log) | MAE (log) | R² | RMSE ($) | MAE ($) | Время обучения |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **ElasticNet (Лучшая)** | **0.1237** | **0.0819** | **0.9092** | **$19 807** | **$13 968** | 0.0135 сек |
| **Lasso** | 0.1248 | 0.0826 | 0.9076 | $19 856 | $14 077 | 0.0132 сек |
| **Ridge** | 0.1311 | 0.0885 | 0.8981 | $21 812 | $15 155 | 0.0031 сек |
| **Linear Regression** | 0.1322 | 0.0913 | 0.8964 | $22 344 | $15 612 | 0.0105 сек |

## Быстрый старт (загрузка модели из репозитория)

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/VDSQ/ml-course-bagautdinov/main/module-2-house-prices"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/enet_model.pkl").content))
scaler = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/scaler.pkl").content))
feature_cols = requests.get(f"{BASE_URL}/models/feature_cols.json").json()
