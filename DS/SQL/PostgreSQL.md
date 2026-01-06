---
tags:
  - ds
  - psql
  - sql
created: 2025-12-24 22:19
---
> [!note] Переходник
> [[]]

> [!summary] Краткое резюме  
> Базовая страница для установки и первичной настройки PostgreSQL.

---

## 1. Установка PostgreSQL (Ubuntu)
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
```

Проверка:
```bash
psql --version
sudo systemctl status postgresql
```
---

## 2. Первый вход (через системного пользователя)
```bash
sudo -u postgres psql
```
Ты внутри psql.

Полезные команды:
```bash
\l        -- список БД
\dt       -- таблицы
\du       -- пользователи
\q        -- выход
```
---

## 3. Создай пользователя и БД (как делают в реальной работе)

```sql
CREATE USER ds_user WITH PASSWORD 'ds_pass';
CREATE DATABASE ds_db OWNER ds_user;

```
Вход уже как обычный пользователь:
```bash
psql -U ds_user -d ds_db -h localhost
```
---
## 4. Минимальная практика без проектов
### 4.1 Создай таблицу
```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    country TEXT,
    age INT,
    salary INT
);
```
### 4.1 Заполни данными
```sql
INSERT INTO users (country, age, salary) VALUES
('KZ', 24, 1200),
('KZ', 30, 2000),
('RU', 28, 1800),
('KZ', 35, 2500);
```
### 4.1 Аналитические запросы (DS-стиль)
```sql
SELECT country, AVG(salary)
FROM users
GROUP BY country;
```
```sql
SELECT *,
       AVG(salary) OVER (PARTITION BY country) AS avg_country_salary
FROM users;
```
---

## 5. PostgreSQL + Python (очень важно для DS)
Установи библиотеки:
```bash
pip install psycopg2-binary sqlalchemy pandas
```
Пример:
```python
import pandas as pd
from sqlalchemy import create_engine

engine = create_engine(
    "postgresql://ds_user:ds_pass@localhost:5432/ds_db"
)

df = pd.read_sql("SELECT * FROM users", engine)
print(df)
```
Это **типичный DS-workflow**.

---

## 6. Практика

1. Задание
2. Вопрос

> [!tip] Подсказка  
> Совет.

---

## 7. Связанные темы

- [[Название другой заметки]]