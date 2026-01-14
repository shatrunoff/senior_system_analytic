# Integration (Интеграции)

## Типы интеграций

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Integration Patterns                              │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   Point-to-Point              Hub-and-Spoke (ESB)                   │
│   ┌───┐     ┌───┐            ┌───┐         ┌───┐                   │
│   │ A │─────│ B │            │ A │─────┐   │ B │                   │
│   └─┬─┘     └─┬─┘            └───┘     │   └───┘                   │
│     │         │                        │     ▲                      │
│     │    ┌────┘                        ▼     │                      │
│     │    │                         ┌───────────┐                    │
│     ▼    ▼                         │    ESB    │                    │
│   ┌───┐ ┌───┐                      │    Hub    │                    │
│   │ C │─│ D │                      └───────────┘                    │
│   └───┘ └───┘                          ▲     │                      │
│                                        │     ▼                      │
│   N*(N-1)/2 связей                 ┌───┐   ┌───┐                   │
│   Сложно масштабировать            │ C │   │ D │                   │
│                                    └───┘   └───┘                   │
│                                    N связей                         │
│                                                                      │
│   Event-Driven                    API Gateway                       │
│   ┌───┐ ┌───┐ ┌───┐              ┌───┐ ┌───┐ ┌───┐                │
│   │ A │ │ B │ │ C │              │ A │ │ B │ │ C │                │
│   └─┬─┘ └─┬─┘ └─┬─┘              └───┘ └───┘ └───┘                │
│     │     │     │                  │     │     │                   │
│     ▼     ▼     ▼                  ▼     ▼     ▼                   │
│   ┌─────────────────┐            ┌─────────────────┐               │
│   │  Message Broker │            │   API Gateway   │               │
│   │  (Kafka/RabbitMQ)│           │                 │               │
│   └─────────────────┘            └────────┬────────┘               │
│     │     │     │                         │                        │
│     ▼     ▼     ▼                         ▼                        │
│   ┌───┐ ┌───┐ ┌───┐                   Clients                     │
│   │ D │ │ E │ │ F │                                                │
│   └───┘ └───┘ └───┘                                                │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Синхронная vs Асинхронная интеграция

| Аспект | Синхронная | Асинхронная |
|--------|------------|-------------|
| Ожидание ответа | Да, блокирует | Нет |
| Coupling | Tight (тесная связь) | Loose (слабая связь) |
| Latency | Зависит от всей цепочки | Низкая для отправителя |
| Reliability | Сложнее (все должны работать) | Проще (очередь буферизует) |
| Примеры | REST, SOAP, gRPC | Kafka, RabbitMQ, SQS |
| Когда использовать | Нужен немедленный ответ | Можно обработать позже |

---

## REST API

### Принципы REST

```
┌─────────────────────────────────────────────────────────────────────┐
│                    REST Constraints                                  │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   1. Client-Server         Разделение клиента и сервера            │
│   2. Stateless             Сервер не хранит состояние клиента      │
│   3. Cacheable             Ответы можно кэшировать                 │
│   4. Uniform Interface     Единообразный интерфейс                 │
│   5. Layered System        Многоуровневая архитектура              │
│   6. Code on Demand (opt)  Код по требованию                       │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### HTTP методы

| Метод | CRUD | Идемпотентность | Описание |
|-------|------|-----------------|----------|
| GET | Read | Да | Получение ресурса |
| POST | Create | Нет | Создание ресурса |
| PUT | Update | Да | Полное обновление |
| PATCH | Update | Нет | Частичное обновление |
| DELETE | Delete | Да | Удаление ресурса |

### HTTP статус коды

| Код | Категория | Примеры |
|-----|-----------|---------|
| 2xx | Success | 200 OK, 201 Created, 204 No Content |
| 3xx | Redirect | 301 Moved, 304 Not Modified |
| 4xx | Client Error | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found |
| 5xx | Server Error | 500 Internal Error, 502 Bad Gateway, 503 Service Unavailable |

### REST Best Practices

```
# Ресурсы - существительные во множественном числе
GET    /users              # Список пользователей
GET    /users/123          # Конкретный пользователь
POST   /users              # Создать пользователя
PUT    /users/123          # Обновить пользователя
DELETE /users/123          # Удалить пользователя

# Вложенные ресурсы
GET    /users/123/orders   # Заказы пользователя
POST   /users/123/orders   # Создать заказ для пользователя

# Фильтрация, сортировка, пагинация
GET    /users?status=active&sort=name&page=2&limit=20

# Версионирование
GET    /v1/users
GET    /v2/users
# или через header: Accept: application/vnd.api.v1+json
```

---

## SOAP

```xml
<!-- SOAP Request -->
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Header>
    <auth:Token>xxx</auth:Token>
  </soap:Header>
  <soap:Body>
    <GetUser xmlns="http://example.com/users">
      <UserId>123</UserId>
    </GetUser>
  </soap:Body>
</soap:Envelope>

<!-- SOAP Response -->
<soap:Envelope xmlns:soap="http://schemas.xmlsoap.org/soap/envelope/">
  <soap:Body>
    <GetUserResponse xmlns="http://example.com/users">
      <User>
        <Id>123</Id>
        <Name>John Doe</Name>
      </User>
    </GetUserResponse>
  </soap:Body>
</soap:Envelope>
```

### REST vs SOAP

| Аспект | REST | SOAP |
|--------|------|------|
| Протокол | HTTP | Любой (HTTP, SMTP, etc.) |
| Формат | JSON, XML, etc. | Только XML |
| Контракт | OpenAPI (опционально) | WSDL (обязательно) |
| Стиль | Архитектурный | Протокол |
| Сложность | Простой | Сложный |
| Стандарты | Нет строгих | WS-Security, WS-Transaction |
| Когда | Web, Mobile, Public API | Enterprise, Legacy, Banking |

---

## GraphQL

```graphql
# Schema
type User {
  id: ID!
  name: String!
  email: String!
  orders: [Order!]!
}

type Order {
  id: ID!
  total: Float!
  status: OrderStatus!
}

type Query {
  user(id: ID!): User
  users(limit: Int, offset: Int): [User!]!
}

type Mutation {
  createUser(input: CreateUserInput!): User!
  updateUser(id: ID!, input: UpdateUserInput!): User!
}

# Query
query GetUserWithOrders($userId: ID!) {
  user(id: $userId) {
    name
    email
    orders {
      id
      total
      status
    }
  }
}
```

### REST vs GraphQL

| Аспект | REST | GraphQL |
|--------|------|---------|
| Endpoints | Много | Один |
| Over-fetching | Да | Нет (запрашиваешь что нужно) |
| Under-fetching | Да (N+1 запросов) | Нет |
| Версионирование | URL/Header | Эволюция схемы |
| Кэширование | HTTP cache | Сложнее |
| Когда | Простые CRUD, Public API | Сложные связи, Mobile |

---

## gRPC

```protobuf
// user.proto
syntax = "proto3";

package user;

service UserService {
  rpc GetUser(GetUserRequest) returns (User);
  rpc ListUsers(ListUsersRequest) returns (stream User);
  rpc CreateUser(CreateUserRequest) returns (User);
}

message User {
  int64 id = 1;
  string name = 2;
  string email = 3;
}

message GetUserRequest {
  int64 id = 1;
}
```

### REST vs gRPC

| Аспект | REST | gRPC |
|--------|------|------|
| Протокол | HTTP/1.1 | HTTP/2 |
| Формат | JSON (текст) | Protobuf (бинарный) |
| Контракт | OpenAPI | .proto файлы |
| Streaming | Нет | Да |
| Производительность | Средняя | Высокая |
| Browser support | Да | Ограничено |
| Когда | Public API, Web | Микросервисы, Internal |

---

## Message Brokers

### Kafka vs RabbitMQ

| Аспект | Kafka | RabbitMQ |
|--------|-------|----------|
| Модель | Log-based | Queue-based |
| Хранение | Долгосрочное | Временное |
| Ordering | По partition | По queue |
| Throughput | Очень высокий | Высокий |
| Replay | Да | Нет |
| Routing | Простой (topics) | Сложный (exchanges) |
| Когда | Event streaming, Analytics | Task queues, RPC |

### Паттерны обмена сообщениями

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Messaging Patterns                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   Point-to-Point (Queue)         Publish-Subscribe (Topic)          │
│   ┌──────────┐                   ┌──────────┐                       │
│   │ Producer │                   │ Publisher│                       │
│   └────┬─────┘                   └────┬─────┘                       │
│        │                              │                             │
│        ▼                              ▼                             │
│   ┌──────────┐                   ┌──────────┐                       │
│   │  Queue   │                   │  Topic   │                       │
│   └────┬─────┘                   └────┬─────┘                       │
│        │                         ┌────┼────┐                        │
│        ▼                         ▼    ▼    ▼                        │
│   ┌──────────┐              ┌────┐ ┌────┐ ┌────┐                   │
│   │ Consumer │              │Sub1│ │Sub2│ │Sub3│                   │
│   └──────────┘              └────┘ └────┘ └────┘                   │
│                                                                      │
│   Один получатель            Все подписчики получают                │
│                                                                      │
│   Request-Reply                  Dead Letter Queue                  │
│   ┌──────────┐                   ┌──────────┐                       │
│   │ Requester│◄─────────────────▶│ Replier  │                       │
│   └──────────┘                   └──────────┘                       │
│        │                              │                             │
│        │ request                      │ reply                       │
│        ▼                              │                             │
│   ┌──────────┐                   ┌────┴─────┐                       │
│   │  Queue   │                   │   DLQ    │ ◄── Failed messages  │
│   └──────────┘                   └──────────┘                       │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Enterprise Integration Patterns (EIP)

### Основные паттерны

| Паттерн | Описание |
|---------|----------|
| Message Router | Направляет сообщение в нужный канал |
| Content-Based Router | Роутинг по содержимому сообщения |
| Message Filter | Фильтрует ненужные сообщения |
| Message Translator | Преобразует формат сообщения |
| Content Enricher | Добавляет данные к сообщению |
| Splitter | Разбивает сообщение на части |
| Aggregator | Собирает части в одно сообщение |
| Scatter-Gather | Рассылает и собирает ответы |

### Saga Pattern

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Saga Pattern (Choreography)                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   Order Service      Payment Service     Inventory Service          │
│        │                   │                    │                   │
│   ┌────┴────┐              │                    │                   │
│   │ Create  │              │                    │                   │
│   │ Order   │──OrderCreated──▶                  │                   │
│   └─────────┘              │                    │                   │
│        │              ┌────┴────┐               │                   │
│        │              │ Process │               │                   │
│        │              │ Payment │──PaymentProcessed──▶              │
│        │              └─────────┘               │                   │
│        │                   │              ┌─────┴─────┐             │
│        │                   │              │ Reserve   │             │
│        │                   │              │ Inventory │             │
│        │                   │              └─────┬─────┘             │
│        │                   │                    │                   │
│        │◀──────────────────┼────InventoryReserved                  │
│   ┌────┴────┐              │                    │                   │
│   │Complete │              │                    │                   │
│   │ Order   │              │                    │                   │
│   └─────────┘              │                    │                   │
│                                                                      │
│   При ошибке - компенсирующие транзакции:                          │
│   InventoryFailed → RefundPayment → CancelOrder                    │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Форматы данных

### JSON vs XML

| Аспект | JSON | XML |
|--------|------|-----|
| Читаемость | Высокая | Средняя |
| Размер | Меньше | Больше |
| Схема | JSON Schema | XSD |
| Namespaces | Нет | Да |
| Комментарии | Нет | Да |
| Типы данных | Базовые | Расширяемые |

### Protobuf vs Avro

| Аспект | Protobuf | Avro |
|--------|----------|------|
| Схема | .proto файлы | JSON |
| Эволюция | По номерам полей | По именам |
| Размер | Очень компактный | Компактный |
| Динамическая типизация | Нет | Да |
| Когда | gRPC, Internal | Kafka, Big Data |

---

## Вопросы на собеседовании

1. **Разница между синхронной и асинхронной интеграцией?**
   - Синхронная: ждём ответ, tight coupling
   - Асинхронная: не ждём, loose coupling, через очереди
   - Выбор зависит от требований к latency и reliability

2. **REST vs SOAP - когда что использовать?**
   - REST: простота, web/mobile, public API
   - SOAP: enterprise, WS-Security, транзакции, legacy

3. **Что такое идемпотентность и почему важна?**
   - Повторный вызов даёт тот же результат
   - Важна для retry логики
   - GET, PUT, DELETE - идемпотентны; POST - нет

4. **Как версионировать API?**
   - URL: /v1/users, /v2/users
   - Header: Accept: application/vnd.api.v1+json
   - Query: /users?version=1
   - Рекомендуется URL для простоты

5. **Kafka vs RabbitMQ?**
   - Kafka: event streaming, replay, высокий throughput
   - RabbitMQ: task queues, сложный routing, RPC

6. **Что такое Saga pattern?**
   - Распределённая транзакция через локальные транзакции
   - Компенсирующие действия при ошибке
   - Choreography (события) или Orchestration (координатор)

7. **Как обеспечить exactly-once delivery?**
   - Технически невозможно гарантировать
   - Реализуется как at-least-once + idempotency
   - Idempotency key для дедупликации

8. **Что такое Circuit Breaker в интеграциях?**
   - Защита от каскадных сбоев
   - При ошибках "размыкается" и fail fast
   - Периодически проверяет восстановление

9. **Как документировать API?**
   - OpenAPI/Swagger для REST
   - WSDL для SOAP
   - GraphQL Schema
   - Protobuf для gRPC

10. **Что такое API Gateway?**
    - Единая точка входа для клиентов
    - Аутентификация, rate limiting, routing
    - Агрегация запросов
    - Примеры: Kong, AWS API Gateway, Nginx

11. **Как обрабатывать ошибки в интеграциях?**
    - Retry с exponential backoff
    - Circuit Breaker
    - Dead Letter Queue для failed messages
    - Мониторинг и алертинг

12. **Что такое Contract-First подход?**
    - Сначала определяем контракт (OpenAPI, proto)
    - Потом реализуем
    - Позволяет параллельную разработку
    - Лучше для интеграций между командами
