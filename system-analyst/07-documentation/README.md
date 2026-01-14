# Documentation (Документация)

## Виды документации

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Types of Documentation                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   Для кого?                                                         │
│                                                                      │
│   ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────┐    │
│   │   Business      │  │   Technical     │  │   End User      │    │
│   │                 │  │                 │  │                 │    │
│   │ • BRD           │  │ • SRS           │  │ • User Guide    │    │
│   │ • Vision        │  │ • Architecture  │  │ • FAQ           │    │
│   │ • Business Case │  │ • API Docs      │  │ • Tutorials     │    │
│   │ • Roadmap       │  │ • Runbooks      │  │ • Release Notes │    │
│   └─────────────────┘  └─────────────────┘  └─────────────────┘    │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## BRD (Business Requirements Document)

### Структура

```
1. Executive Summary
   - Краткое описание проекта
   - Цели и ожидаемые результаты

2. Business Objectives
   - Бизнес-цели
   - KPI и метрики успеха
   - ROI

3. Scope
   - In Scope
   - Out of Scope
   - Assumptions
   - Constraints

4. Stakeholders
   - Список заинтересованных сторон
   - Роли и ответственности

5. Current State (As-Is)
   - Описание текущего процесса
   - Проблемы и pain points

6. Future State (To-Be)
   - Желаемое состояние
   - Ожидаемые улучшения

7. Business Requirements
   - Высокоуровневые требования
   - Приоритеты

8. Timeline
   - Ключевые milestones
   - Зависимости

9. Risks
   - Идентифицированные риски
   - Mitigation strategies

10. Appendix
    - Глоссарий
    - Ссылки
```

---

## SRS (Software Requirements Specification)

### Структура (IEEE 830)

```
1. Introduction
   1.1 Purpose
   1.2 Scope
   1.3 Definitions, Acronyms, Abbreviations
   1.4 References
   1.5 Overview

2. Overall Description
   2.1 Product Perspective
   2.2 Product Functions
   2.3 User Characteristics
   2.4 Constraints
   2.5 Assumptions and Dependencies

3. Specific Requirements
   3.1 External Interface Requirements
       3.1.1 User Interfaces
       3.1.2 Hardware Interfaces
       3.1.3 Software Interfaces
       3.1.4 Communication Interfaces
   3.2 Functional Requirements
       FR-001: [Requirement Name]
       - Description
       - Input
       - Processing
       - Output
       - Priority
   3.3 Non-Functional Requirements
       3.3.1 Performance
       3.3.2 Security
       3.3.3 Reliability
       3.3.4 Availability
       3.3.5 Maintainability
   3.4 Design Constraints
   3.5 Other Requirements

4. Appendices
   4.1 Data Dictionary
   4.2 Analysis Models
```

### Пример функционального требования

```
FR-001: User Registration

Description:
  Система должна позволять новым пользователям 
  регистрироваться с использованием email.

Preconditions:
  - Пользователь не авторизован
  - Email не зарегистрирован в системе

Input:
  - Email (обязательно, формат email)
  - Password (обязательно, мин. 8 символов)
  - Name (обязательно, 2-100 символов)

Processing:
  1. Валидация входных данных
  2. Проверка уникальности email
  3. Хеширование пароля
  4. Создание записи пользователя
  5. Отправка confirmation email

Output:
  - Success: User object, confirmation email sent
  - Error: Validation errors / Email already exists

Priority: High
Source: BRD-2.1
```

---

## Technical Design Document (TDD)

### Структура

```
1. Overview
   - Problem Statement
   - Goals
   - Non-Goals

2. Background
   - Context
   - Current Architecture
   - Related Work

3. Proposed Solution
   - High-Level Design
   - Architecture Diagram
   - Component Description

4. Detailed Design
   - Data Model
   - API Design
   - Sequence Diagrams
   - State Diagrams

5. Alternatives Considered
   - Option A: [Description]
     Pros: ...
     Cons: ...
   - Option B: [Description]
     Pros: ...
     Cons: ...
   - Decision: [Chosen option and rationale]

6. Cross-Cutting Concerns
   - Security
   - Performance
   - Scalability
   - Monitoring
   - Error Handling

7. Implementation Plan
   - Phases
   - Dependencies
   - Timeline

8. Testing Strategy
   - Unit Tests
   - Integration Tests
   - Load Tests

9. Rollout Plan
   - Feature Flags
   - Canary Deployment
   - Rollback Plan

10. Open Questions
    - [Question 1]
    - [Question 2]
```

---

## ADR (Architecture Decision Record)

### Шаблон

```markdown
# ADR-001: Use PostgreSQL as Primary Database

## Status
Accepted

## Date
2024-01-15

## Context
Нам нужно выбрать базу данных для хранения 
пользовательских данных и транзакций.

Требования:
- ACID транзакции
- Сложные запросы с JOIN
- Масштабирование до 10M записей
- Высокая доступность

## Decision
Используем PostgreSQL как основную базу данных.

## Consequences

### Positive
- Надёжные ACID транзакции
- Богатый SQL функционал
- Хорошая экосистема инструментов
- Команда имеет опыт работы

### Negative
- Сложнее горизонтальное масштабирование
- Требует настройки для высокой доступности

### Risks
- При росте >100M записей может потребоваться шардинг

## Alternatives Considered

### MongoDB
- Pros: Гибкая схема, горизонтальное масштабирование
- Cons: Нет ACID на уровне нескольких документов

### MySQL
- Pros: Простота, широкое распространение
- Cons: Меньше возможностей чем PostgreSQL

## References
- [PostgreSQL Documentation](https://postgresql.org/docs)
- [Comparison Article](https://example.com)
```

---

## API Documentation

### OpenAPI + Описания

```yaml
paths:
  /orders:
    post:
      summary: Create a new order
      description: |
        Creates a new order for the authenticated user.
        
        ## Business Rules
        - User must have a verified email
        - Minimum order amount is $10
        - Maximum 100 items per order
        
        ## Rate Limiting
        - 10 requests per minute per user
        
        ## Idempotency
        Use `Idempotency-Key` header to ensure 
        exactly-once processing.
      
      tags:
        - Orders
      
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateOrderRequest'
            examples:
              simple:
                summary: Simple order
                value:
                  items:
                    - product_id: "prod_123"
                      quantity: 2
              with_discount:
                summary: Order with discount code
                value:
                  items:
                    - product_id: "prod_123"
                      quantity: 2
                  discount_code: "SAVE10"
      
      responses:
        '201':
          description: Order created successfully
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Order'
        '400':
          description: |
            Bad Request. Possible reasons:
            - Invalid product_id
            - Quantity <= 0
            - Product out of stock
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Error'
              examples:
                out_of_stock:
                  summary: Product out of stock
                  value:
                    error:
                      code: "OUT_OF_STOCK"
                      message: "Product prod_123 is out of stock"
```

---

## Runbook

### Структура

```markdown
# Runbook: Database Failover

## Overview
Процедура переключения на резервную базу данных 
при отказе primary.

## When to Use
- Primary database недоступна >5 минут
- Критические ошибки репликации
- Плановое обслуживание

## Prerequisites
- Доступ к AWS Console / kubectl
- Права на изменение DNS
- Доступ к мониторингу

## Procedure

### Step 1: Verify Primary is Down
```bash
# Проверить статус primary
psql -h primary.db.internal -c "SELECT 1"

# Проверить метрики
curl http://monitoring/api/v1/query?query=pg_up{instance="primary"}
```

### Step 2: Promote Replica
```bash
# Подключиться к replica
ssh replica.db.internal

# Promote to primary
sudo -u postgres pg_ctl promote -D /var/lib/postgresql/data

# Verify
psql -c "SELECT pg_is_in_recovery()"
# Should return 'f' (false)
```

### Step 3: Update DNS
```bash
# Update Route53
aws route53 change-resource-record-sets \
  --hosted-zone-id Z123456 \
  --change-batch file://dns-failover.json
```

### Step 4: Verify Application
```bash
# Check application logs
kubectl logs -l app=api --tail=100

# Check error rate
curl http://monitoring/api/v1/query?query=http_errors_total
```

## Rollback
Если нужно вернуться на original primary:
1. Остановить приложения
2. Синхронизировать данные
3. Переключить DNS обратно

## Contacts
- DBA Team: @dba-team
- On-call: PagerDuty

## Related
- [Database Architecture](link)
- [Monitoring Dashboard](link)
```

---

## Changelog / Release Notes

### Формат

```markdown
# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added
- New feature X

## [2.1.0] - 2024-01-15

### Added
- User profile avatars (#123)
- Export orders to CSV (#145)

### Changed
- Improved search performance by 50% (#156)
- Updated dependencies

### Deprecated
- Old authentication endpoint (use /v2/auth instead)

### Fixed
- Fixed pagination bug on mobile (#167)
- Fixed email validation (#168)

### Security
- Updated JWT library to fix CVE-2024-1234

## [2.0.0] - 2024-01-01

### Breaking Changes
- Removed deprecated /v1/users endpoint
- Changed response format for /orders

### Migration Guide
See [Migration Guide](docs/migration-v2.md)
```

---

## Диаграммы в документации

### Mermaid

```markdown
## Sequence Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant A as API
    participant D as Database
    participant C as Cache
    
    U->>A: GET /users/123
    A->>C: Get from cache
    alt Cache hit
        C-->>A: User data
    else Cache miss
        A->>D: SELECT * FROM users
        D-->>A: User data
        A->>C: Set cache
    end
    A-->>U: 200 OK
```

## State Diagram

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Paid: payment_received
    Pending --> Cancelled: cancel
    Paid --> Shipped: ship
    Shipped --> Delivered: deliver
    Delivered --> [*]
    Cancelled --> [*]
```
```

### PlantUML

```
@startuml
actor User
participant "API Gateway" as GW
participant "Order Service" as OS
participant "Payment Service" as PS
database "Database" as DB

User -> GW: POST /orders
GW -> OS: createOrder()
OS -> DB: INSERT order
OS -> PS: processPayment()
PS --> OS: payment_id
OS --> GW: order_id
GW --> User: 201 Created
@enduml
```

---

## Вопросы на собеседовании

1. **Какие виды документации создаёт аналитик?**
   - BRD, SRS, User Stories
   - Technical specs, API docs
   - Runbooks, ADR

2. **Что входит в SRS?**
   - Функциональные требования
   - Нефункциональные требования
   - Интерфейсы, ограничения

3. **Что такое ADR?**
   - Architecture Decision Record
   - Документирует решения и их причины
   - Context, Decision, Consequences

4. **Как документировать API?**
   - OpenAPI/Swagger
   - Примеры запросов/ответов
   - Описание ошибок

5. **Что такое Runbook?**
   - Инструкция для операций
   - Пошаговые действия
   - Для инцидентов и maintenance

6. **Как поддерживать документацию актуальной?**
   - Docs as Code
   - Review при изменениях
   - Автогенерация где возможно

7. **BRD vs SRS?**
   - BRD: бизнес-требования, "что и зачем"
   - SRS: технические требования, "как"

8. **Как писать хорошие требования?**
   - Конкретные, измеримые
   - Тестируемые
   - Без двусмысленности
   - С приоритетами
