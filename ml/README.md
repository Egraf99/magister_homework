# Учебные проекты по машинному обучению

Автор: Ходин Егор Олегович.

## Ноутбуки

| Задача | Ноутбук | Результат Kaggle |
|---|---|---|
| Классификация нефтегазовых месторождений | [Oil & Gas](oil-gas/oil_gas_classification.ipynb) | F1-score 0,86317 |
| Прогноз критической температуры сверхпроводников | [Superconductivity](superconductivity/superconductivity.ipynb) | MSE 87,71908 |

Ноутбуки содержат анализ, предобработку, сравнение моделей, подбор параметров и сохранённые результаты. Локальные оценки использовались для выбора моделей; ограничения оценки описаны в выводах.

## Данные

CSV-файлы не включены. Скачайте данные из соответствующего соревнования после принятия его правил:

- [Oil & Gas Field Classification Challenge](https://www.kaggle.com/competitions/oil-gas-field-classification-challenge-2026): `train_oil.csv`, `oil_test.csv` положите в `oil-gas/`.
- [Superconductivity Prediction](https://www.kaggle.com/competitions/superconductivity-prediction-2026): `train.csv`, `test.csv`, `formula_train.csv`, `formula_test.csv` положите в `superconductivity/`.

## Запуск

В репозитории сохранены актуальные версии, скачанные с Kaggle. В ячейках загрузки указаны пути `/kaggle/input/competitions/...`. Для запуска на Kaggle подключите данные соответствующего соревнования. Для локального запуска замените эти пути на имена CSV, расположенных рядом с ноутбуком.

Потребуются Python, JupyterLab, pandas, numpy, matplotlib, seaborn и scikit-learn. Локальные расчёты выполнялись со scikit-learn 1.7.2; полная совместимость с другими версиями не проверялась.

```bash
python -m pip install jupyterlab pandas numpy matplotlib seaborn scikit-learn==1.7.2
jupyter lab
```

Откройте нужный ноутбук, выберите установленное Python-ядро и выполняйте ячейки последовательно. Полный поиск параметров требует времени. Перед запуском проверьте, что загружены именно обучающие и тестовые файлы соответствующего соревнования.

Графики и скриншоты результатов встроены в ноутбуки. Сохранённые выводы могут содержать примеры строк исходных данных.
