# API Design

## REST API Design

### Принципы именования

```
┌─────────────────────────────────────────────────────────────────────┐
│                    REST Naming Conventions                           │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   ✓ Существительные во множественном числе                         │
│   ✓ Lowercase с дефисами                                           │
│   ✓ Иерархия через вложенность                                     │
│                                                                      │
│   ХОРОШО:                          ПЛОХО:                           │
│   GET  /users                      GET  /getUsers                   │
│   GET  /users/123                  GET  /user/123                   │
│   GET  /users/123/orders           GET  /getUserOrders?id=123       │
│   POST /users                      POST /createUser                 │
│   PUT  /users/123                  POST /updateUser                 │
│   DELETE /users/123                GET  /deleteUser?id=123          │
│                                                                      │
│   GET  /order-items                GET  /orderItems                 │
│   GET  /user-profiles              GET  /user_profiles              │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### Query Parameters

```
# Фильтрация
GET /users?status=active&role=admin

# Сортировка
GET /users?sort=created_at&order=desc
GET /users?sort=-created_at  # минус = desc

# Пагинация
GET /users?page=2&limit=20
GET /users?offset=20&limit=20
GET /users?cursor=eyJpZCI6MTIzfQ==  # cursor-based

# Поиск
GET /users?q=john
GET /users?search=john@example.com

# Выбор полей
GET /users?fields=id,name,email

# Включение связей
GET /users?include=orders,profile
```

### Response Format

```json
// Успешный ответ (single resource)
{
  "data": {
    "id": "123",
    "type": "user",
    "attributes": {
      "name": "John Doe",
      "email": "john@example.com"
    }
  }
}

// Успешный ответ (collection)
{
  "data": [...],
  "meta": {
    "total": 100,
    "page": 2,
    "limit": 20,
    "total_pages": 5
  },
  "links": {
    "self": "/users?page=2",
    "first": "/users?page=1",
    "prev": "/users?page=1",
    "next": "/users?page=3",
    "last": "/users?page=5"
  }
}

// Ошибка
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Validation failed",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ]
  }
}
```

---

## OpenAPI (Swagger)

```yaml
openapi: 3.0.3
info:
  title: User API
  version: 1.0.0
  description: API for managing users

servers:
  - url: https://api.example.com/v1

paths:
  /users:
    get:
      summary: List users
      operationId: listUsers
      tags:
        - Users
      parameters:
        - name: status
          in: query
          schema:
            type: string
            enum: [active, inactive]
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
            maximum: 100
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: object
                properties:
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/User'
                  meta:
                    $ref: '#/components/schemas/Pagination'
        '401':
          $ref: '#/components/responses/Unauthorized'

    post:
      summary: Create user
      operationId: createUser
      tags:
        - Users
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateUserRequest'
      responses:
        '201':
          description: User created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '400':
          $ref: '#/components/responses/BadRequest'

  /users/{id}:
    get:
      summary: Get user by ID
      operationId: getUser
      tags:
        - Users
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/User'
        '404':
          $ref: '#/components/responses/NotFound'

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: string
        name:
          type: string
        email:
          type: string
          format: email
        status:
          type: string
          enum: [active, inactive]
        created_at:
          type: string
          format: date-time
      required:
        - id
        - name
        - email

    CreateUserRequest:
      type: object
      properties:
        name:
          type: string
          minLength: 1
          maxLength: 100
        email:
          type: string
          format: email
      required:
        - name
        - email

    Pagination:
      type: object
      properties:
        total:
          type: integer
        page:
          type: integer
        limit:
          type: integer

  responses:
    BadRequest:
      description: Bad request
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/Error'
    Unauthorized:
      description: Unauthorized
    NotFound:
      description: Resource not found

  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

security:
  - bearerAuth: []
```

---

## Версионирование API

| Способ | Пример | Плюсы | Минусы |
|--------|--------|-------|--------|
| URL | /v1/users | Простота, явность | Меняется URL |
| Header | Accept: application/vnd.api.v1+json | Чистые URL | Сложнее тестировать |
| Query | /users?version=1 | Простота | Не RESTful |

### Стратегии версионирования

```
1. Новая версия при breaking changes
   - Удаление поля
   - Изменение типа поля
   - Изменение обязательности

2. Backward compatible changes (не требуют новой версии)
   - Добавление нового поля
   - Добавление нового endpoint
   - Добавление нового query parameter
```

---

## Аутентификация и авторизация

### Методы аутентификации

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Authentication Methods                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   API Key                                                           │
│   Header: X-API-Key: your-api-key                                  │
│   Простой, для server-to-server                                    │
│                                                                      │
│   Basic Auth                                                        │
│   Header: Authorization: Basic base64(user:password)               │
│   Простой, но передаёт credentials                                 │
│                                                                      │
│   Bearer Token (JWT)                                                │
│   Header: Authorization: Bearer eyJhbGciOiJIUzI1NiIs...            │
│   Stateless, самодостаточный                                       │
│                                                                      │
│   OAuth 2.0                                                         │
│   Делегированная авторизация                                       │
│   Access Token + Refresh Token                                     │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

### OAuth 2.0 Flows

| Flow | Когда использовать |
|------|-------------------|
| Authorization Code | Web apps с backend |
| Authorization Code + PKCE | Mobile, SPA |
| Client Credentials | Server-to-server |
| Resource Owner Password | Legacy, trusted apps |

---

## Rate Limiting

```
Headers в ответе:
X-RateLimit-Limit: 100        # Лимит запросов
X-RateLimit-Remaining: 95     # Осталось запросов
X-RateLimit-Reset: 1640000000 # Когда сбросится (Unix timestamp)
Retry-After: 60               # Через сколько секунд повторить

При превышении:
HTTP 429 Too Many Requests
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests",
    "retry_after": 60
  }
}
```

---

## Идемпотентность

```
┌─────────────────────────────────────────────────────────────────────┐
│                    Idempotency                                       │
├─────────────────────────────────────────────────────────────────────┤
│                                                                      │
│   Идемпотентные методы:                                            │
│   GET, PUT, DELETE, HEAD, OPTIONS                                  │
│                                                                      │
│   Не идемпотентные:                                                │
│   POST, PATCH                                                       │
│                                                                      │
│   Idempotency Key для POST:                                        │
│   POST /payments                                                    │
│   Idempotency-Key: unique-request-id-123                           │
│                                                                      │
│   {                                                                 │
│     "amount": 100,                                                  │
│     "currency": "USD"                                               │
│   }                                                                 │
│                                                                      │
│   Сервер сохраняет результат по ключу                              │
│   При повторном запросе возвращает сохранённый результат           │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## HATEOAS

```json
// Hypermedia As The Engine Of Application State
{
  "data": {
    "id": "123",
    "status": "pending",
    "total": 99.99
  },
  "links": {
    "self": "/orders/123",
    "cancel": "/orders/123/cancel",
    "pay": "/orders/123/pay",
    "items": "/orders/123/items"
  },
  "actions": [
    {
      "name": "cancel",
      "method": "POST",
      "href": "/orders/123/cancel"
    },
    {
      "name": "pay",
      "method": "POST",
      "href": "/orders/123/pay",
      "fields": [
        {"name": "payment_method", "type": "string", "required": true}
      ]
    }
  ]
}
```

---

## GraphQL Schema Design

```graphql
# Типы
type User {
  id: ID!
  name: String!
  email: String!
  orders(first: Int, after: String): OrderConnection!
  createdAt: DateTime!
}

type Order {
  id: ID!
  status: OrderStatus!
  total: Money!
  items: [OrderItem!]!
  user: User!
}

type OrderItem {
  id: ID!
  product: Product!
  quantity: Int!
  price: Money!
}

# Enums
enum OrderStatus {
  PENDING
  PAID
  SHIPPED
  DELIVERED
  CANCELLED
}

# Custom scalars
scalar DateTime
scalar Money

# Pagination (Relay-style)
type OrderConnection {
  edges: [OrderEdge!]!
  pageInfo: PageInfo!
  totalCount: Int!
}

type OrderEdge {
  node: Order!
  cursor: String!
}

type PageInfo {
  hasNextPage: Boolean!
  hasPreviousPage: Boolean!
  startCursor: String
  endCursor: String
}

# Input types
input CreateOrderInput {
  items: [OrderItemInput!]!
  shippingAddress: AddressInput!
}

input OrderItemInput {
  productId: ID!
  quantity: Int!
}

# Queries
type Query {
  user(id: ID!): User
  users(first: Int, after: String, filter: UserFilter): UserConnection!
  order(id: ID!): Order
  orders(first: Int, after: String, filter: OrderFilter): OrderConnection!
}

# Mutations
type Mutation {
  createUser(input: CreateUserInput!): CreateUserPayload!
  updateUser(id: ID!, input: UpdateUserInput!): UpdateUserPayload!
  createOrder(input: CreateOrderInput!): CreateOrderPayload!
  cancelOrder(id: ID!): CancelOrderPayload!
}

# Mutation payloads
type CreateOrderPayload {
  order: Order
  errors: [Error!]
}

type Error {
  field: String
  message: String!
}

# Subscriptions
type Subscription {
  orderStatusChanged(orderId: ID!): Order!
}
```

---

## gRPC Service Definition

```protobuf
syntax = "proto3";

package ecommerce.v1;

import "google/protobuf/timestamp.proto";
import "google/protobuf/empty.proto";

// Service definition
service OrderService {
  // Unary RPC
  rpc GetOrder(GetOrderRequest) returns (Order);
  rpc CreateOrder(CreateOrderRequest) returns (Order);
  
  // Server streaming
  rpc ListOrders(ListOrdersRequest) returns (stream Order);
  
  // Client streaming
  rpc BatchCreateOrders(stream CreateOrderRequest) returns (BatchCreateOrdersResponse);
  
  // Bidirectional streaming
  rpc OrderUpdates(stream OrderUpdateRequest) returns (stream OrderUpdateResponse);
}

// Messages
message Order {
  string id = 1;
  string user_id = 2;
  OrderStatus status = 3;
  repeated OrderItem items = 4;
  Money total = 5;
  google.protobuf.Timestamp created_at = 6;
}

message OrderItem {
  string product_id = 1;
  int32 quantity = 2;
  Money price = 3;
}

message Money {
  string currency = 1;
  int64 amount = 2; // в минимальных единицах (центы)
}

enum OrderStatus {
  ORDER_STATUS_UNSPECIFIED = 0;
  ORDER_STATUS_PENDING = 1;
  ORDER_STATUS_PAID = 2;
  ORDER_STATUS_SHIPPED = 3;
  ORDER_STATUS_DELIVERED = 4;
  ORDER_STATUS_CANCELLED = 5;
}

message GetOrderRequest {
  string id = 1;
}

message CreateOrderRequest {
  string user_id = 1;
  repeated OrderItemInput items = 2;
}

message OrderItemInput {
  string product_id = 1;
  int32 quantity = 2;
}

message ListOrdersRequest {
  string user_id = 1;
  int32 page_size = 2;
  string page_token = 3;
}

message BatchCreateOrdersResponse {
  repeated Order orders = 1;
  int32 failed_count = 2;
}
```

---

## Вопросы на собеседовании

1. **Как проектируете REST API?**
   - Ресурсы как существительные
   - HTTP методы для операций
   - Правильные статус коды
   - Версионирование
   - Документация (OpenAPI)

2. **REST vs GraphQL - когда что?**
   - REST: простые CRUD, кэширование, public API
   - GraphQL: сложные связи, mobile (экономия трафика)

3. **Как версионировать API?**
   - URL (/v1/), Header, Query
   - Новая версия при breaking changes
   - Поддержка старых версий

4. **Что такое идемпотентность?**
   - Повторный вызов даёт тот же результат
   - GET, PUT, DELETE идемпотентны
   - POST - нет (используем Idempotency-Key)

5. **Как реализовать пагинацию?**
   - Offset-based: page, limit (простой, но медленный)
   - Cursor-based: cursor (быстрый, для real-time)

6. **Как обрабатывать ошибки в API?**
   - Правильные HTTP статус коды
   - Структурированный error response
   - Код ошибки, сообщение, детали

7. **Что такое HATEOAS?**
   - Hypermedia в ответах
   - Ссылки на связанные ресурсы и действия
   - Клиент не хардкодит URL

8. **Как защитить API?**
   - Аутентификация (JWT, OAuth)
   - Rate limiting
   - Input validation
   - HTTPS

9. **Что такое OpenAPI/Swagger?**
   - Спецификация для описания REST API
   - Генерация документации
   - Генерация клиентов/серверов
   - Contract-first подход

10. **gRPC vs REST?**
    - gRPC: бинарный, HTTP/2, streaming, internal
    - REST: текстовый, HTTP/1.1, простой, public
