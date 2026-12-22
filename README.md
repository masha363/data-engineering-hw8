# ДЗ 8. Интерактивная обработка больших данных

Вариант 10 — Аналитики.

## Содержание

- Анализ ответов Decision-сервиса из ДЗ 7.
- Проверка гипотезы о связи грейда и формата работы.
- Анализ качества полного слоя Silver.
- Оценка экономии запросов к LLM при кешировании.

## Результаты

- Проанализировано 150 ответов модели qwen2.5:3b.
- Полный сегмент Silver: 54 607 вакансий.
- Потенциальная экономия запросов к LLM: 22,77%.
- Количество сэкономленных запросов: 24 870.

## Запуск

Установить зависимости:

    pip install pandas pyarrow matplotlib jupyter

Файл data/silver.parquet необходимо выгрузить
из таблицы silver.vacancies проекта ДЗ 6.

Из директории iceberg-hw:

    .venv/bin/python -c 'from lake import catalog; catalog().load_table("silver.vacancies").scan().to_arrow().to_pandas().to_parquet("../interactive-hw/data/silver.parquet", index=False)'

Запустить из директории interactive-hw:

    jupyter notebook hw8.ipynb

Ноутбук содержит сохранённые результаты выполнения,
таблицы, графики и выводы.

## Предыдущие работы

- ДЗ 6: https://github.com/masha363/data-engineering-hw6
- ДЗ 7: https://github.com/masha363/data-engineering-hw7
