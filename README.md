# project
# Currency Converter

**Автор:** [Буторина Лейла]

## Описание
GUI-приложение для конвертации валют с актуальными курсами, историей в JSON и валидацией ввода.

## Требования
- Python 3.12+
- `pip install requests` (tkinter встроен)

## Установка API-ключа
Не требуется! Используется бесплатный endpoint https://open.er-api.com/v6/latest/[BASE] без ключа (ежедневные обновления, атрибуция обязательна) [web:2][page:0].

Регистрация для Pro (опционально): https://www.exchangerate-api.com/signup

## Использование
1. `python currency_converter.py`
2. Выберите валюты, введите сумму (>0), конвертируйте.
3. История сохраняется в `history.json`.

## Примеры
- USD → EUR: 1 USD = ~0.92 EUR
- RUB → USD: 100 RUB = ~1.05 USD (зависит от курсов)

## Git
Репозиторий: https://github.com/ваш-username/currency-converter

**Атрибуция:** Курсы от Exchange Rate API.
