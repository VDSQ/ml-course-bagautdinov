# 📉 Module 3 — Customer Churn: Ансамблевые методы

**Автор:** Багаутдинов Владимир, группа АСОиУбз-23-1  
**Дата сдачи:** 15-12-2026  

## 📊 Результаты на тестовой выборке

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC | Время обучения |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Random Forest | 0.7622 | 0.5373 | 0.7513 | 0.6265 | 0.8383 | 0.288 сек |
| CatBoost | 0.7559 | 0.5279 | 0.7594 | 0.6228 | 0.8381 | 0.578 сек |
| LightGBM (Baseline) | 0.7601 | 0.5344 | 0.7487 | 0.6236 | 0.8379 | 0.079 сек |
| XGBoost | 0.7693 | 0.5514 | 0.7032 | 0.6181 | 0.8292 | 0.220 сек |
| **LightGBM (Optuna)** | **0.7438** | **0.5111** | **0.7995** | **0.6236** | **0.8460** | — |

## 🚀 Быстрый старт (загрузка модели из репозитория)

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/VDSQ/ml-course-bagautdinov/main/module-3-churn"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/best_model.pkl").content))
feature_cols = requests.get(f"{BASE_URL}/models/feature_cols.json").json()
