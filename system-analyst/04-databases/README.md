# Databases (Базы данных)

## SQL vs NoSQL

```
┌─────────────────────────────────────────────────────────────────────┐
│                    SQL vs NoSQL                                      │
├────────────────────────────────┬────────────────────────────────────┤
│            SQL                 │            NoSQL                   │
├────────────────────────────────┼────────────────────────────────────┤
│ Реляционная модель             │ Различные модели данных            │
│ Строгая схема                  │ Гибкая/без схемы                   │
│ ACID транзакции                │ BASE (eventual consistency)        │
│ Вертикальное масштабирование   │ Горизонтальное масштабирование    │
│ SQL язык запросов              │ Разные API                         │
│ Joins                          │ Денормализация                     │
├────────────────────────────────┼────────────────────────────────────┤
│ PostgreSQL, MySQL, Oracle      │ MongoDB, Cassandra, Redis          │
└────────────────────────────────┴────────────────────────────────────┘
```

## Типы NoSQL

| Тип | Описание | Примеры | Когда использовать |
|-----|----------|---------|-------------------|
| Document | JSON-подобные документы | MongoDB, CouchDB | Гибкая схема, вложенные данные |
| Key-Value | Простые пары ключ-значение | Redis, DynamoDB | Кэш, сессии, простые данные |
| Column-Family | Колоночное хранение | Cassandra, HBase | Аналитика, time-series |
| Graph | Узлы и связи | Neo4j, Amazon Neptune | Социальные сети, рекомендации |

---

## Нормализация

### Нормальные формы

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Normal Forms                                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   1NF (First Normal Form)                                           │
│   • Атомарные значения (нет массивов, списков)                     │
│   • Уникальные строки (есть первичный ключ)                        │
│                                                                      │
│   2NF (Second Normal Form)                                          │
│   • 1NF +                                                           │
│   • Нет частичной зависимости от составного ключа                  │
│                                                                      │
│   3NF (Third Normal Form)                                           │
│   • 2NF +                                                           │
│   • Нет транзитивных зависимостей                                  │
│   • Все неключевые атрибуты зависят только от ключа                │
│                                                                      │
│   BCNF (Boyce-Codd Normal Form)                                     │
│   • 3NF +                                                           │
│   • Каждый детерминант является ключом                             │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Пример нормализации

```
Ненормализованная таблица:
┌────────────────────────────────────────────────────────────────────┐
│ OrderID │ Customer │ CustomerPhone │ Products          │ Total    │
├─────────┼──────────┼───────────────┼───────────────────┼──────────┤
│ 1       │ John     │ 123-456       │ Apple, Banana     │ 15.00    │
│ 2       │ John     │ 123-456       │ Orange            │ 5.00     │
└─────────┴──────────┴───────────────┴───────────────────┴──────────┘

После нормализации (3NF):

Customers:                    Orders:
┌────────────┬───────────┐   ┌─────────┬────────────┬───────┐
│ CustomerID │ Name      │   │ OrderID │ CustomerID │ Total │
├────────────┼───────────┤   ├─────────┼────────────┼───────┤
│ 1          │ John      │   │ 1       │ 1          │ 15.00 │
│            │           │   │ 2       │ 1          │ 5.00  │
└────────────┴───────────┘   └─────────┴────────────┴───────┘

CustomerPhones:               OrderItems:
┌────────────┬───────────┐   ┌─────────┬───────────┬─────┐
│ CustomerID │ Phone     │   │ OrderID │ ProductID │ Qty │
├────────────┼───────────┤   ├─────────┼───────────┼─────┤
│ 1          │ 123-456   │   │ 1       │ 1         │ 1   │
└────────────┴───────────┘   │ 1       │ 2         │ 1   │
                             │ 2       │ 3         │ 1   │
Products:                    └─────────┴───────────┴─────┘
┌───────────┬────────┬───────┐
│ ProductID │ Name   │ Price │
├───────────┼────────┼───────┤
│ 1         │ Apple  │ 5.00  │
│ 2         │ Banana │ 10.00 │
│ 3         │ Orange │ 5.00  │
└───────────┴────────┴───────┘
```

### Денормализация

**Когда денормализовать:**
- Частые JOIN'ы снижают производительность
- Read-heavy нагрузка
- Отчёты и аналитика
- NoSQL базы данных

**Техники:**
- Дублирование данных
- Предрасчитанные агрегаты
- Материализованные представления

---

## ACID vs BASE

### ACID (SQL)

| Свойство | Описание |
|----------|----------|
| **A**tomicity | Транзакция выполняется полностью или не выполняется |
| **C**onsistency | БД переходит из одного валидного состояния в другое |
| **I**solation | Параллельные транзакции не влияют друг на друга |
| **D**urability | Завершённые транзакции сохраняются при сбоях |

### BASE (NoSQL)

| Свойство | Описание |
|----------|----------|
| **B**asically **A**vailable | Система доступна (может вернуть устаревшие данные) |
| **S**oft state | Состояние может меняться со временем |
| **E**ventual consistency | Данные станут консистентными когда-нибудь |

---

## Индексы

### Типы индексов

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Index Types                                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   B-Tree (по умолчанию)                                             │
│   • Для: =, <, >, <=, >=, BETWEEN, LIKE 'prefix%'                  │
│   • Самый универсальный                                             │
│                                                                      │
│   Hash                                                              │
│   • Для: только =                                                   │
│   • Быстрее B-Tree для equality                                    │
│                                                                      │
│   GiST (Generalized Search Tree)                                    │
│   • Для: геоданные, полнотекстовый поиск                           │
│                                                                      │
│   GIN (Generalized Inverted Index)                                  │
│   • Для: массивы, JSONB, полнотекстовый поиск                      │
│                                                                      │
│   BRIN (Block Range Index)                                          │
│   • Для: очень большие таблицы с естественной сортировкой          │
│   • Компактный, но менее точный                                    │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Составные индексы

```sql
-- Порядок колонок важен!
CREATE INDEX idx_user_status_created ON orders(user_id, status, created_at);

-- Этот индекс работает для:
WHERE user_id = 1
WHERE user_id = 1 AND status = 'active'
WHERE user_id = 1 AND status = 'active' AND created_at > '2024-01-01'

-- НЕ работает для:
WHERE status = 'active'  -- нет user_id
WHERE created_at > '2024-01-01'  -- нет user_id и status
```

### Covering Index

```sql
-- Все нужные данные в индексе, не нужно читать таблицу
CREATE INDEX idx_covering ON orders(user_id, status) INCLUDE (total, created_at);

SELECT total, created_at FROM orders WHERE user_id = 1 AND status = 'active';
-- Index Only Scan
```

---

## SQL запросы

### JOIN типы

```
┌─────────────────────────────────────────────────────────────────────┐
│                    JOIN Types                                        │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   INNER JOIN              LEFT JOIN               RIGHT JOIN        │
│   ┌───┬───┐              ┌───┬───┐               ┌───┬───┐         │
│   │ A │ B │              │ A │ B │               │ A │ B │         │
│   │   ├───┤              ├───┼───┤               ├───┼───┤         │
│   │   │███│              │███│███│               │███│███│         │
│   │   ├───┤              ├───┼───┤               ├───┼───┤         │
│   │   │   │              │███│   │               │   │███│         │
│   └───┴───┘              └───┴───┘               └───┴───┘         │
│   Только совпадения      A + совпадения          Совпадения + B    │
│                                                                      │
│   FULL OUTER JOIN         CROSS JOIN                                │
│   ┌───┬───┐              A × B                                     │
│   │ A │ B │              Декартово произведение                    │
│   ├───┼───┤              Каждая строка A с каждой B                │
│   │███│███│                                                         │
│   ├───┼───┤                                                         │
│   │███│███│                                                         │
│   └───┴───┘                                                         │
│   Все из A и B                                                      │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Оконные функции

```sql
-- ROW_NUMBER, RANK, DENSE_RANK
SELECT 
    name,
    department,
    salary,
    ROW_NUMBER() OVER (PARTITION BY department ORDER BY salary DESC) as row_num,
    RANK() OVER (PARTITION BY department ORDER BY salary DESC) as rank,
    DENSE_RANK() OVER (PARTITION BY department ORDER BY salary DESC) as dense_rank
FROM employees;

-- Агрегаты как оконные функции
SELECT 
    name,
    salary,
    AVG(salary) OVER (PARTITION BY department) as dept_avg,
    salary - AVG(salary) OVER (PARTITION BY department) as diff_from_avg
FROM employees;

-- LAG, LEAD
SELECT 
    date,
    revenue,
    LAG(revenue, 1) OVER (ORDER BY date) as prev_revenue,
    revenue - LAG(revenue, 1) OVER (ORDER BY date) as growth
FROM sales;
```

### CTE (Common Table Expressions)

```sql
WITH 
active_users AS (
    SELECT user_id, name 
    FROM users 
    WHERE status = 'active'
),
user_orders AS (
    SELECT user_id, COUNT(*) as order_count, SUM(total) as total_spent
    FROM orders
    GROUP BY user_id
)
SELECT 
    au.name,
    COALESCE(uo.order_count, 0) as orders,
    COALESCE(uo.total_spent, 0) as spent
FROM active_users au
LEFT JOIN user_orders uo ON au.user_id = uo.user_id;

-- Рекурсивный CTE
WITH RECURSIVE subordinates AS (
    SELECT id, name, manager_id, 1 as level
    FROM employees
    WHERE manager_id IS NULL
    
    UNION ALL
    
    SELECT e.id, e.name, e.manager_id, s.level + 1
    FROM employees e
    JOIN subordinates s ON e.manager_id = s.id
)
SELECT * FROM subordinates;
```

---

## Транзакции и изоляция

### Уровни изоляции

| Уровень | Dirty Read | Non-repeatable Read | Phantom Read |
|---------|------------|---------------------|--------------|
| Read Uncommitted | Да | Да | Да |
| Read Committed | Нет | Да | Да |
| Repeatable Read | Нет | Нет | Да |
| Serializable | Нет | Нет | Нет |

### Проблемы конкурентного доступа

```
Dirty Read:
T1: UPDATE balance SET amount = 100 WHERE id = 1;
T2: SELECT amount FROM balance WHERE id = 1;  -- Читает 100
T1: ROLLBACK;  -- T2 прочитал несуществующие данные

Non-repeatable Read:
T1: SELECT amount FROM balance WHERE id = 1;  -- 50
T2: UPDATE balance SET amount = 100 WHERE id = 1; COMMIT;
T1: SELECT amount FROM balance WHERE id = 1;  -- 100 (другое значение!)

Phantom Read:
T1: SELECT COUNT(*) FROM orders WHERE status = 'new';  -- 10
T2: INSERT INTO orders (status) VALUES ('new'); COMMIT;
T1: SELECT COUNT(*) FROM orders WHERE status = 'new';  -- 11 (новая строка!)
```

---

## Проектирование схемы

### Checklist

```
□ Определены все сущности
□ Определены атрибуты каждой сущности
□ Определены первичные ключи
□ Определены связи между сущностями
□ Определены внешние ключи
□ Проведена нормализация (минимум 3NF)
□ Определены индексы для частых запросов
□ Определены ограничения (NOT NULL, UNIQUE, CHECK)
□ Продуманы типы данных
□ Продумана стратегия soft delete (если нужно)
□ Продуманы audit поля (created_at, updated_at, created_by)
```

### Типичные паттерны

```sql
-- Soft Delete
ALTER TABLE users ADD COLUMN deleted_at TIMESTAMP NULL;
CREATE INDEX idx_users_active ON users(id) WHERE deleted_at IS NULL;

-- Audit fields
ALTER TABLE orders ADD COLUMN created_at TIMESTAMP DEFAULT NOW();
ALTER TABLE orders ADD COLUMN updated_at TIMESTAMP DEFAULT NOW();
ALTER TABLE orders ADD COLUMN created_by INTEGER REFERENCES users(id);

-- Enum через CHECK или отдельная таблица
ALTER TABLE orders ADD CONSTRAINT chk_status 
    CHECK (status IN ('new', 'processing', 'shipped', 'delivered'));

-- Или
CREATE TABLE order_statuses (
    code VARCHAR(20) PRIMARY KEY,
    name VARCHAR(100)
);
```

---

## Вопросы на собеседовании

1. **Разница между SQL и NoSQL?**
   - SQL: реляционная модель, ACID, строгая схема
   - NoSQL: разные модели, BASE, гибкая схема
   - Выбор зависит от требований к консистентности и масштабированию

2. **Что такое нормализация и зачем нужна?**
   - Устранение избыточности данных
   - Предотвращение аномалий (insert, update, delete)
   - 3NF обычно достаточно для OLTP

3. **Когда денормализовать?**
   - Read-heavy нагрузка
   - Частые сложные JOIN'ы
   - Отчёты и аналитика
   - NoSQL базы

4. **Как работают индексы?**
   - B-Tree: сбалансированное дерево для поиска
   - Ускоряют SELECT, замедляют INSERT/UPDATE
   - Порядок колонок в составном индексе важен

5. **Что такое ACID?**
   - Atomicity: всё или ничего
   - Consistency: валидное состояние
   - Isolation: изоляция транзакций
   - Durability: сохранность при сбоях

6. **Уровни изоляции транзакций?**
   - Read Uncommitted → Read Committed → Repeatable Read → Serializable
   - Выше уровень = больше блокировок = меньше производительность

7. **Разница между INNER и LEFT JOIN?**
   - INNER: только совпадающие строки
   - LEFT: все из левой + совпадения из правой

8. **Что такое оконные функции?**
   - Вычисления над набором строк без группировки
   - ROW_NUMBER, RANK, LAG, LEAD, агрегаты
   - OVER (PARTITION BY ... ORDER BY ...)

9. **Как оптимизировать медленный запрос?**
   - EXPLAIN ANALYZE
   - Добавить индексы
   - Переписать запрос
   - Денормализация
   - Кэширование

10. **Что такое N+1 проблема?**
    - 1 запрос для списка + N запросов для связанных данных
    - Решение: JOIN или batch loading

11. **Как выбрать между PostgreSQL и MongoDB?**
    - PostgreSQL: сложные связи, транзакции, SQL
    - MongoDB: гибкая схема, горизонтальное масштабирование
    - PostgreSQL с JSONB часто лучший выбор

12. **Что такое партиционирование?**
    - Разделение таблицы на части
    - По диапазону, списку, хешу
    - Улучшает производительность для больших таблиц
