# Лабораторная работа 7 и практика 7

В проекте два блока: анализ продаж по кейсу Loginom (`practicum1.ipynb` и
`practicum1_modified.ipynb`) и полный практикум 7 по моделированию
предрасположенности (`practicum4_modified.ipynb`): выборки, WoE/IV, три модели
с ROC-анализом и прогноз на следующий месяц.

## Файлы

| Файл | Назначение |
|---|---|
| `practicum1.ipynb` | версия 1: шаги 1–16, промпты и код на pandas |
| `practicum1_modified.ipynb` | версия 2 после ревью: функции, проверки, RFM, WoE, ROC-анализ |
| `practicum4_modified.ipynb` | практика 7 целиком: train/test, WoE/IV, три модели с ROC, прогноз на ноябрь 2019 |
| `transactions.csv` | исходные транзакции, 1 008 688 строк |
| `requirements.txt` | зависимости |

## Запуск

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Откройте нужный `.ipynb` в VS Code или Jupyter и выберите окружение `.venv`.

## Про ROC

ROC-кривые и AUC есть в двух ноутбуках:

* `practicum1_modified.ipynb` — шаг 26: тривиальная логрегрессия по `recency`,
  полная логрегрессия на WoE и XGBoost;
* `practicum4_modified.ipynb` — этап 3: те же три модели, ROC-кривые, ΔAUC и
  сохранение лучшей модели в `best_model.pkl`.

В `practicum1.ipynb` ROC нет: это версия до ревью, она заканчивается
ABC/XYZ-анализом. В `practicum4_modified.ipynb` ROC — обязательная часть
практики 7, потому что там строится модель предрасположенности.

`practicum4_modified.ipynb` создаёт `train_sample.csv`, `test_sample.csv`,
`train_woe.csv`, `test_woe.csv`, `binning_process.pkl`, `best_model.pkl` и
`forecast.csv`; эти файлы воспроизводятся при запуске ноутбука сверху вниз.
