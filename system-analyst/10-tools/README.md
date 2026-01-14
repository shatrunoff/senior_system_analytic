# Tools & Techniques

## Инструменты аналитика

### Категории инструментов

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Analyst Toolkit                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   Requirements          Modeling            Collaboration           │
│   ┌─────────────┐      ┌─────────────┐     ┌─────────────┐         │
│   │ Jira        │      │ Draw.io     │     │ Confluence  │         │
│   │ Confluence  │      │ Lucidchart  │     │ Notion      │         │
│   │ Notion      │      │ PlantUML    │     │ Miro        │         │
│   │ Azure DevOps│      │ Enterprise  │     │ Figma       │         │
│   └─────────────┘      │ Architect   │     │ Slack       │         │
│                        └─────────────┘     └─────────────┘         │
│                                                                      │
│   Prototyping          API Design          Data Analysis           │
│   ┌─────────────┐      ┌─────────────┐     ┌─────────────┐         │
│   │ Figma       │      │ Swagger     │     │ Excel       │         │
│   │ Axure       │      │ Postman     │     │ SQL clients │         │
│   │ Balsamiq    │      │ Insomnia    │     │ Tableau     │         │
│   │ Adobe XD    │      │ Stoplight   │     │ Power BI    │         │
│   └─────────────┘      └─────────────┘     └─────────────┘         │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Jira

### Типы задач

| Тип | Описание |
|-----|----------|
| Epic | Большая функциональность |
| Story | User Story |
| Task | Техническая задача |
| Bug | Дефект |
| Sub-task | Подзадача |

### JQL (Jira Query Language)

```sql
-- Мои открытые задачи
assignee = currentUser() AND status != Done

-- Задачи в текущем спринте
sprint in openSprints()

-- Баги с высоким приоритетом
type = Bug AND priority in (High, Highest) AND status != Done

-- Созданные за последнюю неделю
created >= -1w

-- Без оценки
"Story Points" is EMPTY AND type = Story

-- Комбинированный запрос
project = PROJ 
  AND type = Story 
  AND status in ("To Do", "In Progress")
  AND sprint in openSprints()
  ORDER BY priority DESC, created ASC
```

### Workflow

```
┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
│  To Do   │───▶│   In     │───▶│  Review  │───▶│   Done   │
│          │    │ Progress │    │          │    │          │
└──────────┘    └──────────┘    └──────────┘    └──────────┘
                     │                │
                     └────────────────┘
                        (Rework)
```

---

## Confluence

### Структура пространства

```
Project Space/
├── Overview (Home)
├── Requirements/
│   ├── BRD
│   ├── User Stories
│   └── Acceptance Criteria
├── Design/
│   ├── Architecture
│   ├── API Specs
│   └── Data Model
├── Processes/
│   ├── Workflows
│   └── Integrations
├── Meeting Notes/
└── Decisions/
    └── ADRs
```

### Шаблоны страниц

```markdown
## Requirements Document Template

### Overview
[Brief description]

### Business Context
[Why this is needed]

### Scope
| In Scope | Out of Scope |
|----------|--------------|
| ...      | ...          |

### Requirements
| ID | Requirement | Priority | Status |
|----|-------------|----------|--------|
| R1 | ...         | High     | Draft  |

### Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2

### Open Questions
- [ ] Question 1

### Appendix
[Additional materials]
```

---

## Draw.io / Lucidchart

### Типы диаграмм

| Диаграмма | Когда использовать |
|-----------|-------------------|
| Flowchart | Процессы, алгоритмы |
| Sequence | Взаимодействие компонентов |
| ER Diagram | Модель данных |
| Use Case | Функциональность системы |
| Architecture | Компоненты системы |
| Wireframe | UI прототипы |

### Best Practices

```
✓ Один тип диаграммы = одна цель
✓ Не более 7±2 элементов
✓ Консистентные цвета и стили
✓ Легенда при необходимости
✓ Версионирование
```

---

## Postman / Insomnia

### Коллекции

```
API Collection/
├── Auth/
│   ├── Login
│   └── Refresh Token
├── Users/
│   ├── Get Users
│   ├── Get User by ID
│   ├── Create User
│   └── Update User
└── Orders/
    ├── Create Order
    └── Get Orders
```

### Переменные окружения

```json
{
  "dev": {
    "base_url": "http://localhost:8080",
    "api_key": "dev-key"
  },
  "staging": {
    "base_url": "https://staging-api.example.com",
    "api_key": "staging-key"
  },
  "prod": {
    "base_url": "https://api.example.com",
    "api_key": "{{vault:prod-key}}"
  }
}
```

### Pre-request Script

```javascript
// Получить токен перед запросом
const tokenRequest = {
  url: pm.environment.get("base_url") + "/auth/login",
  method: "POST",
  header: { "Content-Type": "application/json" },
  body: {
    mode: "raw",
    raw: JSON.stringify({
      email: pm.environment.get("email"),
      password: pm.environment.get("password")
    })
  }
};

pm.sendRequest(tokenRequest, (err, res) => {
  const token = res.json().access_token;
  pm.environment.set("token", token);
});
```

### Tests

```javascript
// Проверка статуса
pm.test("Status is 200", () => {
  pm.response.to.have.status(200);
});

// Проверка структуры
pm.test("Response has required fields", () => {
  const json = pm.response.json();
  pm.expect(json).to.have.property("id");
  pm.expect(json).to.have.property("name");
});

// Сохранение для следующих запросов
pm.test("Save user ID", () => {
  const json = pm.response.json();
  pm.environment.set("user_id", json.id);
});
```

---

## SQL для аналитика

### Основные запросы

```sql
-- Агрегация
SELECT 
    status,
    COUNT(*) as count,
    AVG(amount) as avg_amount
FROM orders
WHERE created_at >= '2024-01-01'
GROUP BY status
HAVING COUNT(*) > 10
ORDER BY count DESC;

-- JOIN
SELECT 
    u.name,
    COUNT(o.id) as order_count,
    SUM(o.amount) as total_spent
FROM users u
LEFT JOIN orders o ON u.id = o.user_id
GROUP BY u.id, u.name;

-- Подзапрос
SELECT *
FROM users
WHERE id IN (
    SELECT user_id
    FROM orders
    GROUP BY user_id
    HAVING SUM(amount) > 1000
);

-- Window функции
SELECT 
    id,
    amount,
    SUM(amount) OVER (ORDER BY created_at) as running_total,
    ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at) as order_num
FROM orders;

-- CTE
WITH monthly_stats AS (
    SELECT 
        DATE_TRUNC('month', created_at) as month,
        COUNT(*) as orders,
        SUM(amount) as revenue
    FROM orders
    GROUP BY 1
)
SELECT 
    month,
    orders,
    revenue,
    LAG(revenue) OVER (ORDER BY month) as prev_month_revenue
FROM monthly_stats;
```

---

## Excel / Google Sheets

### Полезные функции

```
VLOOKUP / XLOOKUP
=VLOOKUP(A2, Sheet2!A:B, 2, FALSE)
=XLOOKUP(A2, Sheet2!A:A, Sheet2!B:B)

SUMIFS / COUNTIFS
=SUMIFS(C:C, A:A, "Active", B:B, ">100")
=COUNTIFS(A:A, "Bug", B:B, "Open")

Pivot Tables
- Drag fields to Rows, Columns, Values
- Summarize by Count, Sum, Average

Conditional Formatting
- Highlight duplicates
- Color scales
- Data bars
```

---

## Miro / Mural

### Шаблоны для воркшопов

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Workshop Templates                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   Discovery                    Planning                             │
│   • Empathy Map               • User Story Mapping                  │
│   • Customer Journey          • Sprint Planning                     │
│   • Stakeholder Map           • Roadmap                             │
│   • Problem Statement         • Release Planning                    │
│                                                                      │
│   Ideation                     Retrospective                        │
│   • Brainstorming             • Start/Stop/Continue                 │
│   • Crazy 8s                  • 4Ls                                 │
│   • How Might We              • Sailboat                            │
│   • Affinity Diagram          • Timeline                            │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Figma для аналитика

### Wireframes

```
Low-fidelity:
• Boxes и placeholder текст
• Фокус на структуре
• Быстрое создание

High-fidelity:
• Реальный контент
• Цвета и стили
• Интерактивные прототипы
```

### Компоненты

```
Design System/
├── Colors
├── Typography
├── Icons
├── Buttons
├── Forms
│   ├── Input
│   ├── Select
│   └── Checkbox
├── Cards
└── Navigation
```

---

## Техники анализа

### SWOT

```
┌─────────────────────┬─────────────────────┐
│     Strengths       │    Weaknesses       │
│     (Сильные)       │    (Слабые)         │
├─────────────────────┼─────────────────────┤
│   Opportunities     │      Threats        │
│   (Возможности)     │      (Угрозы)       │
└─────────────────────┴─────────────────────┘
```

### 5 Whys

```
Problem: Клиенты жалуются на медленную доставку

Why 1: Почему доставка медленная?
→ Заказы обрабатываются долго

Why 2: Почему обработка долгая?
→ Ручная проверка каждого заказа

Why 3: Почему ручная проверка?
→ Нет автоматической валидации

Why 4: Почему нет автоматизации?
→ Не было приоритетом

Why 5: Почему не было приоритетом?
→ Не измеряли влияние на клиентов

Root Cause: Отсутствие метрик customer satisfaction
```

### Fishbone (Ishikawa)

```
                    ┌─────────────────────────────────────┐
    People ─────────┤                                     │
                    │                                     │
    Process ────────┤         PROBLEM                     │
                    │                                     │
    Technology ─────┤                                     │
                    │                                     │
    Environment ────┤                                     │
                    └─────────────────────────────────────┘
```

---

## Вопросы на собеседовании

1. **Какие инструменты используете?**
   - Jira для задач
   - Confluence для документации
   - Draw.io для диаграмм
   - Postman для API

2. **Как документируете требования?**
   - User Stories в Jira
   - Детали в Confluence
   - Диаграммы для визуализации

3. **Как работаете с API?**
   - Postman для тестирования
   - OpenAPI для документации
   - Примеры запросов/ответов

4. **Какой SQL знаете?**
   - SELECT, JOIN, GROUP BY
   - Window functions
   - Подзапросы, CTE

5. **Как проводите воркшопы?**
   - Miro/Mural для визуализации
   - Подготовленные шаблоны
   - Фасилитация и таймбоксинг

6. **Как анализируете проблемы?**
   - 5 Whys для root cause
   - Fishbone для категоризации
   - SWOT для стратегии
