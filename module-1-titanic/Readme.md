# 🚢 Module 1 — Titanic: EDA + бинарная классификация

**Автор:** Багаутдинов Владимир, группа АСОиУбз-23-1  
**Дата обучения и сдачи:** 2026-12-15

## 📊 Результаты на тестовой выборке

| Модель | Accuracy | Precision | Recall | F1-score | ROC-AUC | Время обучения |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** | 0.8045 | 0.7833 | 0.6812 | 0.7287 | 0.8486 | 0.0020 сек |
| **Decision Tree** | 0.7821 | 0.7419 | 0.6667 | 0.7023 | 0.8132 | 0.0017 сек |

## 🚀 Быстрый старт (загрузка модели из репозитория)

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/VDSQ/ml-course-bagautdinov/main/module-1-titanic"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/lr_model.pkl").content))
scaler = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/scaler.pkl").content))
