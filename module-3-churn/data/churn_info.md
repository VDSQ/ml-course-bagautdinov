# Описание датасета Telco Customer Churn

**Источник:** Kaggle — Telco Customer Churn (`https://www.kaggle.com/datasets/blastchar/telco-customer-churn`)  
**Размер выборки:** 7 043 записи, 21 столбец (19 признаков + `customerID` + целевая переменная `Churn`).  
**Целевая переменная:** `Churn` (`Yes` — клиент ушёл, 1 869 записей / 26.5%; `No` — клиент остался, 5 174 записи / 73.5%).

## Описание признаков

1. **Демографические признаки (4):**
   * `gender` - пол клиента (`Male` / `Female`).
   * `SeniorCitizen` - является ли клиент пенсионером (`1` - да, `0` - нет).
   * `Partner` - наличие супруга/партнёра (`Yes` / `No`).
   * `Dependents` - наличие иждивенцев (`Yes` / `No`).

2. **Подключённые услуги (9):**
   * `PhoneService` - подключение телефонной связи (`Yes` / `No`).
   * `MultipleLines` - наличие нескольких телефонных линий (`Yes` / `No` / `No phone service`).
   * `InternetService` - тип интернет-подключения (`DSL`, `Fiber optic`, `No`).
   * `OnlineSecurity` - услуга онлайн-безопасности (`Yes` / `No` / `No internet service`).
   * `OnlineBackup` - облачное резервное копирование (`Yes` / `No` / `No internet service`).
   * `DeviceProtection` - защита устройства (`Yes` / `No` / `No internet service`).
   * `TechSupport` - приоритетная техническая поддержка (`Yes` / `No` / `No internet service`).
   * `StreamingTV` - потоковое телевидение (`Yes` / `No` / `No internet service`).
   * `StreamingMovies` - потоковое кино (`Yes` / `No` / `No internet service`).

3. **Информация об аккаунте и платежах (6):**
   * `tenure` - срок обслуживания клиента в компании (в месяцах).
   * `Contract` - тип договора (`Month-to-month`, `One year`, `Two year`).
   * `PaperlessBilling` - безбумажный электронный счёт (`Yes` / `No`).
   * `PaymentMethod` - способ оплаты (`Electronic check`, `Mailed check`, `Bank transfer (automatic)`, `Credit card (automatic)`).
   * `MonthlyCharges` - ежемесячный платёж (в долларах США).
   * `TotalCharges` - общая сумма выплат за весь период обслуживания (в исходном CSV хранится как строка, содержит 11 пробельных значений у новых клиентов с `tenure = 0`).